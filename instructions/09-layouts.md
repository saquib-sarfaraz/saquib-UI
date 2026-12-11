# 09 — Layout Architecture, Containers & Spatial Rhythms

This specification documents every verified spatial layout pattern, container width scale, vertical/horizontal padding rhythm, grid architecture, navigation shell, and stacking layer in **Saquib UI**. All dimensions and layout rules reflect the actual source components, expressed generically for reuse across AI-assisted applications.

---

## 1. Root Viewport Shell & Z-Index Layering

### Root Application Shell (`App.jsx`, `src/index.css`)
- **Canvas Baseline**: `background-color: #080A12; color: #F5F6FA; overflow-x: hidden;` on `<body>`, paired with root wrapper `relative min-h-screen font-sans antialiased overflow-x-clip`.
- **Smooth Scroll Engine**: Lenis (`duration: 1.2`, `smoothWheel: true`, `wheelMultiplier: 1.0`, `touchMultiplier: 1.5`) handles viewport scrolling unless `(prefers-reduced-motion: reduce)` is active or an overlay locks scrolling (`window.lenis.stop()` + `document.body.style.overflow = 'hidden'`). Scrollable modals/panes mark themselves with `data-lenis-prevent`.
- **Ambient Backdrop**: Fixed full-viewport radial mesh and `4.5rem × 4.5rem` hairline grid (`AuroraBackground.jsx`) mounted non-interactively behind content.

### Verified Z-Index Stacking Order

| Layer (`z-index`) | Component / Pattern | Positioning |
| --- | --- | --- |
| `z-[-1]` | `AuroraBackground` mesh & grid | `fixed inset-0 pointer-events-none` |
| `z-0` | Sticky Hero stage (`Hero.jsx`) & base sections | `sticky top-0` / static flow |
| `z-[5]` | `HeroWaterRipple` WebGL canvas | `absolute inset-0 pointer-events-none` |
| `z-10` | Foreground section content, glass card interiors, mobile sticky stack cards (`zIndex: 10 + index`), mobile nav drawer `.saquib-os-navigation` (`z-index: 10 !important` inside header wrapper) | `relative` / `sticky` / `absolute` |
| `z-20` | Floating `<nav>` capsule inside header (`Navbar.jsx`) | `relative z-20` |
| `z-40` | Floating "Jump to latest" chat button (`AIChat.jsx`), mobile dropdown backdrop (`InBuzzPage.jsx`), desktop reel steppers (`InBuzzPage.jsx`) | `fixed` / `absolute` |
| `z-50` | Fixed `<header>` (`Navbar.jsx`), floating skill tooltip (`TechTooltip.jsx`), dropdown menu (`InBuzzPage.jsx` utility class, overridden by CSS `z-index: 100 !important` on `.incampus-menu-dropdown`) | `fixed` / `absolute` |
| `z-[100]` | `ScrollProgress` bar, `CommandPalette`, `ProjectModal`, `LivePreviewModal`, `InCampusReelsModal`, `.incampus-menu-dropdown` (CSS) | `fixed` |
| `z-[120]` | Full-screen application routes (`AIPage`, `InBuzzPage`) | `fixed inset-0` |
| `z-[150]` | Full-window arcade overlay (`PlayZoneModal`) | `fixed inset-0` |
| `z-[9999]` | `CustomCursor` spring ring & dot | `fixed inset-0 pointer-events-none` |
| `z-[99999]` | 3D WebGL `BootScreen` overlay | `fixed inset-0` |

---

## 2. Container Width Scale (`max-w-*`)

Every section and overlay picks from a disciplined Tailwind `max-w-*` hierarchy (`mx-auto` centered):

