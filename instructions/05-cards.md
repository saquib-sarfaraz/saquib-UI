# 05 — Cards, Containers & Optical Surfaces

This specification documents the **Saquib UI** Pure Liquid Glass elevation hierarchy, optical material layers, card variants, mobile stacked card decks, and verified interactive states (`Default`, `Hover`, `Active`, `Focus`, `Disabled`, `Mobile`). All CSS properties and component patterns are sourced directly from the reference codebase; unimplemented states are marked `UNKNOWN / NOT DEFINED IN SOURCE`.

---

## 1. Pure Liquid Glass Elevation Architecture

Saquib UI models glass surfaces as **physical optical slabs suspended over a deep obsidian backdrop (`#080A12`)**. Every glass card composes four optical layers:

1. **Directional Translucent Gradient Substrate**: Uses steep vertical gradients (`175deg`, `170deg`, or `165deg`) so the upper region catches top-down ambient white light (`0.06`–`0.095`) before settling into deep slate-obsidian (`#171A25` / `#10131D` / `#080A12` at `0.55`–`0.98` alpha).
2. **Backdrop Refraction & Saturation**: `backdrop-filter: blur(22px–32px) saturate(150%–180%) [contrast(105%)]` paired with `-webkit-backdrop-filter`.
3. **Asymmetric Edge Refraction & Prismatic Rim Mask**:
   - **Perimeter Rim**: `border-top-color` (`0.28`–`0.44`) is significantly brighter than `border` (`0.12`–`0.18`) and `border-bottom-color` (`0.05`–`0.08`).
   - **`.apple-glass-edge` / `.optical-glass-edge`**: Adds a `1px` `::after` prismatic border mask via `padding: 1px` and `mask-composite: exclude` (`-webkit-mask-composite: xor`), tracing a `140deg` metallic reflection around the exact `border-radius: inherit` at `opacity: 0.88`.
4. **Specular Glare Overlay & Multi-Stop Depth Shadows**:
   - **`.apple-specular-glare` / `.optical-specular-sheen`**: Positioned `absolute inset-0 pointer-events-none`, masked vertically with `mask-image: linear-gradient(180deg, rgba(0,0,0,1) 0%, rgba(0,0,0,0.6) 35%, rgba(0,0,0,0) 80%)`. Resting `opacity: 0.72` increases to `0.95` on parent `:hover`.
   - **Shadow Stack**: Outer contact shadow + wide ambient drop shadow (`rgba(0,0,0,0.68–0.95)`) + inner top highlight (`inset 0 1–1.5px`) + inner side rim (`inset 1px 0`) + inner bottom darkening (`inset 0 -1 to -2px`).

### Critical Nesting Rule (Anti-Muddy Glass)
Never place a `backdrop-filter` card inside another `backdrop-filter` card. Inner sub-cards inside Level 1, 2, or 3 surfaces **must** use `.glass-nested-child`, which omits `backdrop-filter` and relies on translucent gradients (`rgba(255,255,255,0.065)` → `rgba(23,26,37,0.55)`) and directional edge highlights to stay crisp.

### Critical Clipping Rule for Specular Glare
`.apple-glass-pill` defaults to `overflow: visible` (for dropdowns/popovers). Whenever a card mounts `<div className="apple-specular-glare" />`, add `overflow-hidden` so the specular gradient clips to `border-radius: inherit`.

---

## 2. Elevation Tier Summary

| Tier | CSS Classes | Backdrop Filter | Top Border Alpha | Primary Role |
| --- | --- | --- | --- | --- |
| **Level 1 (Base)** | `.glass-card`, `.glass-panel` | `blur(24px) saturate(160%)` / `blur(22px) sat(150%)` | `0.32` / `0.28` | Grid cards, showcase panels, embedded containers |
| **Level 2 (Raised)** | `.apple-glass-pill`, `.glass-surface-2` | `blur(28px) saturate(180%) contrast(105%)` | `0.38` | Floating navbar, spotlight cards, KPI tiles, IDE container, timeline cards |
| **Level 3 (Overlay)** | `.optical-modal-card`, `.glass-surface-3`, `.optical-dropdown` | `blur(32px) saturate(180%) contrast(105%)` / `blur(28px) sat(180%)` | `0.44` / `0.40` | Modals, command palette, mobile drawer, tooltips, dropdown menus |
| **Nested Child** | `.glass-nested-child` | None (prevents muddy double blur) | `0.28` | Inner spec boxes, metric sub-tiles, code well, drawer items, tag chips |
| **WebGL Shader** | `LiquidGlassContainer` + `LiquidGlassElement` | WebGL shader (`mix-blend-mode: screen; opacity: 0.28`) | Configurable (`edgeHighlight`) | Desktop timeline/feature cards with real-time chromatic dispersion |

