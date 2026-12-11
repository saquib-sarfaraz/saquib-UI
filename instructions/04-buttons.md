# 04 — Buttons & Interactive Controls

This specification defines every verified button and interactive trigger pattern in the **Saquib UI** Pure Liquid Glass design system. All CSS values, states, tokens, and responsive behaviors are documented directly from verified source styles and components. Where a state is not defined in the source codebase, it is explicitly marked `UNKNOWN / NOT DEFINED IN SOURCE`.

---

## 1. Pure Liquid Glass Button Mechanics

Interactive glass controls derive their physical materiality from **four layered optical effects** rather than flat opacity fills:

1. **Vertical Translucent Body Gradient**: A top-to-bottom specular gradient (`180deg`) transitioning from a subtle white sheen (`rgba(255, 255, 255, 0.11)`) through mid-depth transparency (`0.035`) to near-clear glass (`0.015`).
2. **Backdrop Optical Frost**: `backdrop-filter: blur(20px) saturate(160%)` (with `-webkit-backdrop-filter` prefix) refracts underlying page glows and typography.
3. **Directional Edge Refraction Borders**: A `1px` perimeter border (`rgba(255, 255, 255, 0.18)`) where the top edge catches overhead light (`border-top-color: rgba(255, 255, 255, 0.42)`) and the bottom edge recedes into shadow (`border-bottom-color: rgba(255, 255, 255, 0.08)`).
4. **Multi-Layer Inner & Outer Depth Shadows**: Combines an outer drop shadow (`0 4px 14px -2px rgba(0, 0, 0, 0.48)`), top/left inner specular rim lights (`inset 0 1px 0 0 rgba(255, 255, 255, 0.38)`, `inset 1px 0 1px 0 rgba(255, 255, 255, 0.08)`), and a bottom bevel shadow (`inset 0 -1px 1px 0 rgba(0, 0, 0, 0.45)`).

### Optional Specular Glare Overlay Layer
When a button includes `<div className="apple-specular-glare" />` (or `.optical-specular-sheen`) as a direct child inside an `overflow-hidden` button:
- **Resting opacity**: `0.72` (diagonal `140deg` white gradient masked down `180deg`).
- **Hover amplification**: `.apple-glass-btn:hover > .apple-specular-glare` smoothly transitions opacity to `0.95` over `0.35s ease`.

### Magnetic Pointer Coupling (Desktop Progressive Enhancement)
When `CustomCursor` is active (desktop non-touch pointers with reduced motion off):
- Any `<button>`, `[role="button"]`, or `.btn-magnetic` expands the cursor follower ring to `44px × 44px` with `borderColor: rgba(255, 255, 255, 0.75)` and `boxShadow: 0 0 20px rgba(255, 255, 255, 0.15)`.
- Pointer proximity applies an inline GPU translation: `translate3d(deltaX, deltaY, 0)` where `delta = (pointer - elementCenter) * 0.12`, reset to `translate3d(0px, 0px, 0)` on `mouseout`.
- **Cascade note**: Because `CustomCursor` mutates `element.style.transform` directly, inline transform can temporarily override CSS `:hover { transform: translateY(-1.5px) }` during pointer movement.

---

## 2. Canonical CSS Definitions (`src/index.css`)

### `.apple-glass-btn` / `.optical-glass-btn`

```css
.apple-glass-btn,
.optical-glass-btn {
  position: relative;
  background: linear-gradient(
    180deg,
    rgba(255, 255, 255, 0.11) 0%,
    rgba(255, 255, 255, 0.035) 45%,
    rgba(255, 255, 255, 0.015) 100%
  );
  backdrop-filter: blur(20px) saturate(160%);
  -webkit-backdrop-filter: blur(20px) saturate(160%);
  border: 1px solid rgba(255, 255, 255, 0.18);
  border-top-color: rgba(255, 255, 255, 0.42);
  border-bottom-color: rgba(255, 255, 255, 0.08);
  box-shadow:
    0 4px 14px -2px rgba(0, 0, 0, 0.48),
    inset 0 1px 0 0 rgba(255, 255, 255, 0.38),
    inset 1px 0 1px 0 rgba(255, 255, 255, 0.08),
    inset 0 -1px 1px 0 rgba(0, 0, 0, 0.45);
  transition: all 0.22s cubic-bezier(0.16, 1, 0.3, 1);
  color: #F5F6FA;
  overflow: hidden;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.5);
}
```

### `.optical-active-pill` (Active Segment / Navigation Pill)

