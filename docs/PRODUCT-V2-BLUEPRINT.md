# SyncBOARD v2 — Blueprint de Produto (SaaS)

> Planta-baixa para recomeçar do zero, num repositório novo, com fundação de
> **produto multi-tenant** na Azure, **reaproveitando o visual** do app atual e
> **portando** a lógica de domínio que já está madura. Documento auto-contido:
> pode ser entregue a um chat/dev novo como contexto inicial.

---

## Stack em uma olhada (quem é quem)

| Peça | Escolha | Onde roda |
|---|---|---|
| **Backend/API** | **NestJS** (TypeScript, adapter Fastify) | **Azure Container Apps** (container sempre ligado, sem cold start) |
| **Banco** | **PostgreSQL + Prisma** | **Azure Database for PostgreSQL** |
| **Login/usuários** | **Clerk** (Organizations = Workspaces) | serviço do Clerk (o backend valida o token dele) |
| **Front** | **React + Vite** (o visual atual) | **Azure Static Web Apps** |
| **Realtime** | WebSocket (Nest) → Azure SignalR ao escalar | Azure |
| **Arquivos** | Azure Blob Storage | Azure |
| **Segredos** | Azure Key Vault | Azure |

**Fluxo de uma request:** usuário loga no **Clerk** (front) → recebe token com o
workspace ativo → chama a **API NestJS** com o token → Nest **valida o token**,
descobre usuário + workspace e um *guard* injeta o `TenantContext` → toda query
no **Postgres** (Prisma) já sai filtrada por workspace (isolamento). Um **webhook
do Clerk** espelha `User`/`Workspace`/`Membership` no Postgres.

---

## 0. Contexto e objetivo

O SyncBOARD é um quadro de tarefas (Kanban) com um diferencial: um **fluxo de
homologação** (uma etapa de revisão/aprovação por um homologador designado antes
de publicar) e um **agente de IA** que opera o quadro via API. Hoje ele roda como
**ferramenta interna** de uma empresa (tenant único, whitelist de e-mail). 

**Objetivo da v2:** transformá-lo num **produto SaaS vendável** — multi-tenant,
com cadastro/organizações/papéis, cobrança e onboarding — mantendo o visual atual
e a lógica difícil já resolvida, mas sobre uma fundação limpa que suporte escala
de produto. Infra permanece na **Azure** (já paga pela empresa).

### Por que recomeçar (e não refatorar)
A base atual foi feita para um tenant só: whitelist de e-mail, role única
(`travelcash_user`), documentos CosmosDB denormalizados (comentários/anexos/
histórico embutidos na tarefa), HTML de apresentação gravado no banco, e um
pipeline de deploy frágil (repo de deploy separado, cópia manual). Nada disso é
fundação de produto. O que **vale preservar** é invisível: as **regras de
domínio** (máquina de homologação, concorrência otimista, reconciliação de
realtime, auditoria/provência). Essas a gente **porta como gabarito**, não copia.

---

## 1. Princípios

1. **Multi-tenant desde a primeira linha.** Todo dado pertence a um `workspace`.
2. **Repositório único, um pipeline de deploy.** Fim da cópia entre repos.
3. **Reaproveitar o visual, reconstruir a fundação.** Componentes/design system
   vêm do `web/` atual; dados, auth, API e deploy nascem limpos.
4. **Dados relacionais e estruturados.** Nada de HTML de apresentação no banco;
   render é responsabilidade do front.
5. **Portar a lógica difícil conscientemente.** Reescrever entendendo cada regra,
   com o código atual ao lado como referência.
6. **Fatia vertical primeiro.** Algo vivo de ponta a ponta antes de portar tudo.
7. **Construir em paralelo.** O app atual segue no ar até a v2 empatar.

---

## 2. Decisões de arquitetura (com alternativas)

