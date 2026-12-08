# Plano de 3 dias — Fatia vertical do Workspace

**Meta:** app multi-tenant no ar: **login → criar/entrar em workspace → board
listando e criando tarefas**, com isolamento provado e realtime básico.
**Fora de escopo agora:** homologação, comentários/anexos, agente/MCP, cobrança,
polimento. (Isso vem depois; ver `PRODUCT-V2-BLUEPRINT.md`.)

Stack: NestJS (Container Apps) + Clerk + PostgreSQL/Prisma + front React/Vite
(visual atual). Repo novo, monorepo pnpm/Turborepo.

---

## Pré-requisitos (destravar antes do Dia 1)
- [ ] Repositório novo criado (vazio) no GitHub.
- [ ] Conta **Clerk** criada + um application (Organizations **ON**).
- [ ] Azure: um **PostgreSQL Flexible Server** e um **Container Apps Environment**
  (+ Static Web App e Key Vault). Guardar connection string + chaves.

## Dia 1 — Fundação, dados e API
- [ ] Scaffold do monorepo: `apps/web`, `apps/api`, `packages/{shared,db}`,
  Turborepo, TS, ESLint/Prettier.
- [ ] **Prisma**: schema `Workspace, User, Membership, Project, Task` (+ enums,
  `version` na Task) → migration inicial → seed de 2 workspaces de teste.
- [ ] **NestJS** (adapter Fastify) + `PrismaModule`.
- [ ] **Clerk no back**: validar JWT → extrair `userId` + `orgId`.
- [ ] **TenantContext guard** (global) + `PrismaService` com filtro automático de
  `workspaceId`.
- [ ] `TasksModule`: `GET /tasks` e `POST /tasks` escopados por workspace.
- [ ] Rodando local (Postgres local via Docker).

## Dia 2 — Front e fluxo ponta a ponta
- [ ] Trazer o **design system** do `web/` atual (tokens, tema, componentes base).
- [ ] **Clerk no front**: login + criar/selecionar **organização (workspace)**.
- [ ] **Board mínimo**: listar e criar tarefa consumindo a API.
- [ ] **Webhook do Clerk** → cria/atualiza `User/Workspace/Membership` no Postgres.
- [ ] **Realtime mínimo**: WS gateway no Nest; tarefa nova aparece em outra aba.
- [ ] Teste local completo: logar → workspace → criar tarefa → ver ao vivo.

## Dia 3 — Deploy, prova e acabamento
- [ ] **Deploy**: `web` (Static Web Apps) + `api` (Container Apps) via GitHub
  Actions; **migration** roda no deploy.
- [ ] Segredos no **Key Vault** (Postgres, Clerk).
- [ ] **Prova de isolamento**: dois workspaces não veem dados um do outro.
- [ ] Caça-bugs e deixar **demo-ready**.

---

## Riscos ao prazo (onde o tempo some)
- Configuração de contas/Azure/DNS (não o código). Destravar nos pré-requisitos.
- Webhook do Clerk (se atrasar, dá pra criar `User/Workspace` no primeiro login
  como fallback e deixar o webhook pro Dia 3).
- Deploy/IaC: se apertar, o Dia 3 pode usar deploy manual primeiro e automatizar
  depois.

## Definição de "pronto"
Logar, criar workspace, criar e ver tarefas — **no ambiente deployado** — com dois
workspaces isolados. (= Seção 15 do blueprint.)
