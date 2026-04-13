<div align="center">

# god-designer

**The sovereign meta-skill for design, motion, marketing, and growth — built for Claude.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE.txt)
[![Version](https://img.shields.io/badge/version-2.1.0-c8102e)](./references/skill-manifest.json)
[![Built on Claude](https://img.shields.io/badge/built%20on-Claude%20by%20Anthropic-1a1714)](https://anthropic.com)
[![Skill Format](https://img.shields.io/badge/format-Claude%20Skill%20v1-faf8f4)]()
[![Status](https://img.shields.io/badge/status-stable-1f7a3a)]()

Orchestrates **20+ frontend libraries**. Enforces **WCAG 2.1 AA**. Ships nothing without a **quality gate**.

</div>

---

## Why this exists

Most skills do one thing. `god-designer` teaches Claude to think like a senior creative director: plan before building, orchestrate multiple libraries instead of picking one, bake accessibility into every artifact, and refuse to ship anything that doesn't pass a production quality gate.

## What's in the box

```
god-designer/
├── SKILL.md                   # Entry point — 5 laws + 8 domains + quality gate
├── IDENTITY.md                # Attribution, compatibility, license
├── LICENSE.txt                # MIT
├── README.md                  # This file
└── references/                # Progressive disclosure — loaded on demand
    ├── animation.md           # GSAP + Framer + Three + Rive + Theatre + Lenis code
    ├── visual-system.md       # Color, type, spacing, component tokens
    ├── monetization.md        # Stripe checkout, webhooks, RLS
    ├── libraries.md           # When to use each of the 20+ libraries
    └── skill-manifest.json    # Version + changelog + compatibility
```

## The 8 domains

| # | Domain | Covers |
|---|--------|--------|
| A | Visual Design | 8 aesthetic registers, token discipline, CTA hierarchy |
| B | Brand & Voice | Voice coordinates, copywriting rules |
| C | Animation & Motion | Multi-library orchestration, canonical patterns |
| D | Marketing & Growth | Landing-page structure, growth levers, virality DNA |
| E | Monetization | Stripe integration, pricing, trust signals |
| F | AI-Assisted Production | Figma, Canva, HuggingFace, Claude collaboration |
| G | Engineering & Performance | Perf budgets, framework rules, ship checklist |
| H | Accessibility & Inclusion | RTL, trilingual, WCAG 2.1 AA |

## Libraries orchestrated

Motion: **GSAP · Framer Motion · Motion One · Popmotion · anime.js**
Scroll: **Lenis · GSAP ScrollTrigger**
3D: **Three.js · React Three Fiber · drei · postprocessing · OGL**
Graphics: **Rive · Lottie · Flubber · Splitting.js**
Physics: **Matter.js · Rapier · cannon-es**
Data: **d3 · Observable Plot · Recharts · Visx**
Generative: **p5.js · paper.js · two.js**
Choreography: **Theatre.js**

## Install

### Claude Code
```bash
# Clone into your skills directory
git clone https://github.com/<your-username>/god-designer.git \
  ~/.claude/skills/god-designer
```

### Claude.ai / Cowork mode
1. Download `god-designer.zip` from Releases.
2. Settings → Customize → Skills → Upload.
3. Drag the `.zip`.

### Claude Agent SDK
```ts
import { loadSkill } from '@anthropic-ai/agent-sdk'
await loadSkill('./skills/god-designer')
```

## Usage

The skill triggers automatically on design, motion, and growth language. To force:

```
Use god-designer: redesign the pricing page with multi-library motion.
```

Claude will:
1. Route to the correct domain (here: A + C + E + G).
2. Plan — intent / audience / emotional target / references / motion spec.
3. Build — orchestrating only the libraries the project actually needs.
4. Pass the quality gate before declaring done.

## Example trigger words

`redesign` · `make this better` · `animate this` · `cinematic` · `Shopify quality` · `sovereign aesthetic` · `Figma inspect` · `Canva generate` · `RTL layout` · `accessibility audit` · `landing page` · `convert better` · `pricing page`

## Compatibility

| Host | Tested |
|------|--------|
| Claude Code | ✅ |
| Claude.ai | ✅ |
| Cowork mode | ✅ |
| Claude Agent SDK | ✅ |

Claude models: **Opus 4.6**, **Sonnet 4.6**, **Haiku 4.5** and newer.

## Quality gate

Every artifact must pass before delivery:

```
□ PLAN · SYSTEM · MOTION · SEMANTIC · KEYBOARD ·
  RESPONSIVE · i18n · PERF · COPY · REFS
```

See `SKILL.md` → §QUALITY GATE for the full spec.

## Contributing

Pull requests welcome. Keep SKILL.md under 350 lines. Put deep content in `references/`. Never add brand-specific content to SKILL.md — use references or a downstream fork.

## License & attribution

MIT — see `LICENSE.txt`.

Built on **Claude by Anthropic**. "Claude" and "Anthropic" are trademarks of Anthropic, PBC. This skill is a community project, not affiliated with or endorsed by Anthropic.

---

<div align="center">

**Made by [Hamdi Ben Jarrar](mailto:hamdibenjarrar@gmail.com) · v2.1.0 · 2026**

</div>
