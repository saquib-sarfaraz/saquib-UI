# Buttons Component Reference

Catalog of every interactive button, action pill, segmented control, icon trigger, and CTA pattern in the `saquib-sarfaraz-1` Liquid Glass design system.

**Visual References**
- Primary hover & button surface treatment: [card-hover-and-buttons.png](../../interactions/card-hover-and-buttons.png)
- Navbar action cluster: [desktop-navbar.png](../../screenshots/desktop-navbar.png)
- Hero CTA hierarchy: [desktop-hero.png](../../screenshots/desktop-hero.png)

---

## 1. Button Material Taxonomy

| Variant | Core Class / Styling | Role in Hierarchy | Source Reference |
| --- | --- | --- | --- |
| **Optical Liquid Glass Button** | `.apple-glass-btn` / `.optical-glass-btn` | Secondary actions, toolbars, modal controls, preview triggers | `src/index.css` (`L340-L409`) |
| **High-Contrast Solid Light CTA** | `.apple-glass-btn !bg-white/95 !text-black` (or `bg-white text-black`) | Primary conversion actions (Hero CTA, Resume, Send Email, Submit) | `src/sections/Hero.jsx` (`L204-L211`), `src/components/Navbar.jsx` (`L196-L204`), `src/sections/Contact.jsx` (`L141-L165`) |
| **Refractive Cobalt Action CTA** | `!bg-[#2563EB] hover:!bg-[#1D4ED8]` | Live deployment launch & active filter selection | `src/sections/Projects.jsx` (`L247-L256`, `L421-L430`), `src/components/ProjectModal.jsx` (`L190-L199`), `src/components/SkillOrbit.jsx` (`L50-L54`) |
| **Nested Glass Action Row** | `.glass-nested-child` | Full-width drawer actions & stacked menu rows | `src/components/Navbar.jsx` (`L270-L315`), `src/index.css` (`L201-L232`) |
| **Segmented Pill Toggle** | `.apple-glass-pill` + `.optical-active-pill` | Navigation active pill, ThemeSelector, SkillOrbit view mode | `src/components/Navbar.jsx` (`L160-L178`), `src/components/ThemeSelector.jsx` (`L14-L42`), `src/components/SkillOrbit.jsx` (`L62-L86`) |
| **Circular Icon Button** | `p-2` / `w-8 h-8` / `w-11 h-11` + `rounded-full` | Close triggers, pagination arrows, GitHub icon links, Reel rail controls | `src/components/ProjectModal.jsx` (`L56-L62`), `src/sections/Leadership.jsx` (`L366-L383`), `src/components/incampus/InCampusReelCard.jsx` (`L229-L353`) |

---

## 2. Core Optical Liquid Glass Button (`.apple-glass-btn` / `.optical-glass-btn`)

### Original Appearance & Anatomy
The base button is rendered as a polished translucent glass slab layered over dark obsidian/graphite backgrounds. When combined with `.apple-specular-glare` (primarily inside cards/pills, or as an optional child overlay inside hero/pill shells) and `.apple-glass-edge`, it forms a multi-layer optical surface:

```
┌─────────────────────────────────────────────────────┐
│ Outer Shell: .apple-glass-btn                       │
│  ├─ Backdrop: blur(20px) saturate(160%)             │
│  ├─ Top Rim Border: rgba(255, 255, 255, 0.42)       │
│  ├─ Inner Specular Rim: inset 0 1px 0 white 0.38    │
│  └─ Content Slot: icon (14-16px) + label (z-10)     │
└─────────────────────────────────────────────────────┘
```

### Exact Verified Visual Specifications (`src/index.css:340-409`)

| Property | Exact Token / Value |
| --- | --- |
| **Background (Default)** | `linear-gradient(180deg, rgba(255, 255, 255, 0.11) 0%, rgba(255, 255, 255, 0.035) 45%, rgba(255, 255, 255, 0.015) 100%)` |
| **Backdrop Filter** | `blur(20px) saturate(160%)` (prefixed `-webkit-backdrop-filter` included) |
| **Border** | `1px solid rgba(255, 255, 255, 0.18)`; top `rgba(255, 255, 255, 0.42)`; bottom `rgba(255, 255, 255, 0.08)` |
| **Box Shadow (Default)** | `0 4px 14px -2px rgba(0, 0, 0, 0.48), inset 0 1px 0 0 rgba(255, 255, 255, 0.38), inset 1px 0 1px 0 rgba(255, 255, 255, 0.08), inset 0 -1px 1px 0 rgba(0, 0, 0, 0.45)` |
| **Text Color & Shadow** | `#F5F6FA`, `text-shadow: 0 1px 2px rgba(0, 0, 0, 0.5)` |
| **Overflow & Transition** | `overflow: hidden`, `transition: all 0.22s cubic-bezier(0.16, 1, 0.3, 1)` |
| **Border Radius** | Applied via Tailwind: `rounded-full` (`9999px`) for CTAs/nav pills/icon triggers, `rounded-xl` (`12px`) for form/card buttons, `rounded-lg` (`8px`) for compact close buttons |
| **Typography** | `font-mono` (or `font-sans` in Hero), `text-xs` (`12px`) to `text-sm` (`14px`), `font-bold` (`700`) or `font-semibold` (`600`), compact `[10px]`/`[11px]` in dense toolbars |

