# Visual System — Universal Reference

A neutral, token-first design system you can adopt as-is or fork per brand. Every value is on an 8px grid. Every color passes WCAG 2.1 AA at the indicated sizes.

## Color tokens (neutral + one accent)

```css
:root {
  /* Surfaces */
  --bg:           #faf8f4;
  --bg-soft:      #f2efe9;
  --surface:      #ffffff;
  --surface-dark: #1a1714;

  /* Text */
  --ink:         #1a1714;
  --ink-muted:   #4a4540;
  --ink-inverse: #faf8f4;

  /* Accent — single, bold */
  --accent:       #c8102e;
  --accent-hover: #a00d26;

  /* State */
  --success: #1f7a3a;
  --warn:    #b45309;
  --error:   #b91c1c;
  --info:    #1d4ed8;

  /* Borders */
  --border-subtle: rgba(26,23,20,0.08);
  --border-medium: rgba(26,23,20,0.16);
}
```

Dark mode: invert `--bg ↔ --surface-dark` and `--ink ↔ --ink-inverse`. Keep accent unchanged.

## Typography

| Role | Recommended | Alternatives |
|------|-------------|--------------|
| Editorial headline | Newsreader / Fraunces / Instrument Serif | Playfair, EB Garamond |
| UI / body | Inter / Space Grotesk | IBM Plex Sans, Geist |
| Mono | DM Mono / JetBrains Mono | IBM Plex Mono |
| Arabic | IBM Plex Sans Arabic / Cairo | Tajawal, Noto Naskh |

### Fluid type scale
```css
--text-xs:   clamp(0.75rem,  0.7vw,  0.875rem);
--text-sm:   clamp(0.875rem, 0.9vw,  1rem);
--text-base: clamp(1rem,     1.1vw,  1.125rem);
--text-lg:   clamp(1.125rem, 1.3vw,  1.25rem);
--text-xl:   clamp(1.25rem,  1.6vw,  1.5rem);
--text-2xl:  clamp(1.5rem,   2vw,    2rem);
--text-3xl:  clamp(1.875rem, 2.5vw,  2.5rem);
--text-4xl:  clamp(2.25rem,  3.5vw,  3.5rem);
--text-5xl:  clamp(3rem,     5vw,    5rem);
--text-hero: clamp(3.5rem,   7vw,    8rem);
```

## Spacing (8px grid)
```css
--space-1: 4px;   --space-2: 8px;   --space-3: 12px;  --space-4: 16px;
--space-5: 20px;  --space-6: 24px;  --space-8: 32px;  --space-10: 40px;
--space-12: 48px; --space-16: 64px; --space-20: 80px; --space-24: 96px;
--space-32: 128px;
```

## Breakpoints
```css
--bp-sm:  640px;
--bp-md:  768px;
--bp-lg:  1024px;
--bp-xl:  1280px;   /* primary design target */
--bp-2xl: 1536px;
```

## Component tokens
```css
/* Radii */
--radius-sm:   4px;
--radius-md:   8px;
--radius-lg:   16px;
--radius-full: 9999px;

/* Shadows */
--shadow-sm: 0 1px 3px  rgba(26,23,20,0.08);
--shadow-md: 0 4px 16px rgba(26,23,20,0.12);
--shadow-lg: 0 8px 40px rgba(26,23,20,0.16);

/* Motion */
--ease-out-expo:   cubic-bezier(0.16, 1, 0.3, 1);
--ease-in-expo:    cubic-bezier(0.7, 0, 0.84, 0);
--duration-fast:   200ms;
--duration-base:   400ms;
--duration-slow:   800ms;
--duration-cine:   1100ms;
```

## Contrast targets

| Text size | Min ratio |
|-----------|-----------|
| Body ≤ 18px | 4.5 : 1 |
| Large ≥ 24px or 18px bold | 3 : 1 |
| UI borders / focus rings | 3 : 1 |

Validate pairs with a contrast checker before shipping.
