# 02 — Color System

> **Source Reference**: Verified from `src/index.css#L5-L24`, `tailwind.config.js#L10-L32`, `index.html#L7-L9`, `src/context/ThemeContext.jsx`, `src/components/AuroraBackground.jsx`, `src/components/BootScreen.jsx`, `src/components/HeroWaterRipple.jsx`, `src/components/TechBrandIcon.jsx`, `src/sections/*.jsx`, and `src/ai/**/*.jsx`.

The **SAQUIB UI** color system pairs a deep obsidian-graphite monochromatic foundation with directional white/black glass alpha stops and high-contrast semantic accents.

---

## 1. Core CSS Custom Properties & Tailwind Tokens

Defined verbatim in `src/index.css#L5-L16` and `tailwind.config.js#L10-L24`:

| CSS Variable (`src/index.css`) | Tailwind Key (`tailwind.config.js`) | Hex / Value | Verified Role & Usage |
| :--- | :--- | :--- | :--- |
| `--deep-bg` | `deepBg` | `#080A12` | Primary page canvas (`body`, `index.html` `theme-color`, section backgrounds, scrollbar track) |
| — | `void` | `#0B0D12` | Legacy deep void token (used in `GameZone.jsx#L177,203`, `ErrorFallback.jsx#L20`, `index.html#L128`) |
| `--secondary-bg` | `secondaryBg` | `#10131D` | Secondary recessed surface (`ArchitectureVisualizer`, `SkillOrbit` container, `AIPage` header/footer, `SocialProof` cards) |
| `--graphite-surface` | `graphiteSurface` | `#171A25` | Embedded opaque chip, icon well, badge, timeline pill, assistant bubble (`AIMessage.jsx`), section divider borders (`border-[#171A25]`) |
| `--raised-surface` | `raisedSurface` | `#222633` | Elevated neutral badge (`CurrentInternshipSpotlight`), scrollbar thumb, timeline background track, divider lines, user chat bubble (`AIMessage.jsx#L112`) |
| `--neutral-border` | `neutralBorder` | `#414655` | Standard hairline border on opaque `#171A25` / `#10131D` surfaces and inputs |
| `--highlight-border` | `highlightBorder` | `#747B8B` | Hover border state, scrollbar thumb hover, input placeholder text (`AIPage.jsx#L325`, `TerminalConsole.jsx#L148`), inactive indicator dots |
| `--muted-text` | `mutedText` | `#949BAA` | Tertiary metadata, uppercase eyebrows, timestamps, form labels, secondary terminal output |
| `--silver-text` | `silverText` | `#C6CBD6` | Secondary body prose, subtitle copy, inactive navigation links, badge labels |
| `--primary-text` | `primaryText` | `#F5F6FA` | Primary high-contrast body text (`body` default color, `.apple-glass-pill`, `.optical-glass-input`, `.apple-glass-btn`) |
| `--white-highlight` | `whiteHighlight` | `#FFFFFF` | Display headlines, active labels, pure highlights, primary solid inverted CTA backgrounds (`bg-white text-black` / `!bg-white/95 !text-black`) |
| — | `glass` | `rgba(255, 255, 255, 0.03)` | Base Tailwind glass token |
| — | `border` | `rgba(255, 255, 255, 0.08)` | Base Tailwind hairline border token |

```css
/* Verified :root declarations — src/index.css#L5-L16 */
:root {
  --deep-bg: #080A12;
  --secondary-bg: #10131D;
  --graphite-surface: #171A25;
  --raised-surface: #222633;
  --neutral-border: #414655;
  --highlight-border: #747B8B;
  --silver-text: #C6CBD6;
  --primary-text: #F5F6FA;
  --muted-text: #949BAA;
  --white-highlight: #FFFFFF;
}
```

---

## 2. Extended Surface & Backdrop Hexes Observed in Components

Beyond the core 10 `:root` tokens, components use specific dark slate/obsidian stops for gradient continuity and isolated views:

| Hex Value | Source Location | Usage Context |
| :--- | :--- | :--- |
| `#000000` | `BootScreen.jsx#L130,529,536`, `InBuzzPage.jsx#L510` | Pure black WebGL boot stage, radial vignette edge, video player frame |
| `#05070D` | `AuroraBackground.jsx#L5` | Bottom gradient stop (`from-[#080A12] via-[#0D101A] to-[#05070D]`) |
| `#050816` | `ArchitectureSection.jsx#L5`, `HeroWorkspace3D.jsx#L73,101,114` | Section backdrop & nested code-editor sub-panels |
| `#07090E` | `InBuzzPage.jsx#L300,431,447` | Full-screen video feed backdrop |
| `#090B1A` | `HeroWorkspace3D.jsx#L30` | `bg-[#090B1A]/90` interactive 3D workspace card |
| `#0A0C14` | `InCampusReelsModal.jsx#L54` | Reels modal container |
| `#0B0E17` | `InBuzzPage.jsx#L307` | `bg-[#0B0E17]/90` sticky media header |
| `#0D101A` | `AuroraBackground.jsx#L5`, `Projects.jsx#L64`, `Leadership.jsx#L480`, `ArchitectureVisualizer.jsx#L57`, `MobileTechStackDeck.jsx#L35` | Mid-stop ambient mesh & mobile stacked card deck opaque-glass surface |
| `#0E111A` | `Leadership.jsx#L168,280` | `bg-[#0e111a]/85` resting desktop timeline card |
| `#0E111B` | `InCampusReelsModal.jsx#L60` | Reels modal header bar |
| `#121624` | `Leadership.jsx#L167,279` | `bg-[#121624]/90` hovered desktop timeline card |
| `#24292E` | `Projects.jsx#L263,437`, `ProjectModal.jsx#L206` | `bg-[#24292E]/60` GitHub action pill tint |

### Cinematic Boot Screen Titanium Palette (`src/components/BootScreen.jsx#L9,155,551-593`)
`BootScreen.jsx` uses a dedicated grayscale titanium sub-palette (`#000000` Pure Black, `#17191B` Graphite progress track, `#909498` Procedural brushed base, `#BFC3C7` Metallic Silver text/progress end, `#F5F5F5` White progress core, `#60656B` bottom gradient stop on `SAQUIB OS` title).

---

## 3. Text & Border Hierarchy Mapping (Custom Hex vs. Tailwind `slate-*`)

Across `.jsx` components, custom tokens and Tailwind `slate` utilities are used interchangeably at equivalent contrast tiers:

| Contrast Tier | Custom Hex Token | Equivalent Tailwind Utilities Used in Source |
| :--- | :--- | :--- |
| **Pure Highlight / Headings** | `#FFFFFF` | `text-white` |
| **Primary Reading Text** | `#F5F6FA` | `text-slate-100`, `text-slate-200` |
| **Secondary Body / Subtitles** | `#C6CBD6` | `text-slate-300` |
| **Muted Metadata / Captions** | `#949BAA` | `text-slate-400`, `text-zinc-400` (legacy `text-gray-400`) |
| **Subtle / Placeholder / Disabled** | `#747B8B` | `text-slate-500`, `placeholder-slate-500` (legacy `text-gray-500`) |
| **Glass Hairline Borders** | `rgba(255, 255, 255, 0.08–0.48)` | `border-white/5`, `border-white/10`, `border-white/15`, `border-white/20`, `border-white/30`, `border-white/40` |

---

## 4. Semantic & Chromatic Accent Tokens

Chromatic colors are strictly scoped to functional roles:

### A. Electric Blue — Active States, Primary Interactive CTAs & Metrics
| Hex / RGBA | Tailwind Utility | Verified Usage (`src/`) |
| :--- | :--- | :--- |
| `#2563EB` | `!bg-[#2563EB]` / `border-[#2563EB]/*` | Primary "Live" demo buttons (`Projects.jsx#L166,251,425,491`, `ProjectModal.jsx#L194`), active category pill (`SkillOrbit.jsx#L52`), active mobile nav border (`Navbar.jsx#L335`), active node border (`ArchitectureVisualizer.jsx#L124`), pinned experience card border (`Experience.jsx#L95`) |
| `#1D4ED8` | `hover:!bg-[#1D4ED8]` | Hover state on `#2563EB` primary buttons |
| `#3B82F6` | `text-[#3B82F6]` / `border-[#3B82F6]` | Impact KPI numbers (`SelectedImpact.jsx#L86`), active target icon, pinned timeline node dot & top bar (`Experience.jsx#L80,86,104`), architecture arrow & protocol (`ArchitectureVisualizer.jsx#L79,94,145`) |
| `#60A5FA` | `text-[#60A5FA]` | Hover state on KPI numbers, inline spec links (`Projects.jsx#L328,404`), spec badge text (`ArchitectureVisualizer.jsx#L163,174`) |
| `#93C5FD` | `text-[#93C5FD]` | Link hover (`Projects.jsx#L328`), category hover (`SelectedImpact.jsx#L97`) |
| `rgba(37, 99, 235, 0.28)` / `0.12` / `0.35` | `.optical-active-pill` | `src/index.css#L260-L274`: Active nav/theme/toggle indicator gradient and outer glow |
| `rgba(59, 130, 246, 0.38–0.45)` | — | `.optical-active-pill` border (`0.45`), `.project-card-interactive:hover` border (`0.38`), `BootNetworkGraph.jsx` waveform & pulses (`rgba(59, 130, 246, ...)`), `AboutMe.jsx#L130` (`shadow-[0_0_10px_rgba(59,130,246,0.85)]`) |
| `rgba(147, 197, 253, 0.65)` | — | Top rim highlight on `.optical-active-pill` (`src/index.css#L268`) and `.project-card-interactive:hover` (`src/index.css#L93`) |

### B. Neural / Hero Cyan — Telemetry, AI Search & Specular Glints
- **Hero Stage (`Hero.jsx#L162,175,187,243`)**: `bg-cyan-400` (`shadow-[0_0_10px_rgba(34,211,238,0.9)]`), headline second-word gradient `from-white via-slate-100 to-cyan-200` (`drop-shadow-[0_0_45px_rgba(34,211,238,0.35)]`), role subtitle `text-cyan-400` (`drop-shadow-[0_0_25px_rgba(6,182,212,0.45)]`), scroll arrow `text-cyan-400`.
- **AI Search Workspace (`AIPage.jsx#L203,214,235,263`, `AIAnimatedEmblem.jsx#L45,49,53,93`, `AIChat.jsx#L62`, `AIMessage.jsx#L71,94`)**: `border-cyan-500/30`, `bg-cyan-500/10 text-cyan-400 border-cyan-500/20`, `bg-cyan-950/40 text-cyan-200`, `shadow-cyan-950/40`, `text-sky-400` links, and headline gradient `from-cyan-400 via-purple-300 to-pink-400` + emblem halo `from-cyan-500/20 via-purple-600/15 to-pink-500/20`.
- **WebGL Water Ripple (`HeroWaterRipple.jsx#L151-L153`)**:
  - Silver highlight: `vec3(0.96, 0.98, 1.0)`
  - Cyan glint: `vec3(0.18, 0.84, 0.96)`
  - Graphite tone: `vec3(0.48, 0.54, 0.62)`

### C. Live Status Emerald
- **Live / Production Badge**: `text-emerald-400 bg-emerald-950/40 border border-emerald-500/30 shadow-[0_0_12px_rgba(16,185,129,0.2)]` (`Projects.jsx#L77,214,362`, `ProjectModal.jsx#L70`)
- **Live Indicator / Pulse**: `bg-emerald-400 animate-pulse shadow-[0_0_8px_rgba(52,211,153,0.8)]` (`ArchitectureVisualizer.jsx#L41`), `bg-emerald-500/15 border-emerald-500/30 text-emerald-400` (`InCampusReelsModal.jsx#L62`), `bg-emerald-500/20 text-emerald-300 border-emerald-500/30` (`Footer.jsx#L46`), `bg-emerald-500 text-black` toast (`InCampusReelCard.jsx#L419`), `text-emerald-600` (`Contact.jsx#L156`).

