# `00` — Master Instructions & AI Execution Contract (`saquib-ui`)

> **Role:** Entry-point operational contract for AI coding agents applying `saquib-ui` to greenfield or existing projects.  
> **Reference Architecture:** Verified against Saquib OS (`React 19`, `Vite 8`, `Tailwind CSS 3.4`, `Framer Motion 12`, `Lenis 1.3`, `Three.js 0.185`, `@ybouane/liquidglass 1.0.3`, `lucide-react`, `react-icons`).

---

## 1. Mission & Operating Scope

`saquib-ui` equips AI coding agents with a complete, visually verified **Dark Optical Liquid Glass** design system.  
Your job as an agent is to **translate this visual language cleanly into the user's target project** while keeping their application logic intact, avoiding invented tokens, and verifying final UI quality against [`references/`](../references/).

---

## 2. Priority Hierarchy (Conflict Resolution Order)

When two instructions appear to conflict, resolve in strict descending priority:

1. **Target Project Integrity & User Explicit Requirements**
   - Preserve existing domain models, APIs, routing, auth flows, state management, and business logic. Never delete working features just to match a screenshot layout.
2. **Hard Verification & Safety Guardrails (`AGENTS.md` & This Contract)**
   - Zero invented tokens (`UNKNOWN` over guessing), zero personal portfolio content leakage, accessibility compliance, and WebGL/reduced-motion fallbacks.
3. **Modular Design System Specifications (`instructions/01` through `12`)**
   - Detailed token values, CSS recipes, motion curves, navigation behavior, and responsive patterns.
4. **Visual Reference Targets (`references/`)**
   - Pixel-level mood, surface depth, contrast, and spacing checks across desktop (`1440px`), interactive states, and mobile (`390px`).
5. **Reference Assets & Framework Starters (`assets/`, `examples/`)**
   - Starter code and SVGs to adapt idiomatically to the target stack.

---

## 3. Sequential Instruction Index (`01` through `12`)

List the files inside [`instructions/`](./) and read **`01` through `12`** in numerical order before writing styling or layout code:

| Guide | File | Domain Focus | Key Verification Targets |
| :---: | :--- | :--- | :--- |
| **`00`** | [`00-master-instructions.md`](00-master-instructions.md) | **Master Instructions** *(this file)* | Priority rules, `UNKNOWN` protocol, execution workflow, QA checklist |
| **`01`** | [`01-design-philosophy.md`](01-design-philosophy.md) | **Design Philosophy & Optical Physics** | Light transmission, dark obsidian depth (`#080A12`), engine separation |
| **`02`** | [`02-color-system.md`](02-color-system.md) | **Color System & Theme Context** | `--deep-bg` through `--white-highlight`, cobalt `#2563EB`, `aurora` / `midnight` / `frost` |
| **`03`** | [`03-typography.md`](03-typography.md) | **Typography & HUD Scale** | `Inter` (`font-sans`), `Space Grotesk` (`font-display`), system `font-mono` accents |
| **`04`** | [`04-buttons.md`](04-buttons.md) | **Buttons & Interactive Controls** | `.apple-glass-btn`, white primary CTAs, `#2563EB` live pills, `.optical-active-pill`, magnetic coupling |
| **`05`** | [`05-cards.md`](05-cards.md) | **Cards, Modals & Stacked Decks** | `.glass-card`, `.project-card-interactive`, `.glass-nested-child`, `.optical-modal-card`, mobile decks |
| **`06`** | [`06-glass-effects.md`](06-glass-effects.md) | **Optical Liquid Glass & WebGL / 3D** | 3-level blur hierarchy, `.apple-specular-glare`, `.apple-glass-edge`, `@ybouane/liquidglass`, Three.js |
| **`07`** | [`07-neumorphism.md`](07-neumorphism.md) | **Raised & Inset Optical Micro-Depth** | Top/bottom `inset` bevels, `:active` depressed polarity, `.optical-glass-input` wells |
| **`08`** | [`08-animations.md`](08-animations.md) | **Animations, Springs & Smooth Scroll** | `cubic-bezier(0.16, 1, 0.3, 1)`, Framer Motion springs, `Lenis` (`duration: 1.2`), GLSL/Three.js |
| **`09`** | [`09-layouts.md`](09-layouts.md) | **Page Layouts & Floating Shells** | Container rhythm, z-index stack, floating capsule navbar, `.saquib-os-navigation`, `AIPage` |
| **`10`** | [`10-responsive-design.md`](10-responsive-design.md) | **Responsive Design & Mobile Ergonomics** | Breakpoints, `visualViewport` `--vvh`, `44px` tap targets, mobile card decks, zero overflow |
| **`11`** | [`11-accessibility.md`](11-accessibility.md) | **Accessibility Audit & Remediation** | `prefers-reduced-motion`, `:focus-visible`, `Escape` closing, verified gaps & fixes |
| **`12`** | [`12-implementation-workflow.md`](12-implementation-workflow.md) | **Implementation Workflow & Visual QA** | Framework-agnostic 6-phase porting + visual diff against `references/` |

> **Note:** Read [`01-design-philosophy.md`](01-design-philosophy.md) through [`12-implementation-workflow.md`](12-implementation-workflow.md) sequentially to preserve all design token, optical elevation, and accessibility invariants.

---

