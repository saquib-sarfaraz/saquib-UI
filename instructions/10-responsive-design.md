# 10 — Responsive Design & Breakpoint System

This specification documents how **Saquib UI** adapts layouts, navigation, card hierarchies, overlays, typography, and WebGL/motion workloads across mobile, tablet, and desktop viewports. All breakpoints, media queries, and threshold values come directly from the source codebase.

---

## 1. Breakpoint & Device Detection Matrix

### Tailwind Breakpoints (`tailwind.config.js` uses default Tailwind v3 `screens`)

| Prefix | Min Width | Primary Architectural Shift |
| --- | --- | --- |
| *(base)* | `0px` (`< 640px`) | Single-column stacks (`grid-cols-1`) or compact 2-up KPI/skill grids (`grid-cols-2`), edge-to-edge full-screen overlays (`100dvh`), icon-collapsed navbar actions |
| `sm:` | `640px` | Expanded horizontal padding (`px-6`), desktop Resume CTA visible in navbar, modal URL bar & labels revealed, framed modal cards (`rounded-3xl`), 2-column feature grids (`sm:grid-cols-2`) |
| `md:` | `768px` | **Card-Deck Cutover**: Mobile `MobilePortfolioStack` decks (`md:hidden`) yield to desktop multi-column grids (`hidden md:block`); 3-column skill matrix (`md:grid-cols-3`); inline experience metadata (`md:flex`) |
| `lg:` | `1024px` | **Navigation & Timeline Cutover**: Mobile drawer & hamburger (`lg:hidden`) yield to inline navbar links (`hidden lg:flex`); mobile swipe deck (`lg:hidden`) yields to 4-column horizontal timeline (`hidden lg:block`); 12-column split (`lg:grid-cols-12`); 4-column KPI rows (`lg:grid-cols-4`) |
| `xl:` | `1280px` | Expanded 4-column timeline gaps (`xl:gap-8`) and wider floating stepper offsets (`xl:right-16`) |

> **Verified Anomaly (`xs:`)**: `InCampusReelsModal.jsx` includes `hidden xs:inline-block`, but `xs` is **not** defined in `tailwind.config.js`. Without adding a custom `screens.xs` token, `xs:inline-block` is a no-op and the element remains hidden at all widths.

### Custom CSS `@media` Queries (`src/index.css`)
- `@media (max-width: 639px)`: Tightens `.saquib-os-navigation` max height to `calc(100dvh - 5rem)` (vs `calc(100dvh - 5.5rem)` at `≥ 640px`).
- `@media (min-width: 640px)`: Switches `.incampus-menu-dropdown` from viewport-fixed (`position: fixed; top: 3.75rem; right: 12px; width: min(300px, calc(100vw - 24px))`) to trigger-anchored (`position: absolute; top: calc(100% + 8px); right: 0; width: 260px`).

### JavaScript Viewport & Pointer Checks
- **Auto-Close Mobile Drawer (`Navbar.jsx`)**: Resize listener closes `mobileMenuOpen` whenever `window.innerWidth >= 1024`.
- **3D Performance Scaling (`HeroScene3D.jsx`)**: Checks `window.innerWidth < 768` (`isMobile`): caps devicePixelRatio at `1.0` (vs `1.25`), disables shadow maps (`renderer.shadowMap.enabled = !isMobile`), and lowers particle count from `80` to `30`.
- **Tooltip Edge Collision (`TechTooltip.jsx`)**: Computes `getBoundingClientRect()` on hover/tap: flips below (`placement = 'bottom'`) if `rect.top < 220`; clamps left/right (`hAlign = 'left' | 'right' | 'center'`) if `< 130px` from left or right viewport edge.
- **Touch Pointer Adaptation (`CustomCursor.jsx`, `HeroWaterRipple.jsx`)**: Checks `(pointer: coarse)` and `ontouchstart`: completely disables magnetic custom cursor on touch hardware and suppresses continuous pointer-move ripple trails when `pointerType === 'touch'` or touch-only.
- **Soft Keyboard Viewport Sync (`AIPage.jsx`)**: Listens to `window.visualViewport` `resize` and `scroll` events, updating `--vvh` (`${window.visualViewport.height}px`) so full-screen chat remains sized cleanly above mobile software keyboards.

---

## 2. Component-by-Component Responsive Transformations

### A. Global Navigation (`Navbar.jsx` + `.saquib-os-navigation`)
- **`< 640px`**:
  - Header padding: `p-3` (`sm:p-4`), capsule padding `py-2.5 px-4` (top) or `py-1.5 px-3` (scrolling down).
  - Left: Brand badge + name. Right: Icon-only Search trigger (`p-2`, label `hidden sm:inline`), Resume button hidden (`hidden sm:flex`), Hamburger toggle visible (`lg:hidden p-2`).
  - Open drawer (`.saquib-os-navigation`): `width: min(340px, calc(100vw - 24px))`, right-aligned under navbar (`top: calc(100% + 8px); right: 0`), contains 3 full-width `min-h-[44px]` primary actions, 2-column `.mobile-navigation-grid` (`min-h-[44px]` links, odd last link `col-span-2`), and 3-button `min-h-[40px]` footer (`GitHub · LinkedIn · Resume`).
