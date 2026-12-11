# Mobile & Responsive Patterns Reference

Specification of responsive breakpoints, mobile-specific navigation drawers, sticky scroll-driven card decks, horizontal swipe stacks, viewport keyboard tracking, and touch-safe interactions in `saquib-sarfaraz-1`.

**Visual References**
- Mobile Hero viewport & touch ripple surface: [mobile-hero.png](./mobile-hero.png)
- Mobile Navigation Drawer: [mobile-navbar-drawer.png](./mobile-navbar-drawer.png)
- Mobile Sticky & Stacked Card Decks: [mobile-cards-deck.png](./mobile-cards-deck.png)

---

## 1. Breakpoint System & Mobile Strategy

The codebase uses standard Tailwind CSS v3 breakpoints (`sm: 640px`, `md: 768px`, `lg: 1024px`, `xl: 1280px`) to cleanly separate desktop multi-column layouts from dedicated touch-ergonomic mobile modules:

| Component / Section | Mobile Presentation (`< md` or `< lg`) | Desktop Presentation (`>= md` or `>= lg`) | Switch Boundary |
| --- | --- | --- | --- |
| **Navbar** (`Navbar.jsx`) | Compact brand + AI Search icon button + Hamburger toggle (`lg:hidden`) + `.saquib-os-navigation` drawer | Full horizontal link strip (`hidden lg:flex`) + Resume CTA (`hidden sm:flex`) | `lg` (`1024px`) / `sm` (`640px`) |
| **Hero** (`Hero.jsx`) | `h-[180vh]`, `text-5xl` 2-line wrapped headline (`<br className="sm:hidden" />`), `object-center` video | `h-[200vh]`, `sm:text-7xl md:text-8xl lg:text-9xl` single-line headline, `sm:object-[center_35%]` | `sm` (`640px`) |
| **Projects** (`Projects.jsx`) | `MobilePortfolioStack` vertical sticky scroll deck (`md:hidden`) | Flagship 2-column case study + 2×2 Ecosystem grid + Learning grid (`hidden md:block`) | `md` (`768px`) |
| **Architecture** (`ArchitectureVisualizer.jsx`) | `MobilePortfolioStack` vertical sticky cards (`md:hidden`) | 5-column horizontal node pipeline + active detail panel (`hidden md:block`) | `md` (`768px`) |
| **Leadership** (`Leadership.jsx`) | Horizontal drag-swipe stacked card deck (`block lg:hidden`) | 4-column alternating above/below horizontal timeline (`hidden lg:block`) | `lg` (`1024px`) |
| **Experience** (`Experience.jsx`) | Stacked vertical company/role/location lines (`md:hidden`) + tighter `ml-2 pl-6` rail | Inline bullet-separated metadata row (`hidden md:flex`) + `sm:ml-8 sm:pl-12` rail | `md` (`768px`) |
| **InBuzz Dropdown** (`InBuzzPage.jsx`) | `fixed top-[3.75rem] right-3 w-[min(300px,calc(100vw-24px))]` + mobile backdrop scrim (`sm:hidden`) | `absolute top-[calc(100%+8px)] right-0 w-[260px]` | `sm` (`640px`) |

---

## 2. Mobile Navigation Slide-Down Drawer (`Navbar.jsx`, `src/index.css:473-528`)

### Appearance & Positioning Rules
Unlike full-screen blurred drawers, `.saquib-os-navigation` anchors cleanly beneath the floating pill navbar while keeping the underlying viewport crisp:
- **Position & Width**: `position: absolute !important; top: calc(100% + 8px) !important; right: 0 !important; left: auto !important; width: min(340px, calc(100vw - 24px)) !important;`
- **Height & Overflow**: `max-height: calc(100dvh - 5rem)` (`< 640px`) / `calc(100dvh - 5.5rem)` (`>= 640px`); `overflow-x: hidden !important; overflow-y: auto; z-index: 10 !important;`
- **Surface**: `.optical-dropdown.apple-glass-edge.rounded-3xl.p-4.space-y-3` with `.apple-specular-glare`.
- **Motion**: `opacity: 0, y: -12` -> `opacity: 1, y: 0` (`duration: 0.35`, `ease: [0.16, 1, 0.3, 1]`; exit `0.22s`).
- **Touch Target Ergonomics**:
  - Primary Action buttons (`AI Search`, `Play Zone`, `InCampus InBuzz`): `min-h-[44px] px-3.5 py-2.5 rounded-xl glass-nested-child`.
  - Section links inside `.mobile-navigation-grid` (`grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 8px`): `min-h-[44px] px-3 py-2.5 rounded-xl`. When total section count is odd, the last item spans both columns (`col-span-2`). Active section gets `border-[#2563EB]/60 bg-[#2563EB]/20 font-bold shadow-[0_0_12px_rgba(37,99,235,0.25)]`.
  - Footer Trio (`GitHub`, `LinkedIn`, `Resume`): `flex-1 min-h-[40px] px-2 rounded-xl`.