---

## 3. Verified Card Variants & Complete State Specifications

### Variant 1: Level 1 Base Glass Card (`.glass-card`, `.glass-card-hover`, `.project-card-interactive`)

```css
.glass-card {
  position: relative;
  background: linear-gradient(
    175deg,
    rgba(255, 255, 255, 0.065) 0%,
    rgba(255, 255, 255, 0.015) 25%,
    rgba(23, 26, 37, 0.72) 55%,
    rgba(12, 15, 23, 0.88) 100%
  );
  backdrop-filter: blur(24px) saturate(160%);
  -webkit-backdrop-filter: blur(24px) saturate(160%);
  border: 1px solid rgba(255, 255, 255, 0.13);
  border-top-color: rgba(255, 255, 255, 0.32);
  border-bottom-color: rgba(255, 255, 255, 0.06);
  box-shadow:
    0 4px 14px -2px rgba(0, 0, 0, 0.45),
    0 20px 48px -10px rgba(0, 0, 0, 0.78),
    inset 0 1px 1px 0 rgba(255, 255, 255, 0.32),
    inset 1px 0 1px 0 rgba(255, 255, 255, 0.08),
    inset 0 -1px 1.5px 0 rgba(0, 0, 0, 0.55);
  transition: all 0.4s cubic-bezier(0.16, 1, 0.3, 1);
}
```

- **Anatomy & Proportions (Verified Uses)**:
  - **Flagship Case-Study Card** (`Projects.jsx`): `p-6 md:p-10 rounded-3xl glass-card apple-glass-edge project-card-interactive`, 2-column internal editorial grid (`md:grid-cols-2 gap-8`), `data-cursor-label="FLAGSHIP"`.
  - **Standard Feature / Ecosystem Card** (`Projects.jsx`, `ProjectCard.jsx`, `CurrentlyBuilding.jsx`, `PlayZoneModal.jsx`): `p-6` or `p-7`, `rounded-2xl` or `rounded-3xl`, `flex flex-col justify-between`.
  - **Compact Horizontal Item Card** (`Projects.jsx` learning items): `p-4 rounded-xl flex items-center justify-between gap-4`.
  - **Compact Skill Badge Card** (`TechTooltip.jsx`): `p-2.5 sm:p-3.5 rounded-xl flex items-center justify-between`.
  - **Profile / Summary Container** (`AboutMe.jsx`): `p-8 rounded-3xl` (or `p-5 rounded-2xl` for badge group).
  - **Interactive Terminal Card** (`TerminalConsole.jsx`): `max-w-2xl rounded-2xl` with titlebar, scroll output well (`max-h-48`), and `.optical-glass-input` bottom prompt.

| State | Verified Specification |
| --- | --- |
| **Default** | `.glass-card` gradient, `blur(24px) saturate(160%)`, top border `0.32`, `.apple-glass-edge` rim (`opacity: 0.88`), `.apple-specular-glare` (`opacity: 0.72`). |
| **Hover (`.glass-card-hover:hover`)** | Gradient brightens (`0.095 / 0.025 / rgba(34,38,51,0.78) / rgba(18,22,33,0.92)`), border `0.22` (top `0.48`, bottom `0.10`), `transform: translateY(-4px)`, drop shadow `0 28px 60px -12px rgba(0,0,0,0.85)`, ambient white glow `0 0 25px rgba(255,255,255,0.04)`, top inset `0.48`. Glare child rises to `opacity: 0.95`. |
| **Hover (`.project-card-interactive:hover`)** | `transform: translateY(-4px)`, electric-blue border highlight `rgba(59,130,246,0.38)` & `border-top-color: rgba(147,197,253,0.65)`, blue glow `0 0 30px rgba(37,99,235,0.14)`, top inset `0.55`. Nested `.project-tag-pill` transitions to `border-color: rgba(59,130,246,0.35); color: #f1f5f9`. |
| **Hover (3D Tilt / Skill Variant)** | `ProjectCard.jsx` applies dynamic spring tilt (`rotateX: y * -10`, `rotateY: x * 10`, `scale: 1.02`, `perspective: 1000`). `TechTooltip` & `CurrentlyBuilding` add `hover:border-[#2563EB]/40`. |
| **Active** | `PlayZoneModal` arcade cards: `whileTap={{ scale: 0.98 }}`. Mobile stacked cards: `active:scale-[0.99]`. Other `.glass-card` variants: `UNKNOWN / NOT DEFINED IN SOURCE`. |
| **Focus** | `UNKNOWN / NOT DEFINED IN SOURCE` (cards are non-focusable layout containers; focus styling resides on child interactive controls). |
| **Disabled** | `PlayZoneModal` "Coming Soon" state dims text (`#C6CBD6` / `#949BAA`) and locks footer badge (`cursor-not-allowed`, `bg-[#171A25] border-[#414655]`). Generic `.glass-card:disabled`: `UNKNOWN / NOT DEFINED IN SOURCE`. |
| **Mobile** | Multi-column card grids collapse to `grid-cols-1` (feature cards) or `grid-cols-2` (`TechTooltip`). Below `md` (`<768px`), `Projects.jsx` replaces desktop cards with `MobilePortfolioStack` opaque-frosted deck cards (`bg-[#0D101A]`). |