```css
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
```

---

## 3. Verified Button Variants & State Specifications

### Variant A: Primary High-Contrast Solid White CTA
Used for the highest-priority conversion actions across dark `#080A12` / `#10131D` canvases so primary CTAs stand out clearly against translucent glass surfaces.

- **Pattern A1 — Glass-Laminated White Pill CTA** (used in Hero primary action, Navbar primary action, Recruiter direct mail, Live Preview footer, Game Zone external launch, Play launcher, Contact submit, Mobile drawer footer primary action):
  - **Classes**: `apple-glass-btn !bg-white/95 !text-black hover:!bg-white font-extrabold rounded-full` (or `rounded-xl` for form submit / drawer footer / card launcher).
  - **CSS Cascade Behavior**: `!bg-white/95` sets `background-color` (`rgba(255, 255, 255, 0.95)`), while `.apple-glass-btn` sets `background-image: linear-gradient(...)`, creating a subtle top-lit optical sheen over a solid white core.
  - **Sizing Variants**:
    - Hero CTA: `px-8 py-3.5 text-xs sm:text-sm`
    - Navbar CTA: `px-3.5 sm:px-4 py-1.5 text-xs`
    - Modal / Dashboard CTA: `px-5 py-2.5 text-xs` or `px-6 py-3`
    - Form / Block Submit: `w-full py-3.5 rounded-xl text-xs`
    - Card Footer Play Action: `flex-1 py-2.5 rounded-xl text-xs`
- **Pattern A2 — Pure Flat Solid White CTA** (used in 404 fallback, Error fallback, AI chat send, AI live action chip, Feed error retry, Secondary profile CTA):
  - **Classes**: `bg-white text-black` (or `text-void`), `rounded-full` (or `rounded-xl` for inline AI send/action).

| State | Pattern A1 (`apple-glass-btn !bg-white/95 !text-black`) | Pattern A2 (Standalone `bg-white text-black`) |
| --- | --- | --- |
| **Default** | Solid `rgba(255, 255, 255, 0.95)` under subtle glass gradient, `#000000` text, `shadow-[0_4px_30px_rgba(255,255,255,0.3)]` (Hero) or `shadow-[0_4px_16px_rgba(255,255,255,0.25)]` (Navbar) or `shadow-md`/`shadow-lg` | Solid `#FFFFFF` fill, `#000000` / `#0B0D12` text, `shadow-md` / `shadow-lg` / `shadow-sm` |
| **Hover** | `hover:!bg-white`, `.apple-glass-btn:hover` applies `translateY(-1.5px)`, optional `hover:-translate-y-0.5 hover:scale-[1.02]` | `hover:bg-[#C6CBD6]` (404 / AI send / AI action / legacy), `hover:bg-slate-200` (Feed retry / Profile link), or `hover:shadow-[0_0_30px_rgba(255,255,255,0.25)]` (Error fallback) |
| **Active** | `.apple-glass-btn:active` (`translateY(0.5px) scale(0.985)`, dark inset shadow), plus optional `active:scale-[0.98]` or Framer `whileTap={{ scale: 0.96 }}` | `active:scale-95` (404 button); `UNKNOWN / NOT DEFINED IN SOURCE` on other standalone white buttons |
| **Focus** | `.apple-glass-btn:focus-visible` (`outline: none; box-shadow: 0 0 0 1.5px rgba(255,255,255,0.7), ...`) + optional `focus:outline-none focus-visible:ring-2 focus-visible:ring-white` | `UNKNOWN / NOT DEFINED IN SOURCE` (falls back to native browser focus outline) |
| **Disabled** | `.apple-glass-btn:disabled` (`opacity: 0.35; cursor: not-allowed; transform: none`); Contact form submit adds `disabled:opacity-50` | AI Send button: `disabled:opacity-40 disabled:bg-[#222633] disabled:text-[#747B8B]`; all other standalone white CTAs: `UNKNOWN / NOT DEFINED IN SOURCE` |
| **Mobile** | Navbar CTA hides on `<640px` (`hidden sm:flex`) and moves into mobile drawer footer (`flex-1 min-h-[40px] px-2 rounded-xl`); Hero stacks with `flex-wrap`; Game/Error stack `flex-col sm:flex-row` | Legacy/404/Error use `w-full sm:w-auto` or flex wrapping |

---