### Interactive States

| State | Verified CSS / Tailwind Behavior |
| --- | --- |
| **Hover** | `background: linear-gradient(180deg, rgba(255,255,255,0.17) 0%, rgba(255,255,255,0.065) 45%, rgba(255,255,255,0.025) 100%)`; `border-color: rgba(255,255,255,0.32)`; `border-top-color: rgba(255,255,255,0.6)`; `border-bottom-color: rgba(255,255,255,0.14)`; `transform: translateY(-1.5px)`; outer shadow `0 8px 24px -4px rgba(0,0,0,0.6), 0 0 14px rgba(255,255,255,0.06)`, inner top rim `rgba(255,255,255,0.58)`. Also increases direct child `.apple-specular-glare` opacity from `0.72` to `0.95`. |
| **Active** | `transform: translateY(0.5px) scale(0.985)`; depressed inner top shadow `inset 0 2px 4px 0 rgba(0,0,0,0.55)`, reduced outer drop shadow `0 2px 6px -1px rgba(0,0,0,0.5)`. |
| **Focus (`:focus-visible`)** | `outline: none`; crisp ring `0 0 0 1.5px rgba(255,255,255,0.7), 0 4px 14px -2px rgba(0,0,0,0.48), inset 0 1px 0 0 rgba(255,255,255,0.45)`. Many JSX buttons also layer `focus-visible:ring-2 focus-visible:ring-white`. |
| **Disabled** | `opacity: 0.35; cursor: not-allowed; transform: none; box-shadow: inset 0 1px 0 0 rgba(255,255,255,0.15)`. In `Leadership.jsx` mobile prev/next controls, overridden via `disabled:opacity-20`. In `Contact.jsx`, `disabled:opacity-50`. |
| **Mobile** | Desktop `CustomCursor` magnetic pointer pull (`translate3d(deltaX, deltaY, 0)` at `0.12` damping) is disabled on coarse/touch pointers (`src/components/CustomCursor.jsx:24-30`). Mobile drawer buttons enforce `min-h-[44px]` (`Navbar.jsx:276-331`) or `min-h-[40px]` (`Navbar.jsx:355-377`) for touch targets. |

---

## 3. Primary Solid Light CTA (`!bg-white/95 !text-black` / `bg-white text-black`)

### Original Appearance & Anatomy
Used when a single high-priority conversion action needs immediate visual separation from translucent glass siblings (e.g., Hero `"View Projects"`, Navbar `"Resume"`, Contact `"Send Direct Message"`, PlayZone `"Play"`, LivePreview `"Live Demo"`).

### Exact Verified Specifications

| Instance | Dimensions & Padding | Surface & Typography | Shadow & States | Source |
| --- | --- | --- | --- | --- |
| **Hero Primary CTA** | `px-8 py-3.5 rounded-full` | `apple-glass-btn !bg-white/95 !text-black font-extrabold text-xs sm:text-sm` + `w-4 h-4` icon | `shadow-[0_4px_30px_rgba(255,255,255,0.3)]`; hover `hover:!bg-white hover:-translate-y-0.5 hover:scale-[1.02]` | `src/sections/Hero.jsx:204-211` |
| **Navbar Resume CTA** | `px-3.5 sm:px-4 py-1.5 rounded-full` (`hidden sm:flex`) | `apple-glass-btn !bg-white/95 !text-black font-extrabold text-xs` + `w-3.5 h-3.5` icon | `shadow-[0_4px_16px_rgba(255,255,255,0.25)]`; hover `hover:!bg-white hover:scale-[1.02]`; active `active:scale-[0.98]` | `src/components/Navbar.jsx:196-204` |
| **Contact Submit CTA** | `w-full py-3.5 rounded-xl` | `apple-glass-btn !bg-white/95 !text-black font-extrabold text-xs font-mono` | `shadow-lg`; Framer `whileHover={{ scale: 1.02, y: -2 }}`, `whileTap={{ scale: 0.96 }}` (`stiffness: 400, damping: 18`); disabled `disabled:opacity-50` | `src/sections/Contact.jsx:141-165` |
| **AI Search Submit** | `p-2.5 rounded-xl` (`absolute right-2.5`) | `bg-white text-black font-bold` | Hover `hover:bg-[#C6CBD6]`; disabled `disabled:opacity-40 disabled:bg-[#222633] disabled:text-[#747B8B]` | `src/ai/pages/AIPage.jsx:328-334` |
| **Mobile Drawer Resume** | `flex-1 min-h-[40px] px-2 rounded-xl` | `apple-glass-btn !bg-white/95 !text-black font-extrabold text-[11px] font-mono` | Hover `hover:!bg-white`; `shadow-sm` | `src/components/Navbar.jsx:372-382` |

