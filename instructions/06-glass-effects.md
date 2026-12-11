# 06 — Glass Effects & Optical Material System

> **Source Reference**: Verified from `src/index.css#L33-L424`, `src/components/liquidglass/LiquidGlassContainer.jsx`, `src/components/liquidglass/LiquidGlassElement.jsx`, `src/components/HeroWaterRipple.jsx`, `src/components/HeroScene3D.jsx`, `src/components/HeroWorkspace3D.jsx`, `src/components/BootScreen.jsx`, `src/components/BootNetworkGraph.jsx`, `src/sections/*.jsx`, and `src/components/*.jsx`.

**SAQUIB UI** implements an **Optical Depth & Realistic Liquid Glass Material System** (`src/index.css#L33-L36`). Its primary visual engine is **pure CSS `backdrop-filter` + directional multi-stop gradients + `mask-composite` edge rims**, optionally augmented by **WebGL refraction** (`@ybouane/liquidglass`), while keeping **custom GLSL fluid shaders**, **Three.js 3D scenes**, and **2D Canvas telemetry** cleanly separated.

---

## 1. Engine Separation Matrix (Do Not Conflate)

| Layer / Effect | Exact Technology | Source File(s) | Visual Behavior |
| :--- | :--- | :--- | :--- |
| **3-Level Optical Glass Hierarchy** | Pure CSS (`backdrop-filter`, directional `linear-gradient`, `box-shadow`, `mask-composite: exclude`) | `src/index.css#L38-L424` | Frosted translucent dark cards, floating navbar capsules, modals, dropdowns, recessed inputs, specular glare, and 1px chromatic rim edges. |
| **WebGL Liquid Glass Refraction** | `@ybouane/liquidglass` (`LiquidGlass.init` + `html-to-image` + WebGL shader) | `src/components/liquidglass/LiquidGlassContainer.jsx`, `LiquidGlassElement.jsx`, `src/index.css#L277-L282` | Injects a `<canvas>` inside `[data-glass="true"]` elements with `mix-blend-mode: screen !important` and `opacity: 0.28 !important` for subtle background light bending. |
| **Hero Water Ripple Overlay** | Raw WebGL 1.0 custom GLSL vertex/fragment shaders | `src/components/HeroWaterRipple.jsx` | Simulates 2D circular wave-packet normal gradients (pointer trails & stone-drop clicks) with Blinn-Phong specular (`pow(NdotH, 44.0)`) and Fresnel reflection (`pow(1.0 - NdotV, 3.2)`). Does **not** refract DOM cards. |
| **3D Scenes & Titanium Boot** | Three.js WebGL (`MeshStandardMaterial`, PMREM env maps, `ACESFilmicToneMapping`) | `src/components/BootScreen.jsx`, `src/components/HeroScene3D.jsx` | Procedural 3D titanium emblem assembly, obsidian floor, dual-monitor workstation. Not CSS or `@ybouane/liquidglass` refraction. |
| **Interactive 3D Card Tilt** | Framer Motion `rotateX`/`rotateY` + CSS `backdrop-blur-xl` | `src/components/HeroWorkspace3D.jsx`, `src/sections/WorkspaceSection.jsx`, `src/components/ProjectCard.jsx` | Mouse-tracked `perspective` tilt on translucent containers. |
| **Diagnostic Constellation** | HTML5 2D Canvas (`CanvasRenderingContext2D`) | `src/components/BootNetworkGraph.jsx` | Harmonic sine waveforms, radial gradients, and travelling edge pulse dots. |

---

## 2. Pure CSS Optical Glass Material Hierarchy (3 Levels + Sub-Layers)

### Hierarchy Comparison Table

