# 12 — AI Implementation Workflow (Framework-Independent)

This workflow provides a repeatable, step-by-step protocol for AI agents and engineers to audit any existing web application (React, Next.js, Vue, Svelte, Astro, or plain HTML/CSS) and apply **Saquib UI's Pure Liquid Glass** design system **without breaking business logic or forcing unwanted dependencies**.

---

## 1. Core Architectural Guardrails

1. **CSS-First, Zero Forced Dependencies**:
   - The Pure Liquid Glass visual system (`.glass-card`, `.apple-glass-pill`, `.apple-glass-btn`, `.optical-modal-card`, `.optical-dropdown`, `.glass-nested-child`, `.optical-glass-input`, `.optical-active-pill`, `.apple-specular-glare`, `.apple-glass-edge`) is **100% pure CSS**.
   - Do **not** force `framer-motion`, `lenis`, `three`, `@ybouane/liquidglass`, or even Tailwind CSS onto a target project that uses a different styling/motion stack. Translate layout/spacing utilities into the target app's native CSS, CSS Modules, SCSS, or utility framework.
   - Adopt motion/WebGL/smooth-scroll packages only as opt-in enhancements when the target project already uses them or explicitly requests them.
2. **Strict Separation of Presentation vs. Business Logic**:
   - **NEVER** modify API clients, state management, form validation/submission handlers, authentication, routing logic, event callbacks (`onClick`, `onSubmit`, `onChange`), or accessibility semantics (`disabled`, `aria-*`, `required`, `type`) unless fixing an accessibility gap.
   - Only update container wrappers, surface classes, typography/color tokens, spacing, and visual feedback states.
3. **Avoid Copying Legacy / Unstyled Reference Artifacts**:
   - Do **not** blindly copy class names that exist in legacy source files without corresponding definitions in `src/index.css` or `tailwind.config.js`: `.reveal`, `.about-glass`, `holoCyan`, `xs:`, `pt-safe`, `pb-safe`, `safe-area-inset`, `scrollbar-thin`, `scrollbar-none`. Implement explicit styles or standard CSS alternatives if needed.

---

## 2. Step-by-Step AI Execution Pipeline

### Phase 0 — Target Application Discovery & Audit (Read-Only)
Before modifying any file, inspect the target repository to produce a quick inventory:

1. **Detect Stack & Styling Architecture**:
   - Identify framework (React, Vue, Svelte, Angular, static HTML), styling engine (Tailwind v3/v4, CSS Modules, Sass, Vanilla CSS, styled-components, UI library like MUI/shadcn), and existing theme tokens.
2. **Map Surfaces to Saquib UI Elevation Levels**:
   - **Canvas Root** → Deep Obsidian `#080A12` + primary text `#F5F6FA`
   - **Level 1 Surfaces** (feature cards, grid tiles, embedded viewports) → `.glass-card` / `.glass-panel`
   - **Level 2 Surfaces** (floating headers, spotlight panels, KPI tiles, active timelines) → `.apple-glass-pill`
   - **Level 3 Surfaces** (modals, command palettes, popovers, dropdowns, mobile drawers) → `.optical-modal-card` / `.optical-dropdown`
   - **Nested Inner Blocks** (stat sub-cards, code wells, tag pills, list rows inside Level 1–3 cards) → `.glass-nested-child` *(never stack a `backdrop-filter` surface inside another `backdrop-filter` surface)*
   - **Form Controls** (inputs, search bars, textareas, selects) → `.optical-glass-input`
   - **Sticky/Stacked Overlapping Mobile Decks** → Opaque-frosted `#0D101A` + `backdrop-blur-2xl` *(prevents underlying card text bleed)*
3. **Map Interactive Controls to Button Tiers**:
   - **Primary CTA** → Glass-laminated white pill (`!bg-white/95 !text-black hover:!bg-white`) or solid white (`bg-white text-black`)
   - **Live / Highlight Action** → Electric-Blue Accent Pill (`#2563EB` hover `#1D4ED8`)
   - **Secondary Action / Utility / Icon Trigger** → `.apple-glass-btn`
   - **Active Tab / Nav Indicator** → `.optical-active-pill`
   - **Inline Drawer / List / Prompt Chips** → `.glass-nested-child` rows or `#171A25` / `#414655` pills
4. **Lock Business Logic Boundaries**:
   - List every handler (`onSubmit`, `fetch`, router hooks, store dispatches, conditional renders) that must stay functionally identical.

---

### Phase 1 — Foundation Tokens & Material Stylesheet
Install the design tokens and optical glass primitives in the target app's global stylesheet (preserving existing reset/font rules if needed):