---

### Variant 2: Level 1 Embedded Glass Panel (`.glass-panel`)
Used for large embedded viewport frames (`GameZone.jsx` container).

- **Styling**: `rounded-[32px] glass-panel apple-glass-edge relative overflow-hidden` with `.apple-specular-glare`.
- **CSS Values**: `175deg` gradient (`rgba(255,255,255,0.06)` → `0.015` → `rgba(23,26,37,0.68)` → `rgba(14,17,26,0.85)`), `backdrop-filter: blur(22px) saturate(150%)`, border `0.12` (`top: 0.28`, `bottom: 0.05`), drop `0 20px 45px -8px rgba(0,0,0,0.68)`.
- **States**:
  - **Default**: Top control bar (`p-6 md:p-8 border-b border-white/10`) + embedded viewport (`h-[600px] md:h-[700px] bg-void/30`).
  - **Hover / Active / Focus / Disabled**: `UNKNOWN / NOT DEFINED IN SOURCE`.
  - **Mobile**: Header stacks `flex-col md:flex-row`; action buttons stack `flex-col sm:flex-row`.

---

### Variant 3: Level 2 Raised Optical Glass Card (`.apple-glass-pill` / `.glass-surface-2`)
Used for floating navigation capsules, spotlight modules, metric KPI cards, timeline accordion items, IDE spotlights, dashboards, and 404 cards.

- **CSS Values**: `175deg` gradient (`rgba(255,255,255,0.09)` → `0.02` → `rgba(16,19,29,0.88)` → `rgba(10,12,20,0.95)`), `backdrop-filter: blur(28px) saturate(180%) contrast(105%)`, border `0.15` (`top: 0.38`, `bottom: 0.07`), 7-layer shadow stack (`0 4px 12px -2px`, `0 24px 55px -12px rgba(0,0,0,0.88)`, `0 8px 24px -4px rgba(255,255,255,0.03)`, plus 4 directional insets), `overflow: visible` by default.
- **Verified Sub-Patterns**:
  - **KPI Metric Card** (`SelectedImpact.jsx`): `p-4 sm:p-6 rounded-2xl sm:rounded-3xl apple-glass-pill apple-glass-edge`, 3-zone vertical stack (animated numeric metric + trend icon → label → 2-line description → `border-t border-[#222633]` category footer), `data-cursor-label="METRIC"`.
  - **Spotlight / Dashboard / Form Card** (`CurrentInternshipSpotlight.jsx`, `RecruiterDashboard.jsx`, `Contact.jsx`, `Footer.jsx`): `p-6 md:p-8` or `p-8 md:p-10`, `rounded-3xl`, internal `.glass-nested-child` grids.
  - **Accordion Timeline Card** (`Experience.jsx`): `p-5 sm:p-7 md:p-8 rounded-2xl sm:rounded-3xl`. Pinned/active items apply `border-[#2563EB]/45 shadow-[0_16px_48px_rgba(37,99,235,0.14)]` and a top `h-1` `#3B82F6` animated pulse line.
  - **Interactive IDE Spotlight Card** (`WorkspaceSection.jsx`): `rounded-xl sm:rounded-2xl p-3 sm:p-4`, mouse-reactive `rotateX/Y ±2.5deg`, nested code preview well + collapsible console log drawer.
  - **WebGL-Paired Timeline Card** (`Leadership.jsx` desktop): Wraps `.apple-glass-pill` inside `<LiquidGlassElement>` (`rounded-2xl p-5`).

