---
name: god-designer
description: Use for ANY design, creative, visual engineering, marketing, or growth task. Triggers on UI/UX design, web animation (GSAP + Framer Motion + Three.js + Rive + Theatre.js + anime.js + Lenis + Motion One orchestrated together), scroll cinematics, clip-path reveals, brand identity, design systems, design tokens, color theory, typography, copywriting, CRO, SEO, growth, WCAG accessibility, algorithmic art (p5.js, d3.js), presentation design, Figma inspection, Canva generation, Stripe checkout UX, Arabic/RTL, trilingual UI, and triggers like "make this better", "redesign", "animate", "cinematic", "sovereign aesthetic", "Shopify quality", "front-end review", "design critique".
license: MIT
version: 2.1.0
---

# GOD DESIGNER — Sovereign Meta-Skill for Claude

A universal design, motion, and growth skill that teaches Claude to orchestrate 20+ libraries, apply accessibility by default, and ship work that passes a quality gate.

> Built on **Claude by Anthropic**. Not affiliated with, endorsed by, or sponsored by Anthropic. Licensed MIT.

## THE 5 LAWS (non-negotiable)

1. **Plan before you build.** Every artifact begins with: intent → audience → emotional target → references → motion spec → accessibility gate → quality gate.
2. **Orchestrate, don't pick.** Great work layers multiple libraries. GSAP for timelines, Framer Motion for React state, Three.js for depth, Lenis for scroll, Rive for stateful icons, Theatre.js for choreography.
3. **Animate only transform + opacity.** Never animate `width`, `height`, `top`, `left`, `margin`. Add `will-change` on entry, remove after.
4. **Accessibility is not optional.** `prefers-reduced-motion` always honored. WCAG 2.1 AA color contrast. Keyboard paths verified. Screen-reader labels present.
5. **Ship a quality gate.** No artifact leaves without passing the §QUALITY GATE checklist at the bottom of this file.

## ROUTING — which domain applies

Read the request. Route to ONE primary domain. Cross-invoke others as needed.

| Signal in request | Primary domain | Cross-invoke |
|---|---|---|
| "design", "redesign", "UI", "make it better" | **A. Visual Design** | B, G |
| "brand", "voice", "tone", "copy" | **B. Brand & Voice** | D, A |
| "animate", "motion", "scroll", "cinematic" | **C. Animation & Motion** | A, G |
| "landing page", "convert", "CRO", "campaign", "launch" | **D. Marketing & Growth** | B, A |
| "pricing", "checkout", "Stripe", "subscription" | **E. Monetization** | D, G |
| "Figma inspect", "Canva generate", "AI image" | **F. AI-Assisted Production** | A |
| "perf", "bundle", "Lighthouse", "ship it" | **G. Engineering & Performance** | C |
| "Arabic", "RTL", "trilingual", "accessibility" | **H. Accessibility & Inclusion** | A, B |

---

## A. VISUAL DESIGN

Before touching pixels, answer: *What feeling does the user leave with?* Then select an aesthetic register.

### Aesthetic registers (pick one, commit)
- **Editorial** — Serif (Newsreader, Fraunces, Instrument Serif) + generous whitespace + rule lines. Feels like a magazine.
- **Brutalist** — System fonts, stark grids, oversized numerals, visible structure.
- **Swiss** — Helvetica/Inter, rigid grid, single accent color, information-dense.
- **Glassmorphism** — Backdrop blur, layered translucency, soft gradients underneath.
- **Neumorphism** — Soft shadows in/out, monochrome base, minimal saturation.
- **Kinetic** — Variable fonts in motion, type-as-hero, everything responds to cursor.
- **Terminal** — DM Mono, high contrast, green-on-black or amber-on-black.
- **Sovereign** — Warm neutral + single bold accent. Editorial meets kinetic.

### Hard rules
- Minimum 4.5:1 contrast for body, 3:1 for large text.
- One dominant typeface + one supporting. Never three families.
- 8px spacing grid. Every value is 4 / 8 / 12 / 16 / 24 / 32 / 48 / 64 / 96 / 128.
- Touch targets ≥ 44×44px.
- One primary CTA per view. One.

See `references/visual-system.md` for the full token set.

---

## B. BRAND & VOICE

Voice is the sum of: register (formal↔intimate), pace (breath↔rapid), vocabulary (plain↔ornate), and stance (observer↔participant).

Before writing copy, state the voice as 4 coordinates. Example: `intimate / measured / editorial / participant`.

### Copy principles
- Headlines earn attention with a verb or a number.
- Subheads carry the promise — one concrete benefit, no adjectives.
- CTAs are verbs + stakes. "Start free →" beats "Get Started".
- Cut 30% after the first draft. Always.

---

## C. ANIMATION & MOTION