### Variant B: Secondary Optical Liquid Glass Button (`.apple-glass-btn` / `.optical-glass-btn`)
Used for secondary hero CTAs, navbar utility triggers (`AI Search`, modal launch), project card actions (`View Details`, `Preview`, `GitHub`), filter chips, workspace controls (`Run`), and modal footer controls.

- **Sizing Variants**:
  - Hero Secondary: `px-8 py-3.5 rounded-full text-xs sm:text-sm border-white/20`
  - Modal Secondary: `px-6 py-3 rounded-xl text-sm` (or `px-5 py-2.5 rounded-full text-xs`)
  - Compact Action Pill: `px-4 py-2 rounded-full text-xs` / `px-3 py-1.5 rounded-full text-[11px]` / `px-2.5 py-1 rounded-full text-[11px]`
  - Mini Toolbar Pill: `px-2.5 py-1 rounded-full text-[10px]` (`Run` button)
  - Dark-Tinted Repository Variant: adds `bg-[#24292E]/60 border-white/15` over `.apple-glass-btn`

| State | Verified Specification |
| --- | --- |
| **Default** | `linear-gradient(180deg, rgba(255,255,255,0.11) 0%, rgba(255,255,255,0.035) 45%, rgba(255,255,255,0.015) 100%)`, `blur(20px) saturate(160%)`, border `0.18` (top `0.42`, bottom `0.08`), `color: #F5F6FA`, `text-shadow: 0 1px 2px rgba(0,0,0,0.5)` |
| **Hover** | Gradient rises to `0.17 / 0.065 / 0.025`, border `0.32` (top `0.60`, bottom `0.14`), `transform: translateY(-1.5px)`, shadow adds `0 8px 24px -4px rgba(0,0,0,0.6)` + `0 0 14px rgba(255,255,255,0.06)` + stronger inset top rim `rgba(255,255,255,0.58)` |
| **Active** | `transform: translateY(0.5px) scale(0.985)`, outer drop shrinks to `0 2px 6px -1px rgba(0,0,0,0.5)`, pressed inner shadow `inset 0 2px 4px 0 rgba(0,0,0,0.55)` |
| **Focus** | `:focus-visible`: `outline: none; box-shadow: 0 0 0 1.5px rgba(255,255,255,0.7), 0 4px 14px -2px rgba(0,0,0,0.48), inset 0 1px 0 0 rgba(255,255,255,0.45)`. Navbar variants add `focus-visible:ring-2 focus-visible:ring-white`. |
| **Disabled** | `opacity: 0.35; cursor: not-allowed; transform: none; box-shadow: inset 0 1px 0 0 rgba(255,255,255,0.15)` (Workspace `Run` also adds `disabled:opacity-50`) |
| **Mobile** | Navbar AI Search compresses to icon-only square pill (`p-2 sm:px-3.5 sm:py-1.5` with `hidden sm:inline` label). Modal Fullscreen toggle hides text below `640px` (`hidden sm:inline`). |

---

### Variant C: Electric-Blue Accent Action Pill (`#2563EB`)
Used for "Live / Live Demo" primary product links and active category filter selection.

- **Sizing Variants**:
  - Modal Live CTA: `px-6 py-3 rounded-xl text-sm font-bold`
  - Flagship Card Live CTA: `px-4 py-2 rounded-full text-xs font-extrabold`
  - Mobile Stack / Compact Grid Live CTA: `px-3 py-1` or `px-2.5 py-1 rounded-full text-[11px] font-bold`
  - Active Category Filter Pill: `px-3 sm:px-3.5 py-1.5 rounded-full text-xs font-extrabold` (`bg-[#2563EB] border-[#3B82F6] shadow-[0_0_15px_rgba(37,99,235,0.4)]`)
  - Icon-Only Live Link: `p-2 rounded-full`

| State | Verified Specification |
| --- | --- |
| **Default** | Background `#2563EB`, text `#FFFFFF`, shadow `0 0 20px rgba(37,99,235,0.4)` (modal), `0 0 16px rgba(37,99,235,0.4)` (flagship), `0 0 12px rgba(37,99,235,0.35)` (grid/mobile), or `0 0 10px rgba(37,99,235,0.3)` (icon-only) |
| **Hover** | `hover:!bg-[#1D4ED8]` on Live Demo links; `UNKNOWN / NOT DEFINED IN SOURCE` on active category filter |
| **Active** | `UNKNOWN / NOT DEFINED IN SOURCE` |
| **Focus** | `UNKNOWN / NOT DEFINED IN SOURCE` (relies on native browser outline) |
| **Disabled** | `UNKNOWN / NOT DEFINED IN SOURCE` (omitted from DOM when target URL is null) |
| **Mobile** | Uses compact `px-3 py-1 text-[11px]` inside mobile stacked cards; filter chips wrap via `flex-wrap gap-1.5 sm:gap-2` |

