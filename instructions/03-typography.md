# 03 — Typography

> **Source Reference**: Verified from `index.html#L116-L128`, `tailwind.config.js#L6-L9`, `src/index.css#L22-L26,362,436-443`, `src/sections/*.jsx`, and `src/components/*.jsx`.

Typography in **SAQUIB UI** establishes an editorial-technical contrast: clean geometric sans-serif (`Inter`) drives bold display headlines and readable body prose, while system monospace (`font-mono`) gives OS badges, eyebrows, code snippets, numeric KPIs, buttons, and metadata a precision engineering cadence.

---

## 1. Font Families & Webfont Loading

### Configured Font Stacks (`tailwind.config.js#L6-L9` & `index.html#L116-L121`)
```js
// tailwind.config.js#L6-L9
fontFamily: {
  sans: ['Inter', 'sans-serif'],
  display: ['Space Grotesk', 'sans-serif'],
}
```

```html
<!-- index.html#L116-L121 -->
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link
  href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Space+Grotesk:wght@500;700&display=swap"
  rel="stylesheet"
/>
```

### Verified Font Family Usage Notes
1. **`font-sans` (`Inter`)**: Default root font (`App.jsx#L255` `font-sans antialiased`, `index.html#L128` `antialiased`). Used on all primary section headlines, modal titles, and body paragraphs.
   - *Weight Caveat*: Active headings extensively apply `font-extrabold` (`800`) and `font-black` (`900`), while `index.html#L119` requests `Inter` weights `300;400;500;600;700`. When implementing standalone builds, either load `800;900` from Google Fonts or expect browser-synthesized heavy weights.
2. **`font-mono` (System Monospace)**: **`tailwind.config.js` does not override `fontFamily.mono`**, and no monospace Google Font is imported. `font-mono` resolves to Tailwind CSS v3's default stack (`ui-monospace, SFMono-Regular, Menlo, Monaco, Consolas, "Liberation Mono", "Courier New", monospace`). It is the dominant UI voice for:
   - Navigation links, OS brand badge, theme pills, and action buttons
   - Eyebrow badges, status pills, timestamps, and tech stack chips
   - KPI numeric counters (`SelectedImpact.jsx`) and hero role subtitle (`Hero.jsx`)
   - Code blocks, CLI terminal, and search inputs (`WorkspaceSection.jsx`, `TerminalConsole.jsx`, `AIPage.jsx`, `Contact.jsx`)
3. **`font-display` (`Space Grotesk`)**: Loaded in `index.html` and mapped in `tailwind.config.js`, but used **only** in legacy/fallback components (`About.jsx#L33`, `GameZone.jsx#L112,137`, `ErrorFallback.jsx#L9`, `ProjectCard.jsx#L67`). All primary active sections use `font-sans` with `font-extrabold` or `font-black`.
4. **`font-serif`**: Used once for the italicized mission quote in `Footer.jsx#L21` (`text-sm md:text-base leading-relaxed italic font-serif`).

---

## 2. Responsive Type Scale & Hierarchy

Every size, weight, tracking, and line-height token below is verified verbatim from the source components:

