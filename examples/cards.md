# Liquid Glass Card Examples

Production-ready examples of the 3-level Liquid Glass card stack, blue-silver interactive hover refraction, 3D tilt, nested child containers, KPI metric tiles, and elevated modal surfaces — in both **Semantic HTML + Vanilla CSS** and **Tailwind CSS + React**.

**Visual References**
- Showcase & ecosystem cards: [desktop-projects-cards.png](../references/screenshots/desktop-projects-cards.png)
- Hover lift & edge highlight transitions: [card-hover-and-buttons.png](../references/interactions/card-hover-and-buttons.png)
- Modal surface hierarchy: [project-detail-modal.png](../references/interactions/project-detail-modal.png)

---

## 1. Interactive Ecosystem Service Card (`.glass-card` + `.project-card-interactive`)

Combines Level 1 optical glass (`blur(24px) saturate(160%)`), `.apple-specular-glare`, `.apple-glass-edge` masked border, blur-free `.glass-nested-child` tags, and blue-silver hover refraction.

### Semantic HTML + Vanilla CSS

```html
<!doctype html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <style>
    :root {
      --lg-ease-expo: cubic-bezier(0.16, 1, 0.3, 1);
    }

    body {
      margin: 0;
      min-height: 100vh;
      display: grid;
      place-items: center;
      padding: 24px;
      background: radial-gradient(circle at 20% 25%, #171A25 0%, #080A12 70%);
      color: #F5F6FA;
      font-family: 'Inter', system-ui, sans-serif;
    }

    .lg-card {
      position: relative;
      width: min(440px, 100%);
      padding: 28px;
      border-radius: 16px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      gap: 24px;
      overflow: hidden;
      background: linear-gradient(
        175deg,
        rgba(255, 255, 255, 0.065) 0%,
        rgba(255, 255, 255, 0.015) 25%,
        rgba(23, 26, 37, 0.72) 55%,
        rgba(12, 15, 23, 0.88) 100%
      );
      backdrop-filter: blur(24px) saturate(160%);
      -webkit-backdrop-filter: blur(24px) saturate(160%);
      border: 1px solid rgba(255, 255, 255, 0.13);
      border-top-color: rgba(255, 255, 255, 0.32);
      border-bottom-color: rgba(255, 255, 255, 0.06);
      box-shadow:
        0 4px 14px -2px rgba(0, 0, 0, 0.45),
        0 20px 48px -10px rgba(0, 0, 0, 0.78),
        inset 0 1px 1px 0 rgba(255, 255, 255, 0.32),
        inset 1px 0 1px 0 rgba(255, 255, 255, 0.08),
        inset 0 -1px 1.5px 0 rgba(0, 0, 0, 0.55);
      transition: transform 0.35s var(--lg-ease-expo),
                  border-color 0.35s var(--lg-ease-expo),
                  box-shadow 0.35s var(--lg-ease-expo);
    }

    .lg-card:hover {
      transform: translateY(-4px);
      border-color: rgba(59, 130, 246, 0.38);
      border-top-color: rgba(147, 197, 253, 0.65);
      box-shadow:
        0 12px 32px -4px rgba(0, 0, 0, 0.65),
        0 24px 60px -12px rgba(0, 0, 0, 0.85),
        0 0 30px rgba(37, 99, 235, 0.14),
        inset 0 1.5px 1px 0 rgba(255, 255, 255, 0.55),
        inset 0 -1px 2px 0 rgba(0, 0, 0, 0.65);
    }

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

    .lg-card:hover > .lg-specular-glare {
      opacity: 0.95;
    }

    .lg-card::after {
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

    .lg-card-content {
      position: relative;
      z-index: 1;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .lg-card-meta {
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: 10px;
    }

    /* Nested child surface (no nested backdrop-filter) */
    .lg-nested-chip {
      padding: 4px 10px;
      border-radius: 6px;
      background: linear-gradient(
        165deg,
        rgba(255, 255, 255, 0.065) 0%,
        rgba(255, 255, 255, 0.018) 35%,
        rgba(23, 26, 37, 0.55) 100%
      );
      border: 1px solid rgba(255, 255, 255, 0.12);
      border-top-color: rgba(255, 255, 255, 0.28);
      border-bottom-color: rgba(255, 255, 255, 0.06);
      box-shadow:
        0 4px 12px -2px rgba(0, 0, 0, 0.35),
        inset 0 1px 0 0 rgba(255, 255, 255, 0.26);
      color: #E2E8F0;
      font-weight: 700;
      transition: border-color 0.3s ease, color 0.3s ease;
    }

    .lg-card:hover .lg-tag-pill {
      border-color: rgba(59, 130, 246, 0.35);
      color: #F1F5F9;
    }

    .lg-status-live {
      display: inline-flex;
      align-items: center;
      gap: 6px;
      padding: 3px 10px;
      border-radius: 9999px;
      background: rgba(6, 78, 59, 0.4);
      border: 1px solid rgba(16, 185, 129, 0.3);
      color: #34D399;
      font-weight: 700;
    }

    .lg-card-title {
      margin: 0;
      font-size: 20px;
      font-weight: 800;
      color: #FFFFFF;
    }

    .lg-card-subtitle {
      margin: 2px 0 0;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: 12px;
      color: #E2E8F0;
    }

    .lg-card-desc {
      margin: 0;
      font-size: 12px;
      line-height: 1.6;
      color: #CBD5E1;
    }

    .lg-tag-row {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: 10px;
    }

    .lg-card-footer {
      position: relative;
      z-index: 1;
      padding-top: 16px;
      border-top: 1px solid rgba(255, 255, 255, 0.1);
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
      font-size: 12px;
    }

    .lg-link-action {
      color: #E2E8F0;
      font-weight: 700;
      text-decoration: none;
    }
    .lg-link-action:hover {
      color: #60A5FA;
    }

    .lg-pill-cobalt {
      padding: 6px 12px;
      border-radius: 9999px;
      background: #2563EB;
      color: #FFFFFF;
      font-size: 11px;
      font-weight: 700;
      text-decoration: none;
      box-shadow: 0 0 12px rgba(37, 99, 235, 0.35);
    }
    .lg-pill-cobalt:hover {
      background: #1D4ED8;
    }
  </style>
</head>
<body>
  <article class="lg-card">
    <div class="lg-specular-glare" aria-hidden="true"></div>

    <div class="lg-card-content">
      <div class="lg-card-meta">
        <span class="lg-nested-chip">Core Infrastructure</span>
        <span class="lg-status-live">● Production Live</span>
      </div>

      <div>
        <h3 class="lg-card-title">Edge Telemetry Pipeline</h3>
        <p class="lg-card-subtitle">Event-Driven Observability Mesh</p>
      </div>

      <p class="lg-card-desc">
        Low-latency WebSocket event bus aggregating distributed cluster heartbeats, structured audit logs, and automated anomaly alerts in real time.
      </p>

      <div class="lg-tag-row">
        <span class="lg-nested-chip lg-tag-pill">TypeScript</span>
        <span class="lg-nested-chip lg-tag-pill">WebSockets</span>
        <span class="lg-nested-chip lg-tag-pill">Node.js</span>
        <span class="lg-nested-chip lg-tag-pill">Redis Stream</span>
      </div>
    </div>

    <div class="lg-card-footer">
      <a href="#overview" class="lg-link-action">Architecture Overview →</a>
      <a href="#preview" class="lg-pill-cobalt">Deploy Preview ↗</a>
    </div>
  </article>
</body>
</html>
```

