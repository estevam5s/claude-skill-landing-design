# Imagem de referência → DESIGN.md (adaptado ao nicho)

Quando o usuário fornece um print/imagem de uma landing que ele quer "parecida", o objetivo é
**clonar a linguagem visual, não o site**. Fluxo:

## 1. Ler e analisar a imagem

Leia a imagem com a ferramenta Read (caminho local) e extraia, nesta ordem:

| Dimensão | O que anotar |
|---|---|
| **Paleta** | 5–8 cores em hex: fundo, texto, primária/CTA, acento(s), superfícies, bordas. Note se o fundo é claro/escuro/gradiente |
| **Tipografia** | Serifa ou sans? Peso do display (thin 300 / bold 700+)? Tracking apertado ou solto? Tamanho relativo do hero. Font parecida disponível no Google Fonts (Inter, Sora, Geist, Space Grotesk, Playfair…) |
| **Formas** | Raio dos cards/botões (reto, 8px, 16px, pill), espessura de bordas, uso de sombras vs. bordas |
| **Profundidade** | Flat? Sombras suaves? Glassmorphism? Gradiente mesh? Blobs? Grid de fundo? Noise? |
| **Hero** | Composição: texto centralizado ou 2 colunas? Mockup do produto? Imagem? Ilustração? Badge acima da headline? Quantos CTAs? |
| **Ritmo de seções** | Quais seções aparecem e em que ordem; fundos alternados (branco/cinza/dark)? Bandas de cor? |
| **Componentes marcantes** | Marquee de logos, bento grid, cards de preço (destaque invertido?), depoimentos (carrossel/grid), tabelas comparativas |
| **Efeitos percebidos** | Mesmo numa imagem estática dá pra inferir: gradientes animáveis, elementos flutuantes, contadores, parallax provável |

## 2. Escrever o DESIGN.md

Use o formato getdesign (frontmatter YAML + seções): `colors`, `typography`, `rounded`, `spacing`,
`components`, e prosa com **Overview / Key Characteristics / Do's and Don'ts**. Exemplo de esqueleto:

```markdown
---
name: <nicho>-design-from-reference
description: Linguagem visual extraída da imagem de referência do usuário, adaptada ao nicho <X>.
colors:
  primary: "#..."     # CTA
  ink: "#..."         # texto
  canvas: "#..."      # fundo
  accent: "#..."
  surface: "#..."
  hairline: "#..."
typography:
  display: { fontFamily: "<font Google>", weight: ..., letterSpacing: "...", note: "hero 56–64px" }
  body:    { fontFamily: "...", size: 15-16px }
rounded: { card: ..., button: pill|8px }
---
## Overview
<2 parágrafos descrevendo a linguagem visual da referência>
## Key Characteristics
- <hero pattern>, <profundidade>, <componentes marcantes>
## Do's and Don'ts
- Do: ... / Don't: copiar conteúdo, marca ou screenshots da referência
```

Salve na raiz do projeto. Se já existia um `DESIGN.md`, preserve como `DESIGN.original.md`.

## 3. Adaptar ao nicho (a parte que importa)

A imagem dá a FORMA; o nicho dá o FUNDO. Regras:

- **Copy**: headlines/subs falam da dor e do resultado do nicho do usuário ("Emita notas em segundos",
  "Sua clínica sem fila", "Deploy sem medo") — nunca o texto da referência.
- **Mockup do hero**: recrie o padrão visual (ex.: "card de produto flutuante com progresso") mas
  mostrando a AÇÃO do SaaS do usuário (NF-e autorizando, consulta agendada, análise rodando).
- **Cores**: se a referência conflita com a identidade existente do SaaS (ex.: referência roxa, marca teal),
  pergunte ao usuário OU harmonize: mantenha o acento da marca como cor primária e use a paleta da
  referência nos fundos/gradientes/superfícies.
- **Seções**: siga o ritmo da referência (ex.: se ela alterna bandas claras/escuras, faça igual), mas
  preencha com as seções do checklist da skill que fazem sentido pro nicho (segurança para fintech/saúde,
  API para dev tools, antes/depois para beleza, etc.).
- **Prova social**: personas plausíveis do nicho (contador, dentista, CTO…), nunca os logos da referência.
- **Ícones**: lucide-react com metáforas do nicho.

## 4. Validar contra a imagem

Depois de implementar e deployar, abra o site no browser, tire screenshot e **compare lado a lado com a
referência**: paleta bate? densidade tipográfica bate? profundidade (sombras/gradientes) bate? ritmo de
seções lembra a referência? Ajuste até a semelhança ser reconhecível à primeira vista — sem ser cópia.
