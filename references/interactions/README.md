# Interactions, Physics & Motion Reference

Complete specification of scroll physics, WebGL refraction/ripple shaders, spring cursor mechanics, card tilts, modals, tooltips, and reduced-motion policies in `saquib-sarfaraz-1`.

**Visual References**
- Card hover, specular boost, and button lift: [card-hover-and-buttons.png](./card-hover-and-buttons.png)
- Command Palette modal & backdrop blur: [command-palette-modal.png](./command-palette-modal.png)
- Project Case Study modal & scroll isolation: [project-detail-modal.png](./project-detail-modal.png)
- Theme Selector & optical dropdown popovers: [theme-selector-and-dropdown.png](./theme-selector-and-dropdown.png)

---

## 1. Easing Curves & Timing System

| Token / Mechanism | Exact Value | Usage | Source |
| --- | --- | --- | --- |
| **Expo Out Curve (`.ease-out-expo`)** | `cubic-bezier(0.16, 1, 0.3, 1)` | Glass cards (`0.4s`), glass buttons (`0.22s`), project cards (`0.35s`), images (`0.6s`), drawer entry (`0.35s`), BootScreen exit (`0.65s`), Hero typography (`0.8s–0.9s`) | `src/index.css:29-31, 59, 85, 359, 469`, `Navbar.jsx:232` |
| **Drawer Exit Ease** | `[0.32, 0, 0.67, 0]` (`0.22s`) | Mobile navigation drawer collapse | `src/components/Navbar.jsx:239-240` |
| **Lenis Scroll Ease** | `t => Math.min(1, 1.001 - Math.pow(2, -10 * t))` (`duration: 1.2`) | Global inertial wheel/touch scrolling & anchor jumps | `src/App.jsx:178-185` |
| **Modal Spring** | `stiffness: 300–350, damping: 25–28` | `ProjectModal` (`300 / 25`), `LivePreviewModal` (`350 / 28`) | `ProjectModal.jsx:48`, `LivePreviewModal.jsx:63` |
| **Scroll Progress Spring** | `stiffness: 120, damping: 30, restDelta: 0.001` | Top `2.5px` horizontal scroll indicator | `src/components/ScrollProgress.jsx:5-9` |
| **Timeline Progress Spring** | `stiffness: 100, damping: 30, restDelta: 0.001` | Experience vertical silver fill line | `src/sections/Experience.jsx:24-28` |

---

## 2. Lenis Smooth Scroll & Overlay Scroll Isolation

### Initialization (`src/App.jsx:172-210`)
- Checks `(prefers-reduced-motion: reduce)` first; if true, Lenis is skipped completely.
- Configured with `duration: 1.2`, `smoothWheel: true`, `wheelMultiplier: 1.0`, `touchMultiplier: 1.5`, `infinite: false`.
- Exposes `window.lenis` globally so navigation controls (`Navbar`, `Hero`, `CommandPalette`, `App.handleOSAction`) scroll cleanly with `offset: -60, duration: 1.2`.
- Drives updates via a dedicated `requestAnimationFrame(raf)` loop and disposes cleanly on unmount.

### Modal & Sub-Route Scroll Locking
Whenever a blocking overlay opens (`BootScreen`, `CommandPalette`, `ProjectModal`, `LivePreviewModal`, `PlayZoneModal`, `AIPage`, `InBuzzPage`, `InCampusReelsModal`), two synchronized mechanisms prevent background scroll bleeding:
1. `document.body.style.overflow = 'hidden'` + `window.lenis?.stop()` (restored in `useEffect` cleanup).
2. `data-lenis-prevent` (or `data-lenis-prevent="true"`) placed on scrollable inner modal/feed containers (`ProjectModal.jsx:49`, `LivePreviewModal.jsx:64`, `PlayZoneModal.jsx:135, 233`, `AIPage.jsx:245`, `InBuzzPage.jsx:514`).