- **`640px – 1023px`**:
  - Search button expands to pill with label (`sm:px-3.5 sm:py-1.5`); Resume CTA appears in navbar (`hidden sm:flex`); Hamburger & drawer remain available.
- **`≥ 1024px` (`lg:`)**:
  - Inline nav links (`hidden lg:flex gap-1`) and modal trigger appear inside the capsule; Hamburger & `.saquib-os-navigation` hide (`lg:hidden`); any open drawer auto-closes on resize.

### B. Feature Showcase & Architecture Pipeline (`Projects.jsx`, `ArchitectureVisualizer.jsx`)
- **Mobile (`< 768px`, `md:hidden`)**:
  - Replaces multi-column desktop grids with `<MobilePortfolioStack>` vertical sticky card decks (`max-w-md mx-auto`, `topOffset={76}`, `maxHeight: 'calc(100svh - 94px)'`).
  - Projects deck uses `cardHeight={500}`, `cardSpacing={32}`; Architecture deck uses `cardHeight="auto"`, `cardSpacing={20}`.
  - Cards use opaque-frosted `#0D101A` backgrounds so covered cards behind them never bleed through during sticky stacking.
- **Desktop (`≥ 768px`, `hidden md:block`)**:
  - Projects renders a 2-column flagship case study (`md:grid-cols-2 gap-8`) above 2-column ecosystem and learning grids (`sm:grid-cols-2`).
  - Architecture renders a 5-column horizontal node stream (`grid-cols-5 gap-3`) coupled with a full-width detail specification pane below.

### C. Horizontal Timeline vs. Swipe Deck (`Leadership.jsx`)
- **Mobile & Tablet (`< 1024px`, `block lg:hidden`)**:
  - Renders a single-card interactive depth deck (`max-w-md mx-auto`, `minHeight: '440px'`) supporting Framer Motion horizontal drag (`drag="x"`), prev/next icon buttons (`w-8 h-8`), keyboard `ArrowLeft`/`ArrowRight`, and pagination dots.
- **Desktop (`≥ 1024px`, `hidden lg:block`)**:
  - Expands into a 4-column (`grid-cols-4 gap-6 xl:gap-8`) alternating above/below horizontal timeline inside `max-w-7xl`.

### D. Experience Timeline (`Experience.jsx`)
- **Mobile (`< 640px` / `< 768px`)**:
  - Tighter rail offset (`ml-2 sm:ml-8 pl-6 sm:pl-12`), node markers at `-left-[22px] sm:-left-[46px]`, card padding `p-5 sm:p-7 md:p-8`, radius `rounded-2xl sm:rounded-3xl`.
  - Metadata block swaps from single-line dot-separated desktop row (`hidden md:flex`) to stacked 3-row icon list (`md:hidden`).

### E. Skills Matrix (`Skills.jsx`, `SkillOrbit.jsx`, `TechTooltip.jsx`, `MobileTechStackDeck.jsx`)
- `SkillOrbit.jsx` renders across all viewports:
  - Filter row wraps cleanly (`flex-wrap gap-1.5 sm:gap-2`) alongside the Grid/Orbit view toggle.
  - Grid mode uses `grid-cols-2 md:grid-cols-3 gap-2.5 sm:gap-3` with compact mobile card padding (`p-2.5 sm:p-3.5`).
  - `TechTooltip.jsx` binds both hover (`onMouseEnter`/`onMouseLeave`) and tap (`onClick`) so touch users can inspect popover concepts (`w-60 sm:w-64 max-w-[calc(100vw-32px)]`).
  - *Note*: `MobileTechStackDeck.jsx` also exists as a dedicated vertical list alternative (`flex flex-col gap-6`) for `< md` viewports if a non-popover stack is desired, though `Skills.jsx` currently renders `SkillOrbit` directly.

### F. Overlays, Modals & Full-Screen Feeds
- **Full-Screen AI Chat (`AIPage.jsx`)**:
  - Height tracks `viewportHeight || 'var(--vvh, 100dvh)'`; header compresses (`px-3 py-2.5` vs `sm:px-6 sm:py-4`); OS version pill hides on `< 640px` (`hidden sm:inline-flex`); status pill scales text `text-[9px] sm:text-[10px]`; message bubbles span `max-w-[85%] sm:max-w-[75%]`; input focus triggers `scrollIntoView({ block: 'nearest' })` after `300ms`.