1. **Inject CSS Custom Properties & Base Canvas**:
   - Add `:root` tokens (`--deep-bg: #080A12`, `--secondary-bg: #10131D`, `--graphite-surface: #171A25`, `--raised-surface: #222633`, `--neutral-border: #414655`, `--highlight-border: #747B8B`, `--silver-text: #C6CBD6`, `--primary-text: #F5F6FA`, `--muted-text: #949BAA`, `--white-highlight: #FFFFFF`).
   - Set dark canvas `background-color: #080A12`, `color: #F5F6FA`, `overflow-x: hidden`.
   - If the target app already uses a light theme toggle, either scope Saquib UI under `[data-theme="dark"]` / `.saquib-glass-theme` or explicitly author light-mode overrides (note: reference source defines dark mode only).
2. **Add Pure Liquid Glass Material Classes**:
   - Copy/adapt `.glass-card`, `.glass-card-hover`, `.project-card-interactive`, `.glass-panel`, `.apple-glass-pill`, `.optical-modal-card`, `.optical-dropdown`, `.glass-nested-child`, `.optical-glass-input`, `.optical-active-pill`, `.apple-specular-glare`, `.apple-glass-edge`, `.apple-glass-btn` (plus `.optical-*` aliases if preferred).
   - Add `.ease-out-expo` (`cubic-bezier(0.16, 1, 0.3, 1)`), custom thin dark scrollbar (`#080A12` track, `#222633` thumb, `#747B8B` hover), and a global `@media (prefers-reduced-motion: reduce)` safeguard.
3. **Typography Setup (Optional)**:
   - Configure `Inter` (`sans`), `Space Grotesk` (`display`), and system/preferred monospace (`mono`). If the target app already defines brand fonts, keep them unless instructed otherwise.

---

### Phase 2 — Layout Grid, Containers & Backdrop Architecture
Refactor outer page shells and section wrappers to match Saquib UI's spatial rhythm without changing route hierarchy:

1. **Establish Container Width Hierarchy**:
   - Floating Header: `max-w-6xl` (`1152px`)
   - Wide timelines / showcases: `max-w-7xl` (`1280px`) or `max-w-6xl`
   - Primary feature/KPI sections: `max-w-5xl` (`1024px`)
   - Focused forms, timelines, dashboards, chat streams: `max-w-4xl` (`896px`)
   - Compact spotlight cards / modals: `max-w-3xl` (`768px`) or `max-w-xl` (`576px`)
2. **Apply Stepped Section Padding & Dividers**:
   - Major sections: `py-24 px-4 sm:px-6` (`space-y-12` to `space-y-16`)
   - Standard sections: `py-20 px-4 sm:px-6`
   - Compact bands: `py-16 px-4 sm:px-6`
   - Separate stacked sections with `border-t border-[#171A25]`.
3. **Add Optional Non-Blocking Ambient Backdrop**:
   - Mount subtle radial light blurs and hairline grid (`AuroraBackground` pattern) at `fixed inset-0 pointer-events-none z-[-1]` so translucent `backdrop-filter` glass cards always have soft luminance gradients to refract.
4. **Verify Z-Index Hierarchy**:
   - Backdrop (`-1`) < Content (`0`–`10`) < Header/Popovers (`50`) < Modals/Command Palette (`100`) < Full-Screen Sub-Apps (`120`–`150`).

---

### Phase 3 — Surface & Component Migration
Upgrade each UI component category cleanly, checking inner/outer nesting rules:

1. **Navigation Shell**:
   - Convert top header into a `fixed` floating capsule (`rounded-full apple-glass-pill apple-glass-edge`) inside `max-w-6xl`.
   - Ensure `<nav>` retains `overflow-hidden` if using `.apple-specular-glare`, while its parent wrapper holds `overflow-visible` so the mobile drawer (`.saquib-os-navigation`) or dropdowns can extend underneath cleanly.
   - Apply `.optical-active-pill` to active navigation items.
2. **Cards & Panels**:
   - Add `.glass-card .apple-glass-edge` (and `.glass-card-hover` if interactive) to outer cards; mount `<div class="apple-specular-glare" aria-hidden="true"></div>` inside `overflow-hidden` cards.
   - Convert all inner cards, callouts, spec boxes, and pill tags inside a glass card to `.glass-nested-child` (avoiding double `backdrop-filter`).
   - Standardize radii (`rounded-3xl` for primary/showcase cards, `rounded-2xl` for grid cards & nested boxes, `rounded-xl` for compact items & rows).
