# Navigation Components Reference

Specification of the floating Liquid Glass navigation capsule, scroll-spy active pill, mobile slide-down navigation panel, theme selector, command palette modal, footer, and sub-route headers in `saquib-sarfaraz-1`.

**Visual References**
- Floating Liquid Glass Navbar: [desktop-navbar.png](../../screenshots/desktop-navbar.png)
- Mobile Navigation Drawer: [mobile-navbar-drawer.png](../../mobile/mobile-navbar-drawer.png)
- Command Palette (`⌘K`): [command-palette-modal.png](../../interactions/command-palette-modal.png)
- Theme Selector & Dropdown surfaces: [theme-selector-and-dropdown.png](../../interactions/theme-selector-and-dropdown.png)
- Footer & Philosophy Capsule: [desktop-contact-footer.png](../../screenshots/desktop-contact-footer.png)

---

## 1. Floating Liquid Glass Navbar (`src/components/Navbar.jsx`)

### Original Appearance & Anatomy
A fixed full-width wrapper (`pointer-events-none`) centering a max-width `max-w-6xl` floating capsule. The capsule dynamically compresses vertically when scrolling down (`isScrollingDown`) and highlights the active viewport section with a Framer Motion shared `layoutId="activePill"` refractive blue indicator.

```
<header className="fixed top-0 left-0 right-0 z-50 p-3 sm:p-4 pointer-events-none">
  <div className="w-full max-w-6xl mx-auto relative pointer-events-auto">
    <nav className="rounded-full apple-glass-pill apple-glass-edge backdrop-blur-2xl">
      <div className="apple-specular-glare" />
      ├─ Brand Cluster (w-7 h-7 badge + OS title + version)
      ├─ Desktop Link Strip (hidden lg:flex, 8 items, active .optical-active-pill)
      └─ Right Action Cluster (AI Search btn + Resume CTA + Mobile Menu toggle)
    </nav>
    [AnimatePresence: <div className="saquib-os-navigation lg:hidden optical-dropdown apple-glass-edge" />]
  </div>
</header>
```

### Exact Verified Specifications

| Element | Dimensions, Spacing & Radius | Colors, Blur & Typography |
| --- | --- | --- |
| **Header Wrapper (`L111`)** | `fixed top-0 left-0 right-0 z-50 p-3 sm:p-4` | `pointer-events-none transition-all duration-300` |
| **Nav Capsule (`L114-L122`)** | `w-full max-w-6xl mx-auto rounded-full` (`9999px`); Padding: Default `py-2.5 px-4 sm:px-6 scale-100`, Scrolled (`>40px`) `py-2 px-4 sm:px-6 scale-100`, Scrolling Down (`>100px`) `py-1.5 px-3 sm:px-5 scale-[0.98]` | `.apple-glass-pill.apple-glass-edge` (`blur(28px) saturate(180%) contrast(105%)` + `backdrop-blur-2xl`), `z-20 overflow-hidden transition-all duration-300 transform-gpu` |
| **Brand Emblem (`L128-L140`)** | `w-7 h-7 rounded-full`, `gap-2.5` | `bg-gradient-to-tr from-[#171A25] via-[#414655] to-white/70 border border-white/30 shadow-md`; text `font-mono font-extrabold text-sm text-white drop-shadow-[0_1px_2px_rgba(0,0,0,0.8)]` + version `text-xs text-[#C6CBD6] font-normal` |
| **Desktop Nav Links (`L143-L180`)** | `hidden lg:flex items-center gap-1`; items `px-3 py-1.5 rounded-full` | `font-mono text-xs`; Active: `text-white font-bold` + `.optical-active-pill` (`layoutId="activePill"`, spring `duration: 0.5`); Inactive: `text-[#C6CBD6] hover:text-white` |
| **Modal Nav Trigger (`L148-L158`)** | `px-3 py-1.5 rounded-full` | `.apple-glass-btn text-[#F5F6FA] hover:text-white font-bold shadow-sm` |
| **AI Search Trigger (`L185-L193`)** | `p-2 sm:px-3.5 sm:py-1.5 rounded-full gap-1.5` | `.apple-glass-btn text-white text-xs font-mono font-bold shadow-sm` |
| **Desktop Resume CTA (`L196-L204`)** | `hidden sm:flex px-3.5 sm:px-4 py-1.5 rounded-full gap-1.5` | `.apple-glass-btn !bg-white/95 !text-black hover:!bg-white font-extrabold text-xs shadow-[0_4px_16px_rgba(255,255,255,0.25)]` |
| **Mobile Toggle (`L207-L214`)** | `lg:hidden p-2 rounded-full` | `.apple-glass-btn text-slate-200 hover:text-white` |