- **Auto-Dismissal**: Closes on `Escape`, outside `pointerdown` (ignoring the toggle button), or `window.innerWidth >= 1024` resize.

---

## 3. Sticky Scroll-Driven Card Deck (`MobilePortfolioStack.jsx` / `MobileStackedCardDeck.jsx`)

Used on `< md` (`< 768px`) in `Projects.jsx` (`topOffset={76}`, `cardSpacing={32}`, `cardHeight={500}`) and `ArchitectureVisualizer.jsx` (`topOffset={76}`, `cardSpacing={20}`, `cardHeight="auto"`).

### Mechanics & CSS Geometry
- **Native Sticky Flow**: Each item wrapper renders `className="sticky w-full"` with inline `top: ${topOffset}px` (default `76px`, clearing the fixed navbar), `zIndex: 10 + index`, and `marginBottom: isLast ? '0px' : ${cardSpacing}px` (default `28px`, `0px` on last card for seamless section exit with zero dead scroll space).
- **Card Viewport Bounds**: Inner container uses `w-full max-w-md mx-auto rounded-3xl` with `maxHeight: 'calc(100svh - 94px)'` so cards never overflow small mobile viewports.
- **Surface Style (in `Projects` & `ArchitectureVisualizer`)**: `rounded-3xl bg-[#0D101A] border border-white/20 backdrop-blur-2xl` with deep upward occlusion shadow `shadow-[0_-20px_50px_rgba(0,0,0,0.95),0_15px_35px_rgba(0,0,0,0.85)]` (or `0_-16px_40px_rgba(0,0,0,0.92),0_12px_28px_rgba(0,0,0,0.85)` in Architecture) so incoming sticky cards cleanly eclipse underlying cards.

---

## 4. Horizontal Drag-Swipe Stacked Card Deck (`Leadership.jsx:337-581`)

Rendered below `lg` (`< 1024px`) inside `role="region" aria-label="Mobile Leadership Card Deck"`:

### Depth & Physics Parameters
- **Deck Container**: `relative w-full pb-12 pt-2` with `minHeight: '440px'`.
- **3-Card Depth Stack**:
  - `relativeIdx < 0` (Past/Dismissed): `x: -320` (`0` if reduced motion), `scale: 0.92`, `opacity: 0`, `zIndex: 0`.
  - `relativeIdx === 0` (Active): `x: 0`, `y: 0`, `scale: 1`, `opacity: 1`, `zIndex: 10`, `cursor-grab active:cursor-grabbing`.
  - `relativeIdx === 1` (Next): `y: 16`, `scale: 0.94`, `opacity: 0.72`, `zIndex: 8`, clickable to jump.
  - `relativeIdx === 2` (2nd Behind): `y: 30`, `scale: 0.88`, `opacity: 0.42`, `zIndex: 6`, clickable to jump.
  - `relativeIdx > 2`: `y: 40`, `scale: 0.82`, `opacity: 0`, `zIndex: 4`, `pointer-events-none`.
- **Spring Config**: `type: 'spring', stiffness: 360, damping: 30, mass: 0.8` (`stiffness: 600, damping: 40` under reduced motion).
- **Swipe Gestures**: `drag={isCurrent && !shouldReduceMotion ? 'x' : false}`, `dragConstraints={{ left: 0, right: 0 }}`, `dragElastic={0.4}`, `touch-pan-y` (preserves vertical page scroll). Advances when `offset.x < -45 || velocity.x < -350` and retreats when `offset.x > 45 || velocity.x > 350`.
- **Companion Controls**: Top `w-8 h-8 rounded-full apple-glass-btn` Prev/Next arrows (`disabled:opacity-20`), bottom pagination pills (`w-7 bg-white shadow-[0_0_10px_#ffffff]` active vs `w-2 bg-white/25`), and keyboard `ArrowLeft`/`ArrowRight`.

