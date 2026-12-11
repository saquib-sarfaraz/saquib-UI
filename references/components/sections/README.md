# Page Sections & Architectural Layouts Reference

Catalog of every full-page section, atmospheric backdrop, modal workspace, and sub-route layout mounted in `saquib-sarfaraz-1`.

**Visual References**
- Hero stage: [desktop-hero.png](../../screenshots/desktop-hero.png)
- Projects & flagship showcase: [desktop-projects-cards.png](../../screenshots/desktop-projects-cards.png)
- Skills & architecture sections: [desktop-skills-architecture.png](../../screenshots/desktop-skills-architecture.png)
- Contact & footer sections: [desktop-contact-footer.png](../../screenshots/desktop-contact-footer.png)
- Full-screen AI workspace route (`/ai`): [desktop-ai-workspace.png](../../screenshots/desktop-ai-workspace.png)

---

## 1. Document Shell & Vertical Section Sequence (`src/App.jsx`)

The root application (`App.jsx:254-330`) wraps the page in `ThemeProvider` and `.relative.min-h-screen.font-sans.antialiased.overflow-x-clip.transition-colors.duration-700` over `body { background-color: #080A12; color: #F5F6FA; overflow-x: hidden; }` (`src/index.css:22-26`).

### Global Ambient & Chrome Stack
- **Scroll Progress (`ScrollProgress.jsx`)**: `fixed top-0 left-0 right-0 h-[2.5px] z-[100]`
- **Aurora Background (`AuroraBackground.jsx`)**: `fixed inset-0 z-[-1] pointer-events-none bg-gradient-to-b from-[#080A12] via-[#0D101A] to-[#05070D]` with 3 animated radial light blooms (`blur-[140px]`, `blur-[130px]`, `blur-[150px]`, 10s–14s infinite pulse) and a `4.5rem × 4.5rem` white 1px grid at `opacity-[0.04]`.
- **Navbar (`Navbar.jsx`)**: `fixed top-0 left-0 right-0 z-50`
- **Boot Overlay (`BootScreen.jsx`)**: `fixed inset-0 z-[99999]` (shown once per session unless `?boot=true` or `?replay=true`)
- **Custom Cursor (`CustomCursor.jsx`)**: `fixed inset-0 z-[9999]` (desktop fine-pointer only)

### Mounted Main Section Cadence (`<main>`, `App.jsx:308-321`)

| # | Section | Anchor ID | Container Max Width | Vertical Padding | Background & Divider | Source |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | **Hero** | `#hero` | `max-w-5xl` | `pt-24 pb-8` inside `h-[180vh] sm:h-[200vh]` | `#080A12` + video + vignettes | `src/sections/Hero.jsx` |
| 2 | **WorkspaceSection** | `#workspace` | `max-w-3xl` | `py-6 sm:py-10 px-3 sm:px-6` | `#080A12`, `border-t border-[#171A25]` | `src/sections/WorkspaceSection.jsx` |
| 3 | **AboutMe** | `#about` | `max-w-6xl` | `py-24 px-4 sm:px-6` | `bg-gradient-to-b from-[#080A12] via-[#10131D] to-[#080A12]` | `src/sections/AboutMe.jsx` |
| 4 | **Experience** | `#experience` | `max-w-4xl` | `py-24 px-4 sm:px-6` | `#080A12`, `border-t border-[#171A25]` | `src/sections/Experience.jsx` |
| 5 | **SelectedImpact** | — | `max-w-5xl` | `py-20 px-4 sm:px-6` | `#080A12`, `border-t border-[#171A25]` | `src/sections/SelectedImpact.jsx` |
| 6 | **Leadership** | `#leadership` (`#journey`) | `max-w-7xl` | `py-24 px-4 sm:px-6` | `#080A12`, `border-t border-[#171A25]` | `src/sections/Leadership.jsx` |
| 7 | **Projects** | `#projects` | `max-w-5xl` | `py-20 px-4 sm:px-6` | `#080A12`, `border-t border-[#171A25]` | `src/sections/Projects.jsx` |
| 8 | **ArchitectureSection** | `#architecture` | `max-w-4xl` | `py-12 sm:py-16 md:py-20 px-3 sm:px-6` | `#050816` | `src/sections/ArchitectureSection.jsx` + `ArchitectureVisualizer.jsx` |
| 9 | **CurrentlyBuilding** | `#currently-building` | `max-w-4xl` | `py-16 px-4 sm:px-6` | `#080A12`, `border-t border-[#171A25]` | `src/sections/CurrentlyBuilding.jsx` |
| 10 | **Skills** | `#skills` | `max-w-5xl` | `py-20 px-4 sm:px-6` | `#080A12`, `border-t border-[#171A25]` | `src/sections/Skills.jsx` + `SkillOrbit.jsx` |
| 11 | **SocialProof** | — | `max-w-5xl` | `py-16 px-4 sm:px-6` | `#080A12`, `border-t border-[#171A25]` | `src/sections/SocialProof.jsx` |
| 12 | **Contact** | `#contact` | `max-w-5xl` | `py-24 px-4 sm:px-6` | `#080A12`, `border-t border-[#171A25]` | `src/sections/Contact.jsx` + `RecruiterDashboard.jsx` |

