# Receitas de animações e efeitos (landing de SaaS)

Stack principal: **React + Tailwind + framer-motion** (Next.js ou Vite). Cada receita tem nota de
fallback CSS puro para stacks sem framer-motion (CRA antigo, Vue sem libs).
Troque as cores pelos tokens do `DESIGN.md` do projeto.

## 0. Base de variants (usar em tudo)

```tsx
const EASE = [0.16, 1, 0.3, 1] as const;
const fade = {
  hidden: { opacity: 0, y: 28 },
  show: (i = 0) => ({ opacity: 1, y: 0, transition: { delay: i * 0.07, duration: 0.6, ease: EASE } }),
};
// uso: <motion.div initial="hidden" whileInView="show" viewport={{ once: true, margin: "-80px" }} custom={2} variants={fade}>
```

Sempre incluir no CSS global:
```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: .001ms !important; transition-duration: .001ms !important; }
}
```

## 1. Mesh gradient (hero atmosférico, assinatura Stripe)

CSS puro — troque os stops pelas cores do DESIGN.md:
```css
.mesh-hero {
  background:
    radial-gradient(46% 58% at 8% 14%,  hsl(38 78% 84% / .85), transparent 62%),
    radial-gradient(40% 52% at 38% 4%,  hsl(300 92% 76% / .30), transparent 60%),
    radial-gradient(48% 62% at 68% 10%, hsl(248 96% 62% / .22), transparent 64%),
    radial-gradient(42% 56% at 94% 22%, hsl(173 80% 40% / .34), transparent 60%);
  filter: saturate(1.15);
}
```
Posicione absoluto atrás do hero (`absolute inset-x-0 -top-[68px] h-[560px]`) e dê **parallax**:
```tsx
const { scrollY } = useScroll();
const meshY = useTransform(scrollY, [0, 600], [0, 140]);
<motion.div style={{ y: meshY }} className="mesh-hero pointer-events-none absolute ..." aria-hidden />
```
Grid de linhas por cima (opcional): `background-image` com 2 linear-gradients de 1px + `mask-image: radial-gradient(...)`.

## 2. Headline com reveal por palavra

```tsx
{["Emita", "notas", "fiscais"].map((w, i) => (
  <motion.span key={w} initial={{ opacity: 0, y: 30, filter: "blur(6px)" }}
    animate={{ opacity: 1, y: 0, filter: "blur(0px)" }}
    transition={{ delay: 0.12 + i * 0.09, duration: 0.7, ease: EASE }}
    className="mr-[0.24em] inline-block">{w}</motion.span>
))}
```
Fallback CSS: `animation: fade-up .6s both` com `animation-delay` incremental inline.

## 3. Mockup "ao vivo" no hero (ação principal do SaaS)

Card que simula o produto executando a ação central (emitir nota, agendar consulta, analisar código…),
ciclando estados com `setInterval` + barra de progresso `AnimatePresence`:
```tsx
const STEPS = [{ label: "Preparando…", pct: 35 }, { label: "Processando…", pct: 70 }, { label: "Concluído ✓", pct: 100 }];
const [step, setStep] = useState(0);
useEffect(() => { const t = setInterval(() => setStep(s => (s + 1) % STEPS.length), 2200); return () => clearInterval(t); }, []);
// barra: <motion.div key={step} initial={{ width: 0 }} animate={{ width: `${STEPS[step].pct}%` }} />
```
Chips flutuantes ao redor (`animate={{ y: [0, -12, 0] }} transition={{ duration: 5, repeat: Infinity }}`)
com parallax invertido no scroll. Esconder em mobile (`hidden sm:block`).

## 4. Tilt 3D no hover (cards e mockup do hero)

```tsx
function Tilt({ children, className = "", max = 7 }) {
  const rx = useMotionValue(0), ry = useMotionValue(0);
  const srx = useSpring(rx, { stiffness: 160, damping: 18 });
  const sry = useSpring(ry, { stiffness: 160, damping: 18 });
  return (
    <motion.div className={`preserve-3d ${className}`} style={{ rotateX: srx, rotateY: sry }}
      onMouseMove={(e) => { const r = e.currentTarget.getBoundingClientRect();
        ry.set(((e.clientX - r.left) / r.width - 0.5) * max * 2);
        rx.set(-((e.clientY - r.top) / r.height - 0.5) * max * 2); }}
      onMouseLeave={() => { rx.set(0); ry.set(0); }}>{children}</motion.div>
  );
}
```
CSS necessário: `.perspective-1200 { perspective: 1200px } .preserve-3d { transform-style: preserve-3d }`.

## 5. Showcase 3D no scroll (mockup do painel "levantando")

```tsx
const ref = useRef(null);
const { scrollYProgress } = useScroll({ target: ref, offset: ["start end", "center 0.42"] });
const rotateX = useTransform(scrollYProgress, [0, 1], [26, 0]);
const scale   = useTransform(scrollYProgress, [0, 1], [0.9, 1]);
const opacity = useTransform(scrollYProgress, [0, 0.5], [0.35, 1]);
<div ref={ref} className="perspective-1600">
  <motion.div style={{ rotateX, scale, opacity }} className="preserve-3d">…mockup…</motion.div>
</div>
```
O mockup é um "browser chrome" fake (3 bolinhas + barra de URL) contendo tabela e mini-gráfico do produto,
com linhas entrando (`initial={{ opacity: 0, x: -14 }} whileInView`) e barras crescendo (`initial={{ height: 0 }}`).

## 6. Contadores animados (stats)

