# 08 — Animations, Scroll Physics & Motion Choreography

> **Source Reference**: Verified from `src/index.css#L18-L31,59,85-87,216,243,301,359,460-470`, `src/App.jsx#L139-L210`, `src/hooks/useReveal.js`, `src/components/CustomCursor.jsx`, `src/components/ScrollProgress.jsx`, `src/components/BootScreen.jsx`, `src/components/BootNetworkGraph.jsx`, `src/components/HeroWaterRipple.jsx`, `src/components/HeroScene3D.jsx`, `src/components/HeroWorkspace3D.jsx`, `src/components/MobilePortfolioStack.jsx`, `src/components/SkillOrbit.jsx`, `src/components/AuroraBackground.jsx`, `src/sections/*.jsx`, and modals.

Motion in **SAQUIB UI** combines exponential out-curves (`[0.16, 1, 0.3, 1]`), damped Framer Motion springs, Lenis weighted smooth scroll inertia, hardware-accelerated `clip-path`/transform scroll rigging, and dedicated GPU/Canvas loops with strict reduced-motion and offscreen guards.

---

## 1. Signature Easing Curves & CSS Transition Tokens

### Verified Easing Functions
| Name | Value | Usage | Source Location |
| :--- | :--- | :--- | :--- |
| **Expo Out (Signature)** | `cubic-bezier(0.16, 1, 0.3, 1)` / `[0.16, 1, 0.3, 1]` | `.ease-out-expo`, `.glass-card` (`0.4s`), `.project-card-interactive` (`0.35s`), `.apple-glass-btn` (`0.22s`), `img` (`0.6s`), Hero/About/Projects/Impact/Contact/Boot reveals, mobile menu open (`0.35s`), tooltips (`0.16s`, `0.25s`) | `src/index.css#L29-L31,59,85-87,359,469`, `Hero.jsx`, `AboutMe.jsx`, `SelectedImpact.jsx`, `Projects.jsx`, `Contact.jsx`, `Navbar.jsx#L232`, `BootScreen.jsx#L527,548`, `TechTooltip.jsx#L58,89` |
| **Drawer Exit Ease** | `[0.32, 0, 0.67, 0]` | Mobile nav drawer close (`0.22s`, or `0.1s` reduced motion) | `src/components/Navbar.jsx#L240` |
| **Standard Ease** | `ease` | `.glass-nested-child` (`0.25s`), `.optical-glass-input` (`0.2s`), `.apple-specular-glare` (`0.35s`) | `src/index.css#L216,243,301` |
| **Lenis Scroll Inertia** | `(t) => Math.min(1, 1.001 - Math.pow(2, -10 * t))` | Global weighted page scroll (`duration: 1.2`) | `src/App.jsx#L179-L180` |
| **Cubic Ease-Out (JS)** | `1 - Math.pow(1 - t, 3)` | `AnimatedNumber` count-up (`1500ms`) & `BootScreen` 3D fragment assembly (`1.5s–2.7s`) | `SelectedImpact.jsx#L25`, `BootScreen.jsx#L405` |

### GPU Layer Utility (`src/index.css#L461-L465`)
```css
.gpu-layer {
  transform: translateZ(0);
  backface-visibility: hidden;
  will-change: transform, opacity;
}
```

---

## 2. Lenis Smooth Scroll Architecture (`src/App.jsx#L172-L210`)

```js
// src/App.jsx#L173-L199
const prefersReducedMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;
if (prefersReducedMotion) return;

const lenis = new Lenis({
  duration: 1.2,
  easing: (t) => Math.min(1, 1.001 - Math.pow(2, -10 * t)),
  smoothWheel: true,
  wheelMultiplier: 1.0,
  touchMultiplier: 1.5,
  infinite: false,
});

window.lenis = lenis;
```
- **Boot & Modal Pausing**: Lenis starts paused while `showBootScreen` is true (`lenis.stop()` -> `window.lenis.start()` on completion). Every full-screen overlay and modal (`CommandPalette`, `ProjectModal`, `LivePreviewModal`, `PlayZoneModal`, `AIPage`, `InBuzzPage`, `InCampusReelsModal`) pauses `window.lenis?.stop()`, locks `document.body.style.overflow = 'hidden'`, and attaches `data-lenis-prevent` to inner scroll viewports so wheel events scroll modal content cleanly.
- **Anchor Scrolling (`Hero.jsx#L89`, `Navbar.jsx#L69`, `CommandPalette.jsx#L43`, `App.jsx#L140,157`)**:
  `window.lenis.scrollTo(el, { offset: -60, duration: 1.2 })` (falls back to `el.scrollIntoView({ behavior: 'smooth' })`).

---

## 3. Framer Motion Spring & Variant Presets