| Token | Width | Verified Usage Contexts |
| --- | --- | --- |
| `max-w-7xl` | `1280px` | Wide 4-column horizontal timeline (`Leadership.jsx`) |
| `max-w-6xl` | `1152px` | Floating Navbar capsule container (`Navbar.jsx`), 12-column split showcase (`AboutMe.jsx`), Full-width embedded playground (`GameZone.jsx`) |
| `max-w-5xl` | `1024px` | Standard multi-card sections (`Hero` content stage, `SelectedImpact`, `Projects`, `Skills`, `SkillOrbit`, `SocialProof`, `Contact` outer wrapper, legacy `About`) & wide windows (`PlayZoneModal`, `LivePreviewModal`) |
| `max-w-4xl` | `896px` | Focused editorial, dashboard, and chat layouts (`Experience`, `CurrentlyBuilding`, `ArchitectureVisualizer`, `RecruiterDashboard`, `CurrentInternshipSpotlight`, `Contact` form card, `Footer`, `AIPage` main & input footer) |
| `max-w-3xl` | `768px` | Compact spotlight IDE module (`WorkspaceSection`), 2-column feature grid (`CurrentlyBuilding` inner grid), Case Study modal (`ProjectModal`) |
| `max-w-2xl` | `672px` | Header subtitle blocks (`Leadership`, `Hero` tagline), `TerminalConsole`, `ErrorFallback` copy, `Footer` quote |
| `max-w-xl` | `576px` | Header subtitle blocks (`AboutMe`, `Experience`, `Projects`, `Skills`), Contact `<form>`, `CommandPalette` modal, `HeroWorkspace3D`, `AIPage` empty-state welcome, `LivePreviewModal` URL bar |
| `max-w-md` | `448px` | Mobile card deck wrappers (`MobilePortfolioStack`, `Leadership` mobile deck), 404 fallback card (`App.jsx`), Play fallback container, `AIPage` subtitle |

### Specialized Fixed / Clamped Widths
- **Network Graph Canvas** (`BootNetworkGraph.jsx`): `w-full max-w-[520px] h-[340px] sm:h-[380px]`
- **Mobile Nav Drawer** (`.saquib-os-navigation`): `width: min(340px, calc(100vw - 24px))`
- **Feed Menu Dropdown** (`.incampus-menu-dropdown`): `width: min(300px, calc(100vw - 24px))` on `<640px`; `width: 260px` on `>=640px`
- **Portrait Video Frame**: `sm:w-[440px] md:w-[480px]` (`InBuzzPage.jsx`) or `sm:w-[480px] md:w-[520px] lg:w-[560px]` (`InCampusReelsModal.jsx`)
- **Tooltip Popover** (`TechTooltip.jsx`): `w-60 sm:w-64 max-w-[calc(100vw-32px)]`

---

## 3. Section Padding & Vertical Spacing Rhythms

Sections stack sequentially inside `<main>` with subtle `border-t border-[#171A25]` hairline dividers and alternating obsidian/graphite depth (`#080A12` baseline, `bg-gradient-to-b from-[#080A12] via-[#10131D] to-[#080A12]` on `AboutMe`, `#050816` on `ArchitectureSection`).

| Rhythm Tier | Padding Classes | Inner Vertical Stack | Verified Sections |
| --- | --- | --- | --- |
| **Hero Sticky Stage** | `h-[180vh] sm:h-[200vh]` outer track; `sticky top-0 h-screen px-4 sm:px-8 pt-24 pb-8` | `flex flex-col justify-between items-center` | `Hero.jsx` |
| **Major Editorial** | `py-24 px-4 sm:px-6` | `space-y-16` / `space-y-14` / `space-y-12` | `AboutMe`, `Experience`, `Leadership`, `Contact` |
| **Standard Feature** | `py-20 px-4 sm:px-6` (or `px-6` / `md:px-8`) | `space-y-16` / `space-y-12` | `SelectedImpact`, `Projects`, `Skills`, `GameZone`, `About` |
| **Compact Band** | `py-16 px-4 sm:px-6` | `space-y-10` / `space-y-8` | `CurrentlyBuilding`, `SocialProof`, `Footer` |
| **Stepped Visualizer** | `py-12 sm:py-16 md:py-20 px-3 sm:px-6` | `space-y-5 md:space-y-8` | `ArchitectureSection` |
| **Spotlight Insert** | `py-12 px-4 sm:px-6` | `space-y-6` | `CurrentInternshipSpotlight` |
| **Tight Spotlight** | `py-6 sm:py-10 px-3 sm:px-6` | `space-y-4` | `WorkspaceSection` |

### Standard Section Header Block
Centered vertical stack (`text-center space-y-2` or `space-y-3`) preceding content grids:
1. Optional pill eyebrow (`inline-flex items-center gap-2 px-3.5 py-1` or `px-4 py-1.5 rounded-full text-xs font-mono uppercase tracking-widest`) or mono label (`text-xs font-mono uppercase tracking-widest text-[#C6CBD6] font-bold`).
2. Display heading (`text-3xl sm:text-4xl` or `text-3xl sm:text-5xl font-extrabold text-white tracking-tight`).
3. Constrained subtitle (`max-w-xl` or `max-w-2xl mx-auto text-sm sm:text-base font-mono`).

---

## 4. Grid & Timeline Architectures