| Role | Font Family | Tailwind Classes | Computed Size Range | Weight & Tracking | Primary Source Locations |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Hero H1 Display** | `font-sans` | `text-5xl sm:text-7xl md:text-8xl lg:text-9xl font-black tracking-tight leading-[0.95] uppercase` | `48px` → `72px` → `96px` → `128px` | `900`, `-0.025em`, `0.95` | `Hero.jsx#L172` |
| **Boot Title (`SAQUIB OS`)** | `font-sans` | `text-3xl sm:text-5xl font-black tracking-[0.28em] uppercase` | `30px` → `48px` | `900`, `0.28em` | `BootScreen.jsx#L551` |
| **Section H2 (Large)** | `font-sans` | `text-3xl sm:text-5xl font-extrabold tracking-tight` | `30px` → `48px` | `800`, `-0.025em` | `AboutMe.jsx#L84`, `SelectedImpact.jsx#L65`, `Projects.jsx#L36`, `Contact.jsx#L76` |
| **Section H2 (Standard)** | `font-sans` | `text-3xl sm:text-4xl font-extrabold tracking-tight` | `30px` → `36px` | `800`, `-0.025em` | `Experience.jsx#L42`, `Leadership.jsx#L116`, `Skills.jsx#L12`, `ProjectModal.jsx#L81`, `LivePreviewModal.jsx#L149`, `AIPage.jsx#L262` |
| **Section H2 (Compact)** | `font-sans` | `text-2xl sm:text-3xl font-extrabold tracking-tight` | `24px` → `30px` | `800`, `-0.025em` | `WorkspaceSection.jsx#L94`, `CurrentlyBuilding.jsx#L15`, `CurrentInternshipSpotlight.jsx#L32`, `ErrorFallback.jsx#L9` |
| **Legacy Display H2** | `font-display` | `font-display text-3xl md:text-4xl font-bold` | `30px` → `36px` | `700` | `About.jsx#L33` (`text-4xl`), `GameZone.jsx#L112` |
| **Hero Role Subtitle** | `font-mono` | `text-xl sm:text-2xl md:text-3xl font-extrabold tracking-tight` | `20px` → `24px` → `30px` | `800`, `-0.025em` | `Hero.jsx#L187` |
| **KPI Metric Figures** | `font-mono` | `text-2xl sm:text-4xl font-extrabold tracking-tight` | `24px` → `36px` | `800`, `-0.025em` | `SelectedImpact.jsx#L86` |
| **Feature Card H3 (XL)** | `font-sans` | `text-xl sm:text-2xl md:text-3xl font-extrabold tracking-tight` | `20px` → `24px` → `30px` | `800`, `-0.025em` | `Experience.jsx#L128`, `AboutMe.jsx#L124` (`text-2xl sm:text-3xl`) |
| **Card Title (MD/LG)** | `font-sans` | `text-lg sm:text-xl font-extrabold tracking-tight` / `text-xl font-extrabold` | `18px` → `20px` | `800` | `Leadership.jsx#L511`, `Projects.jsx#L374`, `PlayZoneModal.jsx#L297` |
| **Compact Card Title** | `font-sans` | `text-base sm:text-lg font-bold leading-snug` / `text-base font-extrabold` | `16px` → `18px` | `700` / `800`, `1.375` | `CurrentlyBuilding.jsx#L47`, `Leadership.jsx#L190`, `ArchitectureVisualizer.jsx#L77` |
| **Lead Bio / Scroll Reveal** | `font-sans` | `text-base sm:text-lg leading-relaxed font-normal` | `16px` → `18px` | `400`, `1.625` | `AboutMe.jsx#L19` |
| **Section Lead Subtitle** | `font-mono` | `text-sm sm:text-base font-mono` (`md:text-lg` in Hero) | `14px` → `16px` (`18px`) | `400`–`500` | `Hero.jsx#L192`, `AboutMe.jsx#L87`, `Experience.jsx#L45`, `Leadership.jsx#L120`, `Projects.jsx#L39` |
| **Body Copy (UI)** | `font-sans` | `text-xs sm:text-sm leading-relaxed` / `text-xs leading-relaxed` | `12px` → `14px` | `400`–`500`, `1.625` | `Experience.jsx#L191`, `Leadership.jsx#L200`, `AIMessage.jsx#L30,47`, `Projects.jsx#L288,382` |
| **Subsection Header** | `font-mono` | `text-xs font-mono uppercase tracking-wider font-bold` (or `text-sm`) | `12px`–`14px` | `700`, `0.05em` | `Projects.jsx#L276,340,453`, `ProjectModal.jsx#L112`, `SkillOrbit.jsx#L103` |
| **Section Eyebrow Pill** | `font-mono` | `text-xs font-mono uppercase tracking-widest font-bold` | `12px` | `700`, `0.1em` | `AboutMe.jsx#L81`, `SelectedImpact.jsx#L62`, `Leadership.jsx#L111`, `Projects.jsx#L33` |
| **Nav & Action Pills** | `font-mono` | `font-mono text-xs font-bold` / `font-extrabold` | `12px` | `700`–`800` | `Navbar.jsx#L144,187,200`, `Contact.jsx#L84,147` |
| **Code / CLI Output** | `font-mono` | `text-[11px] font-mono leading-snug` / `text-xs md:text-sm` | `11px`–`14px` | `400` | `WorkspaceSection.jsx#L162`, `TerminalConsole.jsx#L99` |
| **Card Eyebrows** | `font-mono` | `text-[10px] font-mono font-bold tracking-[0.16em] uppercase` | `10px` | `700`, `0.16em`–`0.35em` | `Leadership.jsx#L175,486` (`0.18em`), `BootScreen.jsx#L593` (`0.35em`), `ProjectCard.jsx#L62` (`0.3em`) |
| **Micro Badges / Chips** | `font-mono` | `text-[10px]` / `text-[9px]` (`sm:text-[10px]` or `sm:text-[11px]`) | `9px`–`11px` | `500`–`800` | `Projects.jsx#L70,136`, `TechTooltip.jsx#L71,77`, `SelectedImpact.jsx#L97`, `SocialProof.jsx#L54` |

