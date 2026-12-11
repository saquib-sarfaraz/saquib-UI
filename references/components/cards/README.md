# Cards & Surface Hierarchy Reference

Complete specification of the 3-level Liquid Glass optical surface stack, nested child containers, specular glare layers, prismatic borders, and domain cards across `saquib-sarfaraz-1`.

**Visual References**
- Project & Flagship Liquid Glass cards: [desktop-projects-cards.png](../../screenshots/desktop-projects-cards.png)
- Hover state & border tint transition: [card-hover-and-buttons.png](../../interactions/card-hover-and-buttons.png)
- Project case study modal card: [project-detail-modal.png](../../interactions/project-detail-modal.png)
- Skills & Architecture panels: [desktop-skills-architecture.png](../../screenshots/desktop-skills-architecture.png)

---

## 1. The 3-Level Liquid Glass Surface Stack

Every glass container in the system follows an explicit optical elevation tier defined in `src/index.css`:

```
┌──────────────────────────────────────────────────────────────────────┐
│ Outer Surface Shell (.glass-card | .apple-glass-pill | .optical-modal-card)
│  ├─ Backdrop blur + saturate (+ contrast on Levels 2 & 3)            │
│  ├─ Directional top-lit border (bright top, translucent sides, dark bottom)
│  ├─ Multi-stop inset highlights & deep exterior ambient drop shadows │
│  ├─ [Optional] WebGL Refraction Canvas (.liquid-glass-element > canvas)
│  ├─ Overlay 1: <div className="apple-specular-glare" /> (inset: 0)   │
│  ├─ Overlay 2: ::after via .apple-glass-edge (1px XOR-masked rim)    │
│  └─ Content Slot: relative z-10 (prevents glare/edge occlusion)      │
│      └─ Nested Sub-cards: .glass-nested-child (blur-free inset slab) │
└──────────────────────────────────────────────────────────────────────┘
```

### Exact Optical Layer Tokens (`src/index.css`)

| Level & Class | Background Gradient | Backdrop Filter | Border & Rim Colors | Box Shadow Stack | Source |
| --- | --- | --- | --- | --- | --- |
| **Level 1: `.glass-card`** (Base Cards) | `linear-gradient(175deg, rgba(255,255,255,0.065) 0%, rgba(255,255,255,0.015) 25%, rgba(23,26,37,0.72) 55%, rgba(12,15,23,0.88) 100%)` | `blur(24px) saturate(160%)` | `1px solid rgba(255,255,255,0.13)`, top `rgba(255,255,255,0.32)`, bottom `rgba(255,255,255,0.06)` | `0 4px 14px -2px rgba(0,0,0,0.45), 0 20px 48px -10px rgba(0,0,0,0.78), inset 0 1px 1px 0 rgba(255,255,255,0.32), inset 1px 0 1px 0 rgba(255,255,255,0.08), inset 0 -1px 1.5px 0 rgba(0,0,0,0.55)` | `src/index.css:39-60` |
| **Level 1 Alt: `.glass-panel`** (Large Panels) | `linear-gradient(175deg, rgba(255,255,255,0.06) 0%, rgba(255,255,255,0.015) 30%, rgba(23,26,37,0.68) 60%, rgba(14,17,26,0.85) 100%)` | `blur(22px) saturate(150%)` | `1px solid rgba(255,255,255,0.12)`, top `rgba(255,255,255,0.28)`, bottom `rgba(255,255,255,0.05)` | `0 6px 18px -3px rgba(0,0,0,0.45), 0 20px 45px -8px rgba(0,0,0,0.68), inset 0 1px 1px 0 rgba(255,255,255,0.26), inset 0 -1px 1.5px 0 rgba(0,0,0,0.5)` | `src/index.css:107-126` |
| **Level 2: `.apple-glass-pill` / `.glass-surface-2`** (Raised Cards, Navbars, Banners) | `linear-gradient(175deg, rgba(255,255,255,0.09) 0%, rgba(255,255,255,0.02) 28%, rgba(16,19,29,0.88) 60%, rgba(10,12,20,0.95) 100%)` | `blur(28px) saturate(180%) contrast(105%)` | `1px solid rgba(255,255,255,0.15)`, top `rgba(255,255,255,0.38)`, bottom `rgba(255,255,255,0.07)` | `0 4px 12px -2px rgba(0,0,0,0.5), 0 24px 55px -12px rgba(0,0,0,0.88), 0 8px 24px -4px rgba(255,255,255,0.03), inset 0 1.5px 1px 0 rgba(255,255,255,0.38), inset 1px 0 1px 0 rgba(255,255,255,0.1), inset -1px 0 1px 0 rgba(0,0,0,0.3), inset 0 -1.5px 2px 0 rgba(0,0,0,0.65)` | `src/index.css:129-154` |
| **Level 3: `.optical-modal-card` / `.glass-surface-3`** (Modals) | `linear-gradient(170deg, rgba(255,255,255,0.095) 0%, rgba(255,255,255,0.02) 22%, rgba(16,19,29,0.94) 55%, rgba(8,10,18,0.98) 100%)` | `blur(32px) saturate(180%) contrast(105%)` | `1px solid rgba(255,255,255,0.18)`, top `rgba(255,255,255,0.44)`, bottom `rgba(255,255,255,0.07)` | `0 12px 30px -4px rgba(0,0,0,0.7), 0 36px 90px -15px rgba(0,0,0,0.95), inset 0 1.5px 1px 0 rgba(255,255,255,0.42), inset 1px 0 1px 0 rgba(255,255,255,0.1), inset -1px 0 1px 0 rgba(0,0,0,0.4), inset 0 -2px 3px 0 rgba(0,0,0,0.75)` | `src/index.css:157-179` |
| **Nested Child: `.glass-nested-child`** (Inner Cards & Badges) | `linear-gradient(165deg, rgba(255,255,255,0.065) 0%, rgba(255,255,255,0.018) 35%, rgba(23,26,37,0.55) 100%)` | None (prevents muddy nested blur accumulation) | `1px solid rgba(255,255,255,0.12)`, top `rgba(255,255,255,0.28)`, bottom `rgba(255,255,255,0.06)` | `0 4px 12px -2px rgba(0,0,0,0.35), inset 0 1px 0 0 rgba(255,255,255,0.26), inset 0 -1px 1px 0 rgba(0,0,0,0.38)` | `src/index.css:201-217` |