| # | Decisão | Escolha | Alternativa | Porquê |
|---|---------|---------|-------------|--------|
| 1 | Monorepo | **pnpm + Turborepo** | Nx | Simples, rápido, padrão de mercado |
| 2 | Frontend | **Reusar React + Vite + TS** (`web/` atual) | Next.js | Reuso máximo do visual; zero re-trabalho de tela |
| 3 | Backend | **NestJS (TS)** em container | Fastify; Azure Functions v4 | Estrutura (módulos, DI, guards) escala bem p/ produto |
| 4 | Banco | **PostgreSQL + Prisma** | Cosmos | Relacional = multi-tenant, relatórios, migrations tipadas |
| 5 | Auth | **Clerk** (orgs/convites/papéis prontos) | Entra External ID (all-Azure) | Velocidade de produto; orgs e SSO prontos |
| 6 | Realtime | **Azure SignalR** | Postgres LISTEN/NOTIFY + WS | Nativo Azure, já dominado |
| 7 | Arquivos | **Azure Blob Storage** | S3-compat | Nativo Azure |
| 8 | Hospedagem | **Azure Container Apps** (api) + **Static Web Apps** (web) | App Service | Containers, escala a zero, um pipeline |
| 9 | Cobrança | **Stripe** (fase posterior) | Paddle | Padrão SaaS, bom p/ B2B |

> **Decisões cravadas (3 e 5):** **Backend = NestJS** e **Auth = Clerk**.
> Rationale resumido abaixo; detalhe nas Seções 3 e 8.
>
> - **Backend NestJS (em Container Apps, adapter Fastify):** maturidade de
>   estrutura (módulos, DI, guards p/ multi-tenancy e papéis), servidor
>   persistente que lida bem com pool de conexões Postgres, WebSocket/realtime e
>   jobs de fundo (Stripe/filas), e ecossistema de produto pronto. Container não
>   tem cold start (ver `CONCEITOS.md`). Functions v4 ficaria barato parado mas
>   sofre com cold start, pool de conexão e estrutura fina — bom p/ tool interno,
>   fraco p/ produto.
> - **Auth Clerk:** Organizations = Workspaces prontos (membros, convites,
>   papéis), login social/MFA e UI prontos, caminho de SSO enterprise nos planos
>   pagos. Grátis para começar (ver `CONCEITOS.md`).
> - **Saída all-Azure (só se compliance exigir identidade 100% dentro da Azure):**
>   trocar por **Azure Functions v4 (TS)** + **Entra External ID**. O resto do
>   blueprint não muda.

---

## 3. Stack escolhida (resumo)

- **Linguagem:** TypeScript em tudo (front, back, shared).
- **Front:** React 18 + Vite 5 + design system atual (tokens/tema do `web/`).
- **Back:** NestJS (REST + WebSocket gateway), Prisma, zod para validação.
- **Banco:** Azure Database for PostgreSQL (Flexible Server).
- **Auth:** Clerk (organizations = workspaces, convites, papéis, SSO futuro).
- **Realtime:** Azure SignalR (ou gateway WS do Nest no MVP).
- **Arquivos:** Azure Blob Storage (SAS por workspace).
- **Infra:** Azure Container Apps + Static Web Apps; segredos no Key Vault.
- **CI/CD:** GitHub Actions (um workflow, build+test+deploy por stage).

---

## 4. Estrutura do monorepo

```
syncboard/
├─ apps/
│  ├─ web/                 # React + Vite (visual reaproveitado)
│  └─ api/                 # NestJS (REST + WS + agent API)
├─ packages/
│  ├─ shared/             # tipos, contratos (zod), constantes de domínio
│  ├─ db/                 # schema Prisma + client + migrations
│  └─ ui/                 # (opcional) componentes/design system extraídos
├─ infra/                 # IaC (Bicep/Terraform) dos recursos Azure
├─ .github/workflows/     # um pipeline
├─ turbo.json
└─ pnpm-workspace.yaml
```

Contratos de API vivem em `packages/shared` (schemas zod) e são a fonte única de
verdade para front e back (tipos derivados).

---

## 5. Multi-tenancy