### D. Error, Warning & Interactive Rose
- **Errors**: `bg-rose-500/20 border-rose-400/40 text-rose-300` (`Contact.jsx#L135`), `text-rose-400` (`TerminalConsole.jsx#L127`).
- **Interactive Like Active**: `bg-rose-500/25 border-rose-500 text-rose-400 shadow-[0_0_15px_rgba(244,63,94,0.4)]` (`InCampusReelCard.jsx#L296`).

### E. Third-Party Brand Icons (`src/components/TechBrandIcon.jsx#L27-L78`)
Official brand hex colors are used **exclusively** inside `<TechBrandIcon />` glyphs (`#61DAFB` React, `#F7DF1E` JS, `#3178C6` TS, `#06B6D4` Tailwind, `#E34F26` HTML5, `#1572B6` CSS3, `#0055FF` Framer, `#5FA04E` Node, `#777BB4` PHP, `#3776AB` Python, `#47A248` MongoDB, `#3448C5` Cloudinary, `#F05032` Git, `#F24E1E` Figma, `#646CFF` Vite, `#FF6C37` Postman, `#FFFFFF` Express/Socket.io/Vercel/GitHub/Next.js; plus `#0A66C2` LinkedIn icon in `Navbar.jsx#L369`).

---

## 5. Gradients & Glow Utilities

### Tailwind `backgroundImage` (`tailwind.config.js#L25-L32`)
```js
backgroundImage: {
  'glass-gradient':
    'linear-gradient(145deg, rgba(255, 255, 255, 0.07) 0%, rgba(255, 255, 255, 0.02) 100%)',
  'glow-gradient':
    'radial-gradient(circle at center, rgba(255, 255, 255, 0.08) 0%, transparent 70%)',
  'silver-beam':
    'linear-gradient(90deg, rgba(255, 255, 255, 0.15) 0%, rgba(255, 255, 255, 0.85) 50%, rgba(255, 255, 255, 0.15) 100%)',
}
```

### Tailwind `boxShadow` (`tailwind.config.js#L33-L36`)
- `shadow-neon`: `0 0 20px rgba(255, 255, 255, 0.15)`
- `shadow-card`: `0 8px 32px 0 rgba(0, 0, 0, 0.55)`

### Monochromatic Ambient Glow Overrides (`src/index.css#L426-L443`)
All `.radial-glow-{cyan,orange,purple,yellow,magenta,indigo}` classes resolve identically to:
```css
background: radial-gradient(circle, rgba(255, 255, 255, 0.07) 0%, rgba(8, 10, 18, 0) 70%);
```
And `.text-glow-{cyan,orange,purple,yellow,magenta,indigo}` resolve to:
```css
text-shadow: 0 0 25px rgba(255, 255, 255, 0.45);
```

### Inverted Primary CTA Fill Pattern
High-priority actions across `Hero.jsx#L207`, `Navbar.jsx#L200,377`, `Contact.jsx#L147`, `RecruiterDashboard.jsx#L65`, `LivePreviewModal.jsx#L208`, `PlayZoneModal.jsx#L312`, and `GameZone.jsx#L150` pair `.apple-glass-btn` with:
```html
class="apple-glass-btn !bg-white/95 !text-black hover:!bg-white font-extrabold"
```

---

## 6. Theme Switching State & Missing/Legacy Tokens

| Token / Feature | Source Location | Status |
| :--- | :--- | :--- |
| `data-theme="midnight" \| "aurora" \| "frost"` | `src/context/ThemeContext.jsx#L6-L20`, `src/components/ThemeSelector.jsx#L7-L11` | **State-only / CSS NOT IMPLEMENTED**: Sets `data-theme` on `<html>` (`aurora` default, `frost` if OS prefers light), but no `[data-theme=...]` CSS overrides exist in `src/index.css`. All themes render the `#080A12` obsidian palette. |
| `holoCyan` (`selection:bg-holoCyan`, `border-t-holoCyan`) | `index.html#L128`, `src/components/Loader.jsx#L4` | **UNDEFINED / LEGACY**: Not declared in `tailwind.config.js`. Active app root (`src/App.jsx#L255`) overrides selection with `selection:bg-white/20 selection:text-white`. |