| Level / Class | Alias | Backdrop Filter | Gradient Angle & Body Stops | Top Rim / Base Border | Primary Drop Shadow | Verified Usage |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Level 1 Base**: `.glass-card` | — | `blur(24px) saturate(160%)` | `175deg`: `rgba(255,255,255,0.065)` → `0.015` (25%) → `rgba(23,26,37,0.72)` (55%) → `rgba(12,15,23,0.88)` (100%) | Top `rgba(255,255,255,0.32)`, Base `0.13`, Bottom `0.06` | `0 4px 14px -2px rgba(0,0,0,0.45)`, `0 20px 48px -10px rgba(0,0,0,0.78)` | `AboutMe`, `Projects`, `CurrentlyBuilding`, `ProjectCard`, `TechTooltip`, `TerminalConsole`, `PlayZoneModal` |
| **Level 1 Panel**: `.glass-panel` | — | `blur(22px) saturate(150%)` | `175deg`: `rgba(255,255,255,0.06)` → `0.015` (30%) → `rgba(23,26,37,0.68)` (60%) → `rgba(14,17,26,0.85)` (100%) | Top `rgba(255,255,255,0.28)`, Base `0.12`, Bottom `0.05` | `0 6px 18px -3px rgba(0,0,0,0.45)`, `0 20px 45px -8px rgba(0,0,0,0.68)` | `GameZone` embedded frame |
| **Level 2 Raised**: `.apple-glass-pill` | `.glass-surface-2` | `blur(28px) saturate(180%) contrast(105%)` | `175deg`: `rgba(255,255,255,0.09)` → `0.02` (28%) → `rgba(16,19,29,0.88)` (60%) → `rgba(10,12,20,0.95)` (100%) | Top `rgba(255,255,255,0.38)`, Base `0.15`, Bottom `0.07` | `0 4px 12px -2px rgba(0,0,0,0.5)`, `0 24px 55px -12px rgba(0,0,0,0.88)`, `0 8px 24px -4px rgba(255,255,255,0.03)` | `Navbar`, `Hero` badge, `Experience`, `Leadership`, `SelectedImpact`, `Contact`, `Footer`, `RecruiterDashboard`, `ThemeSelector`, `WorkspaceSection` |
| **Level 3 Modal**: `.optical-modal-card` | `.glass-surface-3` | `blur(32px) saturate(180%) contrast(105%)` | `170deg`: `rgba(255,255,255,0.095)` → `0.02` (22%) → `rgba(16,19,29,0.94)` (55%) → `rgba(8,10,18,0.98)` (100%) | Top `rgba(255,255,255,0.44)`, Base `0.18`, Bottom `0.07` | `0 12px 30px -4px rgba(0,0,0,0.7)`, `0 36px 90px -15px rgba(0,0,0,0.95)` | `CommandPalette`, `ProjectModal`, `LivePreviewModal`, `PlayZoneModal` |
| **Level 3 Popover**: `.optical-dropdown` | — | `blur(28px) saturate(180%)` | `170deg`: `rgba(255,255,255,0.1)` → `0.02` (25%) → `rgba(16,19,29,0.95)` (60%) → `rgba(10,12,20,0.98)` (100%) | Top `rgba(255,255,255,0.4)`, Base `0.18`, Bottom `0.08` | `0 16px 45px -8px rgba(0,0,0,0.85)` | `Navbar` mobile drawer, `TechTooltip` popover, `InBuzzPage` menu |
| **Nested Child**: `.glass-nested-child` | — | **NONE** (avoids double-blur muddiness) | `165deg`: `rgba(255,255,255,0.065)` → `0.018` (35%) → `rgba(23,26,37,0.55)` (100%) | Top `rgba(255,255,255,0.28)`, Base `0.12`, Bottom `0.06` | `0 4px 12px -2px rgba(0,0,0,0.35)` | Stat cards (`AboutMe`), tag pills (`Projects`), modal inner boxes (`ProjectModal`, `LivePreviewModal`), mobile nav items (`Navbar`) |
| **Input Well**: `.optical-glass-input` | — | **NONE** | Solid translucent `rgba(16, 19, 29, 0.75)` | Top `0.08`, Base `0.12`, Bottom `0.2` (inverted) | Inset shadow only (`inset 0 2px 4px 0 rgba(0,0,0,0.5)`) | `Contact` inputs, `LivePreviewModal` URL bar, `TerminalConsole` prompt bar |
| **Active Pill**: `.optical-active-pill` | — | **NONE** | `180deg`: `rgba(37,99,235,0.28)` → `0.12` (50%) → `rgba(255,255,255,0.04)` (100%) | Top `rgba(147,197,253,0.65)`, Base `rgba(59,130,246,0.45)`, Bottom `rgba(37,99,235,0.25)` | `0 2px 12px -1px rgba(37,99,235,0.35)` | `Navbar` `layoutId="activePill"`, `ThemeSelector` `layoutId="themePill"`, `AboutMe` availability pill, `WorkspaceSection` toggle |
| **Glass Slab Btn**: `.apple-glass-btn` | `.optical-glass-btn` | `blur(20px) saturate(160%)` | `180deg`: `rgba(255,255,255,0.11)` → `0.035` (45%) → `0.015` (100%) | Top `rgba(255,255,255,0.42)`, Base `0.18`, Bottom `0.08` | `0 4px 14px -2px rgba(0,0,0,0.48)` | Pill buttons, icon buttons, modal closes across all sections |

