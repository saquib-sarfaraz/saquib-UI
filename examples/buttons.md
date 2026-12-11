# Liquid Glass Button Examples

Production-ready implementations of the Liquid Glass button hierarchy, segmented pill controls, and chip actions — provided in both **Semantic HTML + Vanilla CSS** and **Tailwind CSS + React**.

**Visual References**
- Button surfaces & hover elevation: [card-hover-and-buttons.png](../references/interactions/card-hover-and-buttons.png)
- Navbar action cluster: [desktop-navbar.png](../references/screenshots/desktop-navbar.png)

---

## 1. Action Button Hierarchy

Covers the four core button tiers:
1. **Primary Light CTA** (`"Launch Console"`): High-contrast solid white surface (`#FFFFFF` / `rgba(255,255,255,0.95)`) for the primary conversion action.
2. **Cobalt Accent CTA** (`"Deploy Preview"`): `#2563EB` solid accent with luminous shadow for live deployment actions.
3. **Optical Glass Button** (`"Architecture Overview"`): Multi-layered translucent slab with `blur(20px) saturate(160%)`, directional top rim (`0.42`), specular sheen, and prismatic edge mask.
4. **Disabled Optical Button** (`"Provisioning..."`): Attenuated `0.35` opacity with flattened shadow.

### Semantic HTML + Vanilla CSS

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <style>
    :root {
      --lg-deep-bg: #080A12;
      --lg-primary-text: #F5F6FA;
      --lg-accent-blue: #2563EB;
      --lg-accent-blue-hover: #1D4ED8;
      --lg-ease-expo: cubic-bezier(0.16, 1, 0.3, 1);
    }

    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;
      background: radial-gradient(circle at 30% 20%, #171A25 0%, var(--lg-deep-bg) 65%);
      font-family: 'Inter', system-ui, sans-serif;
      color: var(--lg-primary-text);
    }

    .lg-btn-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 12px;
      padding: 24px;
    }

    /* Base Optical Liquid Glass Button */
    .lg-glass-btn {
      position: relative;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      padding: 10px 18px;
      border-radius: 9999px;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: 12px;
      font-weight: 700;
      color: var(--lg-primary-text);
      text-decoration: none;
      text-shadow: 0 1px 2px rgba(0, 0, 0, 0.5);
      cursor: pointer;
      overflow: hidden;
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
      transition: all 0.22s var(--lg-ease-expo);
    }

    /* Specular curvature glare overlay */
    .lg-specular-glare {
      pointer-events: none;
      position: absolute;
      inset: 0;
      border-radius: inherit;
      background: linear-gradient(
        140deg,
        rgba(255, 255, 255, 0.12) 0%,
        rgba(255, 255, 255, 0.038) 24%,
        rgba(255, 255, 255, 0.008) 45%,
        transparent 70%
      );
      -webkit-mask-image: linear-gradient(180deg, #000 0%, rgba(0, 0, 0, 0.6) 35%, transparent 80%);
      mask-image: linear-gradient(180deg, #000 0%, rgba(0, 0, 0, 0.6) 35%, transparent 80%);
      opacity: 0.72;
      transition: opacity 0.35s ease;
    }

    /* Prismatic rim edge via masked ::after */
    .lg-glass-edge::after {
      content: '';
      position: absolute;
      inset: 0;
      border-radius: inherit;
      padding: 1px;
      background: linear-gradient(
        140deg,
        rgba(255, 255, 255, 0.48) 0%,
        rgba(255, 255, 255, 0.22) 20%,
        rgba(198, 203, 214, 0.12) 42%,
        rgba(116, 123, 139, 0.04) 70%,
        rgba(255, 255, 255, 0.26) 100%
      );
      -webkit-mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
      mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
      -webkit-mask-composite: xor;
      mask-composite: exclude;
      pointer-events: none;
      opacity: 0.88;
    }

    .lg-glass-btn:hover {
      background: linear-gradient(
        180deg,
        rgba(255, 255, 255, 0.17) 0%,
        rgba(255, 255, 255, 0.065) 45%,
        rgba(255, 255, 255, 0.025) 100%
      );
      border-color: rgba(255, 255, 255, 0.32);
      border-top-color: rgba(255, 255, 255, 0.6);
      border-bottom-color: rgba(255, 255, 255, 0.14);
      transform: translateY(-1.5px);
      box-shadow:
        0 8px 24px -4px rgba(0, 0, 0, 0.6),
        0 0 14px rgba(255, 255, 255, 0.06),
        inset 0 1px 1px 0 rgba(255, 255, 255, 0.58),
        inset 1px 0 1px 0 rgba(255, 255, 255, 0.14),
        inset 0 -1px 1.5px 0 rgba(0, 0, 0, 0.45);
    }

    .lg-glass-btn:hover > .lg-specular-glare {
      opacity: 0.95;
    }

    .lg-glass-btn:active {
      transform: translateY(0.5px) scale(0.985);
      box-shadow:
        0 2px 6px -1px rgba(0, 0, 0, 0.5),
        inset 0 2px 4px 0 rgba(0, 0, 0, 0.55),
        inset 0 -1px 0 0 rgba(255, 255, 255, 0.12);
    }

    .lg-glass-btn:focus-visible {
      outline: none;
      box-shadow:
        0 0 0 1.5px rgba(255, 255, 255, 0.7),
        0 4px 14px -2px rgba(0, 0, 0, 0.48),
        inset 0 1px 0 0 rgba(255, 255, 255, 0.45);
    }

    .lg-glass-btn:disabled {
      opacity: 0.35;
      cursor: not-allowed;
      transform: none;
      box-shadow: inset 0 1px 0 0 rgba(255, 255, 255, 0.15);
    }

    .lg-glass-btn > span {
      position: relative;
      z-index: 1;
    }

    /* High-Contrast Primary Light CTA */
    .lg-btn-primary {
      background: rgba(255, 255, 255, 0.95);
      color: #080A12;
      font-weight: 800;
      text-shadow: none;
      box-shadow: 0 4px 24px rgba(255, 255, 255, 0.28);
    }
    .lg-btn-primary:hover {
      background: #FFFFFF;
      color: #080A12;
      transform: translateY(-1.5px) scale(1.02);
      box-shadow: 0 8px 30px rgba(255, 255, 255, 0.36);
    }

    /* Cobalt Accent Live Action CTA */
    .lg-btn-cobalt {
      background: var(--lg-accent-blue);
      border-color: rgba(147, 197, 253, 0.4);
      color: #FFFFFF;
      font-weight: 800;
      box-shadow: 0 0 16px rgba(37, 99, 235, 0.4);
    }
    .lg-btn-cobalt:hover {
      background: var(--lg-accent-blue-hover);
      border-color: rgba(147, 197, 253, 0.65);
      box-shadow: 0 0 22px rgba(37, 99, 235, 0.55);
    }

    /* Circular Icon Button */
    .lg-icon-btn {
      padding: 8px;
      width: 36px;
      height: 36px;
    }
  </style>
</head>
<body>
  <div class="lg-btn-row">
    <a href="#console" class="lg-glass-btn lg-btn-primary">
      <span>Launch Console</span>
    </a>

    <a href="#preview" class="lg-glass-btn lg-btn-cobalt">
      <span>Deploy Preview</span>
    </a>

    <button type="button" class="lg-glass-btn lg-glass-edge">
      <div class="lg-specular-glare" aria-hidden="true"></div>
      <span>Architecture Overview</span>
    </button>

    <button type="button" class="lg-glass-btn lg-icon-btn" aria-label="Workspace Search">
      <div class="lg-specular-glare" aria-hidden="true"></div>
      <span>⌘</span>
    </button>

    <button type="button" class="lg-glass-btn" disabled>
      <span>Provisioning...</span>
    </button>
  </div>
</body>
</html>
```

### Tailwind CSS + React Equivalent

Requires the core optical utility classes (`.apple-glass-btn`, `.apple-glass-edge`, `.apple-specular-glare`) from your stylesheet (`src/index.css`).

```jsx
import { Terminal, ExternalLink, Layers, Search } from 'lucide-react';

export function LiquidGlassButtonGroup() {
  return (
    <div className="flex flex-wrap items-center gap-3 p-6 bg-[#080A12] rounded-3xl">
      {/* 1. Primary Light CTA */}
      <button
        type="button"
        className="px-6 py-2.5 rounded-full apple-glass-btn !bg-white/95 !text-black hover:!bg-white font-extrabold text-xs transition-all flex items-center gap-2 shadow-[0_4px_24px_rgba(255,255,255,0.28)] hover:scale-[1.02] active:scale-[0.98] focus-visible:ring-2 focus-visible:ring-white cursor-pointer"
      >
        <Terminal className="w-3.5 h-3.5 text-black" />
        <span>Launch Console</span>
      </button>

      {/* 2. Cobalt Accent Action */}
      <a
        href="#preview"
        className="px-5 py-2.5 rounded-full !bg-[#2563EB] hover:!bg-[#1D4ED8] text-white font-extrabold text-xs transition-all flex items-center gap-1.5 shadow-[0_0_16px_rgba(37,99,235,0.4)] cursor-pointer"
      >
        <span>Deploy Preview</span>
        <ExternalLink className="w-3.5 h-3.5" />
      </a>

      {/* 3. Secondary Optical Glass Button with Glare + Edge */}
      <button
        type="button"
        className="px-5 py-2.5 rounded-full apple-glass-btn apple-glass-edge text-[#F5F6FA] hover:text-white font-mono text-xs font-bold flex items-center gap-1.5 cursor-pointer focus-visible:ring-2 focus-visible:ring-white"
      >
        <div className="apple-specular-glare" aria-hidden="true" />
        <Layers className="w-3.5 h-3.5 relative z-10" />
        <span className="relative z-10">Architecture Overview</span>
      </button>

      {/* 4. Circular Icon Trigger */}
      <button
        type="button"
        aria-label="Workspace Search"
        className="p-2.5 rounded-full apple-glass-btn text-slate-200 hover:text-white cursor-pointer focus-visible:ring-2 focus-visible:ring-white"
      >
        <Search className="w-4 h-4" />
      </button>

      {/* 5. Disabled State */}
      <button
        type="button"
        disabled
        className="px-5 py-2.5 rounded-full apple-glass-btn font-mono text-xs font-bold"
      >
        Provisioning...
      </button>
    </div>
  );
}
```

---

## 2. Segmented Pill Toggle (Refractive Active Pill)

Matches the system's `.apple-glass-pill` capsule housing an `.optical-active-pill` indicator that glides across options.

### Semantic HTML + Vanilla CSS

```html
<div class="lg-segmented-pill" role="tablist" aria-label="Workspace Views">
  <div class="lg-specular-glare" aria-hidden="true"></div>
  <button type="button" class="lg-seg-btn is-active" role="tab" aria-selected="true">Overview</button>
  <button type="button" class="lg-seg-btn" role="tab" aria-selected="false">Metrics</button>
  <button type="button" class="lg-seg-btn" role="tab" aria-selected="false">Topology</button>
</div>

<style>
  .lg-segmented-pill {
    position: relative;
    display: inline-flex;
    align-items: center;
    gap: 4px;
    padding: 4px;
    border-radius: 9999px;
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
      inset 0 1.5px 1px 0 rgba(255, 255, 255, 0.38);
    overflow: hidden;
  }

  .lg-seg-btn {
    position: relative;
    z-index: 1;
    padding: 6px 14px;
    border-radius: 9999px;
    border: 1px solid transparent;
    background: transparent;
    color: #C6CBD6;
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    font-size: 12px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.22s cubic-bezier(0.16, 1, 0.3, 1);
  }

  .lg-seg-btn:hover {
    color: #FFFFFF;
  }

  .lg-seg-btn.is-active {
    color: #FFFFFF;
    font-weight: 800;
    background: linear-gradient(
      180deg,
      rgba(37, 99, 235, 0.28) 0%,
      rgba(37, 99, 235, 0.12) 50%,
      rgba(255, 255, 255, 0.04) 100%
    );
    border-color: rgba(59, 130, 246, 0.45);
    border-top-color: rgba(147, 197, 253, 0.65);
    border-bottom-color: rgba(37, 99, 235, 0.25);
    box-shadow:
      0 2px 12px -1px rgba(37, 99, 235, 0.35),
      inset 0 1px 1px 0 rgba(255, 255, 255, 0.6),
      inset 0 -1px 1px 0 rgba(0, 0, 0, 0.3);
  }
</style>

<script>
  document.querySelectorAll('.lg-segmented-pill .lg-seg-btn').forEach((btn) => {
    btn.addEventListener('click', () => {
      const parent = btn.closest('.lg-segmented-pill');
      parent.querySelectorAll('.lg-seg-btn').forEach((item) => {
        item.classList.remove('is-active');
        item.setAttribute('aria-selected', 'false');
      });
      btn.classList.add('is-active');
      btn.setAttribute('aria-selected', 'true');
    });
  });
</script>
```

### Tailwind CSS + React Equivalent (with Framer Motion `layoutId`)

```jsx
import { useState } from 'react';
import { motion } from 'framer-motion';

const TABS = [
  { id: 'overview', label: 'Overview' },
  { id: 'metrics', label: 'Metrics' },
  { id: 'topology', label: 'Topology' },
];

export function SegmentedGlassControl() {
  const [activeTab, setActiveTab] = useState('overview');

  return (
    <div
      role="tablist"
      aria-label="Workspace Views"
      className="inline-flex items-center gap-1 p-1 rounded-full apple-glass-pill apple-glass-edge font-mono text-xs relative overflow-hidden"
    >
      <div className="apple-specular-glare" aria-hidden="true" />

      {TABS.map((tab) => {
        const isActive = activeTab === tab.id;
        return (
          <button
            key={tab.id}
            type="button"
            role="tab"
            aria-selected={isActive}
            onClick={() => setActiveTab(tab.id)}
            className={`relative px-3.5 py-1.5 rounded-full transition-colors z-10 cursor-pointer focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-white ${
              isActive ? 'text-white font-extrabold' : 'text-slate-300 hover:text-white font-semibold'
            }`}
          >
            {isActive && (
              <motion.div
                layoutId="segmentedActivePill"
                className="absolute inset-0 rounded-full optical-active-pill -z-10"
                transition={{ type: 'spring', duration: 0.5 }}
              />
            )}
            <span>{tab.label}</span>
          </button>
        );
      })}
    </div>
  );
}
```
