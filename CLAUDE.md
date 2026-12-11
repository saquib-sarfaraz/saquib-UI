# CLAUDE.md — Claude Code Guide for `saquib-ui`

This file configures **Claude Code** when working inside `saquib-ui` or applying `saquib-ui` to another repository. Always treat [`AGENTS.md`](AGENTS.md) and [`instructions/00-master-instructions.md`](instructions/00-master-instructions.md) as the shared source of truth.

---

## 1. System Identity & Reference Stack

`saquib-ui` is an open-source, framework-agnostic **Liquid Glass AI Design System** extracted from the Saquib OS production architecture:

- **Reference UI Stack:** `React 19`, `Vite 8`, `Tailwind CSS 3.4`, `Framer Motion 12`, `Lenis 1.3`, `Three.js 0.185`, `@ybouane/liquidglass 1.0.3`, `lucide-react`, `react-icons`
- **Core Aesthetic:** Deep obsidian void (`#080A12`) paired with physically inspired 3-level optical glass refraction, directional 1px specular top rims, inset/raised micro-depth, `Inter` + `Space Grotesk` + monospace HUD accents, and exponential motion (`cubic-bezier(0.16, 1, 0.3, 1)`).

---

## 2. Mandatory Execution Workflow for Claude Code

1. **Read Specs Before Editing:**
   - Read [`AGENTS.md`](AGENTS.md) and [`instructions/00-master-instructions.md`](instructions/00-master-instructions.md).
   - List and read files `01` through `12` inside [`instructions/`](instructions/) relevant to the task.
   - Inspect visual targets in [`references/`](references/) (`screenshots/`, `interactions/`, `mobile/`) and starter adapters in [`examples/`](examples/).
2. **Audit Target Repository First:**
   - Detect framework (Next.js, React, Vue, Svelte, Astro, plain HTML/CSS), styling engine (Tailwind v3/v4, CSS Modules, vanilla CSS), and existing components.
   - Map existing domain logic, routes, forms, and API hooks so **zero business logic is altered or deleted**.
3. **Apply Tokens Faithfully:**
   - Never invent tokens, color values, or CSS utility classes. If a value is not verified in `saquib-ui` or the target repo, label it `UNKNOWN` rather than guessing.
   - Port only the optical layers needed by the target app; keep `@ybouane/liquidglass`, `Three.js`, and `Lenis` optional and strictly guarded behind WebGL + `prefers-reduced-motion` checks.
4. **Strip All Portfolio Content:**
   - Never copy personal biographies, resumes, project names (`InCampus`, `AI Spend Audit`, `WonderKids`), or `Saquib OS` branding into user products.

---

## 3. Optical Glass & Token Guardrails

- **Color Canvas:** `#080A12` (`--deep-bg`), `#10131D` (`--secondary-bg`), `#171A25` (`--graphite-surface`), `#222633` (`--raised-surface`), `#414655` (`--neutral-border`), `#747B8B` (`--highlight-border`), `#F5F6FA` (`--primary-text`), `#C6CBD6` (`--silver-text`), `#949BAA` (`--muted-text`), `#FFFFFF` (`--white-highlight`), cobalt CTA `#2563EB` (`hover: #1D4ED8`).
- **Themes:** `ThemeContext` provides `aurora` (default dark baseline), `midnight`, and `frost` via `data-theme`; note that the reference CSS defines only the dark `#080A12` `:root` variable set.
- **3-Level Elevation:**
  - **Level 1** (`.glass-card` / `.glass-panel`): `blur(24px) saturate(160%)` cards and panels; hover lifts `-4px`.
  - **Level 2** (`.apple-glass-pill` / `.glass-surface-2`): `blur(28px) saturate(180%) contrast(105%)` floating capsules & navbars.
  - **Level 3** (`.optical-modal-card` / `.glass-surface-3` / `.optical-dropdown`): `blur(32px) saturate(180%) contrast(105%)` modals, command palettes (`⌘K`), and mobile drawers.
- **Anti-Blur-Muddiness Rule:** Inside any Level 1–3 surface, use `.glass-nested-child` for sub-cards/tags and `.optical-glass-input` for recessed inputs.
- **Specular & Edge Layers:** Include `.apple-specular-glare` (140° directional top sheen) and `.apple-glass-edge` (1px masked rim gradient) on hero pills, cards, and modals.
- **WebGL Canvas Rule:** Keep `.liquid-glass-element > canvas` at `mix-blend-mode: screen !important`, `opacity: 0.28 !important`, `pointer-events: none !important`, and `border-radius: inherit !important`.

---

## 4. Verification Before Reporting Done

1. Confirm clean build/lint in the target project after your final edit.
2. Verify desktop (`1440px`), hover/modal/command-palette interactions, and mobile (`390px`, `44px` tap targets, zero horizontal overflow) against [`references/`](references/).
3. Verify `prefers-reduced-motion: reduce`, keyboard navigation (`Tab`, `Escape`), visible `:focus-visible` states, and modal scroll locking.
