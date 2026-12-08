---
name: "SyncBoard"
description: "Sistema de design do SyncBoard com dois modos de layout: Padrão (Moderno, com bordas sutis de 1px, cantos arredondados e sombras ambientes) e Alto Contraste (Neubrutalismo Arredondado, com bordas espessas de 2px em ink, sombras sólidas deslocadas e resposta tátil mecânica)."
---

# SyncBoard | Identidade visual
**Levantamento: 02/12/2026.** A tela pública de acesso foi conferida em produção. Para as telas internas, a referência é a [revisão da main consultada](https://github.com/techtravelcash/syncboard/commit/a8a40aacaa3bc0ac80afa73e95f297da4702f8d0) e o [workflow de publicação](https://github.com/techtravelcash/syncboard/blob/a8a40aacaa3bc0ac80afa73e95f297da4702f8d0/.github/workflows/azure-static-web-apps-purple-forest-04967e110.yml), que aponta para `web/` → `dist`. Não foi aberta sessão autenticada para esta revisão. Por isso, **“integrado”** significa que há referência no frontend consultado, não que cada tela interna foi conferida em produção. Nenhuma alteração foi feita no Syncboard.
## 1. Marca
- **Nome:** SyncBoard (grafia oficial com “Board” em Title Case e sem o sufixo NT). O nome histórico do projeto não faz parte da assinatura do produto.
- **Símbolo Fluxo:** cubo isométrico modular 3×3. Contorno navy; faces em lima, azul e neutro claro. O favicon usa as três faces chapadas, sem a grade, para preservar a leitura em escala pequena.
- **Assinatura horizontal:** cubo seguido do nome em **Liberation Sans Bold convertida em curvas**. Não depende de fonte instalada para renderizar. Proporção original **413,617 × 96**. Usar texto navy em fundo claro e texto claro sobre fundo escuro. As versões monocromáticas existem no kit, mas não substituem os SVGs coloridos usados no login.
- **Referência de aplicação do kit:** assinatura a partir de 176 px de largura quando houver espaço, símbolo completo a partir de 32 px, versão reduzida a partir de 16 px; respiro de 12 unidades no viewBox 96 × 96. Esses valores são diretrizes do kit, não garantias do layout atual: a sidebar React usa o símbolo completo a 28 × 28 px.
- **Login publicado:** painel institucional escuro à esquerda no desktop, com assinatura clara, cubo e a mensagem “Seu trabalho. Em sintonia.”; painel de acesso com “Bom ter você por aqui.”, botão Google e alternância de tema. O HTML inclui assinaturas móveis clara/escura e favicon embutidos. O slogan de rodapé é “Clareza em cada etapa.”
## 2. Cores em uso no código
### Marca, superfícies e ações
| Papel | Claro | Escuro | Uso |
|---|---|---|---|
| Navy `ink` | `#111827` | `#111827` | Base institucional; sidebar e chips ativos |
| Lima `accent` | `#D6F46A` | `#D6F46A` | Destaque com texto navy |
| Azul `action` / foco | `#244FDB` | `#244FDB` | Ação primária, links e contorno de foco; branco sobre azul nos botões |
| Fundo do app | `#F5F7FA` | `#111827` | Área de trabalho |
| Painéis e cards | `#FFFFFF` | `#1B2536` | Superfícies elevadas |
| Borda de painel | `#DCE2EA` | `#3B4A60` | Divisórias, cards e painéis |
| Borda forte | `#7B8798` | `#91A1B8` | Controles e ações secundárias |
| Texto principal | `#111827` | `#F5F7FA` | Títulos e conteúdo |
| Texto secundário | `#526174` | `#B5C1D0` | Metadados e instruções |
| Perigo `danger` | `#A62A24` | `#FFB6AD` | Ações destrutivas e erros, conforme o componente |
O tema escuro está implementado em CSS e no controle do frontend, apesar de o documento histórico o chamar de provisório. A implementação não equivale a homologação. Na aplicação React, o tema é aplicado via `data-theme` e a preferência é guardada localmente.
### Estados operacionais
| Estado | Fundo | Texto | Ícone (Phosphor) |
|---|---|---|---|
| Fila | `#EDF1F6` | `#495A70` | Tray |
| Parado | `#FFF1DD` | `#8C5000` | PauseCircle |
| Andamento | `#EAF0FF` | `#214CC8` | Spinner |
| Homologação | `#F2EAFB` | `#713AA3` | MagnifyingGlass |
| Publicação | `#E4F3ED` | `#17674D` | Rocket |
| Concluída | `#EDF1F6` | `#495A70` | CheckCircle; fora das colunas ativas |
| Erro | `#FFF0EE` | `#A62A24` | Token de feedback, não coluna |
Os badges usam texto e ícone além da cor. As cinco colunas do quadro usam um filete com a cor do estado. As cores de estado não devem ser confundidas com as séries sugeridas para gráficos.

```yaml
colors:
  ink: "#111827"
  on-ink: "#F5F7FA"
  accent: "#D6F46A"
  on-accent: "#111827"
  progress-track: "#CBD5E1"
  status-queue: "#EDF1F6"
  on-status-queue: "#495A70"
  status-paused: "#FFF1DD"
  on-status-paused: "#8C5000"
  status-progress: "#EAF0FF"
  on-status-progress: "#214CC8"
  status-review: "#F2EAFB"
  on-status-review: "#713AA3"
  status-publish: "#E4F3ED"
  on-status-publish: "#17674D"
  status-done: "#EDF1F6"
  on-status-done: "#495A70"
  status-error: "#FFF0EE"
  status-error-border: "#FF9488"
  on-status-error: "#A62A24"
  shadow-inverse-orange: "#FF6B1A"
  light:
    primary: "#244FDB"
    on-primary: "#FFFFFF"
    surface: "#F5F7FA"
    on-surface: "#111827"
    surface-container: "#FFFFFF"
    on-surface-container: "#111827"
    on-surface-variant: "#526174"
    outline: "#111827"
    outline-variant: "#94A3B8"
    danger: "#A62A24"
    on-danger: "#FFFFFF"
  dark:
    primary: "#244FDB"
    on-primary: "#FFFFFF"
    surface: "#111827"
    on-surface: "#F5F7FA"
    surface-container: "#1B2536"
    on-surface-container: "#F5F7FA"
    on-surface-variant: "#B5C1D0"
    outline: "#F5F7FA"
    outline-variant: "#475569"
    danger: "#FFB6AD"
    on-danger: "#111827"
```
## 3. Tipografia, componentes e composição
- **Fontes consolidadas do sistema (Google Fonts):**
  - **Syne 600** (`brand`): assinatura da marca **SyncBoard** no cabeçalho global e no login.
  - **Bebas Neue 400** (`page-title`): títulos principais de página em caixa alta (`QUADRO KANBAN`).
  - **Plus Jakarta Sans 700** (`column-title`, `label-lg`, `label-sm`, título da tarefa no modal): títulos de colunas, título da tarefa no detalhe (`24px`), títulos de seção do resumo (**Progresso**, **Estado**, **Prioridade**, **Projeto**, **Fluxo**) e **Atenção recebida**, nomes dos autores nos comentários, botões de ação (`Atenção (1)`, `Nova tarefa`, `Limpar`, `Recebido, vou olhar!`, `Salvar alterações`), abas e badge de contexto (`Tecnologia`).
  - **DM Sans 400** (`page-subtitle`, `task-title`, leitura e seletores): subtítulos de página, títulos dos cards no quadro, campos de busca/filtros/seletores, descrições (`20px`, incluindo trechos de código na mesma fonte), conteúdo do resumo (**Estado**, **Prioridade**, **Projeto**, **Fluxo** e nomes de pessoas em `body-lg`), comentários (texto, rótulo sem caixa alta e campo de entrada) e mensagem de **Atenção recebida** (`body-lg`).
  - **Space Mono 400/700** (`mono-tag`): códigos de tarefa (`TC-489`), contadores (`02 TAREFAS`, `7`, `3`, `5`), etiquetas do topo do modal (`12,5px`, sem sombra), faixas soldadas de papéis (**Solicitante**, **Responsáveis**, **Homologador** em 700), porcentagens (`40%`), horários (`Atualizado há 18 min` a `14px`, `Hoje · 11:12`) e iniciais nos avatares.
- **Geometria e proporção de viewport:** espaçamento `4/8/12/16/24/32 px`; cantos arredondados em escala consistente (`sm: 6px` em tags `TC-*`, contadores `02 TAREFAS` / `8`, badge `Tecnologia`, abas e botões compactos; `DEFAULT: 10px` em botões de ação, buscas e seletores; `md: 12px` em colunas do quadro com `overflow-hidden`, cards de tarefas, barra de filtros, cartões de pessoas/anexos e bloco de sprint; `lg: 16px` em modais e lightbox; `full: 9999px` em avatares, indicadores de ponto, barras de progresso e barra de rolagem). No desktop, o shell trava na altura da tela (`h-dvh`), mantendo cabeçalho superior, sidebar proporcional (`clamp(220px, 17vw, 260px)`) e barra de filtros sempre visíveis enquanto apenas a área das colunas rola.
- **Navegação:** sidebar navy com cubo, nome e seções Home, Quadro, Lista, Arquivados e Users; barra superior ponta a ponta com badge `Tecnologia` (`rounded-sm`), som, tema, sino e avatar circular `CS`. Nas larguras até 960 px, a sidebar vira menu lateral acionado pelo topo.
- **Home:** quatro KPIs de tarefas ativas, paradas, em homologação e em publicação; bloco de tarefas e área lateral de atenção. O grid de KPIs vira duas colunas até 960 px.
- **Quadro:** barra de busca e filtros (`rounded-md`) sem sombra externa, aplicando sombra individual (`2px 2px 0px`) em cada campo/controle de filtro arredondado. Colunas proporcionais (`clamp(204px, 15.5vw, 248px)`, `rounded-md overflow-hidden`) com rolagem horizontal (wheel, arraste e barra customizada com `border-radius: 9999px`) e coluna fantasma `+ Nova coluna` (`rounded-md`). Acima das colunas, uma **Edge Rail** dedicada exibe indicadores coloridos por estado (`rounded-sm`) para colunas fora da área visível (borda sólida, sem linha inferior, escala e opacidade proporcionais à proximidade). Cards (`rounded-md`) trazem código (`rounded-sm`), prioridade (`Crítica` com borda `status-error-border` e `rounded-sm`), título em DM Sans 400, barra de progresso unificada em azul `primary` (`rounded-full`), avatar circular, porcentagem e comentários.
- **Lista e Arquivados:** tabela para leitura e comparação de tarefas. Quadro e Lista compartilham busca e filtros por projeto, pessoa, prioridade e estado. **Pessoas** exibe avatar ou iniciais circulares quando não há foto de perfil.
- **Detalhe da tarefa (modal conectado aos cards):** modal amplo (`max-w-[1360px] h-[92dvh] rounded-lg`) com cabeçalho à esquerda trazendo **ID da tarefa** em azul `primary` (`TC-489`), **Projeto** (`CASHIA`), **Estado** (sem ícone) e **Prioridade**, todos em Space Mono `rounded-sm` **sem sombra**; à direita, `Solicitar atenção`, `Editar tarefa` (com ícone de lápis e rótulo por extenso), `Excluir tarefa` e fechar `×` (`rounded-sm`). Na coluna esquerda, título da tarefa (`24px` Plus Jakarta Sans 700) e descrição (`20px` DM Sans 400, incluindo trechos de código) ficam **sem caixa**, separados por linha sutil; na base, as abas **Comentários**, **Anexos** e **Histórico** (`rounded-sm`) iniciam fechadas e sobem ao clicar. Quando abertas, a barra exibe à direita o botão de recolher com seta para baixo (`v`, na mesma altura das abas) e, especificamente em **Comentários**, o botão **Expandir / Voltar**, que oculta apenas a descrição e mantém o título da tarefa visível no topo para estender a lista de comentários pelo restante da área. Os comentários usam linhas limpas sem borda ou caixa, com fundo alternado suave (`surface` e `surface-container`), divisória sutil, autor em Plus Jakarta Sans 700, horário em Space Mono e texto em DM Sans 400 recuado após o círculo de iniciais (alinhado ao nome), além de rótulo e campo de novo comentário (`rounded-sm`) também em DM Sans 400. Na coluna direita de resumo, **Solicitante** (`ink`), **Responsáveis** (`primary`, com quebra automática para múltiplos responsáveis) e **Homologador** (`accent`) usam blocos individuais (`rounded-md overflow-hidden`) com faixa de etiqueta soldada no topo; abaixo, **Progresso** (`rounded-full`), **Estado**, **Prioridade**, **Projeto** e **Fluxo** usam títulos em Plus Jakarta Sans 700 com linha sutil próxima ao título e conteúdo em DM Sans 400 (`body-lg`).
- **Login:** layout dividido no desktop com painel institucional escuro à esquerda (assinatura clara, cubo Fluxo em destaque, *“Seu trabalho. Em sintonia.”*) e painel de acesso à direita (*“Bom ter você por aqui.”*, botão Google, e-mail/senha, alternância de tema e rodapé *“Clareza em cada etapa.”*).
- **Movimento:** transições mecânicas de 80 ms; variações de progresso, modais, arraste, notificações e carregamento no CSS, respeitando `prefers-reduced-motion`.
- **Modos de layout do board (Padrão e Alto Contraste):** o SyncBoard compartilha integralmente a mesma paleta, tipografia, estrutura de navegação e posicionamento de dados entre duas opções selecionáveis de layout:
  - **Modo Padrão (Moderno):** bordas sutis de `1px` (`outline-variant`), cantos arredondados amplos (`6/10/12/16/20 px` + `full` em botões de ação, barras de progresso e pílulas de status), barra superior translúcida (`backdrop-blur-md`), cabeçalhos de coluna limpos com contador em pílula alinhado à direita e elevação ambiente suave (`shadow-xs` / `shadow-sm` / `shadow-md`) com transição fluida (`180ms cubic-bezier(0.2, 0, 0, 1)`).
  - **Modo Alto Contraste (Neubrutalismo Arredondado):** bordas espessas de `2px solid` em `ink` (`#111827` no claro; `#F5F7FA` no escuro), cantos arredondados (`6/10/12/16 px` + `9999px` em pílulas e avatares), sombras sólidas deslocadas sem desfoque (`2px 2px 0px` em etiquetas, filtros e colunas; `3px/4px` em botões e controles; `6px` em modais) e física tátil mecânica em duas etapas (hover eleva, clique zera a sombra) para máxima separação visual e contraste.

Icons: Phosphor

```yaml
typography:
  display-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 28px
    fontWeight: 800
    lineHeight: 34px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 22px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: -0.25px
  title-md:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: 0px
  column-title:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 18px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: 0px
  page-title:
    fontFamily: "Bebas Neue"
    fontSize: 38px
    fontWeight: 400
    lineHeight: 42px
    letterSpacing: 0.75px
  page-subtitle:
    fontFamily: "DM Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0px
  task-title:
    fontFamily: "DM Sans"
    fontSize: 15px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
  brand:
    fontFamily: "Syne"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: -0.25px
  mono-tag:
    fontFamily: "Space Mono"
    fontSize: 10.5px
    fontWeight: 400
    lineHeight: 14px
    letterSpacing: 0.5px
  body-lg:
    fontFamily: "DM Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "DM Sans"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 21px
    letterSpacing: 0px
  label-lg:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 13px
    fontWeight: 700
    lineHeight: 18px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Plus Jakarta Sans"
    fontSize: 11.5px
    fontWeight: 700
    lineHeight: 16px
    letterSpacing: 0.25px
```

```yaml
spacing:
  xs: 4px
  sm: 8px
  md: 12px
  lg: 16px
  xl: 24px
  2xl: 32px
```

```yaml
rounded:
  sm: 6px
  DEFAULT: 10px
  md: 12px
  lg: 16px
  user: 12px
  full: 9999px
```

```yaml
motion:
  state-change:
    duration: 80ms
    delay: 0ms
    timingFunction: linear
  surface-enter:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 120ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```
## 4. Assets criados pela Cashia
Caminhos abaixo relativos ao repositório. Os arquivos em `web/public/brand/` são servidos com prefixo `/brand/`. O [manifesto da marca](https://github.com/techtravelcash/syncboard/blob/a8a40aacaa3bc0ac80afa73e95f297da4702f8d0/web/public/brand/manifest.json) registra a origem TC-443, a revisão TC496 e os hashes dos vetores. A publicação da TC496 foi confirmada no histórico; a grafia está visível no login atual.
| Asset | Origem, aplicação e evidência |
|---|---|
| `logo-primary-dark.svg` | **TC-443/TC496.** Assinatura colorida com lettering claro para fundo escuro. Confirmada no painel desktop e entre as variantes mobile embutidas no login público; referenciada também em `Login.tsx`. |
| `logo-primary-light.svg` | **TC-443/TC496.** Assinatura colorida com lettering navy para fundo claro. Identificada na variante mobile clara embutida no HTML do login público. |
| `mark-primary.svg` | **TC-443/TC496.** Cubo modular colorido sem lettering; integrado à sidebar React (`Sidebar.tsx`), ao lado do nome textual. |
| `favicon.svg` | **TC-443/TC496.** Cubo simplificado para a aba; confirmado embutido no login e referenciado no `web/index.html`. No manifesto tem o mesmo hash de `mark-small.svg`. |
| `cube-assembly-512.gif` | **TC-461.** Montagem do cubo, 512 × 512, ciclo de cerca de seis segundos na entrega original. Integrada à área institucional do login; a tela pública usa recursos embutidos. |
| `cube-assembly-128.gif` | **TC-461.** Versão 128 × 128 para carregamento. Integrada a `CubeSpinner.tsx`: abertura/entrada no app e espera de dados da Home, Quadro, Lista e Arquivados, conforme código. |
| `cube-static-512.png` | **TC-461.** Frame estático 512 × 512, previsto para movimento reduzido no login público. O PNG quadrado embutido foi identificado no login; não há troca para esse arquivo no componente de loading React inspecionado. |
| Avatar da Cashia | **TC-472.** Foto da identidade da Cashia reaproveitada como imagem de perfil Google. A aplicação no Syncboard foi confirmada em 08/10. É um asset de perfil, não do kit `/brand/`; a permanência da mesma foto não foi reconfirmada nesta revisão. |
**Variantes entregues no kit, sem uso identificado nas referências atuais examinadas:** `logo-primary-mono-light.svg`, `logo-primary-mono-dark.svg` (assinaturas monocromáticas); `mark-primary-light.svg` (mesmo hash de `mark-primary.svg`), `mark-primary-mono.svg`, `mark-primary-mono-dark.svg` (símbolos completos); `mark-small.svg`, `mark-small-mono.svg`, `mark-small-mono-dark.svg` (símbolos reduzidos; o desenho colorido reduzido está em uso como favicon). Estar no manifesto não prova que o arquivo seja carregado por uma tela.
A biblioteca Phosphor nos componentes React, Lucide no login público, Google Fonts e o ícone do Google são dependências externas ou marcas de terceiros, não assets autorais da Cashia.
## 5. Referências de design entregues separadamente
O manual `Syncboard-manual-visual.pdf`, as pranchas `syncboard-paleta.png` e `syncboard-apoio.png`, e os arquivos `syncboard-cores.css` e `syncboard-apoio.css` foram entregues como **referência e simulação** em 27/10, não como implantação. A prancha `TC496-Proposta-SyncBoard.png` registra a proposta do logo; quem roda no produto são os SVGs, não a prancha. Também não classifiquei como runtime os mockups TC-443/TC-467/TC491, as alternativas “NT” e as capturas arquivadas em `docs/design-reference/`.
- **Secundária para gráficos (referência):** azul profundo `#193AA6`, azul luminoso `#6484E8`, névoa `#EAF0FF`; lima profundo `#7F9F28`, médio `#B8D94F`, suave `#EFF8D0`; slate profundo `#34445B`, médio `#8493A7`, suave `#E8EDF3`.
- **Apoio (referência):** destrutivo `#C43D4D` / hover `#A72F3E`; aviso `#A65B0A` / hover `#874807`; informação `#244FDB`; sucesso em lima `#D6F46A` com texto navy. O vermelho e o âmbar do guia não substituem os tokens já usados no produto.
## Fontes para manutenção
- [Login público](https://syncboard.travelcash.me/login): marca, favicon, tipografia e composição de acesso.
- [Tokens React](https://github.com/techtravelcash/syncboard/blob/a8a40aacaa3bc0ac80afa73e95f297da4702f8d0/web/src/styles/theme.css), [primitivos](https://github.com/techtravelcash/syncboard/blob/a8a40aacaa3bc0ac80afa73e95f297da4702f8d0/web/src/styles/base.css) e [estilos das telas](https://github.com/techtravelcash/syncboard/blob/a8a40aacaa3bc0ac80afa73e95f297da4702f8d0/web/src/styles/app.css): referência para valores ativos no código.
- [Kit original e tokens](https://github.com/techtravelcash/syncboard/blob/a8a40aacaa3bc0ac80afa73e95f297da4702f8d0/app/assets/brand-v2/brand-tokens.json), [TC496: revisão da marca](https://github.com/techtravelcash/syncboard/commit/b77f66a27e29c240c0d97711d2d615d29f7d29e8), [TC-461: animação](https://github.com/techtravelcash/syncboard/commit/9c754af1757f2fa123d8739de8ebc26103b9f7f1) e [captura histórica do design system](https://github.com/techtravelcash/syncboard/blob/a8a40aacaa3bc0ac80afa73e95f297da4702f8d0/docs/DESIGN-SYSTEM.md). Em divergências de escala e comportamento, este inventário distingue o kit histórico, o código React e a tela pública observada.

## Components

Implementação de referência em [`design-system/`](./design-system/): o contrato de
tokens (`tokens.css`), os componentes (`components.css`) e as sticker sheets vivas
em `design-system/components/*.html`, cada uma com marcadores
`<!-- COMPONENT: name -->` e toggle de **tema × skin**. Veja
[`design-system/README.md`](./design-system/README.md).

- **Badge** → `design-system/components/badge.html` — `badge-status`, `badge-numeric`, `badge-dot`
- **Button** → `design-system/components/button.html` — `button-primary`, `button-with-icon`, `button-icon`
- **Card** → `design-system/components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Table** → `design-system/components/table.html` — `table-standard`, `table-interactive`, `table-selectable`
- **Typography** → `design-system/components/typography.html` — `typography-display`, `typography-body`, `typography-label`