---

## 2. Detailed Section Layouts & Anatomy

### 1. Hero Stage (`src/sections/Hero.jsx`)
- **Scroll Architecture**: Outer `<section className="relative w-full h-[180vh] sm:h-[200vh]">` hosts a pinned `<div className="sticky top-0 h-screen w-full overflow-hidden flex flex-col justify-between items-center px-4 sm:px-8 pt-24 pb-8">`.
- **Z-Index Layering**:
  - `z-0`: Full-bleed `<video>` (`/hero-video.mp4`, poster `/hero-poster.jpg`) with scroll-linked scale (`1 -> 1.08`).
  - `z-[1]`: Dynamic dim veil (`#080A12`, opacity `0 -> 0.5`).
  - `z-[2]`: Top gradient vignette (`h-40`), bottom seamless blend vignette (`h-56`), and radial contrast wash (`rgba(8,10,18,0.25) -> 0.65`).
  - `z-[5]`: `HeroWaterRipple` WebGL canvas overlay.
  - `z-10`: Centered foreground hero block (`max-w-5xl my-auto text-center`) + bottom scroll cue (`Explore Architecture`).
- **Typography Scale**:
  - Status pill: `.apple-glass-pill border-white/20 px-3.5 py-1.5 rounded-full text-xs font-mono` with glowing `w-2 h-2 bg-cyan-400` dot.
  - Headline `<h1>`: `text-5xl sm:text-7xl md:text-8xl lg:text-9xl font-black tracking-tight leading-[0.95] uppercase` with `bg-gradient-to-r from-white via-slate-100 to-cyan-200 bg-clip-text text-transparent`.
  - Subtitle role: `text-xl sm:text-2xl md:text-3xl font-extrabold text-cyan-400 font-mono`.
  - Tagline: `text-sm sm:text-base md:text-lg font-mono text-slate-300 max-w-2xl`.

### 2. Spotlight IDE Workspace (`src/sections/WorkspaceSection.jsx`)
- **Header**: Compact eyebrow pill (`bg-[#171A25]/80 border-[#414655] text-[10px] font-mono`) + `text-2xl sm:text-3xl font-extrabold` heading.
- **IDE Card**: `max-w-3xl` `.apple-glass-pill.apple-glass-edge` container featuring 3-dot traffic light chrome, `Developer.tsx` breadcrumb, `Run` / `Copy` / `Console` glass toolbar buttons, `.glass-nested-child` code block with line numbers, animated collapsible console output drawer (`bg-[#10131D] border-[#222633]`), and tech chip footer strip.

### 3. About Me Split Grid (`src/sections/AboutMe.jsx`)
- **Header Anatomy**: Standard section eyebrow badge + `text-3xl sm:text-5xl font-extrabold` title + `text-sm sm:text-base font-mono` lead.
- **12-Column Grid (`grid-cols-1 lg:grid-cols-12 gap-8 items-stretch`)**:
  - **Left Column (`lg:col-span-5`)**: `.glass-card.apple-glass-edge p-8 rounded-3xl` housing floating circular portrait (`w-44 h-44 sm:w-52 sm:h-52`, `y: [0, -8, 0]` 5s loop), active blue availability banner (`.optical-active-pill`), and bottom university/location footer.
  - **Right Column (`lg:col-span-7`)**: Vertical stack (`space-y-6`) of: (1) `.glass-card` Professional Summary with 3 scroll-revealed `WordHighlightParagraph` blocks, (2) 2×2 `.glass-nested-child` quick-stat grid, and (3) `.glass-card` Primary Technical Stack badge cloud.

