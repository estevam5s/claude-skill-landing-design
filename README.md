# claude-skill-landing-design

Skill do [Claude Code](https://claude.com/claude-code) que faz **redesign profissional da landing page de um SaaS**, guiado por um `DESIGN.md` (design system em markdown, ex.: gerado por [`getdesign`](https://www.npmjs.com/package/getdesign)) e, opcionalmente, por uma **imagem de referência** — o Claude extrai a linguagem visual da imagem e adapta ao nicho do seu SaaS.

## O que ela faz

- Detecta o stack (Next.js, Vite, CRA, Vue) e localiza a landing.
- Descobre o **nicho** do SaaS (README, plano de preços, schema) — o conteúdo é sempre do seu produto, nunca copiado da referência.
- Obtém o design system: `DESIGN.md` existente → `npx getdesign@latest add <marca>` → **extração da imagem de referência** → tokens atuais do app.
- Implementa uma landing completa (12–14 seções): hero com mockup "ao vivo" da ação do SaaS, marquee, stats com contadores, bento/cards, showcase 3D no scroll, segurança, integrações/API, depoimentos, preços (do banco quando existir), FAQ, CTA e footer completo.
- Responsiva (mobile-first), animações e efeitos com `prefers-reduced-motion` respeitado — receitas para framer-motion **e** CSS puro.
- Ao final: type-check, build, deploy e **verificação visual no browser**, comparando com a referência.

## Instalação

```bash
git clone https://github.com/estevam5s/claude-skill-landing-design ~/.claude/skills/landing-design
```

Pronto — o Claude Code carrega skills de `~/.claude/skills/` automaticamente.

## Uso

No Claude Code, dentro do projeto do seu SaaS:

```
/landing-design
```

ou em linguagem natural:

- "melhora a landing page desse SaaS"
- "aplica o DESIGN.md no site"
- "usa o design do stripe" (via getdesign)
- "deixa a landing parecida com essa imagem: design/referencia.png"

## Estrutura

| Arquivo | Conteúdo |
|---|---|
| `SKILL.md` | Fluxo completo da skill + checklist de seções + armadilhas conhecidas |
| `references/recipes.md` | 13 receitas de código: mesh gradient, tilt 3D, parallax, showcase rotateX no scroll, contadores, marquee, accordion, toggle de preços com spring, anel SVG… (+ fallbacks CSS puro) |
| `references/image-to-design.md` | Como extrair um `DESIGN.md` de uma imagem e adaptá-lo ao nicho |

## Princípio

> A referência dita a **linguagem visual** (cores, tipografia, formas, profundidade, ritmo).
> O nicho do SaaS dita o **conteúdo** (copy, seções, mockups, personas).
> Nunca copiar texto, marca ou screenshots da referência.

---

Feito com Claude Code · [estevamsouza.com.br](https://estevamsouza.com.br)