### Specular Glare & Prismatic Rim Edge Layers

- **`.apple-specular-glare` / `.optical-specular-sheen` (`src/index.css:285-309`)**:
  - `position: absolute; inset: 0; border-radius: inherit; pointer-events: none;`
  - Gradient: `linear-gradient(140deg, rgba(255, 255, 255, 0.12) 0%, rgba(255, 255, 255, 0.038) 24%, rgba(255, 255, 255, 0.008) 45%, transparent 70%)`
  - Alpha Mask: `linear-gradient(180deg, rgba(0,0,0,1) 0%, rgba(0,0,0,0.6) 35%, rgba(0,0,0,0) 80%)`
  - Opacity: `0.72` default -> `0.95` on parent `:hover` (`transition: opacity 0.35s ease`)
- **`.apple-glass-edge` / `.optical-glass-edge` (`src/index.css:312-337`)**:
  - `::after` pseudo-element, `inset: 0; border-radius: inherit; padding: 1px; pointer-events: none; opacity: 0.88;`
  - Gradient: `linear-gradient(140deg, rgba(255,255,255,0.48) 0%, rgba(255,255,255,0.22) 20%, rgba(198,203,214,0.12) 42%, rgba(116,123,139,0.04) 70%, rgba(255,255,255,0.26) 100%)`
  - Composite Mask: `mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0); mask-composite: exclude; -webkit-mask-composite: xor;`

---

## 2. Hover Modifiers & Interactive Card Transitions

### Standard Glass Lift (`.glass-card-hover`, `src/index.css:62-81`)
- **Transform**: `translateY(-4px)` (`transition: all 0.4s cubic-bezier(0.16, 1, 0.3, 1)`)
- **Background**: Shifts top stop to `rgba(255,255,255,0.095)`, bottom stops to `rgba(34,38,51,0.78)` -> `rgba(18,22,33,0.92)`
- **Border**: `rgba(255,255,255,0.22)`, top `rgba(255,255,255,0.48)`, bottom `rgba(255,255,255,0.1)`
- **Shadow**: `0 8px 22px -4px rgba(0,0,0,0.52), 0 28px 60px -12px rgba(0,0,0,0.85), 0 0 25px rgba(255,255,255,0.04)` + boosted top inset highlight `0.48`

### Project Card Blue-Silver Refraction (`.project-card-interactive`, `src/index.css:84-105`)
- **Transition**: `transform`, `border-color`, `box-shadow` at `0.35s cubic-bezier(0.16, 1, 0.3, 1)`
- **Hover**:
  - `transform: translateY(-4px)`
  - `border-color: rgba(59, 130, 246, 0.38) !important`
  - `border-top-color: rgba(147, 197, 253, 0.65) !important`
  - `box-shadow: 0 12px 32px -4px rgba(0,0,0,0.65), 0 24px 60px -12px rgba(0,0,0,0.85), 0 0 30px rgba(37,99,235,0.14), inset 0 1.5px 1px 0 rgba(255,255,255,0.55), inset 0 -1px 2px 0 rgba(0,0,0,0.65) !important`
  - Nested `.project-tag-pill`: `border-color: rgba(59,130,246,0.35); color: #f1f5f9`

