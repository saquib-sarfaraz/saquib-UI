# 11 — Accessibility Audit & Implementation Baseline

This specification presents a strict, evidence-based audit of the accessibility features **actually verified in the source repository**, alongside **verified gaps and `UNKNOWN` / unimplemented behaviors**. It makes **no fabricated WCAG compliance claims**; instead, it gives implementers exact clarity on what the reference CSS/components already handle and what must be added when adopting **Saquib UI** in production applications.

---

## 1. Verified Accessibility Features in Source

### A. Document Metadata & Landmarks
- **Language & Zoom (`index.html`)**: `<html lang="en">` is declared; `<meta name="viewport" content="width=device-width, initial-scale=1.0" />` preserves pinch-to-zoom (`user-scalable=no` is not set); `<meta name="color-scheme" content="dark" />` signals dark UI to user agents.
- **Landmark Elements**:
  - Top bar uses `<header>` and `<nav aria-label="Main Navigation">` (`Navbar.jsx`).
  - Primary page body wraps inside `<main>` (`App.jsx`, `InBuzzPage.jsx`, `InCampusReelsModal.jsx`, `AIPage.jsx`).
  - Bottom band uses `<footer>` (`Footer.jsx`, `AIPage.jsx`).
  - Sections use `<section>` with heading hierarchy (`<h1>` in `Hero.jsx` / `AIPage.jsx`, `<h2>` / `<h3>` / `<h4>` across sections).
  - Standalone `ProjectCard.jsx` renders as `<motion.article>`.

### B. Verified Keyboard Navigation & Shortcuts