### Verified Spring Configurations
| Component | `stiffness` | `damping` | `mass` / Other | Interaction |
| :--- | :--- | :--- | :--- | :--- |
| `WorkspaceSection.jsx#L102` | `90` | `22` | — | Subtle 3D tilt (`±2.5deg` mouse parallax) on IDE spotlight card |
| `HeroWorkspace3D.jsx#L29` | `100` | `20` | `mass: 0.5` | Deeper 3D tilt (`±10deg` mouse parallax) |
| `Experience.jsx#L24-L28` | `100` | `30` | `restDelta: 0.001` | `useSpring(scrollYProgress)` vertical timeline fill beam |
| `ScrollProgress.jsx#L5-L9` | `120` | `30` | `restDelta: 0.001` | Top `2.5px` global scroll progress bar (`scaleX`) |
| `ProjectCard.jsx#L46` | `300` | `20` | `perspective: 1000` | Interactive card 3D hover tilt (`±5deg`, `scale: 1.02`) |
| `ProjectModal.jsx#L48` | `300` | `25` | — | Modal card enter/exit (`scale: 0.96 -> 1`, `y: 15 -> 0`) |
| `LivePreviewModal.jsx#L63` | `350` | `28` | — | Browser modal enter/exit (`scale: 0.95 -> 1`, `y: 16 -> 0`) |
| `CustomCursor.jsx#L167` | `350` | `28` | — | Follower ring shape/color/border morphing |
| `Leadership.jsx#L462-L465` | `360` (`600` reduced) | `30` (`40` reduced) | `mass: 0.8` | Mobile swipeable stacked card deck (`drag="x"`, threshold `45px` / velocity `350`) |
| `Contact.jsx#L146` | `400` | `18` | — | Submit CTA hover (`scale: 1.02, y: -2`) & tap (`scale: 0.96`) |
| `Navbar.jsx#L173`, `ThemeSelector.jsx#L34` | — | — | `duration: 0.5` | Shared `layoutId` (`"activePill"`, `"themePill"`) spring pill slide |

### Stagger Variants (`src/components/SkillOrbit.jsx#L8-L29`)
```js
const containerVariants = {
  hidden: { opacity: 0 },
  visible: {
    opacity: 1,
    transition: { staggerChildren: 0.08, delayChildren: 0.05 },
  },
};

const categoryVariants = {
  hidden: { opacity: 0, y: 14 },
  visible: {
    opacity: 1,
    y: 0,
    transition: { duration: 0.45, ease: [0.16, 1, 0.3, 1] },
  },
};
```

---

## 4. Scroll-Linked Animations & Viewport Reveals

### 1. Hero Pinned Stage Parallax (`src/sections/Hero.jsx#L14-L49`)
Inside a `h-[180vh] sm:h-[200vh]` container with a `sticky top-0 h-screen` viewport stage:
- `contentOpacity`: `[0, 0.5, 0.85]` → `[1, 0.95, 0]`
- `contentY`: `[0, 0.85]` → `[0, -45]`
- `contentScale`: `[0, 0.85]` → `[1, 0.96]`
- `videoScale`: `[0, 1]` → `[1, 1.08]`
- `videoDim` (dark `#080A12` scrim): `[0, 0.75, 1]` → `[0, 0.2, 0.5]`
- `indicatorOpacity`: `[0, 0.25]` → `[1, 0]`
*(All scroll transforms clamp to static `1` / `0` when `useReducedMotion()` is true.)*

### 2. Dual-Layer Clip-Path Text Reveal (`src/sections/AboutMe.jsx#L8-L33`)
- `useScroll({ target: containerRef, offset: ['start 0.85', 'end 0.45'] })`
- `clipRight = useTransform(scrollYProgress, [0, 1], [100, 0])`
- `clipPath = useTransform(clipRight, (val) => \`inset(0 ${val}% 0 0)\`)`

### 3. Entrance Choreography Patterns
- **Hero Stagger Cascade (`Hero.jsx#L155-L231`)**:
  - Badge: `delay: 0.1`, `duration: 0.8`, `y: 16 -> 0`
  - H1: `delay: 0.25`, `duration: 0.9`, `y: 24 -> 0`, `filter: 'blur(10px)' -> 'blur(0px)'`
  - Role/Tagline: `delay: 0.45`, `duration: 0.9`, `y: 20 -> 0`
  - CTAs: `delay: 0.65`, `duration: 0.9`, `y: 20 -> 0`
  - Scroll Indicator: `delay: 0.9`, `duration: 0.8`, `y: 12 -> 0`
