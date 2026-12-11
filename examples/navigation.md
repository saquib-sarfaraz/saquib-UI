# Liquid Glass Navigation Examples

Production-ready implementations of the floating Liquid Glass navigation capsule, responsive slide-down mobile drawer, and `⌘K` Command Palette modal — provided in both **Semantic HTML + Vanilla CSS/JS** and **Tailwind CSS + React**.

**Visual References**
- Floating Liquid Glass Navbar: [desktop-navbar.png](../references/screenshots/desktop-navbar.png)
- Mobile Slide-Down Drawer: [mobile-navbar-drawer.png](../references/mobile/mobile-navbar-drawer.png)
- Command Palette Modal (`⌘K`): [command-palette-modal.png](../references/interactions/command-palette-modal.png)

---

## 1. Floating Glass Navbar & Mobile Slide-Down Drawer

Features:
- Centered `max-width: 1152px` (`max-w-6xl`) floating pill (`apple-glass-pill` + `apple-glass-edge` + `apple-specular-glare`)
- Scroll compression (`scale(0.98)` when scrolling down)
- Active link `.optical-active-pill` indicator
- Anchored mobile `.optical-dropdown` panel (`width: min(340px, calc(100vw - 24px))`) with `min-height: 44px` touch targets, 2-column `.mobile-navigation-grid`, Escape/outside-tap close, and sharp background preservation.