| State | Verified Specification |
| --- | --- |
| **Default** | Raised Level 2 gradient, `blur(28px) saturate(180%) contrast(105%)`, top border `0.38`, `.apple-specular-glare` `opacity: 0.72`. |
| **Hover** | `.apple-glass-pill:hover > .apple-specular-glare` rises to `opacity: 0.95`. Component hover additions: KPI cards (`whileHover={{ y: -6, scale: 1.02 }}`, `hover:border-[#2563EB]/40`), Timeline non-pinned (`hover:border-white/40 hover:shadow-[0_12px_36px_rgba(0,0,0,0.6)]`), Desktop Leadership (`scale-[1.02] border-white/40 bg-[#121624]/90` + WebGL refraction boost). |
| **Active** | `Experience.jsx` toggles expanded accordion body on click; other Level 2 cards: `UNKNOWN / NOT DEFINED IN SOURCE`. |
| **Focus** | `UNKNOWN / NOT DEFINED IN SOURCE`. |
| **Disabled** | `UNKNOWN / NOT DEFINED IN SOURCE`. |
| **Mobile** | KPI cards arrange in `grid-cols-2 lg:grid-cols-4 gap-3` with compact `p-4` padding; Experience cards switch metadata to stacked vertical list (`md:hidden`); Leadership cards switch from 4-col grid to swipeable deck (`lg:hidden`). |

---

### Variant 4: Level 3 Modal, Command & Dropdown Surfaces (`.optical-modal-card` / `.optical-dropdown`)
- **`.optical-modal-card` / `.glass-surface-3`**:
  - `170deg` gradient (`rgba(255,255,255,0.095)` → `0.02` → `rgba(16,19,29,0.94)` → `rgba(8,10,18,0.98)`), `backdrop-filter: blur(32px) saturate(180%) contrast(105%)`, border `0.18` (`top: 0.44`, `bottom: 0.07`), deep shadow `0 12px 30px -4px rgba(0,0,0,0.7), 0 36px 90px -15px rgba(0,0,0,0.95)` + 4 directional insets.
  - Applied to: Case Study Modal (`max-w-3xl max-h-[85vh] rounded-3xl`), Live Browser Preview Modal (`max-w-5xl h-[88vh] rounded-3xl`), Play Zone Window (`max-w-5xl h-[92vh] sm:h-[90vh] max-h-[850px] rounded-3xl`), Command Palette (`max-w-xl rounded-2xl`).
- **`.optical-dropdown`**:
  - `170deg` gradient (`rgba(255,255,255,0.1)` → `0.02` → `rgba(16,19,29,0.95)` → `rgba(10,12,20,0.98)`), `backdrop-filter: blur(28px) saturate(180%)`, border `0.18` (`top: 0.40`, `bottom: 0.08`), shadow `0 16px 45px -8px rgba(0,0,0,0.85)`.
  - Applied to: Mobile Navigation Drawer (`.saquib-os-navigation rounded-3xl p-4`), Floating Skill Tooltip (`rounded-xl p-3.5 w-60 sm:w-64`), InBuzz Dropdown Menu (`.incampus-menu-dropdown rounded-2xl p-2`).
- **States**:
  - **Default / Entry**: Modals spring in (`opacity: 0, scale: 0.95–0.96, y: 15–20` → `1, 1, 0`).
  - **Hover**: `.optical-modal-card:hover > .apple-specular-glare` raises glare to `0.95`.
  - **Active / Focus / Disabled**: `UNKNOWN / NOT DEFINED IN SOURCE`.
  - **Mobile**: PlayZone shrinks padding (`p-2 sm:p-6`); `.saquib-os-navigation` clamps width to `min(340px, calc(100vw - 24px))`; `.incampus-menu-dropdown` switches to viewport-fixed `top: 3.75rem; right: 12px; width: min(300px, calc(100vw - 24px))`.

---

### Variant 5: Nested Inner Glass Cards (`.glass-nested-child`)
Designed explicitly for placing cards inside Level 1/2/3 glass containers without creating muddy double `backdrop-filter` artifacts.

```css
.glass-nested-child {
  position: relative;
  background: linear-gradient(
    165deg,
    rgba(255, 255, 255, 0.065) 0%,
    rgba(255, 255, 255, 0.018) 35%,
    rgba(23, 26, 37, 0.55) 100%
  );
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-top-color: rgba(255, 255, 255, 0.28);
  border-bottom-color: rgba(255, 255, 255, 0.06);
  box-shadow:
    0 4px 12px -2px rgba(0, 0, 0, 0.35),
    inset 0 1px 0 0 rgba(255, 255, 255, 0.26),
    inset 0 -1px 1px 0 rgba(0, 0, 0, 0.38);
  transition: all 0.25s ease;
}
```

