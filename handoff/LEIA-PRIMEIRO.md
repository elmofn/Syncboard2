# Handoff — SyncBoard v2 (recomeço do zero)

Bundle auto-contido para iniciar o produto SaaS num **repositório novo**. Copie o
conteúdo desta pasta para `docs/` do repo novo e comece pela ordem abaixo.

## Leia nesta ordem
1. **`PRODUCT-V2-BLUEPRINT.md`** — a planta: stack (NestJS + Clerk + Postgres/Prisma
   na Azure), multi-tenancy, modelo de dados, fases e **Seção 7.1 (Theming/Skins)**.
   Comece pela **Seção 18** (passo a passo) com a **Seção 15** (definição de pronto).
2. **`DESIGN-SYSTEM.md`** — a identidade visual: tokens, as 5 fontes por papel, as
   duas skins (`padrao` / `alto-contraste`), e a anatomia das telas.
3. **`design-system/`** — a implementação de referência do design:
   - `tokens.css` — o **contrato de tokens** (copie como base do tema do front).
   - `components.css` + `components/*.html` — componentes canônicos; abra as sheets
     no navegador e use o toggle **Tema × Skin**. Veja `design-system/README.md`.
4. **`CONCEITOS.md`** — glossário (multitenancy, cold start, limites do Clerk grátis).

## Primeira ação no repo novo
Scaffold da **fatia vertical** (login → workspace → board com tarefas), seguindo a
Seção 18 do blueprint. O visual sai do `design-system/` (skin `padrao` primeiro).

## O que este bundle NÃO inclui (de propósito)
- Tickets/telas do app atual (`TC-*`, `UI-V2-*`) — histórico, não produto novo.
- Código do app atual. As **regras de domínio a portar** (homologação, concorrência,
  reconciliação de realtime) estão listadas na **Seção 7** do blueprint, com os
  caminhos dos arquivos-gabarito no repo antigo — puxe-os só na Fase 1+.