```tsx
function Counter({ to, prefix = "", suffix = "", decimals = 0 }) {
  const ref = useRef<HTMLSpanElement>(null);
  const inView = useInView(ref, { once: true, margin: "-40px" });
  useEffect(() => { if (!inView || !ref.current) return;
    const c = animate(0, to, { duration: 1.9, ease: EASE, onUpdate: v => {
      if (ref.current) ref.current.textContent = `${prefix}${v.toLocaleString("pt-BR", { minimumFractionDigits: decimals, maximumFractionDigits: decimals })}${suffix}`; } });
    return () => c.stop(); }, [inView, to]);
  return <span ref={ref} className="tnum">{prefix}0{suffix}</span>;
}
```
`.tnum { font-feature-settings: "tnum"; font-variant-numeric: tabular-nums; }`

## 7. Marquee infinito (logos/compatibilidades)

```css
@keyframes marquee { from { transform: translateX(0) } to { transform: translateX(-50%) } }
.marquee-track { animation: marquee 32s linear infinite; }
.marquee-track:hover { animation-play-state: paused; }
```
```tsx
<div className="relative overflow-hidden">
  {/* fades nas bordas */}
  <div className="pointer-events-none absolute inset-y-0 left-0 z-10 w-24 bg-gradient-to-r from-background to-transparent" />
  <div className="marquee-track flex w-max items-center gap-12">{[...items, ...items].map(...)}</div>
</div>
```
Duplicar o array é obrigatório para o loop ser contínuo.

## 8. Anel de progresso SVG (dias restantes, métricas circulares)

```tsx
const R = 42, C = 2 * Math.PI * R;
<svg viewBox="0 0 100 100" className="-rotate-90">
  <circle cx="50" cy="50" r={R} fill="none" stroke="hsl(var(--muted))" strokeWidth="8" />
  <motion.circle cx="50" cy="50" r={R} fill="none" stroke="hsl(var(--accent))" strokeWidth="8"
    strokeLinecap="round" strokeDasharray={C}
    initial={{ strokeDashoffset: C }} animate={{ strokeDashoffset: C * (1 - pct) }}
    transition={{ duration: 1.4, ease: EASE }} />
</svg>
```

## 9. FAQ accordion animado

```tsx
<AnimatePresence initial={false}>
  {isOpen && (
    <motion.div initial={{ height: 0, opacity: 0 }} animate={{ height: "auto", opacity: 1 }}
      exit={{ height: 0, opacity: 0 }} transition={{ duration: 0.35, ease: EASE }}>
      <p className="px-6 pb-5 text-sm text-muted-foreground">{answer}</p>
    </motion.div>
  )}
</AnimatePresence>
// chevron: <motion.span animate={{ rotate: isOpen ? 180 : 0 }}>
```

## 10. Toggle mensal/anual com spring + preço trocando

```tsx
<button onClick={() => setYearly(!yearly)} className="relative h-6 w-11 rounded-full bg-muted">
  <motion.span layout transition={{ type: "spring", stiffness: 500, damping: 32 }}
    className={`absolute top-0.5 h-5 w-5 rounded-full bg-accent ${yearly ? "left-[22px]" : "left-0.5"}`} />
</button>
// preço: <AnimatePresence mode="popLayout" initial={false}><motion.span key={price} initial={{opacity:0,y:10}} animate={{opacity:1,y:0}} exit={{opacity:0,y:-10}}>
```
Card destacado: fundo dark invertido (`bg-[#141a4e] text-white`) + badge "Mais popular" — padrão Stripe.

## 11. CTA final com blobs flutuantes

```tsx
<div className="mesh-cta relative overflow-hidden rounded-[2rem] px-8 py-16 text-center text-white">
  <motion.div animate={{ y: [0, -14, 0], x: [0, 10, 0] }} transition={{ duration: 9, repeat: Infinity }}
    className="pointer-events-none absolute -left-16 -top-16 h-64 w-64 rounded-full bg-white/10 blur-3xl" />
  …
</div>
```

## 12. Footer completo (4 colunas)

Estrutura: `grid lg:grid-cols-[1.4fr_2fr]` — esquerda: logo + descrição + newsletter (input pill + botão)
+ badges de conformidade; direita: `grid grid-cols-2 sm:grid-cols-4` com colunas Produto/Plataforma/Suporte/Legal,
links com `ArrowUpRight` aparecendo no hover (`opacity-0 group-hover:opacity-100`). Barra inferior:
copyright + "Feito no Brasil 🇧🇷". Cada coluna entra com `whileInView` + stagger.

## 13. Depoimento rotativo (login/hero lateral)

```tsx
useEffect(() => { const t = setInterval(() => setQuote(q => (q + 1) % QUOTES.length), 6000); return () => clearInterval(t); }, []);
<AnimatePresence mode="wait"><motion.figure key={quote} initial={{opacity:0,y:10}} animate={{opacity:1,y:0}} exit={{opacity:0,y:-10}}>…</motion.figure></AnimatePresence>
// dots clicáveis: className={i === quote ? "w-6 bg-accent" : "w-1.5 bg-white/25"}
```

## Fallback sem framer-motion (CSS puro / Vue)

- Reveal on scroll: `IntersectionObserver` que adiciona classe `.in-view`; CSS
  `.reveal { opacity: 0; transform: translateY(24px); transition: .6s cubic-bezier(.16,1,.3,1) } .reveal.in-view { opacity: 1; transform: none }`
  com `transition-delay` por índice.
- Tilt: lib leve `vanilla-tilt` OU só `transition: transform .3s` + `:hover { transform: perspective(900px) rotateX(2deg) rotateY(-2deg) }`.
- Contadores: `requestAnimationFrame` manual.
- Showcase 3D: `animation-timeline: view()` (Chrome) com fallback estático, ou IntersectionObserver + classe.
