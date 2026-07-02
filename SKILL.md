---
name: landing-design
description: Melhora a landing page de um SaaS com base num DESIGN.md (e opcionalmente numa IMAGEM de referência) — deixa o site mais completo e profissional, responsivo, com animações e efeitos (parallax, 3D no scroll, contadores, marquee). Use quando o usuário pedir "melhora a landing page", "aplica o DESIGN.md no site", "deixa a landing parecida com essa imagem/print", "redesign da home do SaaS", ou mencionar getdesign. Se houver imagem de exemplo, extrai a linguagem visual dela e adapta ao nicho do SaaS do usuário (nunca copia o conteúdo da referência).
---

# Landing Design — redesign profissional de landing page de SaaS

Transforma a landing page do SaaS atual num site completo, profissional, responsivo e animado,
guiado por um **`DESIGN.md`** (design system em markdown, ex.: gerado por `npx getdesign@latest add <marca>`)
e, opcionalmente, por uma **imagem de referência** fornecida pelo usuário.

Princípio central: **a referência dita a LINGUAGEM VISUAL (cores, tipografia, formas, profundidade,
ritmo de seções); o NICHO do SaaS dita o CONTEÚDO (copy, seções, ícones, mockups, prova social).**
Nunca copiar textos, marca ou screenshots da referência.

## Quando usar
- "melhora a landing page", "deixa o site mais profissional/completo"
- "aplica o DESIGN.md", "usa o design do stripe/linear/vercel" (via getdesign)
- "deixa parecido com essa imagem" + print/screenshot de outra landing
- "adiciona animações/efeitos 3D no site"

## Passo a passo

### 1. Reconhecer o projeto
- Detecte o stack: Next.js App Router / Pages, Vite+React, CRA, Vue/Nuxt (olhe `package.json`).
- Localize a landing: `src/app/page.tsx`, `src/components/landing/*`, `src/pages/index.*`, `App.tsx` com rota `/`, etc.
- Descubra o **nicho do SaaS**: leia `README.md`, `plano-preco.md`, `DESIGN.md` existente, schema do banco,
  nomes de rotas. Anote: público-alvo, dores, 4–8 features reais, planos/preços reais (se houver tabela `plans`
  no Supabase, os preços da landing devem vir do banco — não hardcode).
- Verifique libs de animação já instaladas (`framer-motion`, `tailwindcss-animate`). Se o stack for
  React+Tailwind sem framer-motion, pergunte antes de adicionar dependência; caso contrário use CSS puro
  (receitas em `references/recipes.md`).

### 2. Obter/gerar o DESIGN.md
Ordem de prioridade:
1. **Já existe `DESIGN.md` na raiz** → use-o como fonte da verdade.
2. **Usuário citou uma marca** (stripe, linear, vercel…) → rode `npx -y getdesign@latest add <marca>`.
   O arquivo sai em `<marca>/DESIGN.md`; preserve o original (`mv DESIGN.md DESIGN.original.md`) e
   ative o novo (`cp <marca>/DESIGN.md ./DESIGN.md`).
3. **Usuário forneceu IMAGEM de referência** → leia a imagem com a ferramenta Read e **escreva um DESIGN.md**
   extraindo a linguagem visual dela. Siga `references/image-to-design.md` (paleta com hex, tipografia,
   raios, sombras, padrão de hero, ritmo de seções, efeitos percebidos).
4. **Nada disso** → gere um DESIGN.md coerente com a identidade atual do app (tokens do globals.css/tailwind).

Se houver imagem **e** DESIGN.md, a imagem refina o DESIGN.md (layout/composição) sem substituir os tokens.

### 3. Planejar as seções (completo e profissional)
Landing completa tem 12–14 seções nesta ordem (adapte nomes ao nicho):
1. **Header** sticky com blur, nav âncoras, CTA pill, menu mobile animado
2. **Hero** — badge de credibilidade, headline com reveal por palavra, sub com a proposta de valor do nicho,
   2 CTAs, prova social (estrelas/contagem), e um **mockup animado do produto** (card "ao vivo" simulando a
   ação principal do SaaS: emissão, agendamento, análise… com progresso/estados que ciclam)