**Modelo:** `Workspace` (o tenant) é o topo do isolamento. Usuários participam de
workspaces via `Membership` com um `role`. **Todo** dado de domínio carrega
`workspaceId`.

**Isolamento (defesa em profundidade):**
1. **Na borda:** o token (Clerk) traz o `orgId`/workspace ativo; um **Guard** do
   Nest injeta um `TenantContext { workspaceId, userId, role }` em cada request.
2. **No acesso a dados:** um `PrismaService` com escopo de tenant que **sempre**
   filtra por `workspaceId` (um middleware/extension do Prisma que injeta o filtro
   e rejeita queries sem ele).
3. **No banco (opcional, recomendado):** **Row-Level Security** no Postgres por
   `workspaceId`, como rede de segurança final.

**Papéis (MVP):** `owner`, `admin`, `member`. (Homologador é uma *designação por
tarefa*, não um papel global.)

---

## 6. Modelo de dados (Postgres/Prisma)

Tabelas principais (campos essenciais; `id` uuid, `createdAt`, `updatedAt` em
todas; FKs com `workspaceId`):

- **Workspace** — `id, name, slug, plan, stripeCustomerId, defaultSkin`
  (`'padrao' | 'alto-contraste'`; skin padrão da empresa; ver Seção 7.1)
- **User** — `id, clerkUserId, email, name, avatarUrl` (identidade global)
- **Membership** — `workspaceId, userId, role, uiSkin` (`uiSkin` = override de skin
  do usuário naquele workspace; `null` = herda `defaultSkin`; único por par).
  *Tema (claro/escuro) é eixo à parte, guardado local no front — não no banco.*
- **Project** — `workspaceId, name, color`
- **Task** — `workspaceId, projectId, numericId (por workspace), title,
  description, status(enum), priority, progress, missingToComplete,
  dueDate, order, version (concorrência), createdById`
- **TaskAssignee** — `taskId, userId` (N responsáveis; tabela de junção)
- **Homologation** — `taskId, reviewerId, state, decidedAt` (o ciclo de revisão)
- **Comment** — `taskId, authorId, bodyJson (estruturado, não HTML), createdAt,
  editedAt`
- **CommentMention** — `commentId, userId`
- **Attachment** — `workspaceId, taskId|commentId, blobUrl, name, contentType,
  size`
- **ActivityLog** — `workspaceId, taskId, actorId, type, dataJson, createdAt`
  (auditoria estruturada; substitui o "history" com HTML)
- **AssignmentHistory** — `taskId, actorId, fromJson, toJson, at` (provência)
- **Notification** — `workspaceId, userId, type, taskId, dataJson, readAt`
- **AgentKey** — `workspaceId, name, hash, lastUsedAt, revokedAt` (chaves do
  agente por workspace; guarda só o hash)

**Regras herdadas que o schema materializa:**
- `numericId` por workspace (sequência por tenant, não global).
- `version` (int) para concorrência otimista (substitui o `_etag` do Cosmos).
- Comentários/anexos/histórico **em tabelas próprias** (resolve o limite de 2MB e
  a contenção do doc único do Cosmos).
- **Nada de HTML** no `bodyJson`/`dataJson` — estrutura; o front renderiza.

---

## 7. Domínio a portar (regras a preservar)

Do app atual, portar como **regras de negócio testadas** (referência:
`api/shared/homologation.js`, `reviewerGuard.js`, `notificationProgress.js`,
`taskProvenance.js`, `web/src/lib/reconcile.ts`):

1. **Máquina de status:** `todo → stopped → inprogress → homologation →
   publication → done` (transições válidas explícitas).
2. **Homologação:** entra em `homologation` exigindo **homologador designado e
   cadastrado**; decisões `approve | reject | forward`; **só o homologador
   designado decide** (aprovação é sempre humana — o agente nunca homologa).
3. **Concorrência otimista:** cliente envia `expectedStatus` + `version`; servidor
   rejeita com **409** se mudou. (Antes era ETag/412→409.)