| State | Verified Specification |
| --- | --- |
| **Default** | `165deg` subtle top-lit translucent gradient, zero `backdrop-filter`, crisp `0.28` top border, `inset 0 1px` highlight. Used for modal info boxes (`p-5 rounded-2xl`), KPI sub-tiles (`p-4 rounded-2xl`), code wells (`p-2.5 sm:p-3 rounded-lg`), list items (`p-3 rounded-xl`), and tag chips. |
| **Hover** | Gradient rises (`0.09 / 0.025 / rgba(34,38,51,0.65)`), border `0.20` (`top: 0.42`), stronger shadow `0 6px 16px -2px rgba(0,0,0,0.45)`, top inset `0.38`. |
| **Active** | Interactive drawer rows add `active:scale-[0.99]`; static sub-cards: `UNKNOWN / NOT DEFINED IN SOURCE`. |
| **Focus / Disabled** | `UNKNOWN / NOT DEFINED IN SOURCE`. |
| **Mobile** | Parent grids collapse `sm:grid-cols-2` / `md:grid-cols-2` / `sm:grid-cols-3` → 1 column (`AboutMe` quick stats retain `grid-cols-2`). |

---

### Variant 6: Mobile Stacked Card Decks & Opaque-Frosted Deck Surfaces
Overlapping sticky or z-stacked mobile cards cannot safely use ultra-transparent `.glass-card` backgrounds because text from covered cards beneath would bleed through. The system uses a **high-opacity obsidian-frosted substrate (`bg-[#0D101A] border-white/20 backdrop-blur-2xl`)** with deep upward/downward contact shadows.

#### Pattern 6A — Vertical Sticky Scroll Stack (`MobilePortfolioStack` / `MobileStackedCardDeck`)
- **Structure**: Wrapper `relative w-full`; each card wrapper is `sticky w-full` with inline `top: ${topOffset}px` (default `76px`), ascending `zIndex: 10 + index` (later cards slide **over** earlier cards), `marginBottom: isLast ? '0px' : '${cardSpacing}px'` (default `28px`; `32px` in Projects, `20px` in Architecture).
- **Card Bounds**: `max-w-md mx-auto rounded-3xl`, `maxHeight: 'calc(100svh - 94px)'`, optional fixed `cardHeight` (`500px` in Projects, `'auto'` in Architecture).
- **Surface Tokens**: `rounded-3xl bg-[#0D101A] border border-white/20 p-5` (or `p-4 sm:p-5`) `shadow-[0_-20px_50px_rgba(0,0,0,0.95),0_15px_35px_rgba(0,0,0,0.85)] backdrop-blur-2xl`.
- **States**:
  - Default: Sticky pinned flow; last card has `marginBottom: 0px` for clean section exit.
  - Active: `active:scale-[0.99]` on clickable Projects cards.
  - Hover / Focus / Disabled: `UNKNOWN / NOT DEFINED IN SOURCE`.
  - Mobile: Rendered exclusively `< 768px` (`md:hidden`).

#### Pattern 6B — Horizontal Swipeable Depth Deck (`Leadership.jsx` Mobile Deck)
- **Container**: `block lg:hidden relative max-w-md mx-auto`, deck stage `minHeight: '440px'`.
- **Gesture Mechanics**: Framer Motion `drag={isCurrent && !shouldReduceMotion ? 'x' : false}`, `dragConstraints={{ left: 0, right: 0 }}`, `dragElastic={0.4}`, swipe advance threshold `offset.x ±45px` or `velocity.x ±350`.
- **Depth Stack Transforms**:
  - `relativeIdx < 0` (past): `x: -320` (`0` if reduced motion), `scale: 0.92`, `opacity: 0`, `zIndex: 0`
  - `relativeIdx === 0` (active): `x: 0, y: 0, scale: 1, opacity: 1, zIndex: 10`, `cursor-grab active:cursor-grabbing`
  - `relativeIdx === 1`: `y: 16, scale: 0.94, opacity: 0.72, zIndex: 8`, `cursor-pointer` (tap brings to front)
  - `relativeIdx === 2`: `y: 30, scale: 0.88, opacity: 0.42, zIndex: 6`, `cursor-pointer`
  - `relativeIdx > 2`: `y: 40, scale: 0.82, opacity: 0, zIndex: 4`, `pointer-events-none`