- **Full-Screen Video Viewer (`InBuzzPage.jsx`, `InCampusReelsModal.jsx`)**:
  - Mobile (`< 640px`): Edge-to-edge `h-[100dvh] w-full` portrait canvas (`border-0`), compact header buttons (`Portfolio` on `<640px` vs `Back to Portfolio` on `sm+`, icon-only `w-9 h-9` menu button), viewport-fixed dropdown (`.incampus-menu-dropdown`) with mobile scrim (`sm:hidden`). Vertical touch swipe gesture requires `|deltaY| > 35px`, `|deltaY| > deltaX * 1.2`, and `deltaTime < 600ms`.
  - Tablet/Desktop (`sm+` / `lg+`): Centers inside a portrait cinema card (`sm:w-[440px] md:w-[480px] sm:h-[92vh] sm:max-h-[880px] sm:rounded-3xl border`) and reveals side `ChevronUp`/`ChevronDown` buttons (`hidden lg:flex right-8 xl:right-16`).
- **Window Modals (`PlayZoneModal.jsx`, `LivePreviewModal.jsx`, `ProjectModal.jsx`)**:
  - `PlayZoneModal`: Outer padding `p-2 sm:p-6`, height `h-[92vh] sm:h-[90vh]`, internal body `p-3 sm:p-8`, arcade cards switch `grid-cols-1 sm:grid-cols-2`.
  - `LivePreviewModal`: Hides URL bar below `640px` (`hidden sm:flex`), truncates title (`max-w-[160px] sm:max-w-[260px]`), stacks overview grid `md:grid-cols-2`.
  - `ProjectModal`: `p-4 sm:p-6`, body `p-6 sm:p-8`, challenge/approach grid `sm:grid-cols-2`.

---

## 3. Responsive Typography, Touch Targets & Overflow Safeguards

### Verified Typography Scaling

| Role | Mobile Base | Desktop / Tablet Scaled |
| --- | --- | --- |
| **Hero Display Title** | `text-5xl` (`48px`), `leading-[0.95]` | `sm:text-7xl md:text-8xl lg:text-9xl` (`72px → 96px → 128px`) |
| **Hero Role Subtitle** | `text-xl` (`20px`) | `sm:text-2xl md:text-3xl` |
| **Section Heading (`h2`)** | `text-2xl` or `text-3xl` (`24px`–`30px`) | `sm:text-3xl`, `sm:text-4xl`, or `sm:text-5xl` |
| **Card Title (`h3`/`h4`)** | `text-base` or `text-lg` or `text-xl` | `sm:text-lg`, `sm:text-2xl md:text-3xl`, or `sm:text-4xl` |
| **Body & Mono Metadata** | `text-xs` (`12px`) / `text-sm` (`14px`) | `sm:text-sm` / `sm:text-base` / `md:text-base` |
| **Micro Badges / Chips** | `text-[9px]` / `text-[10px]` | `sm:text-[10px]` / `sm:text-[11px]` |

### Touch Target Inventory
- **Meets `≥ 44px`**: Mobile drawer primary actions & `.mobile-navigation-grid` links (`min-h-[44px]`), Video action rail icons (`w-11 h-11` = `44px`), Video center play button (`w-16 h-16` = `64px`), Form inputs (`py-3` / `py-4`), Hero CTAs (`py-3.5`).
- **Compact (`32px–40px`)**: Mobile drawer footer row (`min-h-[40px]`), Video header buttons (`h-9` = `36px`), Carousel prev/next (`w-8 h-8` = `32px`), Navbar/Modal icon buttons (`p-2` with `16px–20px` icon ≈ `32px–36px`).
- **Below `32px` (Flagged for Review)**: Leadership pagination dots (`h-1.5`), timeline dots (`w-4 h-4`), preview traffic-light close dot (`w-3.5 h-3.5`).

### Horizontal Overflow & Scroll-Lock Safeguards
1. **Viewport Clipping**: `body { overflow-x: hidden; }` (`src/index.css`), root `<div className="... overflow-x-clip">` (`App.jsx`), and `.saquib-os-navigation { overflow-x: hidden !important; box-sizing: border-box !important; }`. Note: `Projects.jsx` explicitly uses `overflow-visible md:overflow-hidden` on `<section>` so CSS `position: sticky` inside `MobilePortfolioStack` works reliably on mobile!
2. **Flex/Grid Truncation Guards**: Inner flex/grid children across `Navbar`, `InBuzzPage`, `TechTooltip`, and `.mobile-navigation-grid` apply `min-w-0`, `shrink-0` on icons/badges, and `truncate` / `break-words` on text.
3. **Viewport-Clamped Floating Panels**: Mobile drawer (`min(340px, calc(100vw - 24px))`), menu dropdown (`min(300px, calc(100vw - 24px))`), tooltip popover (`max-w-[calc(100vw-32px)]`), and sticky stack (`maxHeight: calc(100svh - 94px)`).
4. **Dynamic Viewport Units & Scroll Isolation**: Uses `100dvh` (`InBuzzPage`, `InCampusReelsModal`, `BootScreen`, `.saquib-os-navigation`), `100svh` (`MobilePortfolioStack`), `--vvh` (`AIPage`), `overscroll-contain` / `overscroll-y-contain`, and `data-lenis-prevent` on internal scrollers.