4. **Provência/auditoria:** solicitante derivado da autenticação (nunca do
   payload); `AssignmentHistory` a cada troca de responsáveis; `ActivityLog`
   estruturado.
5. **Realtime + reconciliação:** eventos `taskCreated/Updated/Deleted/reordered`;
   guarda de reconciliação (versão de estágio de notificação + "ack" monotônico)
   para não aplicar updates obsoletos de outras abas.

---

## 7.1 Theming / Skins (aparência modular)

> **Fonte da verdade visual:** `docs/DESIGN-SYSTEM.md` (design system do SyncBoard,
> com tokens, as 5 fontes, as duas skins e os componentes). Esta seção define só
> **como** esse design vira arquitetura; os **valores** vêm de lá.

O quadro veste **"roupas" (skins)** sobre os **mesmos dados, na mesma posição** da
tela. **Isso já existe na marca:** o design system entrega **dois modos de
layout** — **Padrão (Moderno)** e **Alto Contraste (Neubrutalismo Arredondado)** —
que "compartilham integralmente a mesma paleta, tipografia, estrutura de navegação
e posicionamento de dados". Ou seja, as **duas primeiras skins já estão
especificadas**; a arquitetura só precisa nascer desacoplada para suportá-las (e
as próximas) de graça.

### Dois eixos independentes
- **Tema** (`data-theme`): **claro / escuro** — preferência guardada localmente.
- **Skin** (`data-skin`): **padrao / alto-contraste** — preferência de produto
  (por workspace/usuário, ver Seção 6).

São **ortogonais**: 2 skins × 2 temas = **4 combinações**, todas válidas. O
componente não conhece nenhum dos dois; lê só tokens.

### O que é FIXO (compartilhado entre todas as skins)
Paleta de marca e de estado, as **5 fontes por papel** (Syne=marca,
Bebas Neue=título de página, Plus Jakarta Sans=títulos/labels/botões,
DM Sans=corpo/cards, Space Mono=códigos/%/horários), a escala de espaçamento
`4/8/12/16/24/32`, a navegação (sidebar navy, top bar) e a **posição de todo
dado**. Skin **não toca** nisso.

### O que a SKIN controla (contrato fechado de tokens)
Só estes tokens mudam entre skins — nada mais:
```
--border-width       espessura da borda
--border-role        papel que vira borda (outline-variant | ink)
--shadow-style       ambiente c/ blur | sólida deslocada sem blur
--radius-set         conjunto de raios aplicado
--motion             curva + duração + "física" da interação
--surface-treatment  opaca | translúcida (backdrop-blur)
```

**Skin `padrao` (default):** borda `1px outline-variant`; raios `6/10/12/16/20 +
full`; top bar translúcida (`backdrop-blur`); sombra ambiente (`xs/sm/md`),
transição `180ms cubic-bezier(.2,0,0,1)`.

**Skin `alto-contraste`:** borda `2px solid ink`; raios `6/10/12/16 + 9999`;
sombra **sólida deslocada sem blur** (`2px 2px 0` em etiquetas/filtros/colunas,
`3–4px` controles, `6px` modais); física tátil em 2 etapas (hover eleva, clique
zera) `80ms linear`.

```css
/* contrato: estes tokens SEMPRE existem; cada skin só muda o VALOR */
[data-skin=padrao]         { --border-width:1px; --border-role:var(--outline-variant);
                             --shadow-style:ambient; --surface-treatment:translucent }
[data-skin=alto-contraste] { --border-width:2px; --border-role:var(--ink);
                             --shadow-style:hard-offset; --surface-treatment:opaque }
```

**Regra de ouro:** dado e lógica **nunca** sabem qual tema/skin está ativo.
Componente consome `var(--token)` — zero hex, zero px mágico, zero `box-shadow`
literal. Trocar skin = trocar o atributo no `<html>`; zero re-render, zero remonte.

**Movimento:** base compartilhada (`state-change 80ms linear`, `surface-enter
150ms`, `surface-exit 120ms`); a skin modula a física. Sempre respeitar
`prefers-reduced-motion`.