### 4. Experience Vertical Timeline (`src/sections/Experience.jsx`)
- **Track Structure**: `.relative ml-2 sm:ml-8 pl-6 sm:pl-12 space-y-8` with background `w-1 bg-[#222633]` vertical rail and scroll-animated `w-1 bg-gradient-to-b from-white via-slate-300 to-slate-500 shadow-[0_0_14px_rgba(255,255,255,0.7)]` fill bar.
- **Markers**: `-left-[22px] sm:-left-[46px] top-6 -translate-x-1/2 w-6 h-6 sm:w-7 sm:h-7 rounded-full border-2`. Pinned item uses `border-[#3B82F6]` + pinging blue core; past items use `border-[#747B8B]`.
- **Terminus Banner**: `p-8 rounded-3xl bg-[#171A25]/90 border border-[#414655] backdrop-blur-xl` with bouncing `Rocket` badge.

### 5. Selected Impact Metrics (`src/sections/SelectedImpact.jsx`)
- Centered header (`Target` eyebrow + `text-3xl sm:text-5xl` heading) above a `grid-cols-2 lg:grid-cols-4 gap-3` row of `.apple-glass-pill.apple-glass-edge` metric cards featuring animated count-up figures in `#3B82F6`.

### 6. Leadership Horizontal Timeline & Mobile Deck (`src/sections/Leadership.jsx`)
- **Desktop (`lg:block`, `>= 1024px`)**: `grid-cols-4 gap-6 xl:gap-8 items-center` over a full-width `1px` gradient central beam (`via-white/25`). Columns alternate above (`h-[260px] justify-end`) and below (`h-[260px] justify-start`) the central `w-4 h-4` node button, connected by `h-8 w-[1px]` vertical stems. Cards are wrapped in `<LiquidGlassElement>` + `.apple-glass-pill`.
- **Mobile (`lg:hidden`)**: Replaced by swipeable stacked deck (`minHeight: 440px`) with prev/next buttons and pagination dots.

### 7. Projects Showcase (`src/sections/Projects.jsx`)
- **Desktop (`hidden md:block space-y-16`)**:
  1. **Flagship Card**: Full-width `p-6 md:p-10 rounded-3xl` case study splitting into header/CTA bar and 2-column overview + architecture modules.
  2. **Ecosystem Grid**: `border-l-4 border-white/60 pl-3` subheading + `grid sm:grid-cols-2 gap-6` of `.glass-card.glass-card-hover.project-card-interactive` cards.
  3. **Learning Exercises**: `pt-6 border-t border-white/10` + `grid sm:grid-cols-2 gap-4` horizontal compact cards (`p-4 rounded-xl`).
- **Mobile (`md:hidden`)**: Replaced by `MobilePortfolioStack` sticky scroll deck.
- **Modals Mounted at Bottom**: `ProjectModal` (`max-w-3xl max-h-[85vh]`) and `LivePreviewModal` (`max-w-5xl h-[88vh]`).

### 8. Architecture Visualizer (`src/sections/ArchitectureSection.jsx` & `ArchitectureVisualizer.jsx`)
- Hosted in `bg-[#050816]` wrapper.
- Outer panel: `max-w-4xl mx-auto p-4 sm:p-6 md:p-8 rounded-3xl bg-[#10131D] border border-[#222633] shadow-2xl space-y-5 md:space-y-8`.
- **Desktop (`hidden md:block`)**: `grid-cols-5 gap-3` interactive pipeline nodes (`ArrowRight` connectors at `-right-2`) paired with a `p-6 rounded-2xl bg-[#171A25] border-[#222633]` detail specification card below.
- **Mobile (`md:hidden`)**: `MobilePortfolioStack` with auto-height sticky pipeline cards.

### 9. Currently Building (`src/sections/CurrentlyBuilding.jsx`)
- Centered eyebrow/heading (`text-2xl sm:text-3xl`) over `grid-cols-1 sm:grid-cols-2 gap-5 max-w-3xl mx-auto` of `p-6 rounded-2xl glass-card apple-glass-edge` cards.