---

### Variant D: Segmented & Navigation Active Pills (`.optical-active-pill` & Frosted Segment)
Used inside floating capsule containers (`apple-glass-pill`) to mark the currently selected route, section, theme, or view mode.

- **Subvariant D1 — Blue-Refracting Optical Pill (`.optical-active-pill`)**:
  - Applied as an animated Framer Motion backdrop (`layoutId="activePill"` in Navbar, `layoutId="themePill"` in ThemeSelector, `transition={{ type: 'spring', duration: 0.5 }}`) or static toggle class (Console toggle button).
  - Inactive sibling links/tabs use transparent background (`text-[#C6CBD6] hover:text-white` or `text-slate-300 hover:text-white`).
- **Subvariant D2 — Neutral Frosted Active Segment** (used in Skill Orbit `Grid View` / `Orbit View` switcher):
  - Active: `bg-white/20 text-white font-bold border border-white/30 shadow-sm`
  - Inactive: `text-slate-300 hover:text-white`

| State | Subvariant D1 (`.optical-active-pill`) | Subvariant D2 (Neutral Frosted Segment) |
| --- | --- | --- |
| **Default (Inactive)** | Transparent background, `text-[#C6CBD6]` / `text-slate-300`, `px-3 py-1.5` (Navbar) or `px-2.5 py-1` (Theme) | Transparent background, `text-slate-300`, `px-3 py-1.5 rounded-full` |
| **Default (Selected)** | `.optical-active-pill` (`180deg` blue-to-white glass gradient, `1px solid rgba(59,130,246,0.45)`, top rim `rgba(147,197,253,0.65)`), white bold text | `bg-white/20 text-white font-bold border border-white/30 shadow-sm` |
| **Hover** | `hover:text-white` on inactive items; `UNKNOWN / NOT DEFINED IN SOURCE` on `.optical-active-pill` itself | `hover:text-white` on inactive |
| **Active** | `UNKNOWN / NOT DEFINED IN SOURCE` | `UNKNOWN / NOT DEFINED IN SOURCE` |
| **Focus** | Navbar links: `focus:outline-none focus-visible:ring-2 focus-visible:ring-white`; ThemeSelector: `UNKNOWN / NOT DEFINED IN SOURCE` | `UNKNOWN / NOT DEFINED IN SOURCE` |
| **Disabled** | `UNKNOWN / NOT DEFINED IN SOURCE` | `UNKNOWN / NOT DEFINED IN SOURCE` |
| **Mobile** | Desktop navbar links move into `.mobile-navigation-grid` where active items use `.glass-nested-child` + `border-[#2563EB]/60 bg-[#2563EB]/20 font-bold shadow-[0_0_12px_rgba(37,99,235,0.25)]`. ThemeSelector hides text labels via `hidden lg:inline`. | Preserved inline `flex` pill at all widths |

---

### Variant E: Circular & Square Icon Buttons
Used for close triggers, carousel prev/next, scroll-to-top, social icons, copy/console actions, and media overlay controls.

- **Subvariant E1 — Liquid Glass Icon Button**:
  - Classes: `.apple-glass-btn` with circular `rounded-full` (`p-2`, `p-2.5`, `p-1.5`, `w-8 h-8`) or squircle `rounded-lg` (`p-1.5` in Command Palette) / `rounded-xl` (`p-2.5` Play Fullscreen).
  - States follow `.apple-glass-btn` rules (`Leadership.jsx` carousel prev/next override disabled opacity to `disabled:opacity-20 disabled:cursor-not-allowed`).
- **Subvariant E2 — Media Overlay Dark Glass Icon Controls** (used in full-bleed video feed & modal headers):
  - **Mute / Header Actions**: `p-2.5 rounded-full bg-black/60 border border-white/20 backdrop-blur-md` or `h-9 w-9 sm:w-auto sm:px-3.5 rounded-full bg-white/10 hover:bg-white/20 border-white/15`.
  - **Center Play Trigger**: `w-16 h-16 rounded-full bg-black/60 border border-white/25 backdrop-blur-md shadow-2xl`.
  - **Right Action Rail Icons**: `w-11 h-11 rounded-full bg-black/50 border border-white/15 backdrop-blur-md` (liked state transitions to `bg-rose-500/25 border-rose-500 text-rose-400 scale-105 shadow-[0_0_15px_rgba(244,63,94,0.4)]`).
  - **Desktop Stepper Chevrons**: `p-3 rounded-full backdrop-blur-xl border bg-white/10 border-white/20 text-white hover:bg-white/20 hover:scale-105 active:scale-95` (disabled: `bg-white/5 border-white/5 text-slate-600 cursor-not-allowed`).