### Scroll-Spy & Dismissal Behavior
- **Scroll-Spy (`L16-L48`)**: Tracks `['workspace', 'about', 'experience', 'leadership', 'projects', 'skills', 'contact']` with offset `window.scrollY + window.innerHeight * 0.35 >= el.offsetTop - 100`.
- **Smooth Scroll (`L61-L73`)**: Uses `window.lenis.scrollTo(el, { offset: -60, duration: 1.2 })`, falling back to `el.scrollIntoView({ behavior: 'smooth' })`.
- **Keyboard & Focus**: All interactive nav links/buttons apply `focus:outline-none focus-visible:ring-2 focus-visible:ring-white`.
- **Responsive Breakpoints**: Desktop nav strip visible at `lg:` (`>= 1024px`). Mobile drawer auto-closes on `window.innerWidth >= 1024`, `Escape` key, or `pointerdown` outside `menuRef`.

---

## 2. Mobile Navigation Drawer (`.saquib-os-navigation`)

### Original Appearance & Anatomy
Anchored directly below the floating nav capsule (`top: calc(100% + 8px); right: 0`), never blurring or dimming the underlying page. Uses `.optical-dropdown.apple-glass-edge` (`src/index.css:181-198`, `473-528`).

### Exact Verified Specifications
- **Surface (`.optical-dropdown`)**: `linear-gradient(170deg, rgba(255,255,255,0.1) 0%, rgba(255,255,255,0.02) 25%, rgba(16,19,29,0.95) 60%, rgba(10,12,20,0.98) 100%)`, `backdrop-filter: blur(28px) saturate(180%)`, `border: 1px solid rgba(255,255,255,0.18)`, top rim `rgba(255,255,255,0.4)`, shadow `0 16px 45px -8px rgba(0,0,0,0.85), inset 0 1.5px 1px 0 rgba(255,255,255,0.38)`.
- **Geometry (`src/index.css:473-505`)**: `width: min(340px, calc(100vw - 24px))`, `max-height: calc(100dvh - 5.5rem)` (`5rem` below `640px`), `overflow-y: auto; overflow-x: hidden; z-index: 10`, `p-4 rounded-3xl space-y-3`.
- **Motion (`Navbar.jsx:226-242`)**: Slides from `opacity: 0, y: -12` to `opacity: 1, y: 0` (`duration: 0.35`, `ease: [0.16, 1, 0.3, 1]`; exit `0.22s`, `[0.32, 0, 0.67, 0]`; reduced-motion skips `y` travel with `0.15s`/`0.1s` fades).
- **Internal Structure**:
  1. **Header (`L248-L265`)**: Mini `w-5 h-5` emblem + uppercase title + `X` close icon (`p-1.5 rounded-full hover:bg-white/10`).
  2. **Primary Actions Stack (`L268-L316`)**: 3 full-width `min-h-[44px] px-3.5 py-2.5 rounded-xl glass-nested-child` buttons (`AI Search`, `Play Zone`, `InCampus InBuzz`).
  3. **2-Column Section Grid (`L319-L346`, `.mobile-navigation-grid`)**: `grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 8px`; each link `min-h-[44px] px-3 py-2.5 rounded-xl glass-nested-child`; last odd item spans 2 columns (`col-span-2`); active item gets `border-[#2563EB]/60 bg-[#2563EB]/20 font-bold shadow-[0_0_12px_rgba(37,99,235,0.25)]`.
  4. **Action Footer (`L349-L383`)**: 3 equal flex buttons (`flex-1 min-h-[40px] px-2 rounded-xl`) for GitHub, LinkedIn, and Resume.

---

## 3. Command Palette (`src/components/CommandPalette.jsx`)