---

## 3. WebGL Shaders & Hardware-Accelerated Visual Effects

### A. Hero Water Ripple Shader (`src/components/HeroWaterRipple.jsx`)
A transparent WebGL overlay (`z-[5]`, `pointer-events-none`) rendering live wave interference over the Hero stage:
- **Ripple Pool**: Tracks up to `MAX_RIPPLES = 28` concurrent disturbances with `(x, y)` normalized coords, `spawnTime`, `amplitude` (capped `2.5`), and `type` (`0.0` trail, `1.0` stone drop).
- **Pointer Trail (`type = 0.0`)**: Triggered on `pointermove` (disabled when `e.pointerType === 'touch'` or coarse-only pointer). Throttled to `38ms`, ignores micro-jitter `<= 8px`, scales amplitude by velocity (`clamp(velocity * 0.45, 0.4, 1.25)`), interpolates a midpoint ripple if `dist > 45px`, and decays over `1.1s`.
- **Stone Drop Click (`type = 1.0`)**: Triggered on `pointerdown` anywhere in the Hero stage. Spawns a primary wave (`amplitude: 1.9`) plus a secondary echo ring `45ms` later (`amplitude: 1.1`), with multi-frequency dispersion (`k1 = 38.0`, `k2 = 56.0`), initial center dip (`t < 0.6s`), and `2.5s` decay.
- **Optical Shading**: Perturbs surface normal `N = normalize(vec3(-dIdx, -dIdy, 0.42))`, mixes silver (`0.96, 0.98, 1.0`), cyan glint (`0.18, 0.84, 0.96`), and graphite (`0.48, 0.54, 0.62`) via Fresnel `pow(1.0 - NdotV, 3.2)` and sharp specular `pow(NdotH, 44.0)`.
- **Performance Guards**: DPR capped at `Math.min(devicePixelRatio, 1.5)`; pauses rendering when `document.hidden` or `IntersectionObserver` (`threshold: 0.05`) reports offscreen; disabled if `prefers-reduced-motion: reduce`.

### B. WebGL LiquidGlass Container (`src/components/liquidglass/`)
- **`LiquidGlassContainer.jsx`**: Checks WebGL support + `(prefers-reduced-motion: reduce)`. After a `60ms` layout settle timeout, queries `[data-glass="true"]` descendants and initializes `@ybouane/liquidglass` with defaults:
  - `blurAmount: 0.18, refraction: 0.55, chromAberration: 0.05, edgeHighlight: 0.2, specular: 0.15, fresnel: 1.1, cornerRadius: 32, zRadius: 20, shadowOpacity: 0.25, shadowSpread: 18, shadowOffsetY: 4`
- **`LiquidGlassElement.jsx`**: Wraps target elements (actively used on desktop `Leadership.jsx` cards with `blurAmount: 0.14`, dynamic hover `refraction: 0.4 -> 0.55`, `edgeHighlight: 0.2 -> 0.4`, `specular: 0.15 -> 0.3`, `cornerRadius: 20, zRadius: 16`).
- **Canvas Blend Constraint (`src/index.css:277-282`)**: `.liquid-glass-element > canvas` enforces `pointer-events: none !important; border-radius: inherit !important; mix-blend-mode: screen !important; opacity: 0.28 !important;` so refraction never washes out dark card content.