- **Blur-to-Sharp Section Reveals**:
  - `SelectedImpact.jsx#L56,75`: `opacity: 0, y: 24–28, filter: 'blur(10px)'` → `y: 0, filter: 'blur(0px)'` (`delay: idx * 0.1`, `duration: 0.7–0.8`, `[0.16, 1, 0.3, 1]`).
  - `Contact.jsx#L64`: `opacity: 0, y: 32, filter: 'blur(12px)'` → `y: 0, filter: 'blur(0px)'` (`duration: 0.9`, `[0.16, 1, 0.3, 1]`).
- **Staggered Card Delays**:
  - `CurrentlyBuilding.jsx#L31`, `Experience.jsx#L73`, `Projects.jsx#L351`: `duration: 0.4`, `delay: idx * 0.08`.
  - `SocialProof.jsx#L49`: `duration: 0.4`, `delay: idx * 0.1`.
  - All `whileInView` triggers set `viewport={{ once: true }}` (`margin: '-40px'` in `SkillOrbit.jsx` and `SelectedImpact.jsx`).

### 4. Mobile Sticky Card Stack (`src/components/MobilePortfolioStack.jsx`)
Uses **native CSS `position: sticky` scroll-stacking** (zero JS scroll listener overhead) on `< md` viewports (`Projects.jsx#L55`, `ArchitectureVisualizer.jsx#L48`):
- Sticky pin at `topOffset = 76px`
- Progressive `zIndex: 10 + index` so subsequent cards slide **over** pinned prior cards
- `marginBottom: isLast ? '0px' : '${cardSpacing}px'` (`32px` in `Projects.jsx`, `20px` in `ArchitectureVisualizer.jsx`, `28px` default)
- `maxHeight: 'calc(100svh - 94px)'`.

### 5. Legacy `useReveal` Hook (`src/hooks/useReveal.js`)
Observes elements with `IntersectionObserver({ threshold: 0.1, rootMargin: '0px' })`, adding `'active'` on first intersection (`once = true`). Note: `.reveal` / `.reveal.active` CSS rules are not defined in `src/index.css`; modern sections use Framer Motion `whileInView` instead.

---

## 5. Custom Cursor & Ambient Loops

### Custom Spring Cursor (`src/components/CustomCursor.jsx`)
- **Guards**: Disabled when `(pointer: coarse)`, `'ontouchstart' in window`, or `(prefers-reduced-motion: reduce)`. Sets `document.body.style.cursor = 'none'` on enabled desktops.
- **Layer 1 — Core Dot (`#L142-L148`)**: `6px × 6px` pure white (`shadow-[0_0_10px_rgba(255,255,255,0.9)]`), tracks raw pointer instantaneously via `translate3d`, scales to `0.6` on mouse down, fades (`opacity-0`) over text headings.
- **Layer 2 — Lerped Follower Ring (`#L105-L116,151-L172`)**: `60 FPS` `requestAnimationFrame` lerp (`ease = 0.22`) combined with Framer Motion spring (`stiffness: 350, damping: 28`):
  - `default`: `26 × 26`, border `rgba(255,255,255,0.35)`
  - `link`: `34 × 26`
  - `button`: `44 × 44`, border `rgba(255,255,255,0.75)`, `0 0 20px rgba(255,255,255,0.15)` + **Magnetic Pull** (`deltaX = (clientX - centerX) * 0.12`, `deltaY * 0.12`)
  - `card` (`.hover-card` or `[data-cursor-label]`): `68 × 32`, `borderRadius: '14px'`, fill `rgba(16,19,29,0.9)`, renders `data-cursor-label` or `'OPEN →'`
  - `text` (`h1, h2, h3, .hover-text`): `3 × 24`, `borderRadius: '2px'`
  - **Scroll distortion**: `scale: 0.95, scaleY: 1.2` while scrolling (`150ms` debounce).

### Ambient Continuous Loops
- `AuroraBackground.jsx`: Blob 1 (`opacity: [0.35, 0.55, 0.35]`, `scale: [1, 1.1, 1]`, `10s`), Blob 2 (`opacity: [0.3, 0.5, 0.3]`, `scale: [1, 1.15, 1]`, `14s`), Blob 3 (`opacity: [0.25, 0.45, 0.25]`, `12s`), all `repeat: Infinity, ease: 'easeInOut'`.
- `SkillOrbit.jsx#L130-L141`: Inner ring `rotate: 360` (`30s linear`), outer ring `rotate: -360` (`45s linear`).
- `AboutMe.jsx#L107-L110`: Profile avatar float `y: [0, -8, 0]` (`5s easeInOut`), hover `scale: 1.05`.
- `Hero.jsx#L239-L241`: Scroll arrow bounce `y: [0, 6, 0]` (`1.8s easeInOut`).
- `AIAnimatedEmblem.jsx#L45-L46`: Backlight pulse (`animationDuration: '4s'`).

---

## 6. Procedural 3D, WebGL & Canvas Animation Loops

