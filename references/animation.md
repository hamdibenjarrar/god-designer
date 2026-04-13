# Animation Reference — GOD DESIGNER
> Deep patterns for GSAP · Framer Motion · Three.js · anime.js · Rive · Theatre.js · Lenis

## MYNTHISM V4 — Framer Motion (PRIMARY, use in Next.js)

```tsx
// Page section entrance
const sectionVariants = {
  hidden: { opacity: 0, y: 40 },
  visible: { opacity: 1, y: 0, transition: { duration: 0.8, ease: [0.16, 1, 0.3, 1] } }
}

// Cinematic wipe — text/image reveals
const wipeVariants = {
  hidden: { clipPath: "inset(100% 0 0 0)", opacity: 0 },
  visible: { clipPath: "inset(0% 0 0 0)", opacity: 1,
    transition: { duration: 1.1, ease: [0.16, 1, 0.3, 1] } }
}

// Stagger container
const staggerContainer = {
  hidden: {},
  visible: { transition: { staggerChildren: 0.07, delayChildren: 0.1 } }
}

// Usage
<motion.section variants={staggerContainer} initial="hidden" whileInView="visible"
  viewport={{ once: true, margin: "-100px" }}>
  {items.map(item => <motion.div key={item.id} variants={sectionVariants} />)}
</motion.section>

// Spring-based hover (cards)
<motion.div whileHover={{ scale: 1.02, y: -4 }}
  transition={{ type: "spring", stiffness: 400, damping: 30 }} />

// Heavy component rule
const CouncilChat = dynamic(() => import('./CouncilChat'), { ssr: false })
```

## GSAP (non-MYNTHISM projects or vanilla JS)

```js
// ScrollTrigger with Lenis — CORRECT pattern
const ctx = gsap.context(() => {
  gsap.from("[data-reveal]", {
    clipPath: "inset(0 0 100% 0)",
    y: 60, opacity: 0, duration: 1.1, ease: "expo.out",
    stagger: 0.08,
    scrollTrigger: { trigger: section, start: "top 82%", once: true }
  });
  // Shopify jitter parallax
  document.addEventListener("mousemove", (e) => {
    const mx = (e.clientX / innerWidth) - 0.5;
    const my = (e.clientY / innerHeight) - 0.5;
    document.querySelectorAll("[data-jitter-x]").forEach(el => {
      gsap.to(el, {
        x: mx * +el.dataset.jitterX, y: my * +el.dataset.jitterY,
        duration: 0.6, ease: "power2.out", overwrite: "auto"
      });
    });
  });
}, containerRef);
return () => ctx.revert(); // ALWAYS — prevents memory leak
```

## Three.js (with Lenis — NEVER standalone RAF)

```js
// CORRECT: sync via GSAP ticker
const tickFn = () => renderer.render(scene, camera);
gsap.ticker.add(tickFn);
// WRONG: renderer.setAnimationLoop(() => renderer.render(scene, camera))

// Cleanup (unmount / route change)
return () => {
  gsap.ticker.remove(tickFn);
  geometry.dispose(); material.dispose(); renderer.dispose();
};

// Particle system (BufferGeometry — performant)
const geometry = new THREE.BufferGeometry();
const positions = new Float32Array(count * 3);
// fill positions...
geometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
const material = new THREE.PointsMaterial({ size: 0.02, color: 0xc8102e });
scene.add(new THREE.Points(geometry, material));
```

## anime.js (spring stagger — cards, lists)

```js
anime({
  targets: "[data-card]",
  translateY: [60, 0], opacity: [0, 1],
  rotate: (el, i) => [baseRotations[i] - 15, baseRotations[i]],
  delay: anime.stagger(70, { easing: "easeOutQuad" }),
  easing: "spring(1, 80, 10, 0)", duration: 900
});
```

## CSS Cinematics (no JS required)

```css
/* Bottom-to-top wipe */
.reveal { clip-path: inset(100% 0 0 0); transition: clip-path 1.1s cubic-bezier(0.16,1,0.3,1); }
.reveal.visible { clip-path: inset(0% 0 0 0); }

/* Shimmer button sweep */
.btn { position: relative; overflow: hidden; }
.btn::after {
  content: ''; position: absolute; inset: 0;
  background: linear-gradient(110deg, transparent 30%, rgba(255,255,255,0.15) 50%, transparent 70%);
  transform: translateX(-100%);
}
.btn:hover::after { transform: translateX(100%); transition: transform 0.5s ease; }

/* Reduced motion — always respect */
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
}
```

## Lenis Setup (one instance — never multiple)

```js
const lenis = new Lenis({ duration: 1.2, easing: t => Math.min(1, 1.001 - Math.pow(2, -10*t)) });
gsap.ticker.add(time => lenis.raf(time * 1000));
gsap.ticker.lagSmoothing(0);
// Cleanup
return () => { lenis.destroy(); };
```

## Theatre.js (cinematic timeline sequences)

```js
// lib/theatreProject.ts
import { getProject } from "@theatre/core";
if (typeof window !== "undefined" && process.env.NODE_ENV === "development") {
  import("@theatre/studio").then(s => s.default.initialize());
}
export const project = getProject("MYNTHISM", { state: theatreState }); // theatreState from JSON
export const heroSheet = project.sheet("Hero Entrance");

// Usage
const obj = heroSheet.object("headline", { opacity: 0, y: 60 });
obj.onValuesChange(({ opacity, y }) => { el.style.opacity = opacity; el.style.transform = `translateY(${y}px)`; });
```

## 12 Performance Laws
1. Animate only `transform` + `opacity` — GPU composited, no layout thrash
2. `will-change: transform` only while animating — remove after with `will-change: auto`
3. `gsap.context()` per component — isolates all ScrollTriggers from leaking
4. GSAP `overwrite: "auto"` on rapidly-triggered elements — prevents animation stacking
5. Three.js: always `geometry.dispose()` + `material.dispose()` + `renderer.dispose()` on unmount
6. Lenis: one instance per page — multiple instances cause scroll jank
7. Framer Motion `layout` prop is expensive — use only when layout animation is essential
8. Canvas: `ctx.clearRect(dirtyX, dirtyY, w, h)` not full clear when possible
9. IntersectionObserver > ScrollTrigger for simple show/hide — lower overhead
10. CSS `contain: layout paint` on animation containers — limits browser recalc scope
11. Never multiple RAF callbacks — batch into one via GSAP ticker
12. Always `@media (prefers-reduced-motion: reduce)` — respect user OS setting
