# SyncBoard — Design System (bundle)

Implementação de referência do design system descrito em
[`../DESIGN-SYSTEM.md`](../DESIGN-SYSTEM.md) e da **Seção 7.1** (Theming/Skins) do
[`../PRODUCT-V2-BLUEPRINT.md`](../PRODUCT-V2-BLUEPRINT.md). Sirva de gabarito para o
front novo (`apps/web`): copie `tokens.css` como base do tema e reproduza os
componentes a partir destas sticker sheets.

## Arquivos
- **`tokens.css`** — o **contrato de tokens**. É o coração do sistema:
  - *Fixo* (compartilhado por toda skin, muda só por tema): paleta, estados, as 5
    fontes, espaçamento, raios, foco.
  - *Skin* (conjunto fechado que a "roupa" controla): `--border-width`,
    `--border-role`, `--shadow-*`, `--radius-*`, `--motion-*`, `--surface-blur`.
- **`components.css`** — componentes canônicos; consomem **só** `var(--token)`
  (zero hex, zero px mágico, zero `box-shadow` literal).
- **`components/*.html`** — sticker sheets vivas, com marcadores
  `<!-- COMPONENT: nome -->`. Cada uma tem toggle de **Tema × Skin** no topo.

## Dois eixos independentes
- **Tema** → `data-theme="light|dark"` (preferência local do usuário).
- **Skin** → `data-skin="padrao|alto-contraste"` (preferência de produto).

São ortogonais: **2 skins × 2 temas = 4 combinações**, todas válidas. Defina os dois
no `<html>`, ex.: `<html data-theme="light" data-skin="padrao">`.

## As duas skins
| Token | `padrao` (Moderno) | `alto-contraste` (Neubrutalismo) |
|---|---|---|
| `--border-width` | 1px | 2px |
| `--border-role` | `outline-variant` | `outline` (ink) |
| `--shadow-*` | ambiente (blur) | sólida deslocada (sem blur) |
| `--motion` | 180ms cubic | 80ms linear, física tátil 2 etapas |
| `--surface-blur` | translúcida | opaca |

Uma skin nova = copiar um destes blocos em `tokens.css` e trocar **só** esses
valores. Nunca adicionar token fora do contrato, remarcar HTML ou mudar posição.

## Componentes
- `components/badge.html` — `badge-status`, `badge-numeric`, `badge-dot`
- `components/button.html` — `button-primary`, `button-with-icon`, `button-icon`
- `components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- `components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
- `components/typography.html` — `typography-display`, `typography-body`, `typography-label`

## Como visualizar
Abra qualquer `components/*.html` no navegador (as sheets puxam as fontes do Google
Fonts e os ícones Phosphor via CDN). Use o toggle no topo para alternar tema e skin.

> As sheets são **referência**, não o produto. No `apps/web` real, os mesmos
> tokens viram CSS vars (+ config do Tailwind) e os componentes viram React.
