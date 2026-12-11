# AGENTS.md — Universal AI Agent Execution Contract (`saquib-ui`)

> **Repository:** `saquib-ui` — Open-Source Liquid Glass AI Design System  
> **Reference Architecture:** Distilled from the Saquib OS production UI (`React 19`, `Vite 8`, `Tailwind CSS 3.4`, `Framer Motion 12`, `Lenis 1.3`, `Three.js 0.185`, `@ybouane/liquidglass 1.0.3`, `lucide-react`, `react-icons`).

This file is the authoritative instruction contract for any AI coding agent (OpenAI Codex, Claude Code, Gemini CLI, Antigravity, Cursor, Windsurf, GitHub Copilot, Aider, or custom pipelines) reading or applying `saquib-ui`.

---

## 1. Mandatory Reading Order

Before generating or modifying UI code in a target project, load context in this exact order:

1. **`AGENTS.md`** (this global contract)
2. **[`instructions/00-master-instructions.md`](instructions/00-master-instructions.md)** (priority order, verification protocol, phased execution plan, QA checklist)
3. **Sequential specifications `01` through `12`** inside [`instructions/`](instructions/) (read in numerical order)
4. **Visual & layout references** inside [`references/`](references/) (`screenshots/`, `interactions/`, `mobile/`)
5. **Reusable assets & framework examples** inside [`assets/`](assets/) and [`examples/`](examples/)

---

## 2. Non-Negotiable Principles

1. **Zero Invented Tokens — Strict Grounding Only**
   - Only reference CSS custom properties, utility classes, hex/rgba values, typography stacks, shader defaults, and animation curves explicitly verified in `saquib-ui` or the target repository.
   - Never extrapolate missing tokens or guess component props. If an expected detail is absent from the inspected files, record it explicitly as **`UNKNOWN`** and either derive it from user requirements or ask for clarification.
2. **Preserve Target Application Business Logic**
   - `saquib-ui` is a visual, optical surface, layout, typography, and interaction system.
   - Never overwrite, break, or remove a target project's domain data models, routing semantics, authentication, API endpoints, analytics, state management, or accessibility attributes.
3. **Adapt Cleanly to Any Target Framework**
   - Translate optical glass CSS classes, directional bevels, and motion curves idiomatically into the target project's stack (Next.js, React, Vue, Svelte, Astro, Angular, Remix, Tailwind CSS v3/v4, CSS Modules, or vanilla CSS).
   - Do **not** force-install heavy optional packages (`@ybouane/liquidglass`, `three`, `lenis`, `framer-motion`) unless the target project needs WebGL refraction, 3D scenes, or spring orchestration. The CSS-first optical system must stand completely on its own.
4. **Never Copy Personal Portfolio Content**
   - Never transfer Saquib Sarfaraz's personal bio, resume, private projects (`InCampus`, `AI Spend Audit`, `WonderKids`), social links, or personal identity into user applications.
   - Replace `Saquib OS` branding and `assets/logo/favicon.svg` with the target product's brand identity and domain content.
5. **Visual QA Against `references/`**
   - Before declaring UI implementation complete, compare desktop (`1440px`), interactive states (hover, focus, command palette, modals), and mobile (`390px`) layouts against [`references/`](references/).

---

## 3. Verified Design System Summary

### 3.1 Color & Surface Tokens (`src/index.css` & `tailwind.config.js`)

| Role | CSS Custom Property | Tailwind Token | Value |
| :--- | :--- | :--- | :--- |
| Deep Background Canvas | `--deep-bg` | `deepBg` | `#080A12` |
| Void Alias | — | `void` | `#0B0D12` |
| Secondary Background | `--secondary-bg` | `secondaryBg` | `#10131D` |
| Graphite Surface | `--graphite-surface` | `graphiteSurface` | `#171A25` |
| Raised Surface | `--raised-surface` | `raisedSurface` | `#222633` |
| Neutral Border | `--neutral-border` | `neutralBorder` | `#414655` |
| Highlight Border | `--highlight-border` | `highlightBorder` | `#747B8B` |
| Primary Text | `--primary-text` | `primaryText` | `#F5F6FA` |
| Silver Text | `--silver-text` | `silverText` | `#C6CBD6` |
| Muted Text | `--muted-text` | `mutedText` | `#949BAA` |
| White Highlight | `--white-highlight` | `whiteHighlight` | `#FFFFFF` |
| Base Glass Tint | — | `glass` | `rgba(255, 255, 255, 0.03)` |
| Base Hairline Border | — | `border` | `rgba(255, 255, 255, 0.08)` |
| Interactive Cobalt Accent | — | — | `#2563EB` (`hover: #1D4ED8`) |
| Cobalt Border / Focus | — | — | `#3B82F6` / `#60A5FA` / `#93C5FD` |
| Live Status Emerald | — | — | Tailwind `emerald-400` (`bg-emerald-950/40`, `border-emerald-500/30`) |

### 3.2 Theme Context Architecture (`ThemeContext`)
- Reference `ThemeContext` manages `'aurora' | 'midnight' | 'frost'` state via `data-theme` on `document.documentElement` (`localStorage` key `'saquib_os_theme'`, defaulting to `'aurora'` unless `prefers-color-scheme: light` selects `'frost'`).
- **Verification Note:** The reference `src/index.css` implements only the dark `#080A12` `:root` palette (`aurora` dark baseline). Light-mode or alternate `[data-theme]` CSS variable overrides are **not** defined in the reference stylesheet (`UNKNOWN` / target-defined if the user explicitly requests multi-theme output).