---

## 3. Card Catalog & Verified Dimensions

### A. Flagship Project Showcase Card (`src/sections/Projects.jsx:195-336`)
- **Anatomy**: Outer `glass-card apple-glass-edge project-card-interactive` -> `.apple-specular-glare` -> Top Header Row (`border-b border-white/10 pb-6`) with Eyebrow + Status Pill + Title + Action Cluster -> 2-Column Case Study Grid (`grid md:grid-cols-2 gap-8`).
- **Dimensions & Radius**: `p-6 md:p-10`, `rounded-3xl` (`24px`), `space-y-8`, `shadow-[0_20px_60px_rgba(0,0,0,0.85)]`.
- **Typography**: Eyebrow `[11px] font-mono font-extrabold uppercase tracking-widest`; Title `text-3xl sm:text-4xl font-extrabold text-white`; Subtitle `text-sm font-mono text-slate-300`; Body `text-sm` / `text-xs`.
- **States**: Hover (`whileHover={{ y: -4 }}` + `.project-card-interactive:hover`); `data-cursor-label="FLAGSHIP"`; Active/Focus/Disabled: `UNKNOWN` on card container; Mobile: replaced below `md` (`768px`) by `MobilePortfolioStack`.

### B. Ecosystem & Learning Project Cards (`src/sections/Projects.jsx:345-500`)
- **Ecosystem Grid Card**: `p-7 rounded-2xl glass-card glass-card-hover apple-glass-edge project-card-interactive flex flex-col justify-between space-y-6`. Contains category badge (`glass-nested-child`), status badge (`bg-emerald-950/40 border-emerald-500/30 text-emerald-400` when live), `text-xl font-extrabold`, `text-xs` overview, tech tags (`.glass-nested-child.project-tag-pill`), and bottom footer (`border-t border-white/10 pt-4`) with `Case Study →` + `[Preview] [Live] [GitHub]`.
- **Learning Exercise Card**: `p-4 rounded-xl glass-card glass-card-hover apple-glass-edge project-card-interactive flex items-center justify-between gap-4 font-mono text-xs`.
- **Reusable `ProjectCard.jsx` (`src/components/ProjectCard.jsx:5-188`)**: Supports `variant="detailed" | "compact"` and `header.type="gradient" | "image"` with 3D pointer tilt (`rotateX: y * -10`, `rotateY: x * 10`, `scale: 1.02`, spring `stiffness: 300, damping: 20`).

### C. Impact Metric Card (`src/sections/SelectedImpact.jsx:71-102`)
- **Grid**: `grid-cols-2 lg:grid-cols-4 gap-3`
- **Shell**: `p-4 sm:p-6 rounded-2xl sm:rounded-3xl apple-glass-pill apple-glass-edge hover:border-[#2563EB]/40 shadow-xl backdrop-blur-2xl`
- **Typography**: Animated metric `text-2xl sm:text-4xl font-extrabold text-[#3B82F6] font-mono` (hover `#60A5FA` + `TrendingUp` icon reveal); Label `text-xs font-bold text-slate-200 font-mono`; Description `text-[11px] sm:text-xs text-slate-400 line-clamp-2`; Category footer `text-[9px] sm:text-[10px] font-mono uppercase tracking-wider border-t border-[#222633]`.
- **States**: Hover `whileHover={{ y: -6, scale: 1.02 }}` + `data-cursor-label="METRIC"`; Active/Focus/Disabled: `UNKNOWN`.

### D. Experience Timeline Card (`src/sections/Experience.jsx:92-225`)
- **Shell**: `p-5 sm:p-7 md:p-8 rounded-2xl sm:rounded-3xl apple-glass-pill backdrop-blur-2xl cursor-pointer`
- **Pinned Variant**: `border border-[#2563EB]/45 shadow-[0_16px_48px_rgba(37,99,235,0.14)]` plus top pulsing beam `h-1 bg-gradient-to-r from-transparent via-[#3B82F6] to-transparent animate-pulse`.
- **Expandable Drawer**: Click toggles `expandedId`, animating summary, impact bullets (`CheckCircle2`), and tech stack chips (`bg-[#171A25] border-[#414655]`).
- **Hover**: Non-pinned cards apply `hover:border-white/40 hover:shadow-[0_12px_36px_rgba(0,0,0,0.6)]`. Active/Focus/Disabled: `UNKNOWN`.