| Shortcut / Key | Scope / Component | Verified Behavior |
| --- | --- | --- |
| `Cmd + K` / `Ctrl + K` | `CommandPalette.jsx` | Toggles command palette open/closed (`e.preventDefault()`, resets query on open when closed). Search input sets `autoFocus`. |
| `Escape` | `CommandPalette.jsx`, `Navbar.jsx` (mobile drawer), `ProjectModal.jsx`, `LivePreviewModal.jsx`, `InCampusReelsModal.jsx`, `InBuzzPage.jsx` (menu & viewer) | Closes active overlay/dropdown or navigates back from full-screen feed (`InBuzzPage`). *(See Gap #2 regarding `PlayZoneModal.jsx` and `AIPage.jsx`.)* |
| `ArrowUp` / `ArrowDown` / `PageUp` / `PageDown` / `Home` / `End` | `InBuzzPage.jsx` (`InCampusReelsFeed.jsx` supports `ArrowUp`/`ArrowDown`) | Steps vertically through video feed reels (`e.preventDefault()`). |
| `M` | `InBuzzPage.jsx`, `InCampusReelsFeed.jsx` | Toggles global audio mute/unmute across active feed. |
| `ArrowLeft` / `ArrowRight` | `Leadership.jsx` (mobile deck region) | Navigates previous/next card when the `tabIndex={0}` deck region has focus. |
| `Enter` | `TerminalConsole.jsx`, `AIPage.jsx` (`<form onSubmit>`) | Submits terminal command or search prompt. |

### C. Verified ARIA Attributes & Decorative Hiding

| Component | Verified ARIA & Semantic Attributes |
| --- | --- |
| `Navbar.jsx` | `aria-label="Main Navigation"`, `aria-label` on brand home link, `aria-label="Open AI Search"`, `aria-label="Toggle Navigation Menu"` + `aria-expanded={mobileMenuOpen}`, drawer `role="dialog" aria-modal="true" aria-label="Mobile Navigation Menu"`, `aria-label="Close navigation"` |
| `InCampusReelsModal.jsx` | `role="dialog" aria-modal="true"` with viewer `aria-label`, and close button `aria-label` |
| `InBuzzPage.jsx` | `role="region"` with viewer `aria-label`, back button `aria-label`, menu toggle `aria-label` + `aria-expanded={isMenuOpen}`, `aria-hidden="true"` on mobile scrim, `aria-label="Previous Reel"` / `"Next Reel"` |
| `InCampusReelCard.jsx` | Dynamic mute/unmute `aria-label`, `aria-label="Play video"`, like/share `aria-label`s, tap layer `aria-label={isPaused ? 'Tap to play video' : 'Tap to pause video'}` |
| `Leadership.jsx` | Timeline nodes `tabIndex={0}` with milestone `aria-label`, mobile deck `role="region" tabIndex={0}` with region `aria-label`, prev/next/dot `aria-label`s, `<span className="sr-only" aria-hidden="true" />` |
| `HeroWaterRipple.jsx`, `BootNetworkGraph.jsx` | Decorative `<canvas>` elements marked `aria-hidden="true"` |
| Icon Buttons | `ProjectModal` (`aria-label="Close"`), `LivePreviewModal` (`aria-label="Close modal"`), `PlayZoneModal` (close `aria-label`), `CommandPalette` (`aria-label="Close"`), `Footer` (`aria-label="Scroll to top"`), `RecruiterDashboard` (`aria-label` on social icon links), `Projects` (`aria-label` on external icon links), `AIPage` (back & clear `aria-label`s), `Experience` (`aria-label="Expand details"`) |

### D. Focus-Visible & Input Focus Styling
- **Glass Buttons (`src/index.css`)**: `.apple-glass-btn:focus-visible` and `.optical-glass-btn:focus-visible` apply `outline: none` and a crisp high-contrast `1.5px` ring: `box-shadow: 0 0 0 1.5px rgba(255, 255, 255, 0.7), 0 4px 14px -2px rgba(0, 0, 0, 0.48), inset 0 1px 0 0 rgba(255, 255, 255, 0.45)`.
- **Tailwind Focus Rings**: `Navbar.jsx` links/buttons and `Leadership.jsx` timeline/deck buttons explicitly pair `focus:outline-none focus-visible:ring-2 focus-visible:ring-white`.
- **Glass Inputs (`src/index.css`)**: `.optical-glass-input:focus` and `.optical-glass-input:focus-within` brighten border to `rgba(255, 255, 255, 0.32)` and add `box-shadow: inset 0 2px 4px 0 rgba(0, 0, 0, 0.4), 0 0 0 1.5px rgba(255, 255, 255, 0.25), inset 0 -1px 0 0 rgba(255, 255, 255, 0.2)`.
- **AI Search Input (`AIPage.jsx`)**: `focus:outline-none focus:border-[#747B8B] focus:ring-1 focus:ring-[#747B8B]`.

### E. Reduced Motion (`prefers-reduced-motion: reduce`) Support
Verified active checks across 10 source files:
- **`App.jsx`**: Skips Lenis smooth-scroll inertia initialization.
- **`BootScreen.jsx`**: Skips WebGL 3D boot scene and completes boot transition in `350ms`.
- **`CustomCursor.jsx`**: Disables custom magnetic cursor and preserves native OS pointer.
- **`HeroWaterRipple.jsx`**: Skips WebGL water ripple simulation entirely.
- **`LiquidGlassContainer.jsx`**: Skips WebGL glass shader initialization and switches to CSS `.liquidglass-fallback`.
- **`BootNetworkGraph.jsx`**: Disables harmonic breathing (`breath = 1`) and skips animated pulse particles.
- **`AIAnimatedEmblem.jsx`**: Renders static fallback `<img>` instead of `<video>` autoplay.
- **`Hero.jsx` (`useReducedMotion`)**: Pauses background `<video>` and locks scroll-linked opacity/y/scale transforms to static `1 / 0 / 1`.
- **`Navbar.jsx` (`useReducedMotion`)**: Removes `-12px` vertical slide offset on drawer open/close and shortens duration (`0.15s` / `0.1s`).
- **`Leadership.jsx` (`useReducedMotion`)**: Disables horizontal `drag`, removes `-320px` past-card sweep offset, and switches springs to high stiffness (`600`).

### F. Color & Contrast Tokens (`src/index.css`, `tailwind.config.js`)
- **Dark Surface Palette**: `--deep-bg: #080A12`, `--secondary-bg: #10131D`, `--graphite-surface: #171A25`, `--raised-surface: #222633`.
- **Foreground Text Tokens**: `--white-highlight: #FFFFFF`, `--primary-text: #F5F6FA`, `--silver-text: #C6CBD6`, `--muted-text: #949BAA`.
- **Primary Solid CTA Contrast**: `#000000` (`!text-black` / `text-void`) on `#FFFFFF` / `rgba(255, 255, 255, 0.95)`, and `#FFFFFF` on `#2563EB`.
- **Contrast Audit Status**: `UNKNOWN / NOT VERIFIED BY AUTOMATED CONTRAST AUDIT` — translucent `rgba(...)` glass panels (`backdrop-blur`) composite dynamically over ambient glows and video frames; contrast ratios for `#949BAA` / `text-slate-400` / `text-gray-400` / `text-gray-500` micro-labels over variable glass substrates have not been measured with an automated WCAG contrast tool in source.

---

## 2. Verified Accessibility Gaps & Missing Implementations

The following gaps were directly observed in the source repository and **must be addressed** by adopters targeting WCAG 2.1 AA compliance:

1. **`focus:outline-none` Without a Focus-Visible Replacement**:
   - `Footer.jsx:41` (InBuzz text button), `InCampusReelCard.jsx:233, 254, 290, 321, 342` (mute, play, like, share, external link), `Leadership.jsx:346` (deck region), and `CommandPalette.jsx:215` (search `<input>`) apply `focus:outline-none` without a `focus-visible` ring or `:focus-within` border highlight.
   - Non-`.apple-glass-btn` links and buttons (`#2563EB` live links, standalone `bg-white` CTAs, `SkillOrbit` grid/orbit toggle, `ThemeSelector` pills, `AIActions` / `AISuggestions` chips) define `UNKNOWN` custom focus styles and rely entirely on browser defaults.
2. **Incomplete Dialog Semantics, Focus Trapping & Escape Handling**:
   - `ProjectModal.jsx`, `LivePreviewModal.jsx`, `PlayZoneModal.jsx`, `CommandPalette.jsx`, and `AIPage.jsx` do **not** declare `role="dialog"` or `aria-modal="true"` (only `Navbar` mobile drawer and `InCampusReelsModal` do).
   - **Focus Trapping & Focus Return**: `UNKNOWN / NOT IMPLEMENTED IN SOURCE` — Tabbing inside any open modal/drawer can escape into background page elements behind the backdrop, and closing a modal does not restore focus to the invoking trigger button.
   - `PlayZoneModal.jsx` and `AIPage.jsx` lack an `Escape` key listener to close the overlay.
   - `LivePreviewModal.jsx:73` window close dot (`w-3.5 h-3.5`) relies on `title="Close Preview"` with no `aria-label`.
3. **Command Palette Arrow Navigation Mismatch**:
   - `CommandPalette.jsx:264–267` renders a keyboard legend showing `↑↓ Navigate` and `↵ Select`, yet **no `ArrowUp`, `ArrowDown`, `Enter`, or `selectedIndex` state handler is implemented** in `CommandPalette.jsx`. Users must `Tab` sequentially across filtered result buttons.
4. **Non-Semantic Clickable Elements & Hover-Only / Pointer-Only Triggers**:
   - `Experience.jsx:92` attaches `onClick` to a `<div>` card (nested expand `<button>` lacks `aria-expanded` and `stopPropagation`).
   - `Projects.jsx:62` attaches `onClick` to the mobile stacked card `<div>`.
   - `TechTooltip.jsx:48` attaches `onMouseEnter` / `onClick` to a `<div>` without `tabIndex`, `onFocus`/`onBlur`, `aria-expanded`, or `role="tooltip"` — keyboard-only users cannot trigger tooltips.
   - `InCampusReelCard.jsx:215` uses `<div onPointerDown onPointerUp aria-label=...>` instead of a `<button>` for video tap-to-play/pause.
   - `ArchitectureVisualizer.jsx:117` uses `<motion.div onClick onMouseEnter>` for desktop node selection without `button` semantics or keyboard activation.
5. **Unassociated Form Labels & Missing Live Regions**:
   - `Contact.jsx:87, 99, 112, 123` renders `<label>` elements without `htmlFor` / `id` pairings to their `<input>` and `<textarea>` controls.
   - `Contact.jsx` status/error banners (`errorMsg`, `submitted`) and `AIChat.jsx` / `AIPage.jsx` streaming message list lack `aria-live="polite"` or `role="status"` / `role="log"`.
6. **Partial `prefers-reduced-motion` Coverage**:
   - No global `@media (prefers-reduced-motion: reduce)` CSS rule exists in `src/index.css`.
   - `AuroraBackground.jsx` (10s–14s ambient scale/opacity loops), `ScrollProgress.jsx`, `AboutMe.jsx` floating portrait (`y: [0, -8, 0]`), `About.jsx` spinning rings (`animate-[spin_10s...]`), `HeroWorkspace3D.jsx` floating badge, `WorkspaceSection.jsx` & `ProjectCard.jsx` mouse tilt, and Tailwind `animate-pulse` / `animate-bounce` / `animate-ping` badges continue animating when reduced motion is enabled.
7. **Touch Targets Below 44×44px**:
   - Carousel pagination dots (`h-1.5` in `Leadership.jsx`), timeline node dots (`w-4 h-4`), carousel prev/next buttons (`w-8 h-8` = `32px`), drawer close button (`p-1.5` + `w-4 h-4` ≈ `28px`), and preview traffic-light dot (`w-3.5 h-3.5` = `14px`) are smaller than `44×44px`.
8. **`ThemeContext` Light-Mode Disconnect & Hidden Native Cursor**:
   - `ThemeContext.jsx` detects `(prefers-color-scheme: light)` and sets `data-theme="frost"` on `<html>`, but `src/index.css` defines **zero** `[data-theme="frost"]` CSS overrides (`UNKNOWN / NOT IMPLEMENTED IN SOURCE`), leaving the UI dark `#080A12` regardless of OS theme preference.
   - `CustomCursor.jsx` hides the native pointer (`document.body.style.cursor = 'none'`) on non-touch desktop without reduced motion, which can interfere with software cursor enhancements/magnifiers unless toggled off.

---

## 3. Production Remediation Checklist for Adopters

When porting Saquib UI patterns into a target application:
1. **Never use bare `focus:outline-none`** — always pair with `focus-visible:ring-2 focus-visible:ring-white` (or `.apple-glass-btn:focus-visible`).
2. **Add `role="dialog"`, `aria-modal="true"`, `aria-labelledby`, focus trapping, `Escape` closing, and trigger focus restoration** to all modal overlays.
3. **Use native `<button>` elements** (or add `role="button"`, `tabIndex={0}`, and `Enter`/`Space` key handlers) for expandable cards, node selectors, and tooltip triggers (`onFocus`/`onBlur` + `aria-describedby`).
4. **Bind `<label htmlFor="...">` to matching `id` attributes** and mark async feedback banners/chat logs with `aria-live="polite"`.
5. **Add a global reduced-motion fallback** in base CSS (`@media (prefers-reduced-motion: reduce)`) to suppress continuous `animate-pulse`, `animate-bounce`, and CSS spin loops.
6. **Verify WCAG AA contrast (`≥ 4.5:1` normal text, `≥ 3:1` large text)** on muted labels (`#949BAA`, `#747B8B`) against your target app's actual backdrop colors.