---

## 5. Mobile Tech Stack Deck (`src/components/MobileTechStackDeck.jsx`)

Defined in `src/components/` as a natural vertical document-flow card stack (no sticky overlap) grouping skills by category inside `rounded-3xl bg-[#0D101A] border border-white/20 p-4 sm:p-5 shadow-[0_12px_36px_rgba(0,0,0,0.6)] backdrop-blur-2xl` containers, with nested `p-3 rounded-2xl bg-white/[0.03] border-white/10` skill cards. *(Note: `Skills.jsx` currently mounts `SkillOrbit.jsx` across all breakpoints, which uses `grid-cols-2 md:grid-cols-3`.)*

---

## 6. Mobile Viewport, Soft Keyboard & Touch Gesture Handling

### A. Soft-Keyboard Visual Viewport Tracking (`src/ai/pages/AIPage.jsx:52-72, 179-182, 318-322`)
- Listens to `window.visualViewport` `resize` and `scroll` events, updating React `viewportHeight` state and `--vvh` CSS variable (`style={{ height: viewportHeight ? '${viewportHeight}px' : 'var(--vvh, 100dvh)' }}`).
- Input `onFocus` waits `300ms` for the software keyboard animation, then invokes `inputRef.current?.scrollIntoView({ block: 'nearest', behavior: 'smooth' })`.
- Header truncates desktop-only copy (`Return to Saquib OS`, version badge) and tightens pills (`px-2 py-0.5 text-[9px]` on mobile vs `sm:px-3 sm:py-1 sm:text-[10px]`).

### B. Fullscreen Snap Video Swiping (`InBuzzPage.jsx` & `InCampusReelCard.jsx`)
- **Container**: `h-[100dvh]`, `overflow-y-auto snap-y snap-mandatory touch-pan-y overscroll-y-contain`, `WebkitOverflowScrolling: 'touch'`, `scrollSnapAlign: 'start'`, `scrollSnapStop: 'always'`.
- **Touch Swipe Threshold (`InBuzzPage.jsx:233-254`)**: Requires vertical displacement `|deltaY| > 35px`, vertical dominance `|deltaY| > deltaX * 1.2`, and duration `< 600ms`.
- **Tap vs Scroll Disambiguation (`InCampusReelCard.jsx:128-137`)**: Only toggles Play/Pause when `deltaX < 8px && deltaY < 8px && deltaTime < 350ms`.

### C. Touch Device Optimizations & Safeguards
- **Custom Cursor Disabled (`CustomCursor.jsx:24-30`)**: Detects `(pointer: coarse)` or `'ontouchstart' in window` and immediately returns `null`, leaving native touch interactions untouched.
- **Hero Ripple Touch Policy (`HeroWaterRipple.jsx:199, 329-330, 384-408`)**: Skips continuous cursor trails on touch pointers (`e.pointerType === 'touch' || isTouchOnly`) while keeping single-tap stone-drop ripples active with `touchAction: 'pan-y'` so vertical scrolling never stalls.
- **Tooltips (`TechTooltip.jsx:21-29, 41-45`)**: Supports click/tap toggle on touchscreens and clamps horizontal alignment (`left-0` / `right-0` when within `130px` of viewport edge; `max-w-[calc(100vw-32px)]`).

---

## 7. Source File Index
- `src/index.css` (`L472-L556`)
- `src/components/Navbar.jsx` (`L206-L386`)
- `src/components/MobilePortfolioStack.jsx`, `src/components/MobileStackedCardDeck.jsx`, `src/components/MobileTechStackDeck.jsx`
- `src/sections/Leadership.jsx` (`L337-L581`), `src/sections/Projects.jsx` (`L44-L190`), `src/sections/Hero.jsx`, `src/sections/Experience.jsx`
- `src/components/ArchitectureVisualizer.jsx` (`L46-L107`)
- `src/ai/pages/AIPage.jsx` (`L52-L72`, `L178-L240`, `L318-L322`)
- `src/components/incampus/InBuzzPage.jsx`, `src/components/incampus/InCampusReelCard.jsx`
- `src/components/CustomCursor.jsx`, `src/components/HeroWaterRipple.jsx`, `src/components/TechTooltip.jsx`