### E. Leadership WebGL Card (`src/sections/Leadership.jsx:155-327`)
- **Anatomy**: Wrapped in `<LiquidGlassElement as="div" config={{ blurAmount: 0.14, refraction: 0.4 -> 0.55, edgeHighlight: 0.2 -> 0.4, specular: 0.15 -> 0.3, cornerRadius: 20, zRadius: 16 }}>` with `.apple-glass-pill` + `.apple-specular-glare`.
- **Dimensions**: `w-full p-5 rounded-2xl` inside `h-[260px]` above/below timeline slots.
- **Hover**: `scale-[1.02] border-white/40 bg-[#121624]/90 shadow-[0_16px_36px_rgba(0,0,0,0.85),0_0_20px_rgba(255,255,255,0.08)]`, and date pill inverts to `bg-white text-black border-white`.

### F. Skill Card & Tooltip (`src/components/TechTooltip.jsx:55-134`)
- **Badge Card**: `p-2.5 sm:p-3.5 rounded-xl glass-card glass-card-hover apple-glass-edge hover:border-[#2563EB]/40 hover:shadow-[0_8px_24px_rgba(37,99,235,0.14)]`. Contains `w-7 h-7 sm:w-9 sm:h-9 rounded-xl bg-[#171A25]` brand icon vessel + name (`text-xs sm:text-sm font-bold`) + experience (`text-[10px] sm:text-[11px] font-mono text-slate-400`) + app count pill.
- **Hover / Tap**: `whileHover={{ y: -3 }}`; spawns floating `.optical-dropdown.apple-glass-edge` tooltip (`w-60 sm:w-64 p-3.5 rounded-xl`).

### G. IDE Spotlight Card (`src/sections/WorkspaceSection.jsx:100-244`)
- **Shell**: `rounded-xl sm:rounded-2xl apple-glass-pill apple-glass-edge shadow-[0_25px_65px_rgba(0,0,0,0.85)] backdrop-blur-2xl p-3 sm:p-4 font-mono text-xs`.
- **Interactive Tilt**: Pointer parallax `rotateY: (clientX/w - 0.5)*5`, `rotateX: (clientY/h - 0.5)*-5` (`stiffness: 90, damping: 22`).
- **Inner Code Well**: `.glass-nested-child rounded-lg p-2.5 sm:p-3` with line-number gutter (`border-r border-[#222633]`).

### H. Arcade Game Card (`src/components/PlayZoneModal.jsx:267-336`)
- **Shell**: `p-6 rounded-3xl glass-card glass-card-hover apple-glass-edge`, `whileHover={{ y: -4, scale: 1.01 }}`, `whileTap={{ scale: 0.98 }}`.

### I. Dark Matte Non-Glass Cards (`ArchitectureVisualizer.jsx`, `SocialProof.jsx`, `AIMessage.jsx`)
Not every card uses translucent `backdrop-filter`:
- **Architecture Node Card (`ArchitectureVisualizer.jsx:117-150`)**: `p-4 rounded-2xl border`, selected `bg-[#171A25] border-[#2563EB]/70 shadow-lg shadow-[#2563EB]/15`, default `bg-[#10131D] border-[#222633] hover:border-[#414655]`.
- **Social Proof Card (`SocialProof.jsx:44-66`)**: `p-4 sm:p-5 rounded-2xl bg-[#10131D] border border-[#222633] hover:border-[#414655]`.
- **AI Message Bubble (`AIMessage.jsx:109-123`)**: `max-w-[85%] sm:max-w-[75%] rounded-3xl p-4 sm:p-5 shadow-xl backdrop-blur-2xl border`; User bubble `bg-[#222633] border-[#747B8B] text-[#F5F6FA] rounded-tr-none`; Assistant bubble `bg-[#171A25]/90 border-[#414655] text-[#C6CBD6] rounded-tl-none`.

---

## 4. Source File Index
- `src/index.css` (`L39-L232`, `L276-L337`)
- `src/components/liquidglass/LiquidGlassContainer.jsx`, `src/components/liquidglass/LiquidGlassElement.jsx`
- `src/components/ProjectCard.jsx`
- `src/sections/Projects.jsx`
- `src/sections/SelectedImpact.jsx`
- `src/sections/Experience.jsx`
- `src/sections/Leadership.jsx`
- `src/sections/CurrentlyBuilding.jsx`
- `src/sections/AboutMe.jsx`
- `src/sections/WorkspaceSection.jsx`
- `src/sections/SocialProof.jsx`
- `src/components/TechTooltip.jsx`
- `src/components/RecruiterDashboard.jsx`
- `src/components/PlayZoneModal.jsx`
- `src/components/ArchitectureVisualizer.jsx`
- `src/ai/components/AIMessage.jsx`