- **Subvariant E3 — Unstyled / Legacy Circle Icon Buttons**:
  - `ProjectCard` external link: `w-8 h-8 rounded-full border border-white/10`
  - `Experience` accordion chevron: `p-1.5 sm:p-2 rounded-full bg-[#171A25] text-slate-300 hover:text-white border border-[#414655]`
  - `Navbar` drawer close button: `p-1.5 rounded-full text-slate-400 hover:text-white hover:bg-white/10`
  - `LivePreviewModal` window close dot: `w-3.5 h-3.5 rounded-full bg-slate-600 hover:bg-slate-500`

| State | Subvariant E1 (Glass Icon) | Subvariant E2 (Media Overlay) |
| --- | --- | --- |
| **Default** | `.apple-glass-btn` specular glass | `bg-black/50`–`60` or `bg-white/10`, `backdrop-blur-md`/`xl`, subtle `white/15`–`25` border |
| **Hover** | `.apple-glass-btn:hover` | `hover:bg-black/80` / `hover:bg-white/20`, `hover:scale-105` |
| **Active** | `.apple-glass-btn:active` | `active:scale-90` (Mute) or `active:scale-95` (Play, Share, Header, Steppers) |
| **Focus** | `.apple-glass-btn:focus-visible` (`1.5px` white ring) + optional `focus-visible:ring-2` | Overlay rail buttons use `focus:outline-none` without `focus-visible` ring (`UNKNOWN` custom focus); Header/Stepper buttons use browser default |
| **Disabled** | `opacity: 0.35` (or `disabled:opacity-20` on carousel arrows) | Stepper chevrons: `bg-white/5 border-white/5 text-slate-600 cursor-not-allowed`; others: `UNKNOWN / NOT DEFINED IN SOURCE` |
| **Mobile** | Stepper chevrons hidden (`hidden lg:flex`); Hamburger shown (`lg:hidden`); Header back/menu buttons shrink to `h-9` icon-first pills | Right action rail uses `44px × 44px` (`w-11 h-11`) touch targets |

---

### Variant F: Nested Glass Drawer Rows, Palette Items & Suggestion Chips
Used inside Level 3 dropdowns, command palettes, and AI suggestion trays.

- **Subvariant F1 — Mobile Drawer Action Rows & Grid Tiles** (`Navbar.jsx` mobile menu):
  - **Classes**: `.glass-nested-child`, `min-h-[44px]`, `rounded-xl`, `px-3.5 py-2.5` (primary full-width action) or `px-3 py-2.5` (2-column grid tile), `border border-white/10`.
  - **States**: Default (`.glass-nested-child`), Hover (`hover:border-white/20` + `.glass-nested-child:hover`), Active (`active:scale-[0.99]`), Selected (`border-[#2563EB]/60 bg-[#2563EB]/20 font-bold shadow-[0_0_12px_rgba(37,99,235,0.25)]`), Focus/Disabled (`UNKNOWN / NOT DEFINED IN SOURCE`), Mobile (native mobile pattern inside `min(340px, calc(100vw - 24px))` drawer; odd last item spans `col-span-2`).
- **Subvariant F2 — Command Palette & Dropdown Menu Rows** (`CommandPalette.jsx`, `InBuzzPage.jsx`):
  - **Classes**: `w-full px-3.5 py-2.5 rounded-xl border border-transparent` (Command Palette) or `w-full px-3 py-2.5 rounded-xl` (Dropdown).
  - **States**: Default (transparent), Hover (`hover:bg-white/10 hover:border-white/15`), Active (`active:scale-[0.99]` on Dropdown; `UNKNOWN` on Palette), Focus/Disabled (`UNKNOWN / NOT DEFINED IN SOURCE`), Mobile (constrained inside modal/dropdown).
