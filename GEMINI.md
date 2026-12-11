# GEMINI.md — Gemini CLI & Antigravity Guide (`saquib-ui`)

This file provides workspace instructions for **Gemini CLI** and **Antigravity** agents operating inside `saquib-ui` or adopting `saquib-ui` into a target project. Follow [`AGENTS.md`](AGENTS.md) and [`instructions/00-master-instructions.md`](instructions/00-master-instructions.md) as the canonical contract.

---

## 1. Design System Overview

`saquib-ui` is an open-source, framework-agnostic **Liquid Glass AI Design System** derived from the Saquib OS reference implementation:

- **Verified Reference Stack:** `React 19`, `Vite 8`, `Tailwind CSS 3.4`, `Framer Motion 12`, `Lenis 1.3`, `Three.js 0.185`, `@ybouane/liquidglass 1.0.3`, `lucide-react`, `react-icons`
- **Visual Signature:** Deep void dark canvas (`#080A12`), layered graphite surfaces (`#10131D`, `#171A25`, `#222633`), 3-level optical Liquid Glass elevation, directional 1px top specular bevels, recessed inset inputs, surgical cobalt (`#2563EB`) and white pill CTAs, `Inter` + `Space Grotesk` + `font-mono` typography, and `cubic-bezier(0.16, 1, 0.3, 1)` expo motion.

---

## 2. Grounding & Verification Contract

1. **Read Before Writing:** Start with [`AGENTS.md`](AGENTS.md), [`instructions/00-master-instructions.md`](instructions/00-master-instructions.md), and sequential guides `01` through `12` in [`instructions/`](instructions/), plus visual references in [`references/`](references/).
2. **No Hallucinated Tokens:** Only cite CSS custom properties, utility classes, colors, fonts, or APIs directly observed in `saquib-ui` or target project source files. Any unverified value must be marked **`UNKNOWN`** rather than fabricated.
3. **Preserve Existing Business Logic:** Never disrupt target routing, API calls, database mutations, auth flows, or domain state when applying Saquib UI styling.
4. **Framework-Agnostic Porting:** Convert optical glass utilities and tokens cleanly into the target project's CSS/framework paradigm without forcing unnecessary runtime dependencies.
5. **No Personal Content Copying:** Never reuse Saquib Sarfaraz's portfolio copy, resume links, project descriptions (`InCampus`, `AI Spend Audit`, `WonderKids`), or `Saquib OS` branding inside target applications.

---

## 3. Core Implementation Rules

- **Three-Level Glass Hierarchy:**
  - **Level 1 (`.glass-card` / `.glass-panel`):** `blur(24px) saturate(160%)` cards & embedded containers (`-4px` lift on hover).
  - **Level 2 (`.apple-glass-pill` / `.glass-surface-2`):** `blur(28px) saturate(180%) contrast(105%)` floating navbars & raised capsules.
  - **Level 3 (`.optical-modal-card` / `.glass-surface-3` / `.optical-dropdown`):** `blur(32px) saturate(180%) contrast(105%)` command palettes, dialogs, and drawers.
- **Micro-Depth & Specular Accents:**
  - Use `.glass-nested-child` inside glass surfaces to prevent muddy `backdrop-filter` compounding.
  - Use `.optical-glass-input` for recessed dark inputs (`inset 0 2px 4px 0 rgba(0, 0, 0, 0.5)`).
  - Pair containers with `.apple-specular-glare` (top-left directional reflection) and `.apple-glass-edge` (1px masked edge gradient).
- **WebGL Shader Blending:**
  - When wrapping elements with `@ybouane/liquidglass`, enforce `.liquid-glass-element > canvas` with `mix-blend-mode: screen !important`, `opacity: 0.28 !important`, `pointer-events: none !important`, and `border-radius: inherit !important`.
  - Always gate WebGL/3D effects behind WebGL availability and `prefers-reduced-motion: reduce` checks with full cleanup on unmount.
- **Theme Tokens (`ThemeContext`):**
  - `ThemeContext` supports `'aurora' | 'midnight' | 'frost'` state via `data-theme` on `<html>`; note that reference `src/index.css` ships only the dark `#080A12` `:root` tokens (`aurora` high-contrast baseline).

---

## 4. Visual QA & Accessibility Checklist

- Compare desktop (`1440px`), interactive modals/hover states, and mobile (`390px`) against [`references/screenshots/`](references/screenshots/), [`references/interactions/`](references/interactions/), and [`references/mobile/`](references/mobile/).
- Verify visible `:focus-visible` outlines, `Escape` modal dismissal, background scroll lock (`data-lenis-prevent` where Lenis is active), `44px` minimum mobile tap targets, and clean reduced-motion degradation.