### Níveis além da skin (fora do MVP)
1. **Skin** — mesma estrutura/posição, muda estilo. **É o escopo de agora** (as 2 acima).
2. **View preset** — muda o *arranjo* dos mesmos dados (kanban ↔ lista ↔ timeline).
   Feature de venda; roadmap pós-núcleo (Fase 1+).
3. **Dashboard modular** (blocos arrastáveis) — bem depois, se um dia.

**Limite do escopo "skin":** enquanto a diferença for **só aparência**, é um
arquivo de tokens e nada mais. Se uma skin precisar mudar **estrutura**, aí vira
**variante de componente** via um pequeno *registry* — só quando aparecer a
necessidade, nunca antecipado.

**Investimento-chave:** **travar o contrato de tokens cedo** (o conjunto FIXO + os
6 tokens de skin). É o que faz a 3ª, 4ª… skin saírem de graça. Marca intocável: o
cubo 3×3 e o wordmark vêm dos SVGs do kit (`/brand/`), geometria preservada; skin
muda o fundo atrás da marca, nunca a marca.

---

## 8. Autenticação & autorização

- **Clerk** provê identidade + **Organizations = Workspaces** (convites, papéis,
  troca de org ativa, SSO futuro). O front usa o SDK do Clerk; o back valida o
  JWT do Clerk e extrai `userId` + `orgId`.
- **Mapeamento:** webhook do Clerk cria/atualiza `User` e `Workspace`/`Membership`
  locais (fonte de verdade de domínio continua no nosso Postgres).
- **Autorização:** Guards do Nest por papel + por posse de recurso (o recurso tem
  que ser do `workspaceId` do contexto).
- **Alternativa all-Azure:** Entra External ID (AD B2C) no lugar do Clerk — mesma
  forma (JWT → TenantContext), mais trabalho de montar orgs/convites.

---

## 9. Realtime

- MVP: **WebSocket gateway do NestJS** (um canal por workspace; eventos de tarefa).
- Escala: **Azure SignalR** em modo serverless (o que o app já usa), publicando os
  mesmos eventos. Portar a guarda de reconciliação do front (`reconcile.ts`).

---

## 10. API do agente (DOT) + MCP

Reaproveitar a **Fase 2** já construída, agora multi-tenant:

- Endpoints `/api/agent/*` (listar/criar/atualizar/comentar), **chave por
  workspace** (`AgentKey`, guarda só o hash; header `x-agent-key`).
- **Menor privilégio:** o agente não homologa.
- **Servidor MCP** (`apps/mcp` ou pacote) envolvendo os endpoints como tools, para
  conectar no ChatGPT/Dots. Já existe um protótipo (streamable HTTP, token no
  header ou na URL) que aponta pra API — basta apontar pro backend novo.
- **Auditoria:** toda ação do agente entra no `ActivityLog` atribuída ao
  usuário-agente do workspace.

---

## 11. Infra & deploy (Azure, um pipeline)

- **IaC** em `infra/` (Bicep ou Terraform): Postgres Flexible Server, Container
  Apps Environment, Static Web App, SignalR, Storage, Key Vault, Container
  Registry.
- **Segredos** no **Key Vault** (connection strings, chaves do Stripe/Clerk);
  nada de segredo no repo.
- **CI/CD** (GitHub Actions, um workflow): lint + typecheck + testes → build das
  imagens → deploy `api` (Container Apps) e `web` (Static Web Apps) → migrations
  Prisma. Stages `dev`/`staging`/`prod` por branch/approval.
- **Migrations** versionadas (Prisma Migrate), rodadas no deploy.

---

## 12. Segurança (produto)

- Isolamento de tenant em 3 camadas (Guard + Prisma scoped + RLS).
- Validação de entrada com **zod** em toda borda.
- **Rate-limit** por IP e por chave de agente.
- Segredos no Key Vault; rotação de chaves de agente (gerar/revogar).
- Anexos: SAS com escopo e expiração; verificação de content-type.
- LGPD/GDPR: exportar/apagar dados por workspace; trilha de auditoria.
- Revisão de segurança antes do go-live (checklist dedicado).

