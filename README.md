<div align="center">

<img src="assets/logo/favicon.svg" width="76" height="76" alt="Saquib UI Logo" />

# Saquib UI

**An open-source, AI-first, framework-agnostic Dark Optical Liquid Glass design system.**

<p>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-F5F6FA?style=for-the-badge&labelColor=10131D" alt="MIT License" /></a>
  <img src="https://img.shields.io/badge/AI--First-AGENTS.md%20Ready-2563EB?style=for-the-badge&labelColor=10131D" alt="AI-First" />
  <img src="https://img.shields.io/badge/Aesthetic-Pure%20Liquid%20Glass-3F9AAE?style=for-the-badge&labelColor=10131D" alt="Pure Liquid Glass" />
  <img src="https://img.shields.io/badge/Scope-Framework--Agnostic-C6CBD6?style=for-the-badge&labelColor=10131D" alt="Framework-Agnostic" />
  <img src="https://img.shields.io/badge/Spec-v1.0%20Reference-747B8B?style=for-the-badge&labelColor=10131D" alt="v1.0 Reference" />
</p>

<p>
  <a href="#visual-showcase-gallery">Visual Showcase</a> &nbsp;&middot;&nbsp;
  <a href="#core-design-philosophy">Philosophy</a> &nbsp;&middot;&nbsp;
  <a href="#quick-reference-design-token-matrix">Design Tokens</a> &nbsp;&middot;&nbsp;
  <a href="#how-to-use-with-any-ai-coding-agent">AI Agent Prompts</a> &nbsp;&middot;&nbsp;
  <a href="#repository-map">Repository Map</a> &nbsp;&middot;&nbsp;
  <a href="#license-third-party-attribution--brand-policy">License & Policy</a>
</p>

<br />

<img src="references/screenshots/desktop-hero.png" alt="Saquib UI Desktop Hero Showcase — Dark Void #080A12 and Liquid Glass Pill CTAs" width="100%" />

<sub><strong>Hero Stage Reference (1440px):</strong> Deep void <code>#080A12</code> canvas, radial contrast vignettes, floating Liquid Glass status badge, bold <code>Inter</code> display type, and high-contrast pill CTAs.</sub>

</div>

---

## What Is Saquib UI?

**Saquib UI** is a machine-readable and human-friendly UI specification built so **any AI coding agent** (Claude Code, OpenAI Codex, Cursor, Gemini CLI, GitHub Copilot, or Antigravity) can give your product a cohesive **Dark Optical Liquid Glass** interface without guessing colors, breaking business logic, or leaking portfolio content.

Distilled from the **Saquib OS** production architecture (`React 19`, `Vite 8`, `Tailwind CSS 3.4`, `Framer Motion 12`, `Lenis 1.3`, `Three.js 0.185`, `@ybouane/liquidglass 1.0.3`, `lucide-react`, `react-icons`), every token, elevation layer, motion curve, and interaction pattern in this repo is **100% verified from working source code** and paired with real visual references.

> **Pure CSS Core, Optional WebGL Enhancement:** The 3-level optical glass hierarchy works in **any frontend stack** using pure CSS (`backdrop-filter`, directional specular gradients, and inset/raised bevel shadows). WebGL refraction (`@ybouane/liquidglass`, `Three.js`) and `Lenis` smooth scrolling are strictly progressive enhancements with automatic `prefers-reduced-motion` and WebGL fallbacks.

---

## Visual Showcase Gallery

### 1. Desktop Navigation & Optical Card Surfaces

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="references/screenshots/desktop-navbar.png" alt="Floating Liquid Glass Navbar Capsule" width="100%" />
      <br /><br />
      <strong>Level 2 Floating Navbar Capsule</strong><br />
      <sub><code>.apple-glass-pill</code> + <code>.apple-glass-edge</code> (<code>blur(28px) saturate(180%)</code>) with Framer Motion spring <code>activePill</code> refraction and high-contrast action cluster.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="references/screenshots/desktop-projects-cards.png" alt="Level 1 Optical Glass Project Cards" width="100%" />
      <br /><br />
      <strong>Level 1 Optical Glass Cards &amp; Nested Pills</strong><br />
      <sub><code>.glass-card</code> surfaces (<code>blur(24px) saturate(160%)</code>) paired with <code>.glass-nested-child</code> badges and 1px top specular catchlights to eliminate muddy blur stacking.</sub>
    </td>
  </tr>