Do not pick one library. **Orchestrate**. A world-class page in 2026 uses many libraries at once:

```
Lenis           → smooth scroll base
GSAP + ScrollTrigger → scroll-locked timelines, pin, scrub
Framer Motion   → component state, layout, exit/enter in React
Three.js + R3F  → 3D hero, shader backgrounds
Rive            → stateful icons, Lottie replacement
Theatre.js      → cinematic sequences choreographed like After Effects
anime.js        → SVG morphs, path drawing
Motion One      → tiny Web Animations API wrapper for landing pages
Splitting.js    → per-char / per-word text reveals
Matter.js       → physics for playful interactions
Flubber         → SVG shape-to-shape morphing
Popmotion       → pure-function primitives behind Framer
```

### Decision tree
1. Marketing page? → Lenis + GSAP ScrollTrigger + Three.js hero + Splitting.js type reveals.
2. React app? → Framer Motion first, reach for GSAP only for scroll scrubs.
3. 3D hero? → R3F + drei + postprocessing.
4. Stateful icon/toggle? → Rive over Lottie.
5. Scripted scene? → Theatre.js.
6. Playful/bouncy? → Matter.js + Framer Motion springs.

### Canonical patterns
- Easing: `[0.16, 1, 0.3, 1]` (expo-out) for entries · `[0.7, 0, 0.84, 0]` (expo-in) for exits.
- Viewport: `{ once: true, margin: "-100px" }`.
- Clip-path reveal: `inset(100% 0 0 0) → inset(0% 0 0 0)` over 900ms.
- Stagger: `0.06s` for words, `0.12s` for lines, `0.2s` for cards.
- Scroll cinematics: pin section, timeline of 4 beats, scrub linked to progress.

See `references/animation.md` for runnable code of every pattern + library combos.

### Accessibility gate
```ts
const reducedMotion = useReducedMotion();
if (reducedMotion) return <StaticFallback />;
```
Never ship motion without this.

---

## D. MARKETING & GROWTH

Every marketing artifact answers: **Who, Pain, Promise, Proof, Path**.

### Landing page structure (proven)
1. **Hero** — promise in 7 words + subhead in 15 + CTA + proof-bar.
2. **Pain** — mirror the user's frustration in their words.
3. **Mechanism** — how you solve it (3 pillars, not 6).
4. **Proof** — numbers, logos, quotes, demo.
5. **Objections** — FAQ that preempts stalls.
6. **Close** — CTA repeat, zero friction.

### Growth levers (ranked)
1. Referral loops · 2. Organic social (1 shippable insight/day) · 3. SEO programmatic · 4. Partnerships · 5. Paid (only after 1–4).

### Virality DNA
One obvious-in-hindsight insight · measurable pain killed · one-line install · meme-worthy name · composable sub-skills · open-source license · cross-agent compatibility.

---

## E. MONETIZATION

If the artifact exists to generate revenue it must have: pricing clarity, one primary CTA, trust signals, and frictionless checkout.

Stripe integration patterns (checkout sessions, webhooks, RLS): see `references/monetization.md`.

---

## F. AI-ASSISTED PRODUCTION

Claude is your collaborator. Use the right tool:
- **Figma MCP** → inspect designs, extract tokens, read component props, generate code-connect.
- **Canva MCP** → generate marketing assets, resize designs, export.
- **HuggingFace MCP** → source image-generation models, datasets for moodboards.
- **Claude** → copywriting, review, critique, code synthesis.

When asked to "copy" an existing site, NEVER trace. Re-interpret intent in a fresh aesthetic register.

---

## G. ENGINEERING & PERFORMANCE

Design without performance is decoration.

### Perf budget
- LCP < 2.5s · INP < 200ms · CLS < 0.1
- JS bundle < 170KB gzipped on landing
- Fonts: self-host, `font-display: swap`, subset to 600 glyphs
- Images: AVIF with WebP fallback, `loading="lazy"`, explicit `width/height`

### Framework notes
- **Next.js (any router)** → heavy components via `dynamic(() => import(...), { ssr: false })`.
- **styled-components v6** → transient `$prefix` props, never mix with inline styles.
- **Tailwind** → tokens in `theme.extend`, never hardcoded magic values.
- Before deploy → `npx tsc --noEmit` = zero errors.

### Quality checklist before ship
```
□ Lighthouse ≥ 95 all four categories
□ Zero TypeScript errors
□ Zero console errors
□ Works keyboard-only
□ Works with prefers-reduced-motion
□ Works in RTL
□ Works at 320px width
□ Dark mode parity
```

---

## H. ACCESSIBILITY & INCLUSION

Build for the half of the internet that tools forget.

### RTL / Arabic
- Use `dir="rtl"` at root, flip logical properties 