- **Trigger**: Global `⌘K` / `Ctrl+K` keyboard listener (`L21-L25`) or `onOpenCommandPalette` callback. Locks body scroll and stops Lenis while open (`L12-L18`).
- **Backdrop (`L194`)**: `fixed inset-0 bg-black/80 backdrop-blur-sm`
- **Container (`L202`)**: `w-full max-w-xl optical-modal-card apple-glass-edge rounded-2xl overflow-hidden z-10 backdrop-blur-3xl` positioned at `pt-20 px-4`.
- **Animation (`L198-L201`)**: `initial={{ opacity: 0, scale: 0.96, y: -15 }}` -> `animate={{ opacity: 1, scale: 1, y: 0 }}` (`duration: 0.15`).
- **Result Rows (`L227-L259`)**: `max-h-80 overflow-y-auto p-2 space-y-1`. Each row: `px-3.5 py-2.5 rounded-xl hover:bg-white/10 border border-transparent hover:border-white/15`, leading `p-2 rounded-lg apple-glass-btn` icon box, `text-sm font-medium`, uppercase `[10px] font-mono` category, and hover-revealed `ExternalLink` icon (`opacity-0 group-hover:opacity-100`).
- **Keyboard Hint Footer (`L262-L273`)**: `px-4 py-2.5 border-t border-white/15 bg-black/20 text-[11px] font-mono` showing `↑↓`, `↵`, and `ESC` keycap badges. Note: Arrow-key row traversal inside the list is visually hinted in the footer, while `CommandPalette.jsx` currently binds `⌘/Ctrl+K` and `Escape` (arrow selection behavior `UNKNOWN` / unimplemented in JS).

---

## 4. Theme Selector (`src/components/ThemeSelector.jsx` & `src/context/ThemeContext.jsx`)

- **Status**: Defined in source and wired to `ThemeContext` (`saquib_os_theme` in `localStorage`, sets `data-theme="midnight | aurora | frost"` on `<html>`), though not mounted in `Navbar.jsx` or `App.jsx` and `src/index.css` does not define `[data-theme]` overrides.
- **Visual Spec**: Capsule `.apple-glass-pill.apple-glass-edge` (`p-1 gap-1 rounded-full font-mono text-xs`) with `.apple-specular-glare`. Contains 3 options (`Midnight`, `Aurora`, `Frost`); labels hidden below `lg:` (`hidden lg:inline`), icons always shown; active option mounts `motion.div` with `layoutId="themePill"` and `.optical-active-pill`.

---

## 5. Sub-Route Headers, Scroll Progress & Footer

### Scroll Progress Bar (`src/components/ScrollProgress.jsx`)
- `fixed top-0 left-0 right-0 h-[2.5px] z-[100] pointer-events-none`
- Fill: `bg-gradient-to-r from-white/30 via-white to-white/50 shadow-[0_0_12px_rgba(255,255,255,0.7)]`, driven by Framer `useScroll` + `useSpring(stiffness: 120, damping: 30, restDelta: 0.001)`.

### AI Workspace Header (`src/ai/pages/AIPage.jsx:188-240`)
- `px-3 py-2.5 sm:px-6 sm:py-4 border-b border-[#414655] bg-[#10131D]/90 backdrop-blur-2xl flex items-center justify-between`
- Back button (`rounded-full bg-[#171A25] border-[#414655] hover:border-[#747B8B]`), emblem + `AI Search` + version badge (`hidden sm:inline-flex`), clear history button (`RefreshCw`), and status pill (`bg-cyan-950/40 border-cyan-500/30 text-cyan-200`).

### InBuzz Feed Header & Dropdown (`src/components/incampus/InBuzzPage.jsx:307-425`, `src/index.css:531-556`)
- `h-14 sm:h-16 px-4 sm:px-8 border-b border-white/10 bg-[#0B0E17]/90 backdrop-blur-2xl`
- Responsive dropdown `.incampus-menu-dropdown`: `fixed top-[3.75rem] right-3 w-[min(300px,calc(100vw-24px))] z-[100]` on mobile (`< 640px`), switching to `absolute top-[calc(100%+8px)] right-0 w-[260px]` at `>= 640px`, styled with `.optical-dropdown.apple-glass-edge rounded-2xl p-2`.

### Footer (`src/components/Footer.jsx`)
- `py-16 px-4 sm:px-6 bg-[#080A12] border-t border-[#171A25]` (`max-w-4xl mx-auto space-y-8`)
- Top Philosophy Card: `p-6 md:p-8 rounded-3xl apple-glass-pill apple-glass-edge text-center shadow-xl` with `.apple-specular-glare`.
- Bottom Bar: `pt-4 border-t border-[#222633] flex flex-wrap items-center justify-between gap-4 text-xs font-mono text-slate-400` + live white dot (`animate-pulse`) + social links + scroll-to-top button (`p-2 rounded-full apple-glass-btn`).

---

## 6. Source File Index
- `src/index.css` (`L129-L154`, `L181-L198`, `L260-L274`, `L473-L556`)
- `src/components/Navbar.jsx`
- `src/components/CommandPalette.jsx`
- `src/components/ThemeSelector.jsx`
- `src/context/ThemeContext.jsx`
- `src/components/ScrollProgress.jsx`
- `src/components/Footer.jsx`
- `src/ai/pages/AIPage.jsx`
- `src/components/incampus/InBuzzPage.jsx`