3. **Inputs & Forms**:
   - Apply `.optical-glass-input` to all `<input>`, `<textarea>`, and search field wrappers (`rounded-xl` or `rounded-full`).
   - Bind `<label htmlFor="...">` to explicit `id` attributes and use uppercase `text-[10px]` mono labels (`text-slate-300 font-bold`).
4. **Modals, Drawers & Dropdowns**:
   - Apply `.optical-modal-card .apple-glass-edge` over `bg-black/80`–`85 backdrop-blur-md`/`xl` scrims.
   - Apply `.optical-dropdown .apple-glass-edge` to popovers, tooltips, and menus.
   - Add `overflow-y: auto` + `overscroll-behavior: contain` on modal/drawer bodies.

---

### Phase 4 — Button Hierarchy & Interaction Polish
Apply consistent action hierarchy across every screen:

1. **One Primary CTA Per View**: Convert the primary conversion button/link per section or modal footer to solid high-contrast white (`!bg-white/95 !text-black` + `.apple-glass-btn`, or `bg-white text-black`) or `#2563EB` live action pill.
2. **Secondary & Icon Controls**: Apply `.apple-glass-btn` to secondary actions, toolbar buttons, close icons, and filter pills.
3. **Preserve State Hooks**: Ensure existing `disabled`, `isLoading`, and error/success state logic remains intact, visually mapping disabled states (`opacity: 0.35`, `cursor: not-allowed`) and focus-visible rings (`1.5px` white outline or `focus-visible:ring-2 focus-visible:ring-white`).

---

### Phase 5 — Responsive Adaptation & Mobile Ergonomics
Test and adapt layouts across `< 640px`, `640px–767px`, `768px–1023px`, and `≥ 1024px`:

1. **Mobile Navigation Drawer**: Switch inline desktop links (`hidden lg:flex`) to a compact hamburger toggle (`lg:hidden`) controlling a clamped `.saquib-os-navigation` drawer (`min(340px, calc(100vw - 24px))`) with `min-h-[44px]` touch targets and a 2-column `.mobile-navigation-grid`. Auto-close on `Escape`, outside tap, and viewport resize `>= 1024px`.
2. **Prevent Sticky/Stacked Glass Bleed**: If implementing stacked mobile card decks (`MobilePortfolioStack` pattern), switch translucent `.glass-card` backgrounds to opaque-frosted `#0D101A` (`border-white/20 backdrop-blur-2xl`) and set parent `<section>` overflow to `overflow-visible` on mobile so `position: sticky` functions properly.
3. **Full-Screen Input/Feed Viewports**: Use `100dvh` and `window.visualViewport` (`--vvh`) height syncing on mobile chat/input screens so on-screen keyboards never cover the submit bar.
4. **Zero Horizontal Scroll**: Ensure `min-w-0` + `truncate` on flex/grid children and `max-w-[calc(100vw-24px)]` / `calc(100vw-32px)` on floating popovers/drawers.

---

### Phase 6 — Accessibility Hardening & Verification
Before finalizing any implementation, run this mandatory verification pass (remediating the baseline gaps noted in `11-accessibility.md`):

- [ ] **Pure Glass Layer Check**: Every Level 1/2/3 card has directional top/bottom borders (`border-top-color` > `border-bottom-color`), `.apple-glass-edge`, `.apple-specular-glare` (with `overflow-hidden`), and **no** double-blurred nested `backdrop-filter` children.
- [ ] **Contrast & Readability**: All text over glass and opaque-frosted decks passes contrast checks; primary CTAs remain solid high-contrast white or `#2563EB`.
- [ ] **Keyboard & Dialog Semantics**: Every modal/drawer has `role="dialog"`, `aria-modal="true"`, `Escape` close, focus trap, and focus restoration; every interactive card/tooltip uses native `<button>` or keyboard handlers (`Enter`/`Space`); no bare `focus:outline-none` lacks a `focus-visible` indicator.
- [ ] **Form & Live Regions**: All `<label>` elements map via `htmlFor`/`id`; async status banners and AI chat streams use `aria-live="polite"`.
- [ ] **Reduced Motion**: App respects `prefers-reduced-motion: reduce` across CSS animations, motion transforms, smooth scroll, and WebGL/video loops.
- [ ] **Responsive Breakpoints**: Verified cleanly at `375px` (mobile), `768px` (tablet/md cutover), `1024px` (desktop/lg cutover), and `1440px` with zero horizontal overflow (`document.documentElement.scrollWidth <= window.innerWidth`).
- [ ] **Business Logic Integrity**: All original forms, API calls, navigation routes, state updates, and tests pass with identical functional behavior.
