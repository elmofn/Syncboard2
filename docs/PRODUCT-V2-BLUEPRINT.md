# SyncBOARD v2 — Blueprint de Produto (SaaS)

> Planta-baixa para recomeçar do zero, num repositório novo, com fundação de
> **produto multi-tenant** na Azure, **reaproveitando o visual** do app atual e
> **portando** a lógica de domínio que já está madura. Documento auto-contido:
> pode ser entregue a um chat/dev novo como contexto inicial.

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

> As escolhas 3 e 5 são as mais "trocáveis". Se quiser **tudo nativo Azure**:
> backend em **Azure Functions v4 (TS)** e auth em **Entra External ID**. Se quiser
> **o mais rápido de validar**: NestJS + Clerk como está. O resto do blueprint não
> muda com essa troca.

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

- **Workspace** — `id, name, slug, plan, stripeCustomerId`
- **User** — `id, clerkUserId, email, name, avatarUrl` (identidade global)
- **Membership** — `workspaceId, userId, role` (único por par)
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

## 17. Riscos & decisões em aberto

- **Realtime:** começar com WS do Nest e migrar p/ SignalR, ou já ir de SignalR?
  (Recomendo WS no MVP, SignalR quando escalar.)
- **Auth:** Clerk (rápido, custo por MAU) vs Entra External ID (all-Azure, mais
  setup). Decidir pelo trade-off velocidade × "tudo em casa".
- **Backend:** NestJS (estrutura) vs Functions v4 (serverless puro, mais barato em
  idle). Decidir pelo apetite por estrutura × simplicidade serverless.
- **Migração de dados do app atual:** provavelmente **não migrar** (começar limpo);
  se precisar, script de importação por workspace numa fase posterior.
- **Nome/branding do produto** (hoje carrega "travelcash"/"SyncBOARD").

---

### Como usar este documento
Leve-o para o repositório novo como `docs/BLUEPRINT.md` e comece pela **Fase 0 /
Seção 15**. Cada fase vira um épico; a fatia vertical primeiro, o resto portando
com o código atual como gabarito.