---

## 3. Complete Verified CSS Specification (`src/index.css#L38-L424`)

### Level 1, 2, 3 & Interactive Cards
```css
/* Level 1: Optical Glass Base Cards & Embedded Panels (src/index.css#L39-L126) */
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

.glass-card-hover:hover {
  background: linear-gradient(
    175deg,
    rgba(255, 255, 255, 0.095) 0%,
    rgba(255, 255, 255, 0.025) 25%,
    rgba(34, 38, 51, 0.78) 55%,
    rgba(18, 22, 33, 0.92) 100%
  );
  border-color: rgba(255, 255, 255, 0.22);
  border-top-color: rgba(255, 255, 255, 0.48);
  border-bottom-color: rgba(255, 255, 255, 0.1);
  transform: translateY(-4px);
  box-shadow:
    0 8px 22px -4px rgba(0, 0, 0, 0.52),
    0 28px 60px -12px rgba(0, 0, 0, 0.85),
    0 0 25px rgba(255, 255, 255, 0.04),
    inset 0 1.5px 1px 0 rgba(255, 255, 255, 0.48),
    inset 1px 0 1px 0 rgba(255, 255, 255, 0.12),
    inset 0 -1px 2px 0 rgba(0, 0, 0, 0.65);
}

/* Soft Blue-Silver Hover Transition on Project Cards (src/index.css#L84-L105) */
.project-card-interactive {
  transition: transform 0.35s cubic-bezier(0.16, 1, 0.3, 1),
              border-color 0.35s cubic-bezier(0.16, 1, 0.3, 1),
              box-shadow 0.35s cubic-bezier(0.16, 1, 0.3, 1);
}

.project-card-interactive:hover {
  transform: translateY(-4px);
  border-color: rgba(59, 130, 246, 0.38) !important;
  border-top-color: rgba(147, 197, 253, 0.65) !important;
  box-shadow:
    0 12px 32px -4px rgba(0, 0, 0, 0.65),
    0 24px 60px -12px rgba(0, 0, 0, 0.85),
    0 0 30px rgba(37, 99, 235, 0.14),
    inset 0 1.5px 1px 0 rgba(255, 255, 255, 0.55),
    inset 0 -1px 2px 0 rgba(0, 0, 0, 0.65) !important;
}

.project-card-interactive:hover .project-tag-pill {
  border-color: rgba(59, 130, 246, 0.35);
  color: #f1f5f9;
}

.glass-panel {
  position: relative;
  background: linear-gradient(
    175deg,
    rgba(255, 255, 255, 0.06) 0%,
    rgba(255, 255, 255, 0.015) 30%,
    rgba(23, 26, 37, 0.68) 60%,
    rgba(14, 17, 26, 0.85) 100%
  );
  backdrop-filter: blur(22px) saturate(150%);
  -webkit-backdrop-filter: blur(22px) saturate(150%);
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-top-color: rgba(255, 255, 255, 0.28);
  border-bottom-color: rgba(255, 255, 255, 0.05);
  box-shadow:
    0 6px 18px -3px rgba(0, 0, 0, 0.45),
    0 20px 45px -8px rgba(0, 0, 0, 0.68),
    inset 0 1px 1px 0 rgba(255, 255, 255, 0.26),
    inset 0 -1px 1.5px 0 rgba(0, 0, 0, 0.5);
}

/* Level 2: Raised Optical Glass (src/index.css#L129-L154) */
.apple-glass-pill,
.glass-surface-2 {
  position: relative;
  background: linear-gradient(
    175deg,
    rgba(255, 255, 255, 0.09) 0%,
    rgba(255, 255, 255, 0.02) 28%,
    rgba(16, 19, 29, 0.88) 60%,
    rgba(10, 12, 20, 0.95) 100%
  );
  backdrop-filter: blur(28px) saturate(180%) contrast(105%);
  -webkit-backdrop-filter: blur(28px) saturate(180%) contrast(105%);
  border: 1px solid rgba(255, 255, 255, 0.15);
  border-top-color: rgba(255, 255, 255, 0.38);
  border-bottom-color: rgba(255, 255, 255, 0.07);
  box-shadow:
    0 4px 12px -2px rgba(0, 0, 0, 0.5),
    0 24px 55px -12px rgba(0, 0, 0, 0.88),
    0 8px 24px -4px rgba(255, 255, 255, 0.03),
    inset 0 1.5px 1px 0 rgba(255, 255, 255, 0.38),
    inset 1px 0 1px 0 rgba(255, 255, 255, 0.1),
    inset -1px 0 1px 0 rgba(0, 0, 0, 0.3),
    inset 0 -1.5px 2px 0 rgba(0, 0, 0, 0.65);
  color: #F5F6FA;
  overflow: visible;
}

/* Level 3: Modals & Dropdowns (src/index.css#L157-L198) */
.optical-modal-card,
.glass-surface-3 {
  position: relative;
  background: linear-gradient(
    170deg,
    rgba(255, 255, 255, 0.095) 0%,
    rgba(255, 255, 255, 0.02) 22%,
    rgba(16, 19, 29, 0.94) 55%,
    rgba(8, 10, 18, 0.98) 100%
  );
  backdrop-filter: blur(32px) saturate(180%) contrast(105%);
  -webkit-backdrop-filter: blur(32px) saturate(180%) contrast(105%);
  border: 1px solid rgba(255, 255, 255, 0.18);
  border-top-color: rgba(255, 255, 255, 0.44);
  border-bottom-color: rgba(255, 255, 255, 0.07);
  box-shadow:
    0 12px 30px -4px rgba(0, 0, 0, 0.7),
    0 36px 90px -15px rgba(0, 0, 0, 0.95),
    inset 0 1.5px 1px 0 rgba(255, 255, 255, 0.42),
    inset 1px 0 1px 0 rgba(255, 255, 255, 0.1),
    inset -1px 0 1px 0 rgba(0, 0, 0, 0.4),
    inset 0 -2px 3px 0 rgba(0, 0, 0, 0.75);
}

.optical-dropdown {
  background: linear-gradient(
    170deg,
    rgba(255, 255, 255, 0.1) 0%,
    rgba(255, 255, 255, 0.02) 25%,
    rgba(16, 19, 29, 0.95) 60%,
    rgba(10, 12, 20, 0.98) 100%
  );
  backdrop-filter: blur(28px) saturate(180%);
  -webkit-backdrop-filter: blur(28px) saturate(180%);
  border: 1px solid rgba(255, 255, 255, 0.18);
  border-top-color: rgba(255, 255, 255, 0.4);
  border-bottom-color: rgba(255, 255, 255, 0.08);
  box-shadow:
    0 16px 45px -8px rgba(0, 0, 0, 0.85),
    inset 0 1.5px 1px 0 rgba(255, 255, 255, 0.38),
    inset 0 -1.5px 2px 0 rgba(0, 0, 0, 0.6);
}
```