3. **Marquee** de logos/compatibilidades/integrações do nicho (loop infinito, pausa no hover)
4. **Stats** — 4 números com contadores animados (use métricas plausíveis do nicho)
5. **Features** em bento grid (6 cards, 2 largos) com tilt 3D no hover
6. **Como funciona** — 3 passos com linha conectora animada
7. **Showcase 3D** — mockup do painel real do produto entrando com rotateX no scroll (perspective)
8. **Segurança/confiança** — 4 cards + selos (LGPD, criptografia, uptime, compliance do nicho)
9. **Integrações/API** — cards + painel de código dark se o SaaS tiver API
10. **Depoimentos** — 3 cards com personas do nicho (nomes/roles fictícios plausíveis)
11. **Preços** — do banco quando existir; toggle mensal/anual com spring; card destacado invertido (dark)
12. **FAQ** — accordion animado, 6 perguntas reais do nicho
13. **CTA final** — banner com gradiente/mesh e blobs flutuantes
14. **Footer** completo — 4 colunas de links, newsletter, selos, barra legal, "feito no Brasil" se PT-BR

### 4. Implementar
- **CSS utilities primeiro** (globals.css): mesh gradient (radial-gradients em camadas nas cores do DESIGN.md,
  variante `.dark`), `.tnum` (números tabulares — SaaS financeiro/fiscal), `.perspective-1200/1600` +
  `.preserve-3d`, keyframes de marquee/float, grid de linhas com mask. Receitas prontas: `references/recipes.md`.
- **Não quebre o app**: altere só a landing e utilities aditivas; nunca mude tokens globais usados pelo
  dashboard sem o usuário pedir.
- **Animações** (framer-motion quando React): variants `fade` com stagger, `whileInView` com `viewport={{ once: true }}`,
  contadores com `animate()` + `useInView`, tilt com `useMotionValue`+`useSpring`, parallax com `useScroll`+`useTransform`,
  showcase com `rotateX` 26°→0° no scroll. **Sempre** respeitar `prefers-reduced-motion` (media query global).
- **Responsividade**: mobile-first; headline stair-step (ex.: 40→56→64px); grids 1→2→3 colunas; menu hambúrguer;
  pricing empilha; esconda chips/floats decorativos em `sm:`; teste visual em 375px e 1440px.
- **SEO/meta**: title/description/OG coerentes com o nicho; se pedirem ícone, gere `src/app/icon.svg` +
  `apple-icon.tsx` (next/og) — e **exclua `icon|apple-icon` do matcher do middleware** se houver auth middleware
  (senão o ícone redireciona pro login).
- Textos em **pt-BR** (a menos que o site seja em outro idioma), copy específica do nicho, sem lorem ipsum.

### 5. Verificar e entregar
1. `tsc --noEmit` e `npm run build` limpos.
2. Commit descritivo; deploy `vercel --prod --yes` (padrão do usuário: sempre deployar ao concluir).
3. **Verificação visual obrigatória** com as ferramentas de browser: abrir a URL de produção, screenshot do
   hero, rolar por todas as seções (esperar as animações `whileInView`), conferir footer; se possível,
   testar largura mobile. Corrigir o que estiver quebrado e redeployar.
4. Resumo final: o que mudou por seção, efeitos adicionados e a URL.

## Arquivos de referência
- `references/recipes.md` — receitas de código: mesh, marquee, contadores, tilt 3D, parallax, showcase rotateX,
  accordion FAQ, toggle de preços, footer 4 colunas (React/Tailwind/framer-motion + fallbacks CSS puro).
- `references/image-to-design.md` — como extrair um DESIGN.md de uma imagem de referência e adaptá-lo ao nicho.

## Armadilhas conhecidas
- `bg-current/15` não existe no Tailwind — use `bg-foreground/10`.
- IDs de gradiente em SVG inline colidem se o componente renderizar 2x na página — prefixe (`id="marca-doc"`).
- Middleware de auth intercepta `/icon` e `/apple-icon` → excluir no matcher.
- Planos/preços: se o app tem tabela `plans`, a landing deve ler do banco (mesma fonte do billing).
- Animação `initial={{opacity:0}}` sem `animate`/`whileInView` correspondente deixa a seção invisível — sempre pareie.
- Screenshot logo após navegar pega o site no meio da animação — espere 2–3s antes de avaliar.
- Conteúdo que chega DEPOIS (fetch de planos do banco) com reveal via IntersectionObserver fica invisível:
  o observer foi anexado antes dos elementos existirem. Reobserve quando os dados chegarem
  (ex.: `useLandingFx(plans.length)` re-rodando o efeito sobre `[data-reveal]:not(.in)`), e marque
  contadores já executados (`data-done`) para não reanimá-los.