---

## 13. Observabilidade & qualidade

- **Logs/tracing:** Application Insights / OpenTelemetry.
- **Erros:** Sentry (front + back).
- **Testes:** Vitest (unit/integração), Playwright (e2e das jornadas-chave).
- **Qualidade:** ESLint + Prettier + typecheck no CI como *gate* de PR.
- **Seed/fixtures** de workspace de demonstração.

---

## 14. Roadmap por fases

**Fase 0 — Fundação (fatia vertical fina)**
Monorepo + IaC mínima + Postgres + Prisma + Clerk + NestJS + web plugado. Jornada
viva: **login → criar/entrar num workspace → listar e criar tarefa** (realtime
básico). Deploy automatizado funcionando. *Critério:* algo real no ar, multi-tenant.

**Fase 1 — Núcleo do quadro**
CRUD de tarefas, projetos, drag-drop, ordenação, status, filtros, realtime
completo com reconciliação. Portar o visual do board.

**Fase 2 — Fluxo rico**
Homologação (designação + decisões), comentários estruturados + menções, anexos
(Blob), notificações/badges, auditoria (`ActivityLog`).

**Fase 3 — Agente (DOT) + MCP**
API do agente multi-tenant, chaves por workspace, servidor MCP, guard de menor
privilégio, auditoria do agente.

**Fase 4 — Camada de produto**
Onboarding, papéis/permissões finos, **planos e cobrança (Stripe)**, limites por
plano, página de admin do workspace, convites.

**Fase 5 — Go-to-market**
Observabilidade, revisão de segurança, performance, i18n (pt/en), landing/marketing,
termos/privacidade, trial.

---

## 15. Primeira fatia vertical (definição de "pronto" da Fase 0)

- [ ] Monorepo (pnpm+turbo) com `apps/web`, `apps/api`, `packages/{shared,db}`.
- [ ] Prisma com `Workspace, User, Membership, Project, Task` + migration inicial.
- [ ] Clerk integrado: login e seleção/criação de organização (workspace).
- [ ] API Nest: `TenantContext` guard + `GET/POST /tasks` escopados por workspace.
- [ ] Web: tela de login (Clerk) + board mínimo listando/criando tarefa (visual atual).
- [ ] Realtime básico: criar tarefa aparece em outra aba do mesmo workspace.
- [ ] CI/CD: push → deploy automático de `web` e `api` na Azure; migration roda.
- [ ] Dois workspaces de teste não enxergam dados um do outro (isolamento provado).

---

## 16. O que reusar vs reconstruir

| Reusar (copiar/adaptar) | Reconstruir (limpo) |
|---|---|
| Design system: tokens, tema, CSS, componentes do `web/` | Modelo de dados (relacional, multi-tenant) |
| Conhecimento das regras (status, homologação, concorrência, reconciliação) | Autenticação (produto, orgs) |
| Protótipo do servidor MCP (aponta p/ nova API) | API (NestJS/TS, limpa) |
| UX/fluxos de tela já validados | Deploy (um repo, um pipeline, IaC) |

---

## 17. Decisões & riscos

**Cravadas:**
- **Backend = NestJS** (adapter Fastify) em Azure Container Apps. *(ver Seção 2/3)*
- **Auth = Clerk** (Organizations = Workspaces). *(ver Seção 2/8)*
- **Banco = PostgreSQL + Prisma.** *(ver Seção 2/6)*

**Em aberto (decidir no caminho):**
- **Realtime:** começar com WS do Nest e migrar p/ SignalR, ou já ir de SignalR?
  (Recomendo WS no MVP, SignalR quando escalar.)
- **Migração de dados do app atual:** provavelmente **não migrar** (começar limpo);
  se precisar, script de importação por workspace numa fase posterior.