---

## 4. Refractive Cobalt Accent CTA (`#2563EB`)

Used exclusively for live external application links (`Live` / `Launch Live Demo` / `Live Demo`), active skill filter chips, and active scroll pills.

| Property | Exact Value | Source |
| --- | --- | --- |
| **Background** | `!bg-[#2563EB]` (hover `!bg-[#1D4ED8]`) | `src/sections/Projects.jsx:251, 425, 491` |
| **Shadow** | Flagship: `shadow-[0_0_16px_rgba(37,99,235,0.4)]`; Card: `shadow-[0_0_12px_rgba(37,99,235,0.35)]`; Modal: `shadow-[0_0_20px_rgba(37,99,235,0.4)]` | `src/sections/Projects.jsx:251, 425`, `src/components/ProjectModal.jsx:194` |
| **Sizing & Radius** | Compact card: `px-2.5 py-1 rounded-full text-[11px]`; Flagship: `px-4 py-2 rounded-full text-xs`; Modal: `px-6 py-3 rounded-xl text-sm`; Mobile deck: `px-3 py-1 rounded-full text-[11px]` | `src/sections/Projects.jsx:166, 251, 425`, `src/components/ProjectModal.jsx:194` |
| **Typography** | `text-white font-bold` (`font-extrabold` on flagship/mobile CTA), `font-mono` inside project card footers | `src/sections/Projects.jsx:166, 251` |
| **Active / Focus / Disabled** | Active/Disabled: `UNKNOWN` (not explicitly styled on `#2563EB` links in source); Focus: browser default (`focus-visible:ring` not specified on these `<a>` links) | — |

---

## 5. Segmented Pill Toggles & Active Pill Indicator (`.optical-active-pill`)

### Anatomy
An outer capsule (`.apple-glass-pill.apple-glass-edge`) containing `.apple-specular-glare` plus `<button>` or `<a>` items (`z-10`). The active item mounts a Framer Motion `<motion.div layoutId="..." className="absolute inset-0 rounded-full optical-active-pill -z-10" />` with spring transition `{ type: 'spring', duration: 0.5 }`.

### Verified Specs (`src/index.css:260-274`)
- **Background**: `linear-gradient(180deg, rgba(37, 99, 235, 0.28) 0%, rgba(37, 99, 235, 0.12) 50%, rgba(255, 255, 255, 0.04) 100%)`
- **Border**: `1px solid rgba(59, 130, 246, 0.45)`, `border-top-color: rgba(147, 197, 253, 0.65)`, `border-bottom-color: rgba(37, 99, 235, 0.25)`
- **Box Shadow**: `0 2px 12px -1px rgba(37, 99, 235, 0.35), inset 0 1px 1px 0 rgba(255, 255, 255, 0.6), inset 0 -1px 1px 0 rgba(0, 0, 0, 0.3)`
- **Instances**:
  - `Navbar.jsx` (`L160-L178`): `px-3 py-1.5 rounded-full text-xs font-mono`, inactive `text-[#C6CBD6] hover:text-white`, active `text-white font-bold`
  - `ThemeSelector.jsx` (`L14-L42`): `p-1 rounded-full`, buttons `px-2.5 py-1 rounded-full font-semibold`, active `text-white font-extrabold shadow-sm`, inactive `text-slate-300 hover:text-white`
  - `WorkspaceSection.jsx` (`L147-L157`): console toggle switches between `.optical-active-pill text-white` when open and `.apple-glass-btn text-slate-300` when closed (`p-1.5 rounded-full`).
  - `SkillOrbit.jsx` (`L62-L86`): uses `.apple-glass-pill` capsule (`p-1`), active tab uses `bg-white/20 text-white font-bold border border-white/30 shadow-sm` (`px-3 py-1.5 rounded-full`).

