# Conceitos — perguntas e respostas

Explicações rápidas de termos que aparecem no blueprint do produto v2.

---

## O que é multitenancy?

É um app único que atende **vários clientes separados**, cada um isolado do
outro. "Tenant" = inquilino.

**Analogia:** um **prédio de apartamentos**. O prédio é um só (sua infra, seu
código), mas cada família mora num apartamento e **não enxerga nem acessa** o
apartamento dos outros.

No SyncBOARD como **produto**: cada empresa que comprar vira um **workspace**
(tenant). Os dados (tarefas, usuários, projetos) de uma empresa ficam
**invisíveis** para as outras, mesmo rodando no mesmo servidor e banco. É isso
que permite vender para 100 empresas rodando **um app só**.

- Hoje o SyncBOARD é **single-tenant** (uma empresa só, lista de e-mails chumbada).
- A v2 nasce **multi-tenant** = pronta para vender.

---

## "Cold start atrapalha a UX" — o que é?

Em **serverless** (ex.: Azure Functions), quando ninguém usa por um tempo, a
função **"dorme"** para economizar. Na **primeira** requisição depois disso, ela
precisa **acordar** — carregar o código, abrir conexão com o banco etc. Isso leva
de **1 a vários segundos**.

**"Atrapalha a UX"** = o usuário clica em algo e **espera parado** alguns
segundos (parece travado/lento), justamente na primeira ação depois de um tempo
ocioso. Para um produto que se vende como ágil, passa impressão amadora.

Um **servidor sempre ligado** (container, como o NestJS no Azure Container Apps)
fica **"quente"** o tempo todo → resposta instantânea. Por isso a recomendação de
container para o produto, em vez de serverless.

---

## Clerk é grátis para 5–10 pessoas logarem?

**Sim, tranquilamente.** O plano gratuito (Hobby) do Clerk cobre até **50.000
usuários** por mês e inclui **100 organizações** (= workspaces) grátis. 5–10
pessoas nem chega perto do limite.

⚠️ **Porém a conferir:** no plano grátis pode haver um **limite de membros por
organização** (algumas fontes dizem ~5 por org no grátis; a página atual menciona
20 — está um pouco conflitante). Se você colocar as 10 pessoas dentro de **um
único workspace**, talvez esbarre nesse teto do grátis. Para testar e começar, dá
de boa; se bater o limite, o plano **Pro** resolve e é barato.

Ficam **só no Pro**: remover a marca "Clerk", MFA e **SSO enterprise** (o login
corporativo que clientes grandes pedem) — nada disso é necessário agora.

**Fontes:**
- https://clerk.com/pricing
- https://clerk.com/blog/new-pricing-plans
- https://www.activepieces.com/blog/clerk-pricing-2026-free-pro-and-business-plans

*(Preços mudam — confira a página oficial antes de decidir limites exatos.)*
