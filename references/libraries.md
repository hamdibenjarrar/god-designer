# Library Matrix — when to use each

A practitioner's decision guide for orchestrating animation and graphics libraries in 2026.

## Scroll

| Library | Use when | Avoid when |
|---------|----------|------------|
| **Lenis** | Smooth-scroll base for any marketing site | You need native browser scroll snap points |
| **GSAP ScrollTrigger** | Pinning, scrubbing, timeline-locked scroll | Simple `whileInView` fade-ins |
| **Framer Motion `useScroll`** | Parallax tied to React state | Complex multi-beat timelines |

## Component motion

| Library | Use when |
|---------|----------|
| **Framer Motion** | Default for React — state, layout, gesture, exit/enter |
| **Motion One** | Non-React or micro-landing where bundle size is critical |
| **Popmotion** | Low-level springs without Framer's overhead |

## Timelines & choreography

| Library | Use when |
|---------|----------|
| **GSAP** | Multi-element timelines, SVG plugin work |
| **Theatre.js** | Designer-authored scenes with keyframe editor |
| **anime.js** | SVG path drawing, morph, staggered primitives |

## 3D & shaders

| Library | Use when |
|---------|----------|
| **Three.js** | Raw WebGL control, heavy custom shaders |
| **React Three Fiber (R3F)** | Three.js inside React — always prefer over raw Three in React apps |
| **@react-three/drei** | Helpers on top of R3F — cameras, controls, loaders |
| **postprocessing** | Bloom, DoF, chromatic aberration, vignette |
| **OGL** | Tiny alternative to Three for minimal 3D |

## Stateful graphics & icons

| Library | Use when | Replaces |
|---------|----------|----------|
| **Rive** | Stateful icons, toggles, interactive illustrations | Lottie |
| **Lottie** | Pre-rendered After Effects exports only | — |
| **Flubber** | SVG shape-to-shape morphing | — |

## Type

| Library | Use when |
|---------|----------|
| **Splitting.js** | Per-char / per-word reveal with CSS vars |
| **GSAP SplitText** | Commercial — richer API than Splitting.js |
| **Variable fonts + CSS** | Weight / width animation with zero JS |

## Physics & play

| Library | Use when |
|---------|----------|
| **Matter.js** | 2D physics — draggable elements, gravity, bouncing |
| **Rapier (via R3F)** | 3D physics |
| **cannon-es** | Lighter 3D physics alternative |

## Data visualization

| Library | Use when |
|---------|----------|
| **d3** | Custom charts, raw SVG data binding |
| **Observable Plot** | Quick grammar-of-graphics charts |
| **Recharts / Visx** | React-first chart components |

## Generative / algorithmic

| Library | Use when |
|---------|----------|
| **p5.js** | Creative coding sketches, particle systems |
| **paper.js** | Vector-based generative work |
| **two.js** | 2D drawing with a simple scene graph |

## Orchestration patterns

### Marketing page (2026 standard)
```
Lenis (smooth scroll base)
  └─ GSAP ScrollTrigger (pin + scrub the hero)
       └─ Three.js R3F hero (shader background)
       └─ Splitting.js (per-word headline reveal)
  └─ Framer Motion (component-level state below the fold)
  └─ Rive (stateful logo / icons)
```

### React app
```
Framer Motion everywhere
  └─ Lenis only if content-heavy
  └─ GSAP only for one-off scroll scrubs
  └─ Rive for state-driven iconography
```

### Editorial long-read
```
Lenis + GSAP ScrollTrigger pinning
  + Theatre.js for scripted cinematic sections
  + anime.js for SVG illustration reveals
```