---

## 6. Specialized Interactive Buttons & Chips

### Suggestion & Prompt Chips (`src/ai/components/AISuggestions.jsx`)
- **Dimensions & Radius**: `px-3.5 py-1.5 rounded-full`
- **Surface**: `bg-[#171A25] border border-[#414655]`, `shadow-sm`
- **Typography**: `font-mono text-xs text-[#C6CBD6]` with leading `○` indicator (`text-white`)
- **Hover**: `hover:border-[#747B8B] hover:text-white`
- **Active / Focus / Disabled**: `UNKNOWN` (uses browser default outline; no disabled state)

### AI Action Chips (`src/ai/components/AIActions.jsx`)
- **Dimensions & Radius**: `px-3 py-1.5 rounded-xl font-mono text-xs`
- **Variants**:
  - `project`: `bg-white/10 border border-[#747B8B]/40 text-[#F5F6FA] font-semibold` -> hover `hover:text-white hover:bg-white/20`
  - `live`: `bg-white text-black font-bold` -> hover `hover:bg-[#C6CBD6]`
  - `github` / `resume`: `bg-[#222633] border border-[#414655] text-[#C6CBD6] font-semibold` -> hover `hover:text-white hover:border-[#747B8B]`
  - `scroll`: `bg-[#171A25] border border-[#414655] text-[#C6CBD6] font-medium` -> hover `hover:text-white hover:border-[#747B8B]`

### Full-Screen Video / Reel Overlay Controls (`src/components/incampus/InCampusReelCard.jsx`, `InBuzzPage.jsx`)
- **Top Mute Pill (`L230-L242`)**: `p-2.5 rounded-full bg-black/60 border border-white/20 backdrop-blur-md shadow-lg`, hover `hover:bg-black/80`, active `active:scale-90`
- **Center Play Trigger (`L250-L258`)**: `w-16 h-16 rounded-full bg-black/60 border border-white/25 backdrop-blur-md shadow-2xl`, hover `hover:scale-105`, active `active:scale-95`
- **Right Rail Action Buttons (`L287-L352`)**: `w-11 h-11 rounded-full bg-black/50 border border-white/15 backdrop-blur-md`, hover `group-hover:bg-white/20`, active `active:scale-95`; liked state swaps to `bg-rose-500/25 border-rose-500 text-rose-400 scale-105 shadow-[0_0_15px_rgba(244,63,94,0.4)]`
- **Desktop Step Arrows (`InBuzzPage.jsx:480-506`)**: `p-3 rounded-full backdrop-blur-xl border`, enabled `bg-white/10 border-white/20 text-white hover:bg-white/20 hover:scale-105 active:scale-95`, disabled `bg-white/5 border-white/5 text-slate-600 cursor-not-allowed`

---

## 7. Source File Index
- `src/index.css` (`L201-L232`, `L260-L274`, `L285-L309`, `L340-L409`)
- `src/components/Navbar.jsx` (`L150-L215`, `L257-L384`)
- `src/components/ThemeSelector.jsx` (`L1-L44`)
- `src/components/CustomCursor.jsx` (`L48-L92` magnetic pull)
- `src/sections/Hero.jsx` (`L204-L221`)
- `src/sections/Projects.jsx` (`L147-L184`, `L229-L269`, `L401-L444`, `L478-L496`)
- `src/sections/Leadership.jsx` (`L233-L248`, `L365-L384`, `L562-L574`)
- `src/sections/Contact.jsx` (`L141-L165`)
- `src/components/ProjectModal.jsx` (`L56-L62`, `L188-L219`)
- `src/components/LivePreviewModal.jsx` (`L92-L98`, `L203-L233`)
- `src/components/PlayZoneModal.jsx` (`L156-L227`, `L309-L334`)
- `src/components/SkillOrbit.jsx` (`L46-L86`)
- `src/components/RecruiterDashboard.jsx` (`L61-L102`)
- `src/ai/components/AISuggestions.jsx` (`L1-L27`)
- `src/ai/components/AIActions.jsx` (`L1-L103`)
- `src/components/incampus/InBuzzPage.jsx` (`L310-L342`, `L480-L506`)
- `src/components/incampus/InCampusReelCard.jsx` (`L229-L353`)