### C. 3D Cinematic Boot Sequence (`src/components/BootScreen.jsx`)
- Fullscreen Three.js scene (`z-[99999]`, `100dvh`) with procedural brushed titanium `CanvasTexture`, `PMREMGenerator` studio envMap, obsidian reflective floor plane (`y = -1.75`), 120 particle dust points, dual torus rings, octahedral core, and 6 assembling prism fragments.
- **6-Phase Timeline**:
  1. `0.0s–0.5s` (`power-on`): Center spark point light + horizontal radial light streak.
  2. `0.5s–1.5s` (`awakening`): Sweeping spotlight (`-6 -> +6`) + camera dolly (`z: 7.2 -> 6.4`).
  3. `1.5s–2.7s` (`assembling`): Cubic-out lerp of 6 dispersed fragments into locked perimeter (`z: 6.4 -> 5.6`).
  4. `2.7s–3.8s` (`identity`): `SAQUIB OS` dimensional title blur-in + skewed `white/50` specular sheen sweep (`1.1s`).
  5. `3.8s–4.5s` (`ready`): `1.5px` luminous progress line fills `45% -> 100%`, core pulse at `4.1s–4.4s`, `SYSTEM READY` fade-in.
  6. `4.5s+`: Triggers exit (`opacity: 0, scale: 1.03, filter: blur(16px)` over `650ms`), sets `sessionStorage('saquib_os_booted', 'true')`, and disposes all geometries, materials, textures, and renderer.
- **Safeguards**: Hard `5500ms` fallback timer; `350ms` immediate exit on `prefers-reduced-motion`; `window.__replayBoot()` resets session flag for replay via Command Palette.

---

## 4. Custom Spring Cursor & Magnetic Interaction (`src/components/CustomCursor.jsx`)

Disabled automatically when `(pointer: coarse)`, `'ontouchstart' in window`, or `(prefers-reduced-motion: reduce)`. Otherwise hides native cursor (`document.body.style.cursor = 'none'`) and renders two GPU-accelerated layers (`willChange: 'transform'`):

1. **Core Dot**: `6px × 6px` pure white `#FFFFFF` circle (`shadow-[0_0_10px_rgba(255,255,255,0.9)]`), tracks raw `clientX/Y` instantaneously via `translate3d`. Scales to `0.6` on mousedown; fades to `opacity-0` on `text`.
2. **Follower Ring**: Interpolated via `requestAnimationFrame` (`ease = 0.22`) with Framer Motion spring morphing (`stiffness: 350, damping: 28`):

| Context Target Selector | Width × Height | Radius | Border & Background |
| --- | --- | --- | --- |
| **Default** | `26px × 26px` | `9999px` | `rgba(255,255,255,0.35)` border, `rgba(255,255,255,0.03)` bg |
| **Link (`a`)** | `34px × 26px` | `9999px` | Same as default |
| **Button (`button, [role="button"], .btn-magnetic`)** | `44px × 44px` | `9999px` | `rgba(255,255,255,0.75)` border, `0 0 20px rgba(255,255,255,0.15)` glow |
| **Card (`.hover-card, [data-cursor-label]`)** | `68px × 32px` | `14px` | `rgba(255,255,255,0.75)` border, `rgba(16,19,29,0.9)` bg, displays `data-cursor-label` (e.g. `EXPLORE →`, `FLAGSHIP`, `METRIC`) |
| **Heading (`h1, h2, h3, .hover-text`)** | `3px × 24px` | `2px` | Vertical text-bar morph |
| **Mouse Down / Scrolling** | `scale: 0.88` (down) | — | Scroll stretches vertically (`scaleY: 1.2, scale: 0.95` for `150ms`) |

- **Magnetic Pull (`L76-L92`)**: Hovered buttons shift `translate3d((clientX - centerX) * 0.12, (clientY - centerY) * 0.12, 0)` and reset on `mouseout`.

---

## 5. Scroll-Linked Content & Hover Physics