### Tailwind CSS + React Equivalent (with 3D Pointer Tilt)

```jsx
import { useState } from 'react';
import { motion } from 'framer-motion';
import { Eye, ExternalLink } from 'lucide-react';

export function InteractiveServiceCard({
  category = 'Core Infrastructure',
  status = 'Production Live',
  title = 'Edge Telemetry Pipeline',
  subtitle = 'Event-Driven Observability Mesh',
  description = 'Low-latency WebSocket event bus aggregating distributed cluster heartbeats, structured audit logs, and automated anomaly alerts in real time.',
  tags = ['TypeScript', 'WebSockets', 'Node.js', 'Redis Stream'],
  onInspect,
  onPreview,
}) {
  const [tilt, setTilt] = useState({ rotateX: 0, rotateY: 0, scale: 1 });

  const handleMouseMove = (e) => {
    const rect = e.currentTarget.getBoundingClientRect();
    const x = (e.clientX - rect.left) / rect.width - 0.5;
    const y = (e.clientY - rect.top) / rect.height - 0.5;
    setTilt({ rotateX: y * -10, rotateY: x * 10, scale: 1.02 });
  };

  return (
    <motion.article
      onMouseMove={handleMouseMove}
      onMouseLeave={() => setTilt({ rotateX: 0, rotateY: 0, scale: 1 })}
      animate={tilt}
      transition={{ type: 'spring', stiffness: 300, damping: 20 }}
      style={{ transformStyle: 'preserve-3d', perspective: 1000 }}
      className="p-7 rounded-2xl glass-card glass-card-hover apple-glass-edge project-card-interactive flex flex-col justify-between space-y-6 relative overflow-hidden"
    >
      <div className="apple-specular-glare" aria-hidden="true" />

      <div className="space-y-3 relative z-10">
        <div className="flex items-center justify-between">
          <span className="text-[10px] font-mono text-white px-2.5 py-0.5 rounded glass-nested-child font-extrabold">
            {category}
          </span>
          <span className="text-[10px] font-mono font-bold text-emerald-400 bg-emerald-950/40 border border-emerald-500/30 px-2 py-0.5 rounded-full flex items-center gap-1">
            <span className="w-1.5 h-1.5 rounded-full bg-emerald-400 animate-pulse" />
            <span>{status}</span>
          </span>
        </div>

        <div className="space-y-1">
          <h3 className="text-xl font-extrabold text-white">{title}</h3>
          <p className="text-xs font-mono text-slate-200 font-medium">{subtitle}</p>
        </div>

        <p className="text-slate-200 text-xs leading-relaxed">{description}</p>

        <div className="flex flex-wrap gap-1.5 pt-1">
          {tags.map((tag) => (
            <span
              key={tag}
              className="px-2.5 py-0.5 rounded-md glass-nested-child project-tag-pill text-[10px] font-mono text-slate-200 font-medium transition-all duration-300"
            >
              {tag}
            </span>
          ))}
        </div>
      </div>

      <div className="pt-4 border-t border-white/10 flex items-center justify-between font-mono text-xs relative z-10">
        <button
          type="button"
          onClick={onInspect}
          className="text-slate-200 hover:text-[#60A5FA] font-bold flex items-center gap-1 cursor-pointer transition-colors"
        >
          <span>Architecture Overview</span>
          <span>→</span>
        </button>

        <div className="flex items-center gap-1.5">
          <button
            type="button"
            onClick={onPreview}
            className="px-2.5 py-1 rounded-full apple-glass-btn text-white font-bold text-[11px] flex items-center gap-1 cursor-pointer"
          >
            <Eye className="w-3 h-3" />
            <span>Preview</span>
          </button>

          <a
            href="#deploy"
            className="px-2.5 py-1 rounded-full !bg-[#2563EB] hover:!bg-[#1D4ED8] text-white font-bold text-[11px] flex items-center gap-1 shadow-[0_0_12px_rgba(37,99,235,0.35)]"
          >
            <span>Deploy Preview</span>
            <ExternalLink className="w-3 h-3" />
          </a>
        </div>
      </div>
    </motion.article>
  );
}
```