### 1. Three.js Boot Sequence (`src/components/BootScreen.jsx`)
- **6-Phase Timeline** (`4.5s` run + `0.65s` exit, `5.5s` safety timeout):
  - `0.0s–0.5s` (`power-on`): Center spark `PointLight` + additive laser streak scale (`0 -> 14 -> 18`).
  - `0.5s–1.5s` (`awakening`): Sweeping `SpotLight` (`-6 -> +6`), camera push `z: 7.2 -> 6.4`.
  - `1.5s–2.7s` (`assembling`): 6 titanium prism fragments lerp via `1 - Math.pow(1 - t, 3)` into ring lock (`z: 6.4 -> 5.6`).
  - `2.7s–3.8s` (`identity`): `SAQUIB OS` fades in (`0.6s [0.16, 1, 0.3, 1]`) + travelling `skew-x-[-25deg]` white specular sheen (`1.1s easeInOut, delay: 0.15s`).
  - `3.8s–4.5s` (`ready`): Progress bar fills `45% -> 100%` (`0.6s easeOut`), `SYSTEM READY` fades in (`0.4s`), specular core pulse (`4.1s–4.4s`).
  - `4.5s+` (Exit): `opacity: 0, scale: 1.03, filter: 'blur(16px)'` over `0.65s [0.16, 1, 0.3, 1]`, followed by full Three.js `geometry`, `material`, texture, PMREM, and renderer disposal.
- **Reduced Motion**: Exits automatically after `350ms` without initializing WebGL (`BootScreen.jsx#L112-L118`).

### 2. WebGL Water Ripple (`src/components/HeroWaterRipple.jsx`)
- **Throttle & Filtering**: Movement ripples throttled to `38ms`, ignores micro-jitter `<= 8px`, interpolates midpoint ripple when `dist > 45px`, disabled on touch-only devices (`pointer: coarse` without `pointer: fine`).
- **Wave Lifetimes**: Cursor trail (`1.1s`, speed `0.44`), stone-drop click (`2.5s`, speed `0.38`) with paired secondary ring offset by `45ms`. Max `28` simultaneous ripples (`MAX_RIPPLES = 28`).
- **Performance**: DPR clamped to `1.5`, pauses automatically when offscreen (`IntersectionObserver`, `threshold: 0.05`) or `document.hidden`, skips draw calls when `ripples.length === 0`.

### 3. Three.js Workstation (`src/components/HeroScene3D.jsx`) & 2D Network Graph (`src/components/BootNetworkGraph.jsx`)
- `HeroScene3D`: DPR capped (`1.0` mobile / `1.25` desktop), pauses via `IntersectionObserver`, smooth cursor lerp (`0.05`), scroll-aware head posture reset (`window.scrollY < 300`), disposes all GPU resources on unmount.
- `BootNetworkGraph`: Harmonic dual-sine center waveform + travelling electric-blue edge pulses; suppresses breathing oscillation (`breath = 1`) and pulse particles under `prefers-reduced-motion`.

---

## 7. Reduced-Motion Guard Coverage Matrix

| Component / Hook | Reduced-Motion Behavior |
| :--- | :--- |
| `src/App.jsx#L174-L175` | Skips Lenis smooth scroll initialization entirely |
| `src/sections/Hero.jsx#L57-L60,109,148-150` | Pauses background `<video>`, freezes scroll parallax scale/opacity/Y transforms |
| `src/components/Navbar.jsx#L226-L241` | Removes `y: -12` slide offset on mobile drawer, cuts duration (`0.15s` enter / `0.1s` exit) |
| `src/sections/Leadership.jsx#L408,442,463-464` | Disables horizontal card drag/swipe offset, tightens spring (`stiffness: 600, damping: 40`) |
| `src/components/CustomCursor.jsx#L25-L30` | Disables custom cursor and restores native system pointer |
| `src/components/BootScreen.jsx#L112-L118` | Skips Three.js boot stage and exits after `350ms` |
| `src/components/BootNetworkGraph.jsx#L110,160,241` | Disables harmonic node breathing and travelling pulse particles |
| `src/components/HeroWaterRipple.jsx#L196-L197` | Disables WebGL ripple shader loop completely |
| `src/components/liquidglass/LiquidGlassContainer.jsx#L56-L62` | Falls back to `.liquidglass-fallback` (pure CSS glass without WebGL shader) |
| `src/ai/components/AIAnimatedEmblem.jsx#L13-L19,57` | Swaps `<video>` loop for static `/assets/ai/ai-logo.png` fallback |
| `AuroraBackground.jsx`, `SkillOrbit.jsx`, `AboutMe.jsx#L107` | *Implementation Gap*: Infinite Framer Motion ambient loops do not read `useReducedMotion()` in source — AI agents porting these should wrap continuous `repeat: Infinity` animations in `prefers-reduced-motion` checks. |