### 10. Skills Matrix & Orbit (`src/sections/Skills.jsx` & `SkillOrbit.jsx`)
- Top filter bar (`All`, `Frontend`, `Backend`, `Database`, `Tools`) + `Grid View` / `Orbit View` segmented pill toggle.
- **Grid Mode**: Stacked categories with `border-l-2 border-white/60 pl-3` titles and `grid-cols-2 md:grid-cols-3 gap-2.5 sm:gap-3` `TechTooltip` cards.
- **Orbit Mode**: `min-h-[380px] rounded-3xl bg-[#10131D] border-[#222633]` container with central `w-24 h-24 rounded-full` core node, two counter-rotating rings (`240px` at `30s`, `340px` at `-45s`), and 8 trigonometric skill pills (`radius = 130px`).

### 11. Social Proof (`src/sections/SocialProof.jsx`)
- `grid-cols-2 lg:grid-cols-4 gap-3` credential cards (`bg-[#10131D] border-[#222633]`) followed by a full-width GitHub CTA banner (`flex-col sm:flex-row justify-between p-6 rounded-2xl bg-[#10131D]`).

### 12. Contact & Recruiter Dashboard (`src/sections/Contact.jsx` & `RecruiterDashboard.jsx`)
- Top card: `RecruiterDashboard` (`max-w-4xl p-6 md:p-8 rounded-3xl apple-glass-pill apple-glass-edge`) with 3-column metadata (`grid sm:grid-cols-3 gap-4`) and direct action CTAs.
- Bottom card: Contact form (`max-w-4xl p-8 sm:p-10 rounded-3xl apple-glass-pill apple-glass-edge`) with centered header and `max-w-xl` `.optical-glass-input` form.

---

## 3. Full-Screen Sub-Routes & Standalone/Legacy Sections

- **AI Search Route (`/ai`, `src/ai/pages/AIPage.jsx`)**: `fixed inset-0 z-[120] bg-[#080A12] flex flex-col justify-between` sized dynamically via `window.visualViewport` (`--vvh, 100dvh`). Contains sticky header (`L188`), scrollable `max-w-4xl` conversation viewport (`L243`) with `AIAnimatedEmblem` (`w-44 h-44` to `md:w-64 md:h-64`) + `AISuggestions` + `AIChat`, and sticky bottom prompt bar (`L302`).
- **InBuzz Video Route (`/inbuzz`, `src/components/incampus/InBuzzPage.jsx`)**: `fixed inset-0 z-[120] bg-[#07090E] flex flex-col` with `h-14 sm:h-16` header, centered portrait card (`sm:w-[440px] md:w-[480px] sm:h-[92vh] sm:max-h-[880px] sm:rounded-3xl`), `snap-y snap-mandatory` scroll container, and desktop right-edge prev/next controls (`right-8 xl:right-16`).
- **404 Not Found View (`App.jsx:212-241`)**: Centered `max-w-md p-8 rounded-3xl apple-glass-pill border-white/20` card over `AuroraBackground`.
- **Legacy / Unmounted Sections in Source**: `src/sections/About.jsx` (older `about-glass rounded-[40px]` bio layout), `src/sections/GameZone.jsx` (inline `#game` iframe wrapper superseded by `PlayZoneModal.jsx`), `src/components/CurrentInternshipSpotlight.jsx`, `src/sections/EngineeringJourney.jsx` (re-export of `Leadership`).

---

## 4. Source File Index
- `src/App.jsx`
- `src/components/AuroraBackground.jsx`
- `src/sections/Hero.jsx`, `WorkspaceSection.jsx`, `AboutMe.jsx`, `Experience.jsx`, `SelectedImpact.jsx`, `Leadership.jsx`, `Projects.jsx`, `ArchitectureSection.jsx`, `CurrentlyBuilding.jsx`, `Skills.jsx`, `SocialProof.jsx`, `Contact.jsx`
- `src/components/ArchitectureVisualizer.jsx`, `SkillOrbit.jsx`, `RecruiterDashboard.jsx`, `BootScreen.jsx`
- `src/ai/pages/AIPage.jsx`, `src/components/incampus/InBuzzPage.jsx`
- Legacy unmounted: `src/sections/About.jsx`, `src/sections/GameZone.jsx`, `src/sections/EngineeringJourney.jsx`, `src/components/CurrentInternshipSpotlight.jsx`
