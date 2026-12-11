# Visual Reference Screenshots Index

Authentic headless-browser captures rendered directly from the unmodified `saquib-sarfaraz-1` Vite + React 19 application (`BootScreen` bypassed via `sessionStorage.setItem('saquib_os_booted', 'true')` so the main Liquid Glass interface renders immediately).

---

## 1. Desktop Viewports (`1440×900` CSS)

| File | Resolution (PNG) | Section / Route | Captured State & Verified CSS / Component Classes |
| :--- | :--- | :--- | :--- |
| [desktop-hero.png](./desktop-hero.png) | `1440×900` | `#hero` (`Hero.jsx`) | Full-bleed dark cyan particle backdrop (`hero-poster.jpg` / `hero-video.mp4`), `HeroWaterRipple` WebGL layer, `.apple-glass-pill` status badge, gradient display headline, white primary `.apple-glass-btn` + dark glass CTA, and floating `Navbar`. |
| [desktop-navbar.png](./desktop-navbar.png) | `2560×200` (`2×` crop of `1280×100` CSS) | `header > nav` (`Navbar.jsx`) | Floating capsule using `.apple-glass-pill`, `.apple-glass-edge`, `.apple-specular-glare`, `.optical-active-pill` active route highlight (`Workspace`), `.apple-glass-btn` action cluster (`🎮 Play Zone`, `AI Search`), and white `Resume` pill. |
| [desktop-projects-cards.png](./desktop-projects-cards.png) | `1440×900` | `#projects` (`Projects.jsx`) | 2-column Ecosystem grid (`AI Spend Audit`, `Campus Chat Engine`, `College Search API`, `XYXO Game Engine`) rendered with `.glass-card`, `.glass-card-hover`, `.apple-glass-edge`, `.project-card-interactive`, `.glass-nested-child` tech chips (`TechBrandIcon`), `.apple-glass-btn` (`Preview`, GitHub), and `#2563EB` `Live` CTA pills. |
| [desktop-skills-architecture.png](./desktop-skills-architecture.png) | `1440×900` | `#skills` (`Skills.jsx` / `SkillOrbit.jsx`) | Technical Matrix Liquid Glass panels: `#2563EB` active filter pill + `.apple-glass-btn` category filters, `.apple-glass-pill` segmented view toggle (`Grid View` / `Orbit View`), and 3-column `.glass-card.glass-card-hover.apple-glass-edge` skill cards (`TechTooltip`). |
| [desktop-contact-footer.png](./desktop-contact-footer.png) | `1440×900` | `#contact` + `footer` (`Contact.jsx`, `Footer.jsx`) | Contact `.apple-glass-pill` card with `.optical-glass-input` dark recessed fields and full-width white `.apple-glass-btn` submit button, paired with the `Footer` `.apple-glass-pill` mission card (`Developer Philosophy & Mission`) and bottom metadata/links bar. |
| [desktop-ai-workspace.png](./desktop-ai-workspace.png) | `1440×900` | `/ai` (`AIPage.jsx`) | Full-screen AI Search Workspace (`100dvh` / `#080A12`) featuring `backdrop-blur-2xl` header bar (`Return to Saquib OS`, `AI Search v3.0`, `NEURAL MODEL READY`), `AIAnimatedEmblem` (`ai-logo-poster.webp` / `ai-logo.png`), `AISuggestions` starter chips, and bottom sticky query bar. |

---

## 2. Mobile Viewports (`390×844` CSS, `2×` DPR)

| File | Resolution (PNG) | Section / State | Captured State & Verified CSS / Component Classes |
| :--- | :--- | :--- | :--- |
| [mobile-hero.png](../mobile/mobile-hero.png) | `780×1688` | `#hero` + mobile `Navbar` | Mobile `Navbar` (`lg:hidden`) showing monogram, `AI Search` icon button, and hamburger toggle inside `.apple-glass-pill`, stacked hero typography (`text-5xl`), and full-width pill buttons. |
| [mobile-navbar-drawer.png](../mobile/mobile-navbar-drawer.png) | `780×1688` | `Navbar.jsx` drawer open | `.saquib-os-navigation` anchored directly below navbar (`.optical-dropdown.apple-glass-edge`), `min-h-[44px]` `.glass-nested-child` action rows (`AI Search`, `Play Zone`, `InCampus InBuzz`), 2-column `.mobile-navigation-grid` (`col-span-2` on odd trailing item), and 3-button compact footer. |
| [mobile-cards-deck.png](../mobile/mobile-cards-deck.png) | `780×1688` | `#projects` (`MobilePortfolioStack.jsx`) | Native CSS `sticky` vertical card deck (`top: 76px`, ascending `zIndex: 10 + index`, `rounded-3xl bg-[#0D101A] border-white/20 backdrop-blur-2xl`) demonstrating `AI Spend Audit` sliding below/over `InCampus`. |

---

## 3. Interaction States (`1440×900` CSS)

| File | Resolution (PNG) | Triggered State | Verified Behavior & CSS / Component Classes |
| :--- | :--- | :--- | :--- |
| [card-hover-and-buttons.png](../interactions/card-hover-and-buttons.png) | `1440×900` | Pointer hover on `AI Spend Audit` card & `Preview` button | Shows `.project-card-interactive:hover` (`-4px` lift, blue-silver border `rgba(59,130,246,0.38)` / top `rgba(147,197,253,0.65)`, `rgba(37,99,235,0.14)` glow), `.apple-specular-glare` boost (`opacity: 0.95`), `.apple-glass-btn:hover`, and `CustomCursor` 44px interactive ring. |
| [command-palette-modal.png](../interactions/command-palette-modal.png) | `1440×900` | `CommandPalette` open (`isOpen={true}`) | Level 3 `.optical-modal-card.apple-glass-edge` (`backdrop-blur-3xl`) over `bg-black/80 backdrop-blur-sm` scrim, search input bar, `.apple-glass-btn` action icon tiles, and `↑↓ / ↵ / ESC` keyboard footer. |
| [project-detail-modal.png](../interactions/project-detail-modal.png) | `1440×900` | `ProjectModal` open (`View Details` clicked) | Level 3 `.optical-modal-card.apple-glass-edge` (`max-h-[85vh]`, `data-lenis-prevent`), `glass-nested-child` category badge & stack chips, emerald `Live Platform` indicator, and 2-column Challenge/Approach nested panels. |
| [theme-selector-and-dropdown.png](../interactions/theme-selector-and-dropdown.png) | `1440×900` | `TechTooltip` popover open + `SkillOrbit` pill toggle | Demonstrates `.optical-dropdown.apple-glass-edge` floating metadata popover (`HTML5 & CSS3` concepts in `.glass-nested-child` pills) alongside `.apple-glass-pill` segmented mode switcher (`Grid View` / `Orbit View`). *(Note: `ThemeSelector.jsx` exists in source but is not mounted in `Navbar.jsx`.)* |