- **Subvariant F3 — Graphite Prompt & AI Action Chips** (`AISuggestions.jsx`, `AIActions.jsx`):
  - **Suggestion Chip**: `px-3.5 py-1.5 rounded-full bg-[#171A25] border border-[#414655] hover:border-[#747B8B] text-[#C6CBD6] hover:text-white font-mono text-xs`.
  - **Action Chip Variants**:
    - Solid White (`live`): `bg-white text-black hover:bg-[#C6CBD6]`
    - Translucent Action (`project` / `playzone`): `bg-white/10 border-[#747B8B]/40` or `border-[#414655]`, `hover:bg-white/20 text-[#F5F6FA] hover:text-white`
    - Graphite Action (`github` / `resume`): `bg-[#222633] border-[#414655] text-[#C6CBD6] hover:text-white hover:border-[#747B8B]`
    - Scroll Action (`scroll`): `bg-[#171A25] border-[#414655] text-[#C6CBD6] hover:text-white hover:border-[#747B8B]`
  - **States**: Active / Focus / Disabled: `UNKNOWN / NOT DEFINED IN SOURCE`; Mobile: wraps naturally via `flex-wrap gap-2`.

---

### Variant G: Text / Ghost Buttons & Pagination Dots
- **Text / Ghost Action Buttons**:
  - Modal dismiss hint: `px-4 py-2 text-xs font-mono text-slate-400 hover:text-white`
  - Inline case-study link button: `text-xs font-mono text-[#60A5FA] hover:text-[#93C5FD] underline font-bold`
  - Secondary bordered outline button (`ErrorFallback` / `About`): `px-6 py-3 rounded-full border border-white/10 text-gray-200 hover:bg-white/5`
  - Active/Focus/Disabled: `UNKNOWN / NOT DEFINED IN SOURCE`
- **Carousel Pagination Dots** (`Leadership.jsx` mobile deck):
  - Default (inactive): `h-1.5 w-2 rounded-full bg-white/25 hover:bg-white/50`
  - Selected (active): `h-1.5 w-7 rounded-full bg-white shadow-[0_0_10px_#ffffff]`
  - Active/Focus/Disabled: `UNKNOWN / NOT DEFINED IN SOURCE`
  - Mobile: Visible only `< 1024px` (`lg:hidden`).

---

## 4. State Coverage Quick Reference

| Variant | Default | Hover | Active | Focus | Disabled | Mobile |
| --- | --- | --- | --- | --- | --- | --- |
| **Solid White + Glass CTA** | `!bg-white/95 !text-black` | `hover:!bg-white`, `-1.5px` lift | `scale(0.985)` + inset shadow | `1.5px` white ring (`focus-visible`) | `opacity: 0.35` (`0.5` form) | Drawer relocation / `w-full` |
| **Standalone Solid White CTA** | `bg-white text-black` | `hover:bg-[#C6CBD6]` / `slate-200` | `active:scale-95` (404 only) | `UNKNOWN / NOT DEFINED IN SOURCE` | `opacity-40` (AI Send only) | `w-full sm:w-auto` / stack |
| **Optical Glass (`.apple-glass-btn`)** | `180deg` translucent + `blur(20px)` | Brighter gradient + `-1.5px` lift | `scale(0.985)` + dark inset | `1.5px` white ring (`focus-visible`) | `opacity: 0.35`, `not-allowed` | Icon collapse (`sm:inline` label) |
| **Electric Blue (`#2563EB`)** | `bg-[#2563EB]` + glow | `hover:!bg-[#1D4ED8]` | `UNKNOWN / NOT DEFINED IN SOURCE` | `UNKNOWN / NOT DEFINED IN SOURCE` | `UNKNOWN / NOT DEFINED IN SOURCE` | Compact `px-3 py-1 text-[11px]` |
| **Active Pill (`.optical-active-pill`)** | Blue-white refracting glass | `hover:text-white` (inactive) | `UNKNOWN / NOT DEFINED IN SOURCE` | `ring-2 ring-white` (Navbar only) | `UNKNOWN / NOT DEFINED IN SOURCE` | Relocated to 2-col drawer grid |
| **Media Overlay Icons** | `bg-black/50–60` + `blur-md` | `hover:bg-white/20` / `scale-105` | `active:scale-90` / `95` | `UNKNOWN` (`focus:outline-none` gaps) | `bg-white/5 text-slate-600` (Steppers) | `44px` (`w-11 h-11`) rail targets |
| **Nested Drawer Rows** | `.glass-nested-child` | Brighter rim + `border-white/20` | `active:scale-[0.99]` | `UNKNOWN / NOT DEFINED IN SOURCE` | `UNKNOWN / NOT DEFINED IN SOURCE` | `min-h-[44px]` + 2-col grid |