### Semantic HTML + Vanilla CSS + Vanilla JS

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <style>
    :root {
      --lg-deep-bg: #080A12;
      --lg-primary-text: #F5F6FA;
      --lg-silver-text: #C6CBD6;
      --lg-ease-expo: cubic-bezier(0.16, 1, 0.3, 1);
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 200vh;
      background: radial-gradient(circle at 50% 0%, #171A25 0%, var(--lg-deep-bg) 60%);
      color: var(--lg-primary-text);
      font-family: 'Inter', system-ui, sans-serif;
    }

    .lg-header {
      position: fixed;
      top: 0;
      left: 0;
      right: 0;
      z-index: 50;
      padding: 12px;
      pointer-events: none;
    }
    @media (min-width: 640px) { .lg-header { padding: 16px; } }

    .lg-nav-wrap {
      position: relative;
      width: 100%;
      max-width: 1152px;
      margin: 0 auto;
      pointer-events: auto;
    }

    .lg-nav-capsule {
      position: relative;
      z-index: 20;
      width: 100%;
      padding: 10px 16px;
      border-radius: 9999px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      overflow: hidden;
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
        inset 0 1.5px 1px 0 rgba(255, 255, 255, 0.38),
        inset 0 -1.5px 2px 0 rgba(0, 0, 0, 0.65);
      transition: all 0.3s var(--lg-ease-expo);
    }

    @media (min-width: 640px) { .lg-nav-capsule { padding: 10px 24px; } }
    .lg-nav-capsule.is-compact { padding-top: 6px; padding-bottom: 6px; transform: scale(0.98); }

    .lg-specular-glare {
      pointer-events: none;
      position: absolute;
      inset: 0;
      border-radius: inherit;
      background: linear-gradient(140deg, rgba(255,255,255,0.12) 0%, rgba(255,255,255,0.038) 24%, transparent 70%);
      -webkit-mask-image: linear-gradient(180deg, #000 0%, rgba(0,0,0,0.6) 35%, transparent 80%);
      mask-image: linear-gradient(180deg, #000 0%, rgba(0,0,0,0.6) 35%, transparent 80%);
      opacity: 0.72;
    }

    .lg-glass-edge::after {
      content: '';
      position: absolute;
      inset: 0;
      border-radius: inherit;
      padding: 1px;
      background: linear-gradient(140deg, rgba(255,255,255,0.48) 0%, rgba(255,255,255,0.22) 20%, rgba(198,203,214,0.12) 42%, rgba(116,123,139,0.04) 70%, rgba(255,255,255,0.26) 100%);
      -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
      mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
      -webkit-mask-composite: xor;
      mask-composite: exclude;
      pointer-events: none;
      opacity: 0.88;
    }

    .lg-brand {
      position: relative;
      z-index: 10;
      display: flex;
      align-items: center;
      gap: 10px;
      text-decoration: none;
      color: #FFFFFF;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-weight: 800;
      font-size: 14px;
    }

    .lg-brand-badge {
      width: 28px;
      height: 28px;
      border-radius: 9999px;
      display: grid;
      place-items: center;
      font-size: 12px;
      background: linear-gradient(45deg, #171A25, #414655, rgba(255,255,255,0.7));
      border: 1px solid rgba(255,255,255,0.3);
    }

    .lg-brand-version {
      font-size: 12px;
      font-weight: 400;
      color: var(--lg-silver-text);
    }

    .lg-desktop-links {
      display: none;
      align-items: center;
      gap: 4px;
      position: relative;
      z-index: 10;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: 12px;
    }
    @media (min-width: 1024px) { .lg-desktop-links { display: flex; } }

    .lg-nav-link {
      padding: 6px 12px;
      border-radius: 9999px;
      color: var(--lg-silver-text);
      text-decoration: none;
      border: 1px solid transparent;
      transition: all 0.2s ease;
    }
    .lg-nav-link:hover { color: #FFFFFF; }
    .lg-nav-link.is-active {
      color: #FFFFFF;
      font-weight: 700;
      background: linear-gradient(180deg, rgba(37,99,235,0.28) 0%, rgba(37,99,235,0.12) 50%, rgba(255,255,255,0.04) 100%);
      border-color: rgba(59,130,246,0.45);
      border-top-color: rgba(147,197,253,0.65);
      box-shadow: 0 2px 12px -1px rgba(37,99,235,0.35), inset 0 1px 1px 0 rgba(255,255,255,0.6);
    }

    .lg-nav-actions {
      position: relative;
      z-index: 10;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .lg-glass-btn {
      padding: 6px 14px;
      border-radius: 9999px;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: 12px;
      font-weight: 700;
      color: #FFFFFF;
      text-decoration: none;
      background: linear-gradient(180deg, rgba(255,255,255,0.11) 0%, rgba(255,255,255,0.035) 45%, rgba(255,255,255,0.015) 100%);
      border: 1px solid rgba(255,255,255,0.18);
      border-top-color: rgba(255,255,255,0.42);
      cursor: pointer;
    }

    .lg-cta-light {
      display: none;
      background: rgba(255,255,255,0.95);
      color: #080A12;
      font-weight: 800;
      box-shadow: 0 4px 16px rgba(255,255,255,0.25);
    }
    @media (min-width: 640px) { .lg-cta-light { display: inline-flex; } }

    .lg-menu-toggle {
      padding: 8px 10px;
    }
    @media (min-width: 1024px) { .lg-menu-toggle { display: none; } }

    /* Mobile Slide-Down Drawer */
    .lg-mobile-drawer {
      position: absolute;
      top: calc(100% + 8px);
      right: 0;
      width: min(340px, calc(100vw - 24px));
      max-height: calc(100dvh - 5.5rem);
      overflow-y: auto;
      padding: 16px;
      border-radius: 24px;
      z-index: 10;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      background: linear-gradient(170deg, rgba(255,255,255,0.1) 0%, rgba(255,255,255,0.02) 25%, rgba(16,19,29,0.95) 60%, rgba(10,12,20,0.98) 100%);
      backdrop-filter: blur(28px) saturate(180%);
      -webkit-backdrop-filter: blur(28px) saturate(180%);
      border: 1px solid rgba(255,255,255,0.18);
      border-top-color: rgba(255,255,255,0.4);
      box-shadow: 0 20px 50px rgba(0,0,0,0.85), inset 0 1.5px 1px 0 rgba(255,255,255,0.38);
      display: none;
      flex-direction: column;
      gap: 12px;
    }
    .lg-mobile-drawer.is-open { display: flex; }
    @media (min-width: 1024px) { .lg-mobile-drawer.is-open { display: none; } }

    .lg-drawer-grid {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 8px;
    }

    .lg-nested-row {
      min-height: 44px;
      padding: 10px 12px;
      border-radius: 12px;
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 12px;
      color: #E2E8F0;
      text-decoration: none;
      background: linear-gradient(165deg, rgba(255,255,255,0.065) 0%, rgba(255,255,255,0.018) 35%, rgba(23,26,37,0.55) 100%);
      border: 1px solid rgba(255,255,255,0.12);
      border-top-color: rgba(255,255,255,0.28);
    }
    .lg-nested-row.is-active {
      color: #FFFFFF;
      font-weight: 700;
      border-color: rgba(37,99,235,0.6);
      background: rgba(37,99,235,0.2);
    }
  </style>
</head>
<body>
  <header class="lg-header">
    <div class="lg-nav-wrap">
      <nav class="lg-nav-capsule lg-glass-edge" id="navCapsule" aria-label="Main Navigation">
        <div class="lg-specular-glare" aria-hidden="true"></div>

        <a href="#top" class="lg-brand">
          <div class="lg-brand-badge">N</div>
          <span>Nexus OS <span class="lg-brand-version">v3.0</span></span>
        </a>

        <div class="lg-desktop-links">
          <a href="#overview" class="lg-nav-link is-active">Overview</a>
          <a href="#systems" class="lg-nav-link">Systems</a>
          <a href="#topology" class="lg-nav-link">Topology</a>
          <a href="#metrics" class="lg-nav-link">Metrics</a>
          <a href="#docs" class="lg-nav-link">Docs</a>
        </div>

        <div class="lg-nav-actions">
          <button type="button" class="lg-glass-btn">Workspace Search</button>
          <a href="#console" class="lg-glass-btn lg-cta-light">Launch Console</a>
          <button
            type="button"
            class="lg-glass-btn lg-menu-toggle"
            id="drawerToggle"
            aria-label="Toggle Navigation Menu"
            aria-expanded="false"
          >
            ☰
          </button>
        </div>
      </nav>

      <div
        class="lg-mobile-drawer lg-glass-edge"
        id="mobileDrawer"
        role="dialog"
        aria-modal="true"
        aria-label="Mobile Navigation Menu"
      >
        <a href="#search" class="lg-nested-row"><strong>Workspace Search</strong><span>→</span></a>
        <div class="lg-drawer-grid">
          <a href="#overview" class="lg-nested-row is-active"><span>Overview</span><span>→</span></a>
          <a href="#systems" class="lg-nested-row"><span>Systems</span><span>→</span></a>
          <a href="#topology" class="lg-nested-row"><span>Topology</span><span>→</span></a>
          <a href="#metrics" class="lg-nested-row"><span>Metrics</span><span>→</span></a>
        </div>
      </div>
    </div>
  </header>

  <script>
    const capsule = document.getElementById('navCapsule');
    const toggle = document.getElementById('drawerToggle');
    const drawer = document.getElementById('mobileDrawer');
    let lastY = window.scrollY;

    window.addEventListener('scroll', () => {
      const y = window.scrollY;
      capsule.classList.toggle('is-compact', y > lastY && y > 100);
      lastY = y;
    }, { passive: true });

    const setDrawer = (open) => {
      drawer.classList.toggle('is-open', open);
      toggle.setAttribute('aria-expanded', String(open));
    };

    toggle.addEventListener('click', () => setDrawer(!drawer.classList.contains('is-open')));
    window.addEventListener('keydown', (e) => { if (e.key === 'Escape') setDrawer(false); });
    document.addEventListener('pointerdown', (e) => {
      if (!drawer.contains(e.target) && !toggle.contains(e.target)) setDrawer(false);
    });
    window.addEventListener('resize', () => { if (window.innerWidth >= 1024) setDrawer(false); });
  </script>
</body>
</html>
```

### Tailwind CSS + React Equivalent

```jsx
import { useState, useEffect, useRef } from 'react';
import { motion, AnimatePresence } from 'framer-motion';
import { Search, Menu, X, Terminal } from 'lucide-react';

const NAV_LINKS = [
  { id: 'overview', label: 'Overview' },
  { id: 'systems', label: 'Systems' },
  { id: 'topology', label: 'Topology' },
  { id: 'metrics', label: 'Metrics' },
  { id: 'docs', label: 'Docs' },
];

export function LiquidGlassNavbar({ onOpenSearch, onOpenConsole }) {
  const [activeId, setActiveId] = useState('overview');
  const [isScrollingDown, setIsScrollingDown] = useState(false);
  const [mobileOpen, setMobileOpen] = useState(false);
  const menuRef = useRef(null);

  useEffect(() => {
    let lastY = window.scrollY;
    const onScroll = () => {
      const currentY = window.scrollY;
      setIsScrollingDown(currentY > lastY && currentY > 100);
      lastY = currentY;
    };
    window.addEventListener('scroll', onScroll, { passive: true });
    return () => window.removeEventListener('scroll', onScroll);
  }, []);

  useEffect(() => {
    if (!mobileOpen) return;
    const onKey = (e) => e.key === 'Escape' && setMobileOpen(false);
    const onPointer = (e) => {
      if (menuRef.current?.contains(e.target)) return;
      if (e.target.closest('button[aria-label="Toggle Navigation Menu"]')) return;
      setMobileOpen(false);
    };
    window.addEventListener('keydown', onKey);
    document.addEventListener('pointerdown', onPointer);
    return () => {
      window.removeEventListener('keydown', onKey);
      document.removeEventListener('pointerdown', onPointer);
    };
  }, [mobileOpen]);

  return (
    <header className="fixed top-0 left-0 right-0 z-50 p-3 sm:p-4 pointer-events-none">
      <div className="w-full max-w-6xl mx-auto relative pointer-events-auto">
        <nav
          aria-label="Main Navigation"
          className={`w-full rounded-full apple-glass-pill apple-glass-edge transition-all duration-300 transform-gpu relative z-20 overflow-hidden backdrop-blur-2xl flex items-center justify-between ${
            isScrollingDown ? 'py-1.5 px-3 sm:px-5 scale-[0.98]' : 'py-2.5 px-4 sm:px-6 scale-100'
          }`}
        >
          <div className="apple-specular-glare" aria-hidden="true" />

          <a href="#overview" className="flex items-center gap-2.5 font-mono relative z-10 shrink-0 focus-visible:ring-2 focus-visible:ring-white rounded-full">
            <div className="w-7 h-7 rounded-full bg-gradient-to-tr from-[#171A25] via-[#414655] to-white/70 flex items-center justify-center text-white font-bold text-xs border border-white/30">
              N
            </div>
            <span className="font-extrabold text-sm text-white tracking-tight">
              Nexus OS <span className="text-xs text-[#C6CBD6] font-normal ml-0.5">v3.0</span>
            </span>
          </a>

          <div className="hidden lg:flex items-center gap-1 font-mono text-xs relative z-10">
            {NAV_LINKS.map((link) => {
              const isActive = activeId === link.id;
              return (
                <a
                  key={link.id}
                  href={`#${link.id}`}
                  onClick={() => setActiveId(link.id)}
                  className={`px-3 py-1.5 rounded-full transition-all relative focus-visible:ring-2 focus-visible:ring-white ${
                    isActive ? 'text-white font-bold' : 'text-[#C6CBD6] hover:text-white'
                  }`}
                >
                  {isActive && (
                    <motion.div
                      layoutId="navbarActivePill"
                      className="absolute inset-0 rounded-full optical-active-pill -z-10"
                      transition={{ type: 'spring', duration: 0.5 }}
                    />
                  )}
                  <span>{link.label}</span>
                </a>
              );
            })}
          </div>

          <div className="flex items-center gap-2 relative z-10 shrink-0">
            <button
              type="button"
              onClick={onOpenSearch}
              className="p-2 sm:px-3.5 sm:py-1.5 rounded-full apple-glass-btn text-white text-xs font-mono font-bold flex items-center gap-1.5 cursor-pointer focus-visible:ring-2 focus-visible:ring-white"
              aria-label="Open Workspace Search"
            >
              <Search className="w-3.5 h-3.5" />
              <span className="hidden sm:inline">Workspace Search</span>
            </button>

            <button
              type="button"
              onClick={onOpenConsole}
              className="hidden sm:flex px-4 py-1.5 rounded-full apple-glass-btn !bg-white/95 !text-black hover:!bg-white font-extrabold text-xs items-center gap-1.5 shadow-[0_4px_16px_rgba(255,255,255,0.25)] hover:scale-[1.02] active:scale-[0.98] cursor-pointer"
            >
              <Terminal className="w-3.5 h-3.5" />
              <span>Launch Console</span>
            </button>

            <button
              type="button"
              onClick={() => setMobileOpen(!mobileOpen)}
              className="lg:hidden p-2 rounded-full apple-glass-btn text-slate-200 hover:text-white cursor-pointer"
              aria-label="Toggle Navigation Menu"
              aria-expanded={mobileOpen}
            >
              {mobileOpen ? <X className="w-5 h-5" /> : <Menu className="w-5 h-5" />}
            </button>
          </div>
        </nav>

        <AnimatePresence>
          {mobileOpen && (
            <motion.div
              ref={menuRef}
              role="dialog"
              aria-modal="true"
              aria-label="Mobile Navigation Menu"
              initial={{ opacity: 0, y: -12 }}
              animate={{ opacity: 1, y: 0, transition: { duration: 0.35, ease: [0.16, 1, 0.3, 1] } }}
              exit={{ opacity: 0, y: -12, transition: { duration: 0.22, ease: [0.32, 0, 0.67, 0] } }}
              className="absolute top-[calc(100%+8px)] right-0 w-[min(340px,calc(100vw-24px))] max-h-[calc(100dvh-5.5rem)] overflow-y-auto overflow-x-hidden z-10 lg:hidden p-4 rounded-3xl optical-dropdown apple-glass-edge space-y-3 font-mono text-sm shadow-[0_20px_50px_rgba(0,0,0,0.85)] backdrop-blur-2xl"
            >
              <div className="apple-specular-glare" aria-hidden="true" />
              <div className="grid grid-cols-2 gap-2 relative z-10">
                {NAV_LINKS.map((link, index) => {
                  const isActive = activeId === link.id;
                  const isLastOdd = index === NAV_LINKS.length - 1 && NAV_LINKS.length % 2 === 1;
                  return (
                    <a
                      key={link.id}
                      href={`#${link.id}`}
                      onClick={() => { setActiveId(link.id); setMobileOpen(false); }}
                      className={`min-h-[44px] px-3 py-2.5 rounded-xl glass-nested-child text-xs flex items-center justify-between border ${
                        isLastOdd ? 'col-span-2' : ''
                      } ${
                        isActive
                          ? 'text-white border-[#2563EB]/60 bg-[#2563EB]/20 font-bold shadow-[0_0_12px_rgba(37,99,235,0.25)]'
                          : 'text-slate-200 border-white/10'
                      }`}
                    >
                      <span className="truncate">{link.label}</span>
                      <span className="text-[10px]">→</span>
                    </a>
                  );
                })}
              </div>
            </motion.div>
          )}
        </AnimatePresence>
      </div>
    </header>
  );
}
```

---

## 2. Command Palette Modal (`⌘K`)

Level 3 `.optical-modal-card` container (`blur(32px) saturate(180%) contrast(105%)`) over a `bg-black/80 backdrop-blur-sm` scrim, with real-time query filtering and keyboard hint footer.

### Semantic HTML + Vanilla CSS + Vanilla JS

```html
<div class="lg-cmd-overlay" id="cmdOverlay" hidden>
  <div class="lg-cmd-backdrop" id="cmdBackdrop"></div>
  <div class="lg-cmd-card lg-glass-edge" role="dialog" aria-modal="true" aria-label="Workspace Command Palette">
    <div class="lg-specular-glare" aria-hidden="true"></div>

    <div class="lg-cmd-header">
      <span class="lg-cmd-search-icon">⌕</span>
      <input type="text" id="cmdInput" class="lg-cmd-input" placeholder="Type a command or search..." />
      <button type="button" id="cmdClose" class="lg-cmd-close" aria-label="Close">✕</button>
    </div>

    <div class="lg-cmd-list" id="cmdList"></div>

    <div class="lg-cmd-footer">
      <div><kbd>↑↓</kbd> Navigate <kbd>↵</kbd> Select</div>
      <div><kbd>ESC</kbd> Close</div>
    </div>
  </div>
</div>

<style>
  .lg-cmd-overlay {
    position: fixed;
    inset: 0;
    z-index: 100;
    display: flex;
    align-items: flex-start;
    justify-content: center;
    padding: 80px 16px 0;
  }
  .lg-cmd-overlay[hidden] { display: none; }

  .lg-cmd-backdrop {
    position: fixed;
    inset: 0;
    background: rgba(0, 0, 0, 0.8);
    backdrop-filter: blur(4px);
  }

  .lg-cmd-card {
    position: relative;
    z-index: 10;
    width: 100%;
    max-width: 576px;
    border-radius: 16px;
    overflow: hidden;
    background: linear-gradient(170deg, rgba(255,255,255,0.095) 0%, rgba(255,255,255,0.02) 22%, rgba(16,19,29,0.94) 55%, rgba(8,10,18,0.98) 100%);
    backdrop-filter: blur(32px) saturate(180%) contrast(105%);
    -webkit-backdrop-filter: blur(32px) saturate(180%) contrast(105%);
    border: 1px solid rgba(255,255,255,0.18);
    border-top-color: rgba(255,255,255,0.44);
    box-shadow: 0 12px 30px -4px rgba(0,0,0,0.7), 0 36px 90px -15px rgba(0,0,0,0.95), inset 0 1.5px 1px 0 rgba(255,255,255,0.42);
  }

  .lg-cmd-header {
    position: relative;
    z-index: 1;
    display: flex;
    align-items: center;
    gap: 12px;
    padding: 14px 16px;
    border-bottom: 1px solid rgba(255,255,255,0.15);
    background: rgba(255,255,255,0.02);
  }

  .lg-cmd-input {
    width: 100%;
    background: transparent;
    border: none;
    outline: none;
    color: #FFFFFF;
    font-size: 14px;
    font-weight: 500;
  }

  .lg-cmd-close {
    padding: 6px 8px;
    border-radius: 8px;
    border: 1px solid rgba(255,255,255,0.18);
    background: rgba(255,255,255,0.08);
    color: #94A3B8;
    cursor: pointer;
  }
  .lg-cmd-close:hover { color: #FFFFFF; }

  .lg-cmd-list {
    position: relative;
    z-index: 1;
    max-height: 320px;
    overflow-y: auto;
    padding: 8px;
  }

  .lg-cmd-item {
    width: 100%;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 10px 14px;
    border-radius: 12px;
    border: 1px solid transparent;
    background: transparent;
    color: #E2E8F0;
    text-align: left;
    cursor: pointer;
  }
  .lg-cmd-item:hover {
    background: rgba(255,255,255,0.1);
    border-color: rgba(255,255,255,0.15);
    color: #FFFFFF;
  }

  .lg-cmd-footer {
    position: relative;
    z-index: 1;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 10px 16px;
    border-top: 1px solid rgba(255,255,255,0.15);
    background: rgba(0,0,0,0.2);
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    font-size: 11px;
    color: #94A3B8;
  }

  .lg-cmd-footer kbd {
    padding: 2px 6px;
    border-radius: 4px;
    background: rgba(255,255,255,0.1);
    border: 1px solid rgba(255,255,255,0.15);
    color: #E2E8F0;
  }
</style>

<script>
  const COMMANDS = [
    { label: 'Open Workspace Search', category: 'Workspace' },
    { label: 'Inspect Architecture Overview', category: 'Navigation' },
    { label: 'Trigger Deploy Preview', category: 'Deployments' },
    { label: 'Launch Console Session', category: 'Operations' },
  ];

  const overlay = document.getElementById('cmdOverlay');
  const input = document.getElementById('cmdInput');
  const list = document.getElementById('cmdList');

  const renderList = (q = '') => {
    const items = COMMANDS.filter((c) =>
      c.label.toLowerCase().includes(q.toLowerCase()) ||
      c.category.toLowerCase().includes(q.toLowerCase())
    );
    list.innerHTML = items.length
      ? items.map((c) => `<button type="button" class="lg-cmd-item"><span>${c.label}</span><small>${c.category}</small></button>`).join('')
      : `<div style="padding:24px;text-align:center;color:#94A3B8;font-size:12px;">No matching commands</div>`;
  };

  window.addEventListener('keydown', (e) => {
    if ((e.metaKey || e.ctrlKey) && e.key.toLowerCase() === 'k') {
      e.preventDefault();
      overlay.hidden = !overlay.hidden;
      if (!overlay.hidden) { input.value = ''; renderList(''); input.focus(); }
    } else if (e.key === 'Escape' && !overlay.hidden) {
      overlay.hidden = true;
    }
  });

  document.getElementById('cmdBackdrop').addEventListener('click', () => (overlay.hidden = true));
  document.getElementById('cmdClose').addEventListener('click', () => (overlay.hidden = true));
  input.addEventListener('input', (e) => renderList(e.target.value));
</script>
```

### Tailwind CSS + React Equivalent

```jsx
import { useState, useEffect } from 'react';
import { motion, AnimatePresence } from 'framer-motion';
import { Search, Layers, Terminal, Rocket, X, ExternalLink } from 'lucide-react';

const COMMAND_LIST = [
  { id: 'search', label: 'Open Workspace Search', category: 'Workspace', icon: Search },
  { id: 'arch', label: 'Inspect Architecture Overview', category: 'Navigation', icon: Layers },
  { id: 'deploy', label: 'Trigger Deploy Preview', category: 'Deployments', icon: Rocket },
  { id: 'console', label: 'Launch Console Session', category: 'Operations', icon: Terminal },
];

export function CommandPaletteModal({ isOpen, onClose, onSelect }) {
  const [query, setQuery] = useState('');

  useEffect(() => {
    const handleKey = (e) => {
      if (e.key === 'Escape' && isOpen) onClose();
    };
    window.addEventListener('keydown', handleKey);
    return () => window.removeEventListener('keydown', handleKey);
  }, [isOpen, onClose]);

  const filtered = COMMAND_LIST.filter(
    (item) =>
      item.label.toLowerCase().includes(query.toLowerCase()) ||
      item.category.toLowerCase().includes(query.toLowerCase())
  );

  return (
    <AnimatePresence>
      {isOpen && (
        <div className="fixed inset-0 z-[100] flex items-start justify-center pt-20 px-4">
          <motion.div
            initial={{ opacity: 0 }}
            animate={{ opacity: 1 }}
            exit={{ opacity: 0 }}
            onClick={onClose}
            className="fixed inset-0 bg-black/80 backdrop-blur-sm"
          />

          <motion.div
            initial={{ opacity: 0, scale: 0.96, y: -15 }}
            animate={{ opacity: 1, scale: 1, y: 0 }}
            exit={{ opacity: 0, scale: 0.96, y: -15 }}
            transition={{ duration: 0.15 }}
            className="relative w-full max-w-xl optical-modal-card apple-glass-edge rounded-2xl overflow-hidden z-10 backdrop-blur-3xl"
          >
            <div className="apple-specular-glare" aria-hidden="true" />

            <div className="flex items-center px-4 py-3.5 border-b border-white/15 gap-3 relative z-10 bg-white/[0.02]">
              <Search className="w-4 h-4 text-white shrink-0" />
              <input
                type="text"
                autoFocus
                placeholder="Type a command or search..."
                value={query}
                onChange={(e) => setQuery(e.target.value)}
                className="w-full bg-transparent text-white placeholder-slate-400 focus:outline-none text-sm font-medium"
              />
              <button
                type="button"
                onClick={onClose}
                className="apple-glass-btn text-slate-400 hover:text-white p-1.5 rounded-lg cursor-pointer"
                aria-label="Close"
              >
                <X className="w-4 h-4" />
              </button>
            </div>

            <div className="max-h-80 overflow-y-auto p-2 space-y-1 relative z-10">
              {filtered.map((item) => {
                const Icon = item.icon;
                return (
                  <button
                    key={item.id}
                    type="button"
                    onClick={() => { onSelect?.(item.id); onClose(); }}
                    className="w-full flex items-center justify-between px-3.5 py-2.5 rounded-xl hover:bg-white/10 border border-transparent hover:border-white/15 text-left group transition-all cursor-pointer"
                  >
                    <div className="flex items-center gap-3">
                      <div className="p-2 rounded-lg apple-glass-btn text-[#C6CBD6] group-hover:text-white">
                        <Icon className="w-4 h-4" />
                      </div>
                      <div>
                        <div className="text-sm font-medium text-slate-200 group-hover:text-white">
                          {item.label}
                        </div>
                        <div className="text-[10px] text-slate-400 uppercase tracking-wider font-mono">
                          {item.category}
                        </div>
                      </div>
                    </div>
                    <ExternalLink className="w-3.5 h-3.5 text-slate-500 group-hover:text-white opacity-0 group-hover:opacity-100 transition-opacity" />
                  </button>
                );
              })}
            </div>

            <div className="px-4 py-2.5 border-t border-white/15 bg-black/20 flex items-center justify-between text-[11px] text-slate-400 font-mono relative z-10">
              <div className="flex items-center gap-2">
                <span className="px-1.5 py-0.5 rounded bg-white/10 text-slate-200 border border-white/15">↑↓</span>
                <span>Navigate</span>
                <span className="px-1.5 py-0.5 rounded bg-white/10 text-slate-200 border border-white/15 ml-2">↵</span>
                <span>Select</span>
              </div>
              <div className="flex items-center gap-1">
                <span className="px-1.5 py-0.5 rounded bg-[#222633] text-[#C6CBD6] border border-[#414655]">ESC</span>
                <span>Close</span>
              </div>
            </div>
          </motion.div>
        </div>
      )}
    </AnimatePresence>
  );
}
```