---

## 2. Raised KPI Metric Grid (Level 2 `.apple-glass-pill`)

Matches `SelectedImpact.jsx`: 2-column mobile / 4-column desktop metric tiles using Level 2 raised surfaces and `#3B82F6` tabular figures.

### Semantic HTML + Vanilla CSS

```html
<div class="lg-metric-grid">
  <div class="lg-metric-card">
    <div class="lg-specular-glare" aria-hidden="true"></div>
    <div class="lg-metric-body">
      <div class="lg-metric-value">Sub-18ms</div>
      <div class="lg-metric-label">Edge Dispatch Latency</div>
      <p class="lg-metric-desc">P99 WebSocket fan-out across regional telemetry clusters.</p>
    </div>
    <div class="lg-metric-footer">Performance</div>
  </div>

  <div class="lg-metric-card">
    <div class="lg-specular-glare" aria-hidden="true"></div>
    <div class="lg-metric-body">
      <div class="lg-metric-value">99.98%</div>
      <div class="lg-metric-label">Cluster Uptime SLA</div>
      <p class="lg-metric-desc">Automated failover across multi-zone stateless workers.</p>
    </div>
    <div class="lg-metric-footer">Reliability</div>
  </div>
</div>

<style>
  .lg-metric-grid {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 12px;
  }
  @media (min-width: 1024px) {
    .lg-metric-grid { grid-template-columns: repeat(4, minmax(0, 1fr)); }
  }

  .lg-metric-card {
    position: relative;
    padding: 24px;
    border-radius: 24px;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    gap: 8px;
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
      inset 0 1.5px 1px 0 rgba(255, 255, 255, 0.38);
    transition: transform 0.3s cubic-bezier(0.16, 1, 0.3, 1), border-color 0.3s ease;
  }

  .lg-metric-card:hover {
    transform: translateY(-6px) scale(1.02);
    border-color: rgba(37, 99, 235, 0.4);
  }

  .lg-metric-body { position: relative; z-index: 1; }
  .lg-metric-value {
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    font-size: 32px;
    font-weight: 800;
    color: #3B82F6;
  }
  .lg-metric-card:hover .lg-metric-value { color: #60A5FA; }
  .lg-metric-label {
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    font-size: 12px;
    font-weight: 700;
    color: #E2E8F0;
    margin-top: 6px;
  }
  .lg-metric-desc {
    font-size: 12px;
    color: #94A3B8;
    line-height: 1.5;
    margin: 6px 0 0;
  }
  .lg-metric-footer {
    position: relative;
    z-index: 1;
    padding-top: 8px;
    border-top: 1px solid #222633;
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    font-size: 10px;
    text-transform: uppercase;
    letter-spacing: 0.05em;
    color: #94A3B8;
  }
</style>
```