| Interaction | Implementation | Exact Parameters | Source |
| --- | --- | --- | --- |
| **Hero Parallax Camera** | Framer `useScroll` on `180vh/200vh` section | `contentOpacity [0,0.5,0.85]->[1,0.95,0]`, `contentY [0,0.85]->[0,-45]`, `contentScale ->[1,0.96]`, `videoScale ->[1,1.08]`, `videoDim [0,0.75,1]->[0,0.2,0.5]`, `indicatorOpacity [0,0.25]->[1,0]` | `src/sections/Hero.jsx:14-49` |
| **Word Highlight Reveal** | Scroll-linked `clip-path` overlay | `offset: ['start 0.85', 'end 0.45']`, `clipPath: inset(0 ${100->0}% 0 0)` revealing white text over `text-slate-400/80` | `src/sections/AboutMe.jsx:8-33` |
| **Metric Count-Up** | `requestAnimationFrame` on `useInView` | `duration: 1500ms`, `1 - Math.pow(1 - progress, 3)` ease-out, `margin: '-40px'`, `once: true` | `src/sections/SelectedImpact.jsx:6-45` |
| **ProjectCard 3D Tilt** | Mouse relative coords -> spring rotation | `rotateX: y * -10`, `rotateY: x * 10`, `scale: 1.02`, `perspective: 1000`, spring `stiffness: 300, damping: 20` | `src/components/ProjectCard.jsx:20-47` |
| **IDE Window Parallax** | Window-wide `mousemove` | `rotateY: (x - 0.5) * 5`, `rotateX: (y - 0.5) * -5`, spring `stiffness: 90, damping: 22` | `src/sections/WorkspaceSection.jsx:27-37, 100-102` |
| **Orbital Ring Rotation** | CSS/Framer continuous spin | Inner ring `240px` (`360deg`, `30s linear`), Outer ring `340px` (`-360deg`, `45s linear`) | `src/components/SkillOrbit.jsx:129-141` |
| **Intersection Reveal Hook** | `useReveal.js` | `IntersectionObserver` (`threshold: 0.1`, `once: true`) adds `.active` class to `.reveal` elements (note: `.reveal` opacity/transform CSS rules are not defined in `src/index.css`) | `src/hooks/useReveal.js:3-34` |

---

## 6. Popover, Tooltip & Modal Mechanics

- **TechTooltip Collision Flipping (`src/components/TechTooltip.jsx:11-30`)**: Measures `getBoundingClientRect()` on hover/tap. Flips tooltip below card when `rect.top < 220`, pins left when `rect.left < 130`, pins right when `window.innerWidth - rect.right < 130`. Animates `opacity: 0->1, y: ±6->0, scale: 0.98->1` over `0.16s`.
- **LivePreviewModal Fallback (`src/components/LivePreviewModal.jsx:25-39`)**: Displays spinning loader while iframe loads; swaps to rich project overview panel if `project.demoUrl` is absent (`4000ms` safety timer) or `onError` fires.
- **CommandPalette (`src/components/CommandPalette.jsx:20-37`)**: Global `⌘K` / `Ctrl+K` toggle and `Escape` dismissal.
- **PlayZoneModal (`src/components/PlayZoneModal.jsx:61-73, 111-130`)**: Integrates browser Fullscreen API (`requestFullscreen` / `webkitRequestFullscreen`) synced via `fullscreenchange` events, plus iframe key reload and ESC exit cleanup.

---

## 7. Source File Index
- `src/index.css`, `src/App.jsx`
- `src/components/HeroWaterRipple.jsx`, `src/components/BootScreen.jsx`, `src/components/CustomCursor.jsx`
- `src/components/liquidglass/LiquidGlassContainer.jsx`, `src/components/liquidglass/LiquidGlassElement.jsx`
- `src/components/ProjectCard.jsx`, `src/components/TechTooltip.jsx`, `src/components/CommandPalette.jsx`, `src/components/LivePreviewModal.jsx`, `src/components/PlayZoneModal.jsx`, `src/components/ScrollProgress.jsx`, `src/components/SkillOrbit.jsx`
- `src/sections/Hero.jsx`, `src/sections/WorkspaceSection.jsx`, `src/sections/AboutMe.jsx`, `src/sections/SelectedImpact.jsx`, `src/sections/Experience.jsx`, `src/sections/Leadership.jsx`
- `src/hooks/useReveal.js`