## 4. Verification Rules (`UNKNOWN` Protocol)

AI agents operating on `saquib-ui` must enforce strict epistemic accuracy:

1. **Cite Only Observed Values:** Never state a hex color, blur radius, box-shadow, CSS variable, font weight, or library prop unless you directly read it in `saquib-ui` or the target repository.
2. **Never Fill Gaps by Guessing:** If a needed specification is missing or unimplemented in the reference files, record **`UNKNOWN`** explicitly.
   - *Verified example:* `ThemeContext` switches `data-theme` between `'aurora'`, `'midnight'`, and `'frost'`, **but** the reference `src/index.css` only defines the dark `#080A12` `:root` palette. Exact light-mode (`frost`) CSS variable overrides are **`UNKNOWN`** in the reference source and must be authored explicitly if light mode is requested by the user.
3. **Verify Target Dependencies First:** Never import `@ybouane/liquidglass`, `framer-motion`, `lenis`, `three`, or `lucide-react` into a target project without verifying `package.json` (or asking/installing cleanly if appropriate for the target stack).

---

## 5. Phased Execution Contract

Follow these five phases for every UI build or redesign task:

### Phase 1 — Target Discovery & Logic Protection
- Inspect the target project's `package.json`, framework config, CSS setup, routes, and state management.
- Document existing interactive handlers, API calls, form validation, and business constraints so **none are lost**.

### Phase 2 — Token & Optical Foundation
- Port verified CSS variables (`--deep-bg: #080A12` through `--white-highlight: #FFFFFF`) and Tailwind theme tokens (`deepBg`, `void`, `secondaryBg`, `graphiteSurface`, `raisedSurface`, `neutralBorder`, `highlightBorder`, `primaryText`, `silverText`, `mutedText`).
- Configure `Inter`, `Space Grotesk`, and monospace utilities (`font-mono`).
- Port the 3-level Liquid Glass utilities (`.glass-card`, `.apple-glass-pill`, `.optical-modal-card`, `.glass-nested-child`, `.optical-glass-input`, `.apple-glass-btn`, `.apple-specular-glare`, `.apple-glass-edge`).

### Phase 3 — Surface & Interaction Implementation
- Apply `#080A12` deep canvas and subtle ambient background layers without distracting high-saturation blobs.
- Map UI elements to the correct elevation level:
  - **Level 1:** Cards & panels (`.glass-card`)
  - **Level 2:** Floating navigation capsules & segment pills (`.apple-glass-pill`)
  - **Level 3:** Modals, command palettes (`⌘K`), dropdowns, and drawers (`.optical-modal-card`, `.optical-dropdown`)
- Enforce `.glass-nested-child` for any card/tag inside a glass parent, and `.optical-glass-input` for inputs.
- If using WebGL refraction (`@ybouane/liquidglass`), enforce `.liquid-glass-element > canvas` (`mix-blend-mode: screen !important`, `opacity: 0.28 !important`, `pointer-events: none !important`) plus WebGL/`prefers-reduced-motion` fallback.

### Phase 4 — Domain Content & Identity Hygiene
- Verify **zero** personal portfolio text, resumes, personal URLs, or `Saquib OS` branding appear in the target application.
- Bind all UI slots strictly to the target application's real data, domain copy, and brand assets.

### Phase 5 — Build Verification & Visual QA
- Run the target project's build/typecheck/lint commands after your final edit.
- Inspect rendered desktop (`1440px`), interactive states, and mobile (`390px`) against [`references/`](../references/).

---

## 6. Visual QA & Acceptance Checklist

Before concluding work, verify every item below:

- [ ] **Canvas & Contrast:** Background sits cleanly on `#080A12`; primary headings `#F5F6FA` / `#FFFFFF` and body text `#C6CBD6` / `#949BAA` maintain crisp legibility.
- [ ] **Specular Top Rim & Bevel:** Cards and floating pills show subtle bright 1px top catchlights (`rgba(255,255,255,0.32–0.44)`) and dark lower bevel shadows — never flat matte gray boxes.
- [ ] **Zero Blur Muddiness:** Child cards/tags inside glass containers use `.glass-nested-child` instead of compounding full `backdrop-filter: blur(24px+)` layers.
- [ ] **WebGL Screen Blend (if enabled):** Refraction shader canvases blend delicately (`mix-blend-mode: screen`, `opacity: 0.28`) with zero white-wash artifacts and clean fallback when WebGL is disabled.
- [ ] **Interactive Polish:** Hover lifts (`-4px` cards, `-1.5px` buttons), active press compression (`scale(0.985)`), and cobalt (`#2563EB`) focus/active accents match [`references/interactions/`](../references/interactions/).
- [ ] **Overlays & Scroll Locking:** Modals and Command Palette (`⌘K`) lock background scroll cleanly, close via `Escape` and backdrop click, and support inner scroll (`data-lenis-prevent` if using Lenis).
- [ ] **Mobile Ergonomics (`390px`):** Zero horizontal scroll, `44px` minimum tap targets, clean drawer bounding (`min(340px, calc(100vw - 24px))`), matching [`references/mobile/`](../references/mobile/).
- [ ] **Accessibility:** Visible `:focus-visible` outlines, semantic ARIA roles on dialogs/menus, and full `prefers-reduced-motion: reduce` support.