### Tailwind CSS + React Equivalent

```jsx
import { motion } from 'framer-motion';
import { TrendingUp } from 'lucide-react';

const METRICS = [
  { id: 'latency', value: 'Sub-18ms', label: 'Edge Dispatch Latency', desc: 'P99 WebSocket fan-out across regional telemetry clusters.', category: 'Performance' },
  { id: 'uptime', value: '99.98%', label: 'Cluster Uptime SLA', desc: 'Automated failover across multi-zone stateless workers.', category: 'Reliability' },
  { id: 'nodes', value: '140+', label: 'Active Mesh Nodes', desc: 'Distributed edge workers executing zero-trust validation.', category: 'Scale' },
  { id: 'throughput', value: '48k/s', label: 'Events Processed', desc: 'Sustained ingestion rate with zero backpressure drop.', category: 'Throughput' },
];

export function MetricGrid() {
  return (
    <div className="grid grid-cols-2 lg:grid-cols-4 gap-3 text-left">
      {METRICS.map((item) => (
        <motion.div
          key={item.id}
          whileHover={{ y: -6, scale: 1.02 }}
          className="p-4 sm:p-6 rounded-2xl sm:rounded-3xl apple-glass-pill apple-glass-edge hover:border-[#2563EB]/40 space-y-2 shadow-xl backdrop-blur-2xl transition-all duration-300 group flex flex-col justify-between relative overflow-hidden"
        >
          <div className="apple-specular-glare" aria-hidden="true" />
          <div className="space-y-1.5 relative z-10">
            <div className="text-2xl sm:text-4xl font-extrabold text-[#3B82F6] font-mono tracking-tight group-hover:text-[#60A5FA] transition-colors flex items-center justify-between">
              <span>{item.value}</span>
              <TrendingUp className="w-4 h-4 text-[#3B82F6] opacity-0 group-hover:opacity-100 transition-opacity shrink-0" />
            </div>
            <div className="text-xs font-bold text-slate-200 font-mono leading-snug">
              {item.label}
            </div>
            <p className="text-[11px] sm:text-xs text-slate-400 leading-relaxed line-clamp-2">
              {item.desc}
            </p>
          </div>
          <div className="text-[9px] sm:text-[10px] font-mono uppercase tracking-wider text-slate-400 pt-1.5 border-t border-[#222633] group-hover:text-[#93C5FD] transition-colors relative z-10">
            {item.category}
          </div>
        </motion.div>
      ))}
    </div>
  );
}
```

---

## 3. Level 3 Elevated Modal Card (`.optical-modal-card`)

Uses the highest optical depth tier (`blur(32px) saturate(180%) contrast(105%)`, top border `rgba(255,255,255,0.44)`) with `.glass-nested-child` inner detail blocks and bottom action footer.

### Semantic HTML + Vanilla CSS