- **Card Surface**: `rounded-3xl bg-[#0D101A] border border-white/20 p-5 sm:p-6 shadow-[0_22px_50px_rgba(0,0,0,0.92),0_0_24px_rgba(255,255,255,0.05)] backdrop-blur-2xl` + `.apple-specular-glare`.

#### Pattern 6C — Non-Overlapping Mobile Card Stack (`MobileTechStackDeck.jsx`)
- Uses natural `flex flex-col gap-6` (explicitly avoids `sticky` overlap due to variable-height skill lists) with `rounded-3xl bg-[#0D101A] border border-white/20 p-4 sm:p-5 shadow-[0_12px_36px_rgba(0,0,0,0.6)] backdrop-blur-2xl` and inner `p-3 rounded-2xl bg-white/[0.03] border border-white/10 hover:border-white/20` rows.

---

### Variant 7: Solid Obsidian & Graphite Structural Cards
Used where high legibility, low visual noise, or crisp chart/code/message framing is required without heavy translucency.

- **Architecture & Credentials Cards** (`ArchitectureVisualizer.jsx`, `SocialProof.jsx`, `SkillOrbit.jsx` Orbit canvas):
  - Outer panel: `bg-[#10131D] border border-[#222633] rounded-3xl` (or `rounded-2xl` in SocialProof with `hover:border-[#414655]`).
  - Interactive Pipeline Node (`ArchitectureVisualizer.jsx`): Default `bg-[#10131D] border-[#222633] hover:border-[#414655]`; Hover `whileHover={{ y: -3, scale: 1.02 }}`; Selected `bg-[#171A25] border-[#2563EB]/70 shadow-lg shadow-[#2563EB]/15`.
- **Chat Message Bubbles** (`AIMessage.jsx`):
  - User Bubble: `max-w-[85%] sm:max-w-[75%] rounded-3xl rounded-tr-none p-4 sm:p-5 bg-[#222633] border border-[#747B8B] text-[#F5F6FA] shadow-xl backdrop-blur-2xl`.
  - Assistant Bubble: `max-w-[85%] sm:max-w-[75%] rounded-3xl rounded-tl-none p-4 sm:p-5 bg-[#171A25]/90 border border-[#414655] text-[#C6CBD6] shadow-xl backdrop-blur-2xl`.
- **3D Tilt Workspace Card** (`HeroWorkspace3D.jsx`): `rounded-3xl bg-[#090B1A]/90 border border-zinc-800 shadow-2xl p-4 md:p-6 backdrop-blur-xl` with `rotateX/Y ±10deg`.
- **States**: Hover documented above (`SocialProof`, `ArchitectureVisualizer`, `MobileTechStackDeck`); Active / Focus / Disabled: `UNKNOWN / NOT DEFINED IN SOURCE`.

---

### Variant 8: WebGL Liquid Glass Shader Cards (`LiquidGlassContainer` + `LiquidGlassElement`)
Progressive WebGL optical refraction layer wrapping `@ybouane/liquidglass`.

- **Container Defaults (`LiquidGlassContainer.jsx`)**:
  - `blurAmount: 0.18`, `refraction: 0.55`, `chromAberration: 0.05`, `edgeHighlight: 0.2`, `specular: 0.15`, `fresnel: 1.1`, `cornerRadius: 32`, `zRadius: 20`, `shadowOpacity: 0.25`, `shadowSpread: 18`, `shadowOffsetY: 4`.
- **Per-Card Overrides (`Leadership.jsx` desktop)**:
  - Resting: `blurAmount: 0.14`, `refraction: 0.4`, `edgeHighlight: 0.2`, `specular: 0.15`, `cornerRadius: 20`, `zRadius: 16`.
  - Hover: `refraction: 0.55`, `edgeHighlight: 0.4`, `specular: 0.3`.
- **Canvas Compositing Rule (`src/index.css`)**:
  - `.liquid-glass-element > canvas` enforces `pointer-events: none !important; border-radius: inherit !important; mix-blend-mode: screen !important; opacity: 0.28 !important;` so the WebGL shader acts purely as specular light refraction without washing out dark `#080A12` text contrast.
- **Fallback Behavior**: Automatically switches container class from `liquidglass-active` to `liquidglass-fallback` when WebGL is unavailable, initialization throws, or `(prefers-reduced-motion: reduce)` matches.