---

## 3. Specialized Typography Effects

### 1. Gradient Clipping on Display Headlines
Used selectively on the secondary word(s) of section titles and hero headlines:
- **Hero Cyan-Silver (`Hero.jsx#L175`)**:
  `bg-gradient-to-r from-white via-slate-100 to-cyan-200 bg-clip-text text-transparent drop-shadow-[0_0_45px_rgba(34,211,238,0.35)]`
- **Monochromatic Silver (`Leadership.jsx#L117`, `GameZone.jsx#L114`)**:
  `bg-gradient-to-r from-white via-[#C6CBD6] to-[#747B8B] bg-clip-text text-transparent`
- **Slate-Silver (`SelectedImpact.jsx#L66`, `Projects.jsx#L37`, `WorkspaceSection.jsx#L95`, `Contact.jsx#L77`)**:
  `bg-gradient-to-r from-white via-slate-200 to-slate-400 bg-clip-text text-transparent`
- **Brushed Titanium Vertical (`BootScreen.jsx#L551`)**:
  `bg-gradient-to-b from-white via-[#BFC3C7] to-[#60656B] bg-clip-text text-transparent`
- **AI Search Chromatic (`AIPage.jsx#L263`)**:
  `bg-gradient-to-r from-cyan-400 via-purple-300 to-pink-400 bg-clip-text text-transparent`

### 2. Text Shadows & Optical Readability
- **Glass Button Legibility (`src/index.css#L362`)**: `.apple-glass-btn` / `.optical-glass-btn` applies `text-shadow: 0 1px 2px rgba(0, 0, 0, 0.5);` so crisp `#F5F6FA` text remains readable over shifting blurred backdrops.
- **Monochromatic Text Glow (`src/index.css#L436-L443`)**: `.text-glow-{cyan,orange,purple,yellow,magenta,indigo}` all emit `text-shadow: 0 0 25px rgba(255, 255, 255, 0.45);`.
- **Hero Drop Shadows (`Hero.jsx#L172,187,192`)**:
  - H1: `drop-shadow-[0_12px_40px_rgba(0,0,0,0.9)]`
  - Role: `drop-shadow-[0_0_25px_rgba(6,182,212,0.45)]`
  - Tagline: `drop-shadow-[0_2px_12px_rgba(0,0,0,0.85)]` with `text-balance`

### 3. Scroll-Driven Dual-Layer Reading Highlight (`src/sections/AboutMe.jsx#L8-L33`)
A `WordHighlightParagraph` pairs two identical stacked `<p>` nodes (`font-sans text-base sm:text-lg leading-relaxed font-normal`):
- Base layer: `text-slate-400/80`
- Top revealed layer: `text-white select-none pointer-events-none` clipped progressively via `clip-path: inset(0 ${val}% 0 0)` as the paragraph scrolls from `start 0.85` to `end 0.45`.

---

## 4. Base CSS Typography Rules for AI Agents

```css
/* Verified defaults from index.html#L128, src/index.css#L22-L26, and src/App.jsx#L255 */
body {
  background-color: #080A12;
  color: #F5F6FA;
  font-family: 'Inter', sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* Recommended complete Google Fonts import if using font-extrabold (800) & font-black (900) */
/* In source index.html#L119, Inter requests 300;400;500;600;700; adding 800;900 avoids browser synthesis */
```