### 3.3 Typography Stack (`index.html` & `tailwind.config.js`)
- **UI & Body (`font-sans`):** `'Inter', sans-serif` (weights `300`–`700` loaded; paired with Tailwind `font-extrabold` / `font-black` for high-impact headings)
- **Display (`font-display`):** `'Space Grotesk', sans-serif` (weights `500`, `700`)
- **HUD / Metadata / Code (`font-mono`):** System monospace stack (`ui-monospace, SFMono-Regular, ...`) used for status badges, eyebrows, nav pills, tags, and keyboard shortcuts.

### 3.4 Three-Level Optical Liquid Glass Hierarchy

1. **Level 1 — Base Cards & Embedded Panels** (`.glass-card`, `.glass-card-hover`, `.glass-panel`, `.project-card-interactive`)
   - `backdrop-filter: blur(24px) saturate(160%)` (`.glass-panel`: `blur(22px) saturate(150%)`)
   - Directional 1px specular top rim (`border-top-color: rgba(255, 255, 255, 0.32)`), subtle bottom shadow bevel, hover lift `translateY(-4px)`.
2. **Level 2 — Raised Floating Capsules & Navbars** (`.apple-glass-pill`, `.glass-surface-2`)
   - `backdrop-filter: blur(28px) saturate(180%) contrast(105%)`
   - Bright top bevel (`rgba(255, 255, 255, 0.38)`), deep elevation shadow (`0 24px 55px -12px rgba(0, 0, 0, 0.88)`).
3. **Level 3 — Overlays, Modals, Command Palettes & Drawers** (`.optical-modal-card`, `.glass-surface-3`, `.optical-dropdown`)
   - `backdrop-filter: blur(32px) saturate(180%) contrast(105%)` (`.optical-dropdown`: `blur(28px) saturate(180%)`)
   - Deepest backdrop stop (`rgba(8, 10, 18, 0.98)`) for crisp readability over blurred content.
4. **Companion Optical Rules**
   - **Nested Glass (`.glass-nested-child`):** Use inside any Level 1–3 surface instead of stacking another `backdrop-filter` container, preventing muddy blur artifacts.
   - **Inset Inputs (`.optical-glass-input`):** Inverted lighting (`inset 0 2px 4px 0 rgba(0, 0, 0, 0.5)` top shadow, subtle `rgba(255, 255, 255, 0.2)` bottom catchlight).
   - **Specular Glare & Prismatic Edge:** `.apple-specular-glare` (`.optical-specular-sheen`) adds a 140° masked top sheen; `.apple-glass-edge::after` (`.optical-glass-edge::after`) adds a 1px `mask-composite: exclude` rim reflection.
   - **Interactive Glass Buttons (`.apple-glass-btn` / `.optical-glass-btn`):** `blur(20px) saturate(160%)`, hover lift `-1.5px`, active press `translateY(0.5px) scale(0.985)`, accessible `focus-visible` outline, `disabled` `opacity: 0.35`.
   - **WebGL Shader Blending (`.liquid-glass-element > canvas`):** **Always** keep `pointer-events: none !important`, `border-radius: inherit !important`, `mix-blend-mode: screen !important`, and `opacity: 0.28 !important` so `@ybouane/liquidglass` refraction blends as pure light instead of washing dark glass white.

### 3.5 Motion, Scroll & Accessibility Standards
- **Easing Curve:** `cubic-bezier(0.16, 1, 0.3, 1)` (`.ease-out-expo` and Framer Motion `[0.16, 1, 0.3, 1]`).
- **Smooth Scroll:** Lenis (`duration: 1.2`) disabled when `prefers-reduced-motion: reduce`; scrollable modals apply `data-lenis-prevent` and pause background scroll when open.
- **Reduced Motion & Fallbacks:** WebGL shaders (`@ybouane/liquidglass`, `HeroWaterRipple`, `Three.js`), `Lenis`, and custom desktop cursor (`pointer: coarse` check) must disable cleanly on reduced motion or touch devices and dispose GPU resources on unmount.
- **Mobile Navigation & Touch:** Minimum `44px` tap targets (`min-h-[44px]`), constrained floating drawer width (`min(340px, calc(100vw - 24px))`), zero horizontal overflow (`overflow-x: hidden` / `overflow-x-clip`).

---

## 4. Pre-Handoff Verification Checklist

- [ ] Target app business logic, routes, and APIs work identically before and after styling.
- [ ] Zero personal portfolio copy, resumes, or personal social links exist in the output.
- [ ] All colors, glass levels, borders, and fonts match verified `saquib-ui` tokens (no invented variables).
- [ ] Nested surfaces use `.glass-nested-child`; inputs use `.optical-glass-input`; WebGL canvases use `mix-blend-mode: screen` (`opacity: 0.28`).
- [ ] Keyboard `Escape`, focus-visible outlines, `aria-*` modal roles, and `prefers-reduced-motion` behave correctly.
- [ ] Desktop (`1440px`), interactive modals/hover states, and mobile (`390px`) match the visual standards in `references/`.