- **Nome/branding do produto** (hoje carrega "travelcash"/"SyncBOARD").
- **Clerk grátis:** conferir o teto de membros por organização no plano grátis se
  um workspace passar de ~5–10 pessoas (ver `CONCEITOS.md`).

**Desktop (futuro, opcional):** se quisermos um app de Windows/Mac, **embrulhar o
mesmo app web** com **Tauri** (leve) ou Electron → vira `.exe`/instalável, **um
codebase só**, mesma API. Não construir um app nativo separado. Alternativa ainda
mais leve: PWA (instalável direto do navegador). Decisão: **web-first**; desktop é
uma casca posterior, não um produto à parte.

---

## 18. Fase 0 — passo a passo sequenciado (checklist inicial)

Ordem sugerida para sair do zero até a fatia vertical no ar. Faça de cima para
baixo; cada bloco é um commit (ou PR) pequeno.

**A. Esqueleto do repo**
1. [ ] Criar repo novo + `pnpm init` + `pnpm-workspace.yaml` + Turborepo.
2. [ ] Pastas `apps/web`, `apps/api`, `packages/shared`, `packages/db`, `infra`.
3. [ ] TypeScript base, ESLint + Prettier, `turbo.json` (dev/build/lint/test).
4. [ ] `.env.example` + leitura de config (zod) em cada app.

**B. Banco (packages/db)**
5. [ ] Prisma init apontando p/ Postgres (local via Docker para dev).
6. [ ] Schema inicial: `Workspace, User, Membership, Project, Task` (+ enums de
   status e papel; `version` na Task).
7. [ ] Primeira migration + client gerado + seed de 2 workspaces de teste.

**C. Backend (apps/api — NestJS)**
8. [ ] Nest + adapter Fastify + `PrismaModule`.
9. [ ] Integração Clerk: validação do JWT (middleware/guard) → extrai `userId` +
   `orgId`.
10. [ ] `TenantContext` guard global: injeta `{ workspaceId, userId, role }`.
11. [ ] `PrismaService` com escopo de tenant (filtro `workspaceId` automático).
12. [ ] Webhook do Clerk: cria/atualiza `User`/`Workspace`/`Membership` locais.
13. [ ] `TasksModule`: `GET /tasks` e `POST /tasks` (escopados por workspace,
   validados com zod do `packages/shared`).

**D. Frontend (apps/web)**
14. [ ] Trazer design system do `web/` atual (tokens, tema, componentes base).
15. [ ] Clerk no front: login + seletor/criação de organização (workspace).
16. [ ] Tela de board mínima: listar e criar tarefa (consumindo a API).

**E. Realtime (mínimo)**
17. [ ] WS gateway no Nest por workspace; emitir `taskCreated`.
18. [ ] Front assina e insere a tarefa nova ao vivo (teste com 2 abas).

**F. Infra & deploy (infra + CI/CD)**
19. [ ] IaC mínima (Bicep/Terraform): Postgres, Container Apps env, Static Web App,
   Key Vault, Container Registry.
20. [ ] GitHub Actions: lint+typecheck+test → build imagem `api` → deploy
   `api` (Container Apps) e `web` (SWA) → rodar migration.
21. [ ] Segredos no Key Vault (Postgres, Clerk).

**G. Prova de fundação**
22. [ ] Logar, criar workspace, criar tarefa — tudo no ambiente deployado.
23. [ ] **Isolamento provado:** dois workspaces não enxergam dados um do outro.

> Ao concluir F+G, a Fase 0 está "pronta" (ver Seção 15). A partir daí, Fase 1
> (núcleo do board) portando o visual e as regras do app atual.

---

### Como usar este documento
Leve-o para o repositório novo como `docs/BLUEPRINT.md` (junto com
`CONCEITOS.md`) e comece pela **Seção 18 (passo a passo) / Seção 15 (critério de
pronto)**. Cada fase vira um épico; a fatia vertical primeiro, o resto portando
com o código atual como gabarito.