### Nested Glass, Inputs, Active Pill & Optical Sub-Layers
```css
/* Nested Glass Child — omits backdrop-filter (src/index.css#L201-L232) */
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

.glass-nested-child:hover {
  background: linear-gradient(
    165deg,
    rgba(255, 255, 255, 0.09) 0%,
    rgba(255, 255, 255, 0.025) 35%,
    rgba(34, 38, 51, 0.65) 100%
  );
  border-color: rgba(255, 255, 255, 0.2);
  border-top-color: rgba(255, 255, 255, 0.42);
  box-shadow:
    0 6px 16px -2px rgba(0, 0, 0, 0.45),
    inset 0 1px 1px 0 rgba(255, 255, 255, 0.38),
    inset 0 -1px 1px 0 rgba(0, 0, 0, 0.45);
}

/* Active Segment Indicator (#2563EB refraction) (src/index.css#L260-L274) */
.optical-active-pill {
  background: linear-gradient(
    180deg,
    rgba(37, 99, 235, 0.28) 0%,
    rgba(37, 99, 235, 0.12) 50%,
    rgba(255, 255, 255, 0.04) 100%
  );
  border: 1px solid rgba(59, 130, 246, 0.45);
  border-top-color: rgba(147, 197, 253, 0.65);
  border-bottom-color: rgba(37, 99, 235, 0.25);
  box-shadow:
    0 2px 12px -1px rgba(37, 99, 235, 0.35),
    inset 0 1px 1px 0 rgba(255, 255, 255, 0.6),
    inset 0 -1px 1px 0 rgba(0, 0, 0, 0.3);
}

/* Specular Glare Sheen Overlay (src/index.css#L285-L309) */
.apple-specular-glare,
.optical-specular-sheen {
  pointer-events: none;
  position: absolute;
  inset: 0;
  border-radius: inherit;
  background: linear-gradient(
    140deg,
    rgba(255, 255, 255, 0.12) 0%,
    rgba(255, 255, 255, 0.038) 24%,
    rgba(255, 255, 255, 0.008) 45%,
    transparent 70%
  );
  mask-image: linear-gradient(180deg, rgba(0, 0, 0, 1) 0%, rgba(0, 0, 0, 0.6) 35%, rgba(0, 0, 0, 0) 80%);
  -webkit-mask-image: linear-gradient(180deg, rgba(0, 0, 0, 1) 0%, rgba(0, 0, 0, 0.6) 35%, rgba(0, 0, 0, 0) 80%);
  opacity: 0.72;
  transition: opacity 0.35s ease;
}

.apple-glass-pill:hover > .apple-specular-glare,
.glass-card:hover > .apple-specular-glare,
.apple-glass-btn:hover > .apple-specular-glare,
.optical-modal-card:hover > .apple-specular-glare {
  opacity: 0.95;
}

/* 1px Masked Rim Dispersion Edge (src/index.css#L312-L337) */
.apple-glass-edge,
.optical-glass-edge {
  position: relative;
}
.apple-glass-edge::after,
.optical-glass-edge::after {
  content: '';
  position: absolute;
  inset: 0;
  border-radius: inherit;
  padding: 1px;
  background: linear-gradient(
    140deg,
    rgba(255, 255, 255, 0.48) 0%,
    rgba(255, 255, 255, 0.22) 20%,
    rgba(198, 203, 214, 0.12) 42%,
    rgba(116, 123, 139, 0.04) 70%,
    rgba(255, 255, 255, 0.26) 100%
  );
  -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  -webkit-mask-composite: xor;
  mask-composite: exclude;
  pointer-events: none;
  opacity: 0.88;
}

/* Ambient Optical Refraction Halo Bed (src/index.css#L412-L424) */
.optical-refraction-bed {
  position: absolute;
  inset: -10px;
  background: radial-gradient(
    circle at 30% 40%,
    rgba(255, 255, 255, 0.05),
    rgba(198, 203, 214, 0.02) 40%,
    transparent 70%
  );
  filter: blur(30px);
  pointer-events: none;
  z-index: 0;
}
```