</table>

### 2. Micro-Depth Hover States, Popovers, Modals & AI Search Workspace

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="references/interactions/card-hover-and-buttons.png" alt="Interactive Card Hover Lift and Polished Glass Buttons" width="100%" />
      <br /><br />
      <strong>Hover Lift &amp; Cobalt Rim Feedback</strong><br />
      <sub><code>.project-card-interactive:hover</code> elevates <code>-4px</code> with soft cobalt-silver rim refraction (<code>#3B82F6</code> / <code>#93C5FD</code>) and <code>.apple-glass-btn</code> specular bevels + <code>44px</code> custom cursor ring.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="references/interactions/command-palette-modal.png" alt="Level 3 Command Palette Modal" width="100%" />
      <br /><br />
      <strong>Level 3 Command Palette Modal</strong><br />
      <sub><code>.optical-modal-card</code> (<code>blur(32px) saturate(180%)</code>) over <code>backdrop-blur-sm</code> scrim, keyboard footer cues (<code>↑↓</code>, <code>↵</code>, <code>ESC</code>), and background scroll locking.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="references/interactions/project-detail-modal.png" alt="Level 3 Project Detail Case Study Modal" width="100%" />
      <br /><br />
      <strong>Level 3 Detail Modal &amp; Nested Modules</strong><br />
      <sub>Deep obsidian modal backdrop (<code>rgba(8, 10, 18, 0.98)</code>), <code>data-lenis-prevent</code> internal scroll isolation, and clean <code>.glass-nested-child</code> architectural blocks.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="references/interactions/theme-selector-and-dropdown.png" alt="Optical Dropdown Popover and Segmented Control" width="100%" />
      <br /><br />
      <strong>Optical Dropdown &amp; Segmented Pill</strong><br />
      <sub><code>.optical-dropdown.apple-glass-edge</code> collision-aware popover with <code>.glass-nested-child</code> chips alongside <code>.apple-glass-pill</code> Grid/Orbit switcher.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <img src="references/screenshots/desktop-skills-architecture.png" alt="Technical Matrix Glass Grid and Cobalt Filter Pills" width="100%" />
      <br /><br />
      <strong>Technical Matrix Grid &amp; Filter Pills</strong><br />
      <sub>Active cobalt <code>#2563EB</code> filter pill paired with <code>.apple-glass-btn</code> chips and 3-column <code>.glass-card.glass-card-hover</code> tiles.</sub>
    </td>
    <td width="50%" valign="top">
      <img src="references/screenshots/desktop-contact-footer.png" alt="Recessed Optical Inputs and Philosophy Footer Card" width="100%" />
      <br /><br />
      <strong>Recessed Inputs &amp; Footer Capsule</strong><br />
      <sub>Inverted-lighting <code>.optical-glass-input</code> wells (top dark inner shadow + bottom catchlight), high-contrast white CTA, and bottom metadata bar.</sub>
    </td>
  </tr>
</table>

<p align="center">
  <img src="references/screenshots/desktop-ai-workspace.png" alt="Full-Screen AI Search Workspace" width="100%" />
  <br />
  <sub><strong>Full-Screen AI Search Workspace (<code>/ai</code>):</strong> <code>100dvh</code> canvas featuring <img src="assets/logo/ai-logo.png" width="16" height="16" alt="AI Emblem" /> emblem art, quick suggestion pills, and <code>visualViewport</code>-aware recessed search composer.</sub>
</p>

### 3. Mobile Architecture (`390px` Responsive Ergonomics)

<table>
  <tr>
    <td width="33.3%" valign="top">
      <img src="references/mobile/mobile-hero.png" alt="Mobile Hero Viewport" width="100%" />
      <br /><br />
      <strong>Mobile Hero Stage</strong><br />
      <sub>Responsive display scale, centered status capsule, and stacked pill CTAs with zero horizontal clip.</sub>
    </td>
    <td width="33.3%" valign="top">
      <img src="references/mobile/mobile-navbar-drawer.png" alt="Mobile Saquib OS Glass Navigation Drawer" width="100%" />
      <br /><br />
      <strong>Floating Glass Drawer</strong><br />
      <sub><code>.saquib-os-navigation</code> anchored directly beneath the capsule with a 2-column <code>44px</code> tap-target grid.</sub>
    </td>
    <td width="33.3%" valign="top">
      <img src="references/mobile/mobile-cards-deck.png" alt="Mobile Scroll-Driven Sticky Stacked Card Deck" width="100%" />
      <br /><br />
      <strong>Sticky Stacked Card Deck</strong><br />
      <sub>Native CSS <code>position: sticky</code> deck with ascending <code>z-index</code> layering and zero trailing empty scroll track.</sub>
    </td>
  </tr>
</table>

---

## Core Design Philosophy

Saquib UI models glass as a **physical, light-transmitting optical material** over a deep obsidian void rather than generic translucent white gray boxes:

1. **Three-Level Optical Liquid Glass Hierarchy**
   - **Level 1 (`.glass-card`, `.glass-panel`):** Base cards and embedded panels (`blur(24px) saturate(160%)` / `blur(22px) saturate(150%)`) with directional top illumination and hover lift (`-4px`).
   - **Level 2 (`.apple-glass-pill`, `.glass-surface-2`):** Elevated floating capsules and fixed navbars (`blur(28px) saturate(180%) contrast(105%)`) with crisp rim depth.
   - **Level 3 (`.optical-modal-card`, `.glass-surface-3`, `.optical-dropdown`):** Command palettes, modals, and drawers (`blur(32px) saturate(180%) contrast(105%)`) anchored over deep `rgba(8, 10, 18, 0.98)` backdrops.
   - **Zero Blur Muddiness (`.glass-nested-child`):** Child pills, badges, and cards inside glass parents intentionally omit heavy `backdrop-filter` stacking to keep edges razor-sharp.

2. **Directional Specular Glare & Prismatic Edge Dispersion**
   - `.apple-specular-glare` (`.optical-specular-sheen`) renders a masked `140deg` top-left surface reflection (`opacity: 0.72` -> `0.95` on hover).
   - `.apple-glass-edge::after` (`.optical-glass-edge::after`) uses `mask-composite: exclude` to render a hairline `1px` gradient rim simulating edge light dispersion without occupying layout box space.

3. **WebGL Shader Refraction with `screen` Blending**
   - `LiquidGlassContainer` wraps `@ybouane/liquidglass` (`1.0.3`) with default optical tuning (`refraction: 0.55`, `chromAberration: 0.05`, `fresnel: 1.1`, `blurAmount: 0.18`).
   - `.liquid-glass-element > canvas` enforces `mix-blend-mode: screen !important`, `opacity: 0.28 !important`, and `pointer-events: none !important` so WebGL refraction contributes pure optical light highlights without washing out dark glass contrast.
   - Automatic WebGL + `prefers-reduced-motion` detection falls back seamlessly to pure CSS glass.

4. **Raised & Inset Micro-Depth**
   - **Raised controls** (`.apple-glass-btn`, `.apple-glass-pill`) catch overhead light (`inset 0 1px 0 rgba(255,255,255,0.38)`) and cast a dark bottom lip (`inset 0 -1px 1px rgba(0,0,0,0.45)`), compressing smoothly on click (`translateY(0.5px) scale(0.985)`).
   - **Recessed inputs** (`.optical-glass-input`) invert the lighting: dark inner top shadow (`inset 0 2px 4px rgba(0,0,0,0.5)`) paired with a subtle bright bottom catchlight (`rgba(255,255,255,0.2)`).

5. **Dark Void `#080A12` Palette & Surgical Accents**
   - Restrained obsidian and graphite surfaces (`#080A12`, `#10131D`, `#171A25`, `#222633`) keep typography crisp (`#F5F6FA`, `#C6CBD6`, `#949BAA`), reserving color strictly for interactive intent: cobalt `#2563EB` (`hover: #1D4ED8`), pure white primary pill CTAs (`bg-white/95 text-black`), and `emerald-400` live status indicators.

---

## Quick Reference Design Token Matrix

All tokens below are **verified directly** from `src/index.css`, `tailwind.config.js`, `index.html`, `src/context/ThemeContext.jsx`, and `src/components/liquidglass/LiquidGlassContainer.jsx`.

### Colors & Surfaces

| Token Role | CSS Variable (`src/index.css`) | Tailwind Key (`tailwind.config.js`) | Value | Usage |
| :--- | :--- | :--- | :--- | :--- |
| Deep Canvas | `--deep-bg` | `deepBg` | `#080A12` | Primary page & section background |
| Void Alias | — | `void` | `#0B0D12` | Secondary deep dark surface / icon backdrop |
| Secondary BG | `--secondary-bg` | `secondaryBg` | `#10131D` | Mid-depth modals, inputs & gradient stops |
| Graphite Surface | `--graphite-surface` | `graphiteSurface` | `#171A25` | Embedded modules, nested pills & badges |
| Raised Surface | `--raised-surface` | `raisedSurface` | `#222633` | Elevated badges, hover surfaces & scrollbars |
| Neutral Border | `--neutral-border` | `neutralBorder` | `#414655` | Structural card & keycap borders |
| Highlight Border | `--highlight-border` | `highlightBorder` | `#747B8B` | Focused rim highlights & active scrollbar hover |
| Primary Text | `--primary-text` | `primaryText` | `#F5F6FA` | Headings, button labels & primary copy |
| Silver Text | `--silver-text` | `silverText` | `#C6CBD6` | Subtitles, nav items & secondary copy |
| Muted Text | `--muted-text` | `mutedText` | `#949BAA` | Captions, timestamps & placeholders |
| White Highlight | `--white-highlight` | `whiteHighlight` | `#FFFFFF` | Specular rims, primary pill CTAs & focus rings |
| Base Glass Tint | — | `glass` | `rgba(255, 255, 255, 0.03)` | Subtle translucent fill |
| Hairline Border | — | `border` | `rgba(255, 255, 255, 0.08)` | Subtle divider lines |
| Primary Cobalt | — | — | `#2563EB` (`hover: #1D4ED8`) | Live demo CTAs, `.optical-active-pill`, active filters |
| Cobalt Glow / Rim | — | — | `#3B82F6` / `#60A5FA` / `#93C5FD` | Hover borders, active focus & link highlights |
| Live Status | — | — | Tailwind `emerald-400` | Live deployment indicators & pulsing dots |

> **Theme Context Note:** `ThemeContext` manages `'aurora'`, `'midnight'`, and `'frost'` state via `data-theme` on `<html>` (defaulting to `'aurora'`, or `'frost'` if `prefers-color-scheme: light` matches with no saved preference). The reference `src/index.css` implements only the dark `#080A12` `:root` palette; add explicit `[data-theme]` overrides only when your target project requires multi-theme switching.

### Optical Surface Classes

| Class (`src/index.css`) | Elevation | Backdrop Filter | Key Characteristic |
| :--- | :---: | :--- | :--- |
| `.glass-card` / `.glass-card-hover` | Level 1 | `blur(24px) saturate(160%)` | Base cards; lifts `-4px` on hover |
| `.glass-panel` | Level 1 | `blur(22px) saturate(150%)` | Embedded architectural panels |
| `.apple-glass-pill` / `.glass-surface-2` | Level 2 | `blur(28px) saturate(180%) contrast(105%)` | Floating navbar & hero capsules |
| `.optical-modal-card` / `.glass-surface-3` | Level 3 | `blur(32px) saturate(180%) contrast(105%)` | Command palette (`⌘K`) & detail modals |
| `.optical-dropdown` | Level 3 | `blur(28px) saturate(180%)` | Floating menus & mobile drawers |
| `.glass-nested-child` | Nested | *None (layered gradient)* | Child panels inside glass cards (prevents blur muddiness) |
| `.optical-glass-input` | Inset | `rgba(16, 19, 29, 0.75)` fill | Recessed top inner shadow + bottom catchlight |
| `.apple-glass-btn` / `.optical-glass-btn` | Control | `blur(20px) saturate(160%)` | `-1.5px` hover lift, `0.985` active scale, `0.35` disabled |
| `.optical-active-pill` | Indicator | `#2563EB` tinted gradient | Active navigation tab & segment highlight |
| `.apple-specular-glare` / `.optical-specular-sheen` | Overlay | Masked `140deg` gradient | Directional top surface reflection |
| `.apple-glass-edge::after` / `.optical-glass-edge::after` | Rim | `mask-composite: exclude` | `1px` prismatic edge dispersion highlight |

### Typography, Motion & WebGL Tuning

| Category | Verified Specification |
| :--- | :--- |
| **Sans Body & Headings** | `'Inter', sans-serif` (weights `300`, `400`, `500`, `600`, `700` loaded; `font-extrabold` / `font-black` accents) |
| **Display Font** | `'Space Grotesk', sans-serif` (weights `500`, `700` — `font-display`) |
| **Monospace HUD** | Tailwind default `font-mono` for eyebrows, tags, nav capsules, and keyboard shortcuts |
| **Expo Easing** | `cubic-bezier(0.16, 1, 0.3, 1)` (`.ease-out-expo` & Framer Motion transitions) |
| **Smooth Scroll** | `Lenis` (`duration: 1.2`, disabled automatically under `prefers-reduced-motion: reduce`) |
| **WebGL Defaults (`LiquidGlassContainer`)** | `blurAmount: 0.18`, `refraction: 0.55`, `chromAberration: 0.05`, `edgeHighlight: 0.2`, `specular: 0.15`, `fresnel: 1.1`, `cornerRadius: 32`, `zRadius: 20` |
| **WebGL Canvas Blend** | `.liquid-glass-element > canvas` enforces `mix-blend-mode: screen !important`, `opacity: 0.28 !important`, `pointer-events: none !important` |

---

## How to Use with Any AI Coding Agent

Clone or reference `saquib-ui` alongside your project, then copy one of the ready-to-use prompts below.

### Universal Master Prompt (Works with Any Agent)

```text
Read ./saquib-ui/AGENTS.md and ./saquib-ui/instructions/00-master-instructions.md, then follow instructions/01 through 12 and inspect ./saquib-ui/references/ before writing any code.

Apply the Saquib UI Dark Optical Liquid Glass design system to my current repository:
1. Preserve 100% of my existing business logic, routes, APIs, forms, and domain data.
2. Adapt the CSS tokens (#080A12 canvas, 3-level optical glass hierarchy, .glass-nested-child, .optical-glass-input, specular glare, and cubic-bezier(0.16, 1, 0.3, 1) motion) cleanly to my project's framework and styling setup.
3. Only use verified tokens from saquib-ui — mark any missing value as UNKNOWN rather than inventing one.
4. Never copy personal portfolio text, resumes, or Saquib OS branding into my app.
5. Perform visual QA across desktop (1440px), hover/modal states, and mobile (390px) against ./saquib-ui/references/ and run the project build/lint checks after editing.
```

<details>
<summary><strong>Tool-Specific Prompts (Claude Code, OpenAI Codex, Cursor, Gemini CLI, GitHub Copilot, Antigravity)</strong></summary>

<br />

#### Claude Code (`CLAUDE.md`)
```text
Follow ./saquib-ui/CLAUDE.md, ./saquib-ui/AGENTS.md, and ./saquib-ui/instructions/00-master-instructions.md. Audit my target codebase first, map existing logic so nothing breaks, and restyle the UI using Saquib UI's 3-level Liquid Glass CSS tokens, Inter + Space Grotesk + font-mono typography, and accessible modal/reduced-motion behavior. Compare the result against ./saquib-ui/references/ and run build verification.
```

#### OpenAI Codex (`AGENTS.md`)
```text
Use ./saquib-ui/AGENTS.md and ./saquib-ui/instructions/00-master-instructions.md as your execution contract. Read instructions/01 through 12 in order, apply the verified #080A12 optical Liquid Glass tokens cleanly to my framework, keep all target domain logic untouched, avoid personal portfolio data, and validate the build and visual checklist.
```

#### Cursor / Windsurf
```text
@saquib-ui/AGENTS.md @saquib-ui/instructions/00-master-instructions.md @saquib-ui/references/
Refactor the UI components in this workspace to match the Saquib UI Liquid Glass design system (Level 1 .glass-card, Level 2 .apple-glass-pill, Level 3 .optical-modal-card, .glass-nested-child, .optical-glass-input). Keep all existing state and API logic intact, strip any placeholder portfolio copy, and verify responsive layout at 1440px and 390px.
```

#### Gemini CLI / Antigravity (`GEMINI.md`)
```text
Load ./saquib-ui/GEMINI.md and ./saquib-ui/instructions/00-master-instructions.md, inspect the visual references under ./saquib-ui/references/, and apply the Saquib UI optical glass system to this repository. Verify every CSS variable and class name directly from saquib-ui, preserve existing business logic, ensure prefers-reduced-motion and keyboard focus parity, and run visual QA against the reference screenshots.
```

#### GitHub Copilot (`.github/copilot-instructions.md`)
```text
Follow #file:saquib-ui/.github/copilot-instructions.md and #file:saquib-ui/instructions/00-master-instructions.md to apply the Dark Optical Liquid Glass surface system (#080A12, 3-level blur hierarchy, .glass-nested-child, .apple-specular-glare, #2563EB cobalt active pills) to the selected components without modifying business logic or introducing unverified tokens.
```

</details>

---

## Repository Map

```text
saquib-ui/
├── README.md                          # Visual showcase, token matrix & AI agent quickstart
├── LICENSE                            # MIT License (Copyright (c) 2026 Saquib Sarfaraz)
├── AGENTS.md                          # Universal AI agent execution contract (Codex, Cursor, etc.)
├── CLAUDE.md                          # Claude Code instructions
├── GEMINI.md                          # Gemini CLI & Antigravity instructions
├── .github/
│   ├── copilot-instructions.md        # GitHub Copilot repository guidelines
│   └── CONTRIBUTING.md                # Contributor standards, QA rules & brand/license policy
├── instructions/
│   ├── 00-master-instructions.md      # Priority hierarchy, UNKNOWN protocol & execution workflow
│   ├── 01-design-philosophy.md        # Core optical identity & CSS vs WebGL/Three.js separation
│   ├── 02-color-system.md             # Verified CSS variables, Tailwind tokens & ThemeContext
│   ├── 03-typography.md               # Inter, Space Grotesk, system font-mono & responsive scale
│   ├── 04-buttons.md                  # Optical glass buttons, CTAs, cobalt pills & state matrix
│   ├── 05-cards.md                    # 3-level cards, modals, nested pills & mobile stacked decks
│   ├── 06-glass-effects.md            # Optical glass CSS + @ybouane/liquidglass WebGL specs
│   ├── 07-neumorphism.md              # Raised & inset optical bevel shadows (recessed & active states)
│   ├── 08-animations.md               # Expo easing, Framer Motion springs, Lenis & GLSL shaders
│   ├── 09-layouts.md                  # Section rhythm, grids, floating navbar & drawer architecture
│   ├── 10-responsive-design.md        # Breakpoints, touch targets, viewport sync & overflow guards
│   ├── 11-accessibility.md            # Keyboard, ARIA, focus-visible, reduced-motion & audit gaps
│   └── 12-implementation-workflow.md  # Framework-agnostic 6-phase adoption & QA workflow
├── references/
│   ├── components/                    # Detailed specs for buttons, cards, inputs, navigation & sections
│   ├── screenshots/                   # 1440px desktop captures + visual reference index
│   ├── interactions/                  # Hover states, buttons, command palette, modals & dropdowns
│   └── mobile/                        # 390px mobile hero, glass drawer & stacked deck captures
├── assets/
│   ├── INVENTORY.md                   # SHA-256 audit of copied vs excluded portfolio assets
│   ├── logo/                          # favicon.svg & ai-logo.png
│   ├── backgrounds/                   # hero-poster.jpg & boot-poster.jpg
│   ├── icons/                         # icons.svg sprite & icon library documentation
│   ├── images/                        # ai-logo-poster.webp
│   └── textures/                      # Procedural CSS/WebGL/Three.js surface documentation
└── examples/
    ├── buttons.md                     # Pure CSS/HTML & Tailwind/React optical button recipes
    ├── cards.md                       # Interactive glass cards, KPI grids & Level 3 modal shells
    ├── navigation.md                  # Floating capsule navbar, mobile drawer & command palette
    └── page-layouts.md                # Sticky hero, recessed contact form, mobile deck & AI layout
```

### Quick Navigation Links

- **Agent Entry Points:** [`AGENTS.md`](AGENTS.md) &middot; [`CLAUDE.md`](CLAUDE.md) &middot; [`GEMINI.md`](GEMINI.md) &middot; [`.github/copilot-instructions.md`](.github/copilot-instructions.md)
- **Master Specification:** [`instructions/00-master-instructions.md`](instructions/00-master-instructions.md) &middot; [`01 Philosophy`](instructions/01-design-philosophy.md) &middot; [`02 Colors`](instructions/02-color-system.md) &middot; [`03 Typography`](instructions/03-typography.md) &middot; [`04 Buttons`](instructions/04-buttons.md) &middot; [`05 Cards`](instructions/05-cards.md) &middot; [`06 Glass`](instructions/06-glass-effects.md) &middot; [`07 Micro-Depth`](instructions/07-neumorphism.md) &middot; [`08 Motion`](instructions/08-animations.md) &middot; [`09 Layouts`](instructions/09-layouts.md) &middot; [`10 Responsive`](instructions/10-responsive-design.md) &middot; [`11 Accessibility`](instructions/11-accessibility.md) &middot; [`12 Workflow`](instructions/12-implementation-workflow.md)
- **Visual QA & Examples:** [`references/screenshots/`](references/screenshots/README.md) &middot; [`references/interactions/`](references/interactions/README.md) &middot; [`references/mobile/`](references/mobile/README.md) &middot; [`assets/INVENTORY.md`](assets/INVENTORY.md) &middot; [`examples/`](examples/)
- **Contributing:** [`.github/CONTRIBUTING.md`](.github/CONTRIBUTING.md)

---

## License, Third-Party Attribution & Brand Policy

- **MIT License:** All original documentation, AI instruction files, optical CSS specifications, examples, and SVG assets authored in **Saquib UI** are open-source under the [MIT License](LICENSE) (`Copyright (c) 2026 Saquib Sarfaraz`).
- **Third-Party Packages & Fonts:** Optional or referenced upstream libraries — including `@ybouane/liquidglass`, `three`, `framer-motion`, `lenis`, `lucide-react`, `react-icons`, `tailwindcss`, `clsx`, `tailwind-merge`, and Google Fonts (`Inter`, `Space Grotesk`) — remain governed by their own respective upstream licenses.
- **Brand & Personal Content Policy:** Saquib UI extracts the **visual and optical design language** of Saquib OS. When shipping your own products, do **not** copy Saquib Sarfaraz's personal biography, resume, personal projects, or `Saquib OS` identity, and replace [`assets/logo/favicon.svg`](assets/logo/favicon.svg) with your own brand mark.