```html
<div class="lg-modal-backdrop" role="dialog" aria-modal="true" aria-label="Architecture Specification">
  <div class="lg-modal-card lg-glass-edge">
    <div class="lg-specular-glare" aria-hidden="true"></div>

    <header class="lg-modal-header">
      <div class="lg-modal-badges">
        <span class="lg-nested-chip">Core Runtime</span>
        <span class="lg-status-live">● Production Live</span>
      </div>
      <h2>Zero-Trust Mesh Gateway</h2>
      <p>Distributed Identity &amp; Edge Routing Plane</p>
    </header>

    <div class="lg-modal-body">
      <div class="lg-modal-split">
        <section class="lg-nested-panel">
          <h4>Engineering Challenge</h4>
          <p>Maintaining sub-15ms token verification across 14 edge regions without centralized lookup bottlenecks.</p>
        </section>
        <section class="lg-nested-panel">
          <h4>Technical Approach</h4>
          <p>Deployed rotating asymmetric keys to regional memory caches with optimistic replay protection.</p>
        </section>
      </div>
    </div>

    <footer class="lg-modal-footer">
      <a href="#preview" class="lg-pill-cobalt">Deploy Preview ↗</a>
      <button type="button" class="lg-link-action" style="background:none;border:none;cursor:pointer;">Press ESC to close</button>
    </footer>
  </div>
</div>

<style>
  .lg-modal-backdrop {
    position: fixed;
    inset: 0;
    z-index: 100;
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 24px;
    background: rgba(0, 0, 0, 0.85);
    backdrop-filter: blur(12px);
  }

  .lg-modal-card {
    position: relative;
    width: 100%;
    max-width: 768px;
    max-height: 85vh;
    overflow-y: auto;
    border-radius: 24px;
    color: #E2E8F0;
    background: linear-gradient(
      170deg,
      rgba(255, 255, 255, 0.095) 0%,
      rgba(255, 255, 255, 0.02) 22%,
      rgba(16, 19, 29, 0.94) 55%,
      rgba(8, 10, 18, 0.98) 100%
    );
    backdrop-filter: blur(32px) saturate(180%) contrast(105%);
    -webkit-backdrop-filter: blur(32px) saturate(180%) contrast(105%);
    border: 1px solid rgba(255, 255, 255, 0.18);
    border-top-color: rgba(255, 255, 255, 0.44);
    border-bottom-color: rgba(255, 255, 255, 0.07);
    box-shadow:
      0 12px 30px -4px rgba(0, 0, 0, 0.7),
      0 36px 90px -15px rgba(0, 0, 0, 0.95),
      inset 0 1.5px 1px 0 rgba(255, 255, 255, 0.42),
      inset 0 -2px 3px 0 rgba(0, 0, 0, 0.75);
  }

  .lg-modal-header {
    position: relative;
    z-index: 1;
    padding: 32px;
    background: rgba(255, 255, 255, 0.02);
    border-bottom: 1px solid rgba(255, 255, 255, 0.15);
  }
  .lg-modal-badges { display: flex; align-items: center; gap: 10px; font-family: ui-monospace, SFMono-Regular, Menlo, monospace; font-size: 12px; }
  .lg-modal-header h2 { margin: 12px 0 6px; font-size: 30px; font-weight: 800; color: #FFFFFF; }
  .lg-modal-header p { margin: 0; font-family: ui-monospace, SFMono-Regular, Menlo, monospace; font-size: 14px; color: #CBD5E1; }

  .lg-modal-body { position: relative; z-index: 1; padding: 32px; }
  .lg-modal-split { display: grid; grid-template-columns: 1fr; gap: 20px; }
  @media (min-width: 640px) { .lg-modal-split { grid-template-columns: 1fr 1fr; } }

  .lg-nested-panel {
    padding: 20px;
    border-radius: 16px;
    background: linear-gradient(165deg, rgba(255,255,255,0.065) 0%, rgba(255,255,255,0.018) 35%, rgba(23,26,37,0.55) 100%);
    border: 1px solid rgba(255, 255, 255, 0.12);
    border-top-color: rgba(255, 255, 255, 0.28);
    box-shadow: 0 4px 12px -2px rgba(0, 0, 0, 0.35), inset 0 1px 0 0 rgba(255, 255, 255, 0.26);
  }
  .lg-nested-panel h4 { margin: 0 0 8px; font-family: ui-monospace, SFMono-Regular, Menlo, monospace; font-size: 11px; text-transform: uppercase; color: #94A3B8; }
  .lg-nested-panel p { margin: 0; font-size: 13px; line-height: 1.6; color: #CBD5E1; }

  .lg-modal-footer {
    position: relative;
    z-index: 1;
    padding: 18px 32px;
    border-top: 1px solid rgba(255, 255, 255, 0.15);
    display: flex;
    align-items: center;
    justify-content: space-between;
  }
</style>
```