### A. 12-Column Asymmetric Split (`AboutMe.jsx`)
- `grid grid-cols-1 lg:grid-cols-12 gap-8 items-stretch`
- Left Column (`lg:col-span-5`): Visual identity / profile showcase card (`flex flex-col items-center justify-between`).
- Right Column (`lg:col-span-7`): Stacked summary card + `grid grid-cols-2 gap-4` quick-stat cards + badge cluster card (`flex flex-col justify-between space-y-6`).

### B. 2-Column & 4-Column Responsive Card Grids
- **KPI / Credential 4-Up Grid** (`SelectedImpact.jsx`, `SocialProof.jsx`): `grid grid-cols-2 lg:grid-cols-4 gap-3`
- **Feature / Ecosystem 2-Up Grid**:
  - `grid sm:grid-cols-2 gap-6` (`Projects.jsx` ecosystem cards, `ProjectModal.jsx` challenge/approach)
  - `grid grid-cols-1 sm:grid-cols-2 gap-5` (`CurrentlyBuilding.jsx` inside `max-w-3xl`)
  - `grid grid-cols-1 sm:grid-cols-2 gap-4` (`PlayZoneModal.jsx` arcade grid)
  - `grid sm:grid-cols-2 gap-4` (`Projects.jsx` compact learning strip, `Contact.jsx` name/email row)
- **Skill Category 3-Up Grid** (`SkillOrbit.jsx`): `grid grid-cols-2 md:grid-cols-3 gap-2.5 sm:gap-3`
- **Metadata 3-Up Strip** (`RecruiterDashboard.jsx`): `grid sm:grid-cols-3 gap-4`
- **Legacy Media Split** (`About.jsx`): `grid md:grid-cols-[300px_1fr] gap-12 items-center`

### C. Vertical Scroll-Linked Timeline (`Experience.jsx`)
- Track wrapper: `relative ml-2 sm:ml-8 pl-6 sm:pl-12 space-y-8`
- Dual vertical rail lines at `left-0 top-3 bottom-8 w-1 rounded-full`: static base track (`bg-[#222633]`) + Framer `useSpring` `scaleY` luminous fill (`transformOrigin: 'top'`).
- Milestone node circles centered directly over the rail: `absolute -left-[22px] sm:-left-[46px] top-6 -translate-x-1/2 w-6 h-6 sm:w-7 sm:h-7 rounded-full`.

### D. 4-Column Alternating Horizontal Timeline (`Leadership.jsx`, `lg+`)
- Horizontal center beam: `absolute left-8 right-8 top-1/2 -translate-y-1/2 h-[1px]`
- 4 equal columns: `grid grid-cols-4 gap-6 xl:gap-8 relative z-20 items-center`
- Each column (`min-h-[580px]`) splits cleanly into three vertical bands:
  1. **Above Slot** (`h-[260px] flex flex-col justify-end items-center`): Card + `h-8` `w-[1px]` connector down to node.
  2. **Center Node Slot** (`h-10 flex items-center justify-center z-30`): `w-4 h-4` interactive dot resting directly on the horizontal beam.
  3. **Below Slot** (`h-[260px] flex flex-col justify-start items-center`): `h-8` `w-[1px]` connector down from node + Card.

### E. 5-Node Interactive Pipeline (`ArchitectureVisualizer.jsx`, `md+`)
- Node row: `grid grid-cols-5 gap-3 py-4` with right-edge connector arrows (`absolute -right-2 top-1/2 -translate-y-1/2 z-10`).
- Detail pane directly below (`p-6 rounded-2xl`): displays specification header, protocol, and layer description for the hovered/clicked node.

---

## 5. Navigation, Drawer & Dropdown Positioning

### Floating Capsule Navbar (`Navbar.jsx`)
- Outer fixed bar: `fixed top-0 left-0 right-0 z-50 p-3 sm:p-4 pointer-events-none`
- Inner max-width shell: `w-full max-w-6xl mx-auto relative pointer-events-auto`
- Nav pill (`flex items-center justify-between rounded-full apple-glass-pill apple-glass-edge`):
  - **At top (`y <= 40`)**: `py-2.5 px-4 sm:px-6 scale-100`
  - **Scrolled up (`y > 40`)**: `py-2 px-4 sm:px-6 scale-100`
  - **Scrolling down (`y > 100`)**: `py-1.5 px-3 sm:px-5 scale-[0.98]`
- Left cluster: Brand emblem + title; Center (`hidden lg:flex gap-1`): nav links + modal trigger; Right (`flex items-center gap-2`): primary/utility buttons + hamburger toggle (`lg:hidden`).

### Mobile Navigation Drawer (`.saquib-os-navigation` & `.mobile-navigation-grid`)
Defined in `src/index.css` lines 473–528 and mounted inside the `max-w-6xl` Navbar wrapper so it aligns directly beneath the right edge of the pill:

```css
.saquib-os-navigation {
  position: absolute !important;
  top: calc(100% + 8px) !important;
  right: 0 !important;
  left: auto !important;
  width: min(340px, calc(100vw - 24px)) !important;
  max-width: calc(100vw - 24px) !important;
  min-width: 0 !important;
  box-sizing: border-box !important;
  max-height: calc(100dvh - 5.5rem); /* 100dvh - 5rem on @media (max-width: 639px) */
  overflow-x: hidden !important;
  overflow-y: auto;
  z-index: 10 !important;
  transform-origin: top center;
}

.mobile-navigation-grid {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 8px;
  width: 100%;
  min-width: 0;
  box-sizing: border-box;
}
```

- **Internal Stack (`p-4 rounded-3xl space-y-3`)**:
  1. Drawer titlebar + close button (`border-b border-white/15 pb-2.5`)
  2. Full-width primary app triggers (`space-y-2`, `min-h-[44px]`)
  3. 2-column section links inside `.mobile-navigation-grid` (`min-h-[44px]`; if total link count is odd, the final item spans `col-span-2`)
  4. Compact 3-column external/CTA footer (`gap-1.5`, `flex-1 min-h-[40px]`)

### Responsive Utility Menu Dropdown (`.incampus-menu-dropdown`)
Defined in `src/index.css` lines 531–556:
- **Mobile (`< 640px`)**: Viewport-fixed to avoid parent header clipping — `position: fixed !important; top: 3.75rem; right: 12px !important; width: min(300px, calc(100vw - 24px)) !important; z-index: 100 !important;`, paired with a `sm:hidden` dark scrim (`bg-black/40 backdrop-blur-[2px]`).
- **Desktop / Tablet (`≥ 640px`)**: Anchored relative to its trigger container — `position: absolute !important; top: calc(100% + 8px) !important; right: 0 !important; width: 260px !important;`.

---

## 6. Full-Viewport App Shells & Modal Dialog Layouts

### Full-Viewport Flex Workspace (`AIPage.jsx`, `InBuzzPage.jsx`)
Both full-screen sub-routes share a locked 3-band vertical flex architecture (`fixed inset-0 z-[120] flex flex-col overflow-hidden w-screen`):
1. **Top Bar (`shrink-0`)**: Sticky translucent header (`px-3 py-2.5 sm:px-6 sm:py-4` in AI Workspace; `h-14 sm:h-16 px-4 sm:px-8` in Video Viewer with dead-centered brand mark via `absolute left-1/2 top-1/2 -translate-x-1/2 -translate-y-1/2`).
2. **Scrollable Middle Viewport (`flex-1 min-h-0`)**:
   - **AI Chat Stream**: `overflow-y-auto p-4 sm:p-8 max-w-4xl w-full mx-auto space-y-8 overscroll-contain` (`data-lenis-prevent`). Total shell height tracks `window.visualViewport.height` (`--vvh`, fallback `100dvh`).
   - **Vertical Snap Video Stage**: `flex items-center justify-center p-0 sm:p-4 md:p-6`, containing centered portrait stage (`w-full h-full sm:h-[92vh] sm:max-h-[880px] sm:w-[440px] md:w-[480px]`) with `overflow-y-auto snap-y snap-mandatory overscroll-y-contain`.
3. **Bottom Input Bar (`AIPage.jsx` `shrink-0`)**: `p-4 sm:p-6 border-t border-[#414655] bg-[#10131D]/90 backdrop-blur-2xl` housing a `max-w-4xl mx-auto` search `<form>`.

### Centered Modal Dialog Patterns
- **Standard Backdrop**: `fixed inset-0 z-[100]` (or `z-[150]` for PlayZone) with `bg-black/80`–`bg-black/90` and `backdrop-blur-sm` (`CommandPalette`), `backdrop-blur-md` (`ProjectModal`), `backdrop-blur-xl` (`LivePreviewModal`), or `backdrop-blur-2xl` (`PlayZoneModal`, `InCampusReelsModal`).
- **Command Palette Positioning**: Top-weighted alignment (`flex items-start justify-center pt-20 px-4`) with `max-h-80 overflow-y-auto` result list.
- **Document/Preview Window Positioning**: Centered alignment (`flex items-center justify-center p-2/3/4 sm:p-6`) with `data-lenis-prevent` scroll isolation and internal fixed header/footer bars flanking a `flex-1 overflow-y-auto` body (`LivePreviewModal`, `PlayZoneModal`).