### Standard Glass Composition Pattern in JSX
Almost every Level 1, 2, or 3 container composes the material class, `.apple-glass-edge`, `overflow-hidden`, and the `.apple-specular-glare` child overlay:
```jsx
<div className="relative rounded-3xl glass-card apple-glass-edge p-6 overflow-hidden">
  <div className="apple-specular-glare" />
  <div className="relative z-10">{/* Foreground content */}</div>
</div>
```
*Note*: Because `.apple-glass-pill` defines `overflow: visible` (`src/index.css#L153`), components using `.apple-glass-pill` alongside `.apple-specular-glare` (`Navbar.jsx#L116`, `Leadership.jsx#L165`, `ThemeSelector.jsx#L14`, `SelectedImpact.jsx#L81`, `Contact.jsx#L68`, `Footer.jsx#L13`) explicitly add Tailwind `overflow-hidden` so the specular gradient respects rounded corners. (If using WebGL `@ybouane/liquidglass` drop-shadow bleed outside the box, `overflow: visible` is required per the library's limitations.)

### Ad-Hoc Inline Backdrop Blur Patterns
Outside the named CSS classes, components use Tailwind backdrop utilities directly:
- **Modal Scrims**: `bg-black/85 backdrop-blur-md` (`ProjectModal.jsx#L40`), `bg-black/80 backdrop-blur-xl` (`LivePreviewModal.jsx#L55`), `bg-black/80 backdrop-blur-sm` (`CommandPalette.jsx#L194`), `bg-black/80 backdrop-blur-2xl` (`PlayZoneModal.jsx#L136`), `bg-black/90 backdrop-blur-2xl` (`InCampusReelsModal.jsx#L48`), `bg-black/40 backdrop-blur-[2px]` (`InBuzzPage.jsx#L350`).
- **Mobile Stacked Cards**: `rounded-3xl bg-[#0D101A] border border-white/20 backdrop-blur-2xl` (`Projects.jsx#L64`, `Leadership.jsx#L480`, `ArchitectureVisualizer.jsx#L57`, `MobileTechStackDeck.jsx#L35`).
- **Subtle Micro-Blur**: `CustomCursor.jsx#L168` (`backdrop-blur-[2px]`), `SkillOrbit.jsx#L124` (`backdrop-blur-md`), `InCampusReelCard.jsx#L233,254` (`backdrop-blur-md`).

---

## 4. WebGL `@ybouane/liquidglass` Architecture & Configuration

### Wrapper Components
- **`src/components/liquidglass/LiquidGlassContainer.jsx`**:
  1. Verifies WebGL support (`canvas.getContext('webgl') || canvas.getContext('experimental-webgl')`) and `window.matchMedia('(prefers-reduced-motion: reduce)').matches`.
  2. Sets container class `liquidglass-active` or `liquidglass-fallback`.
  3. After a `60ms` layout settle timeout, queries `[data-glass="true"]` elements and calls `await LiquidGlass.init({ root: currentRoot, glassElements, defaults: defaultConfig })`.
  4. Calls `instance.destroy()` on unmount to clean up WebGL contexts and injected canvases.
- **`src/components/liquidglass/LiquidGlassElement.jsx`**:
  - Renders `<Component data-glass="true" data-config={configString} className="liquid-glass-element ..." style={{ position: 'relative', ...style }} />`.

### Verified `defaultConfig` (`LiquidGlassContainer.jsx#L29-L41`)
```js
defaultConfig = {
  blurAmount: 0.18,
  refraction: 0.55,
  chromAberration: 0.05,
  edgeHighlight: 0.2,
  specular: 0.15,
  fresnel: 1.1,
  cornerRadius: 32,
  zRadius: 20,
  shadowOpacity: 0.25,
  shadowSpread: 18,
  shadowOffsetY: 4,
}
```

### Verified Per-Element Config (`src/sections/Leadership.jsx#L157-L164, #L269-L276`)
```js
config={{
  blurAmount: 0.14,
  refraction: isHovered ? 0.55 : 0.4,
  edgeHighlight: isHovered ? 0.4 : 0.2,
  specular: isHovered ? 0.3 : 0.15,
  cornerRadius: 20,
  zRadius: 16,
}}
```

### Critical WebGL Blend Override (`src/index.css#L276-L282`)
Without this override, the WebGL canvas can create an opaque white wash over dark themes:
```css
/* Ensure WebGL LiquidGlass canvas blends as pure light refraction, avoiding white wash */
.liquid-glass-element > canvas {
  pointer-events: none !important;
  border-radius: inherit !important;
  mix-blend-mode: screen !important;
  opacity: 0.28 !important;
}
```

### Structural Constraints Verified in Source & Package
1. **Direct Children Rule (`@ybouane/liquidglass/README.md#L76,208`)**: Glass elements (`[data-glass="true"]`) must be **direct children** of `root` (`LiquidGlassContainer`) when `LiquidGlass.init` runs, and the root itself is never captured into the refraction texture.
2. **Actual Runtime Usage in Source**: `Leadership.jsx` mounts `<LiquidGlassElement>` without a parent `<LiquidGlassContainer>`, while `Navbar.jsx` and `Projects.jsx` import the components without rendering them. Thus, in the shipped runtime, CSS optical glass classes render the visual surface directly, and `<LiquidGlassContainer>` provides the drop-in WebGL shader enhancement layer when mounted around direct-child `<LiquidGlassElement>` nodes.
3. **Avoid `:first-child` CSS Rules**: `@ybouane/liquidglass` injects its `<canvas>` as the **first child** of each glass element.