### Tailwind CSS + React Equivalent

```jsx
import { motion, AnimatePresence } from 'framer-motion';
import { X, ExternalLink, ShieldAlert, Cpu } from 'lucide-react';

export function ArchitectureModalCard({ isOpen, onClose }) {
  return (
    <AnimatePresence>
      {isOpen && (
        <div className="fixed inset-0 z-[100] flex items-center justify-center p-4 sm:p-6 overflow-y-auto text-left">
          <motion.div
            initial={{ opacity: 0 }}
            animate={{ opacity: 1 }}
            exit={{ opacity: 0 }}
            onClick={onClose}
            className="fixed inset-0 bg-black/85 backdrop-blur-md"
          />

          <motion.div
            initial={{ opacity: 0, scale: 0.96, y: 15 }}
            animate={{ opacity: 1, scale: 1, y: 0 }}
            exit={{ opacity: 0, scale: 0.96, y: 15 }}
            transition={{ type: 'spring', damping: 25, stiffness: 300 }}
            className="relative w-full max-w-3xl max-h-[85vh] optical-modal-card apple-glass-edge rounded-3xl overflow-y-auto z-10 text-slate-200"
          >
            <div className="apple-specular-glare" aria-hidden="true" />

            <div className="relative p-8 bg-white/[0.02] border-b border-white/15 z-10">
              <button
                type="button"
                onClick={onClose}
                className="apple-glass-btn absolute top-4 right-4 p-2 rounded-full text-slate-400 hover:text-white cursor-pointer"
                aria-label="Close"
              >
                <X className="w-4 h-4" />
              </button>

              <div className="space-y-2">
                <div className="flex items-center gap-3">
                  <span className="text-xs font-mono uppercase tracking-widest text-white font-semibold px-3 py-1 rounded-full glass-nested-child">
                    Core Runtime
                  </span>
                  <span className="text-xs font-mono text-emerald-400 px-3 py-1 rounded-full bg-emerald-950/40 border border-emerald-500/30 font-bold">
                    ● Production Live
                  </span>
                </div>
                <h2 className="text-3xl font-extrabold text-white tracking-tight">
                  Zero-Trust Mesh Gateway
                </h2>
                <p className="text-slate-300 text-base font-mono">
                  Distributed Identity &amp; Edge Routing Plane
                </p>
              </div>
            </div>

            <div className="p-6 sm:p-8 space-y-6 relative z-10">
              <div className="grid sm:grid-cols-2 gap-6">
                <div className="p-5 rounded-2xl glass-nested-child space-y-2">
                  <h4 className="text-xs font-mono uppercase tracking-wider text-slate-400 flex items-center gap-1.5 font-semibold">
                    <ShieldAlert className="w-4 h-4 text-white" /> Engineering Challenge
                  </h4>
                  <p className="text-xs md:text-sm text-slate-300 leading-relaxed">
                    Maintaining sub-15ms token verification across 14 edge regions without centralized lookup bottlenecks.
                  </p>
                </div>

                <div className="p-5 rounded-2xl glass-nested-child space-y-2">
                  <h4 className="text-xs font-mono uppercase tracking-wider text-slate-400 flex items-center gap-1.5 font-semibold">
                    <Cpu className="w-4 h-4 text-slate-300" /> Technical Approach
                  </h4>
                  <p className="text-xs md:text-sm text-slate-300 leading-relaxed">
                    Deployed rotating asymmetric keys to regional memory caches with optimistic replay protection.
                  </p>
                </div>
              </div>

              <div className="pt-4 border-t border-white/15 flex items-center justify-between gap-4">
                <a
                  href="#preview"
                  className="px-6 py-3 rounded-xl !bg-[#2563EB] hover:!bg-[#1D4ED8] text-white font-bold text-sm flex items-center gap-2 shadow-[0_0_20px_rgba(37,99,235,0.4)]"
                >
                  <span>Deploy Preview</span>
                  <ExternalLink className="w-4 h-4" />
                </a>

                <button
                  type="button"
                  onClick={onClose}
                  className="px-4 py-2 text-xs font-mono text-slate-400 hover:text-white cursor-pointer"
                >
                  Press ESC to close
                </button>
              </div>
            </div>
          </motion.div>
        </div>
      )}
    </AnimatePresence>
  );
}
```

