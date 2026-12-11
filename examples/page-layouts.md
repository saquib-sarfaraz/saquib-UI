# Liquid Glass Page Layout Examples

Complete structural patterns for full-viewport sticky hero stages, recessed optical glass contact forms with editorial footers, mobile sticky scroll card decks, and `100dvh` AI workspace shells — in both **Semantic HTML + Vanilla CSS** and **Tailwind CSS + React**.

**Visual References**
- Sticky Hero layout: [desktop-hero.png](../references/screenshots/desktop-hero.png)
- Recessed form & footer capsule: [desktop-contact-footer.png](../references/screenshots/desktop-contact-footer.png)
- Full-height AI workspace shell: [desktop-ai-workspace.png](../references/screenshots/desktop-ai-workspace.png)
- Mobile sticky scroll card stack: [mobile-cards-deck.png](../references/mobile/mobile-cards-deck.png)

---

## 1. Sticky Full-Viewport Hero Stage

Matches the pinned `h-[180vh] sm:h-[200vh]` outer container with a `sticky top-0 h-screen` stage, top/bottom gradient contrast vignettes, radial wash, glass status badge, uppercase gradient headline, and dual CTA cluster.

### Semantic HTML + Vanilla CSS

```html
<section class="lg-hero-track">
  <div class="lg-hero-stage">
    <div class="lg-aurora-layer" aria-hidden="true"></div>
    <div class="lg-vignette-top" aria-hidden="true"></div>
    <div class="lg-vignette-bottom" aria-hidden="true"></div>
    <div class="lg-vignette-radial" aria-hidden="true"></div>

    <div class="lg-hero-content">
      <div class="lg-status-pill">
        <span class="lg-status-dot"></span>
        <span>Cluster Status • Ready to Deploy</span>
      </div>

      <h1 class="lg-hero-title">
        CLOUD <span class="lg-title-accent">PLATFORM</span>
      </h1>

      <p class="lg-hero-subtitle">Distributed Systems & Edge Runtime_</p>
      <p class="lg-hero-lead">
        Resilient multi-region orchestration with sub-20ms state synchronization and transparent optical UI telemetry.
      </p>

      <div class="lg-hero-actions">
        <a href="#architecture" class="lg-cta-primary">Architecture Overview</a>
        <a href="#preview" class="lg-cta-glass">Deploy Preview</a>
      </div>
    </div>

    <a href="#architecture" class="lg-scroll-cue">
      <span>Explore Infrastructure</span>
      <span>↓</span>
    </a>
  </div>
</section>

<style>
  .lg-hero-track {
    position: relative;
    width: 100%;
    height: 180vh;
    background: #080A12;
  }
  @media (min-width: 640px) { .lg-hero-track { height: 200vh; } }

  .lg-hero-stage {
    position: sticky;
    top: 0;
    height: 100vh;
    width: 100%;
    overflow: hidden;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    align-items: center;
    padding: 96px 16px 32px;
    text-align: center;
  }

  .lg-aurora-layer {
    position: absolute;
    inset: 0;
    background:
      radial-gradient(circle at 25% 20%, rgba(255, 255, 255, 0.045), transparent 55%),
      radial-gradient(circle at 80% 45%, rgba(34, 211, 238, 0.05), transparent 50%),
      linear-gradient(to bottom, #080A12, #0D101A, #05070D);
    z-index: 0;
  }

  .lg-vignette-top {
    position: absolute;
    inset: 0 0 auto 0;
    height: 160px;
    background: linear-gradient(to bottom, rgba(8, 10, 18, 0.9), rgba(8, 10, 18, 0.4), transparent);
    z-index: 2;
    pointer-events: none;
  }

  .lg-vignette-bottom {
    position: absolute;
    inset: auto 0 0 0;
    height: 224px;
    background: linear-gradient(to top, #080A12, rgba(8, 10, 18, 0.75), transparent);
    z-index: 2;
    pointer-events: none;
  }

  .lg-vignette-radial {
    position: absolute;
    inset: 0;
    background: radial-gradient(circle at center, rgba(8, 10, 18, 0.25) 0%, rgba(8, 10, 18, 0.65) 85%);
    z-index: 2;
    pointer-events: none;
  }

  .lg-hero-content {
    position: relative;
    z-index: 10;
    max-width: 1024px;
    margin: auto 0;
    display: flex;
    flex-direction: column;
    align-items: center;
  }

  .lg-status-pill {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    padding: 6px 14px;
    border-radius: 9999px;
    margin-bottom: 24px;
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    font-size: 12px;
    color: #E2E8F0;
    background: linear-gradient(175deg, rgba(255,255,255,0.09) 0%, rgba(16,19,29,0.88) 60%, rgba(10,12,20,0.95) 100%);
    border: 1px solid rgba(255, 255, 255, 0.2);
    backdrop-filter: blur(24px);
  }

  .lg-status-dot {
    width: 8px;
    height: 8px;
    border-radius: 9999px;
    background: #22D3EE;
    box-shadow: 0 0 10px rgba(34, 211, 238, 0.9);
  }

  .lg-hero-title {
    margin: 0;
    font-size: clamp(48px, 9vw, 120px);
    font-weight: 900;
    line-height: 0.95;
    letter-spacing: -0.03em;
    text-transform: uppercase;
    color: #FFFFFF;
  }

  .lg-title-accent {
    background: linear-gradient(to right, #FFFFFF, #F1F5F9, #A5F3FC);
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
  }

  .lg-hero-subtitle {
    margin: 24px 0 12px;
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    font-size: clamp(20px, 2.5vw, 30px);
    font-weight: 800;
    color: #22D3EE;
  }

  .lg-hero-lead {
    margin: 0;
    max-width: 640px;
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    font-size: clamp(14px, 1.5vw, 18px);
    line-height: 1.65;
    color: #CBD5E1;
  }

  .lg-hero-actions {
    display: flex;
    flex-wrap: wrap;
    justify-content: center;
    gap: 16px;
    padding-top: 32px;
  }

  .lg-cta-primary,
  .lg-cta-glass {
    padding: 14px 32px;
    border-radius: 9999px;
    font-size: 14px;
    text-decoration: none;
    transition: transform 0.25s cubic-bezier(0.16, 1, 0.3, 1);
  }

  .lg-cta-primary {
    background: rgba(255, 255, 255, 0.95);
    color: #080A12;
    font-weight: 800;
    box-shadow: 0 4px 30px rgba(255, 255, 255, 0.3);
  }
  .lg-cta-primary:hover { transform: translateY(-2px) scale(1.02); background: #FFFFFF; }

  .lg-cta-glass {
    background: linear-gradient(180deg, rgba(255,255,255,0.11) 0%, rgba(255,255,255,0.02) 100%);
    border: 1px solid rgba(255, 255, 255, 0.2);
    border-top-color: rgba(255, 255, 255, 0.42);
    color: #FFFFFF;
    font-weight: 700;
    backdrop-filter: blur(20px) saturate(160%);
  }
  .lg-cta-glass:hover { transform: translateY(-2px) scale(1.02); }

  .lg-scroll-cue {
    position: relative;
    z-index: 10;
    display: flex;
    flex-direction: column;
    align-items: center;
    gap: 6px;
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    font-size: 11px;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    color: #94A3B8;
    text-decoration: none;
  }
</style>
```

### Tailwind CSS + React Equivalent

```jsx
import { useRef } from 'react';
import { motion, useScroll, useTransform } from 'framer-motion';
import { ArrowDown, Layers, Rocket } from 'lucide-react';

export function StickyHeroStage() {
  const containerRef = useRef(null);
  const { scrollYProgress } = useScroll({
    target: containerRef,
    offset: ['start start', 'end start'],
  });

  const contentOpacity = useTransform(scrollYProgress, [0, 0.5, 0.85], [1, 0.95, 0]);
  const contentY = useTransform(scrollYProgress, [0, 0.85], [0, -45]);
  const contentScale = useTransform(scrollYProgress, [0, 0.85], [1, 0.96]);

  return (
    <section ref={containerRef} className="relative w-full h-[180vh] sm:h-[200vh] bg-[#080A12] select-none">
      <div className="sticky top-0 h-screen w-full overflow-hidden flex flex-col justify-between items-center px-4 sm:px-8 pt-24 pb-8">
        <div className="absolute inset-x-0 top-0 h-40 bg-gradient-to-b from-[#080A12]/90 via-[#080A12]/40 to-transparent pointer-events-none z-[2]" />
        <div className="absolute inset-x-0 bottom-0 h-56 bg-gradient-to-t from-[#080A12] via-[#080A12]/75 to-transparent pointer-events-none z-[2]" />
        <div className="absolute inset-0 bg-[radial-gradient(circle_at_center,rgba(8,10,18,0.25)_0%,rgba(8,10,18,0.65)_85%)] pointer-events-none z-[2]" />

        <motion.div
          style={{ opacity: contentOpacity, y: contentY, scale: contentScale }}
          className="relative z-10 max-w-5xl mx-auto w-full text-center flex flex-col items-center justify-center my-auto px-4"
        >
          <div className="mb-6">
            <span className="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full apple-glass-pill border border-white/20 text-xs font-mono text-slate-200 backdrop-blur-xl">
              <span className="w-2 h-2 rounded-full bg-cyan-400 animate-pulse shadow-[0_0_10px_rgba(34,211,238,0.9)]" />
              <span>Cluster Status • Ready to Deploy</span>
            </span>
          </div>

          <h1 className="text-5xl sm:text-7xl md:text-8xl lg:text-9xl font-black tracking-tight text-white leading-[0.95] uppercase">
            CLOUD <br className="sm:hidden" />
            <span className="bg-gradient-to-r from-white via-slate-100 to-cyan-200 bg-clip-text text-transparent">
              PLATFORM
            </span>
          </h1>

          <div className="pt-6 space-y-3 max-w-2xl mx-auto">
            <div className="text-xl sm:text-2xl md:text-3xl font-extrabold text-cyan-400 font-mono">
              Distributed Systems &amp; Edge Runtime<span className="text-white animate-pulse">_</span>
            </div>
            <p className="text-slate-300 text-sm sm:text-base md:text-lg font-mono leading-relaxed">
              Resilient multi-region orchestration with sub-20ms state synchronization and transparent optical UI telemetry.
            </p>
          </div>

          <div className="flex flex-wrap items-center justify-center gap-4 pt-8">
            <a
              href="#architecture"
              className="px-8 py-3.5 rounded-full apple-glass-btn !bg-white/95 !text-black hover:!bg-white font-extrabold text-xs sm:text-sm transition-all flex items-center gap-2.5 shadow-[0_4px_30px_rgba(255,255,255,0.3)] hover:-translate-y-0.5 hover:scale-[1.02]"
            >
              <Layers className="w-4 h-4 text-black" />
              <span>Architecture Overview</span>
            </a>

            <a
              href="#preview"
              className="px-8 py-3.5 rounded-full apple-glass-btn text-white font-bold text-xs sm:text-sm transition-all flex items-center gap-2.5 border-white/20 hover:-translate-y-0.5 hover:scale-[1.02]"
            >
              <Rocket className="w-4 h-4" />
              <span>Deploy Preview</span>
            </a>
          </div>
        </motion.div>

        <a href="#architecture" className="relative z-10 pb-2 flex flex-col items-center gap-2 text-[11px] font-mono text-slate-400 uppercase tracking-widest hover:text-white">
          <span>Explore Infrastructure</span>
          <ArrowDown className="w-4 h-4 text-cyan-400" />
        </a>
      </div>
    </section>
  );
}
```

---

## 2. Recessed Optical Form Section & Philosophy Footer

Uses Level 2 `.apple-glass-pill` containers paired with inverted `.optical-glass-input` cavities (dark top border/inset shadow + bright bottom edge highlight).

### Semantic HTML + Vanilla CSS

```html
<section class="lg-form-section">
  <div class="lg-glass-pill lg-glass-edge lg-form-card">
    <div class="lg-specular-glare" aria-hidden="true"></div>

    <div class="lg-form-header">
      <span class="lg-eyebrow-pill">Direct Channel</span>
      <h2>Request Provisioning Access</h2>
      <p>Submit cluster requirements or technical integration inquiries.</p>
    </div>

    <form class="lg-contact-form">
      <div class="lg-field-row">
        <label class="lg-field">
          <span>Requester Name</span>
          <input type="text" class="lg-recessed-input" placeholder="e.g. Alex Rivera" required />
        </label>
        <label class="lg-field">
          <span>Work Email</span>
          <input type="email" class="lg-recessed-input" placeholder="ops@example.com" required />
        </label>
      </div>

      <label class="lg-field">
        <span>Project / Cluster Scope</span>
        <input type="text" class="lg-recessed-input" placeholder="e.g. Multi-region telemetry rollout" />
      </label>

      <label class="lg-field">
        <span>Specification Notes</span>
        <textarea rows="4" class="lg-recessed-input" placeholder="Describe throughput targets, SLA requirements, or questions..." required></textarea>
      </label>

      <button type="submit" class="lg-submit-btn">Send Request</button>
    </form>
  </div>
</section>

<footer class="lg-footer">
  <div class="lg-glass-pill lg-glass-edge lg-footer-capsule">
    <div class="lg-specular-glare" aria-hidden="true"></div>
    <span class="lg-eyebrow-pill">Platform Principles</span>
    <p class="lg-quote">"Clarity, predictable latency, and zero-friction developer ergonomics across every surface."</p>
    <div class="lg-footer-meta">Nexus Core Systems • v3.0</div>
  </div>
</footer>

<style>
  .lg-form-section,
  .lg-footer {
    padding: 64px 16px;
    background: #080A12;
    border-top: 1px solid #171A25;
  }

  .lg-glass-pill {
    position: relative;
    max-width: 896px;
    margin: 0 auto;
    padding: 32px;
    border-radius: 24px;
    overflow: hidden;
    background: linear-gradient(175deg, rgba(255,255,255,0.09) 0%, rgba(255,255,255,0.02) 28%, rgba(16,19,29,0.88) 60%, rgba(10,12,20,0.95) 100%);
    backdrop-filter: blur(28px) saturate(180%) contrast(105%);
    -webkit-backdrop-filter: blur(28px) saturate(180%) contrast(105%);
    border: 1px solid rgba(255,255,255,0.15);
    border-top-color: rgba(255,255,255,0.38);
    box-shadow: 0 24px 55px -12px rgba(0,0,0,0.88), inset 0 1.5px 1px 0 rgba(255,255,255,0.38);
  }

  .lg-form-header {
    position: relative;
    z-index: 1;
    text-align: center;
    margin-bottom: 28px;
  }
  .lg-form-header h2 { margin: 12px 0 8px; color: #FFFFFF; font-size: 32px; font-weight: 800; }
  .lg-form-header p { margin: 0; color: #CBD5E1; font-family: ui-monospace, SFMono-Regular, Menlo, monospace; font-size: 13px; }

  .lg-eyebrow-pill {
    display: inline-block;
    padding: 6px 14px;
    border-radius: 9999px;
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    font-size: 11px;
    text-transform: uppercase;
    letter-spacing: 0.1em;
    color: #F5F6FA;
    background: linear-gradient(180deg, rgba(255,255,255,0.11) 0%, rgba(255,255,255,0.02) 100%);
    border: 1px solid rgba(255,255,255,0.18);
    border-top-color: rgba(255,255,255,0.42);
  }

  .lg-contact-form {
    position: relative;
    z-index: 1;
    max-width: 576px;
    margin: 0 auto;
    display: flex;
    flex-direction: column;
    gap: 16px;
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
  }

  .lg-field-row {
    display: grid;
    grid-template-columns: 1fr;
    gap: 16px;
  }
  @media (min-width: 640px) { .lg-field-row { grid-template-columns: 1fr 1fr; } }

  .lg-field {
    display: flex;
    flex-direction: column;
    gap: 6px;
  }
  .lg-field > span {
    font-size: 10px;
    font-weight: 700;
    text-transform: uppercase;
    color: #CBD5E1;
  }

  /* Recessed Optical Input */
  .lg-recessed-input {
    width: 100%;
    padding: 12px 16px;
    border-radius: 12px;
    font-family: inherit;
    font-size: 12px;
    color: #F5F6FA;
    background: rgba(16, 19, 29, 0.75);
    border: 1px solid rgba(255, 255, 255, 0.12);
    border-top-color: rgba(255, 255, 255, 0.08);
    border-bottom-color: rgba(255, 255, 255, 0.2);
    box-shadow:
      inset 0 2px 4px 0 rgba(0, 0, 0, 0.5),
      inset 0 -1px 0 0 rgba(255, 255, 255, 0.12);
    transition: all 0.2s ease;
  }

  .lg-recessed-input:focus {
    outline: none;
    border-color: rgba(255, 255, 255, 0.32);
    border-top-color: rgba(255, 255, 255, 0.2);
    border-bottom-color: rgba(255, 255, 255, 0.4);
    box-shadow:
      inset 0 2px 4px 0 rgba(0, 0, 0, 0.4),
      0 0 0 1.5px rgba(255, 255, 255, 0.25),
      inset 0 -1px 0 0 rgba(255, 255, 255, 0.2);
  }

  .lg-submit-btn {
    width: 100%;
    padding: 14px;
    border-radius: 12px;
    border: none;
    background: rgba(255, 255, 255, 0.95);
    color: #080A12;
    font-family: inherit;
    font-size: 12px;
    font-weight: 800;
    cursor: pointer;
    box-shadow: 0 10px 25px rgba(0, 0, 0, 0.5);
  }
  .lg-submit-btn:hover { background: #FFFFFF; }

  .lg-footer-capsule { text-align: center; }
  .lg-quote { position: relative; z-index: 1; font-style: italic; color: #F1F5F9; max-width: 640px; margin: 16px auto; }
  .lg-footer-meta { position: relative; z-index: 1; font-family: ui-monospace, SFMono-Regular, Menlo, monospace; font-size: 12px; color: #94A3B8; }
</style>
```

### Tailwind CSS + React Equivalent

```jsx
import { useState } from 'react';
import { Mail, Send, Loader2, CheckCircle2 } from 'lucide-react';

export function OpticalContactSection() {
  const [form, setForm] = useState({ name: '', email: '', scope: '', notes: '' });
  const [status, setStatus] = useState('idle'); // 'idle' | 'sending' | 'sent'

  const handleSubmit = (e) => {
    e.preventDefault();
    setStatus('sending');
    setTimeout(() => setStatus('sent'), 600);
  };

  return (
    <section className="py-24 px-4 sm:px-6 bg-[#080A12] border-t border-[#171A25]">
      <div className="max-w-4xl mx-auto p-8 sm:p-10 rounded-3xl apple-glass-pill apple-glass-edge space-y-8 shadow-[0_20px_60px_rgba(0,0,0,0.85)] relative overflow-hidden">
        <div className="apple-specular-glare" aria-hidden="true" />

        <div className="text-center space-y-2 relative z-10">
          <div className="inline-flex items-center gap-1.5 px-4 py-1.5 rounded-full apple-glass-btn text-white text-xs font-mono uppercase tracking-widest">
            <Mail className="w-4 h-4" /> Direct Channel
          </div>
          <h2 className="text-3xl sm:text-5xl font-extrabold text-white tracking-tight">
            Request Provisioning Access
          </h2>
          <p className="text-slate-300 text-sm max-w-md mx-auto font-mono">
            Submit cluster requirements or technical integration inquiries.
          </p>
        </div>

        <form onSubmit={handleSubmit} className="space-y-4 max-w-xl mx-auto font-mono text-xs relative z-10">
          <div className="grid sm:grid-cols-2 gap-4">
            <div className="space-y-1">
              <label className="text-slate-300 font-bold uppercase text-[10px]">Requester Name</label>
              <input
                type="text"
                required
                placeholder="e.g. Alex Rivera"
                value={form.name}
                onChange={(e) => setForm({ ...form, name: e.target.value })}
                className="w-full px-4 py-3 rounded-xl optical-glass-input text-white placeholder-slate-500"
              />
            </div>

            <div className="space-y-1">
              <label className="text-slate-300 font-bold uppercase text-[10px]">Work Email</label>
              <input
                type="email"
                required
                placeholder="ops@example.com"
                value={form.email}
                onChange={(e) => setForm({ ...form, email: e.target.value })}
                className="w-full px-4 py-3 rounded-xl optical-glass-input text-white placeholder-slate-500"
              />
            </div>
          </div>

          <div className="space-y-1">
            <label className="text-slate-300 font-bold uppercase text-[10px]">Project Scope</label>
            <input
              type="text"
              placeholder="e.g. Multi-region telemetry rollout"
              value={form.scope}
              onChange={(e) => setForm({ ...form, scope: e.target.value })}
              className="w-full px-4 py-3 rounded-xl optical-glass-input text-white placeholder-slate-500"
            />
          </div>

          <div className="space-y-1">
            <label className="text-slate-300 font-bold uppercase text-[10px]">Specification Notes</label>
            <textarea
              rows={4}
              required
              placeholder="Describe throughput targets, SLA requirements, or questions..."
              value={form.notes}
              onChange={(e) => setForm({ ...form, notes: e.target.value })}
              className="w-full px-4 py-3 rounded-xl optical-glass-input text-white placeholder-slate-500 leading-relaxed"
            />
          </div>

          <button
            type="submit"
            disabled={status === 'sending'}
            className="w-full py-3.5 rounded-xl apple-glass-btn !bg-white/95 !text-black hover:!bg-white font-extrabold text-xs flex items-center justify-center gap-2 shadow-lg disabled:opacity-50 cursor-pointer"
          >
            {status === 'sending' ? (
              <>
                <Loader2 className="w-4 h-4 animate-spin" />
                <span>Submitting...</span>
              </>
            ) : status === 'sent' ? (
              <>
                <CheckCircle2 className="w-4 h-4 text-emerald-600" />
                <span>Request Logged</span>
              </>
            ) : (
              <>
                <Send className="w-4 h-4" />
                <span>Send Request</span>
              </>
            )}
          </button>
        </form>
      </div>
    </section>
  );
}
```

---

## 3. Mobile Sticky Scroll Card Deck (`MobilePortfolioStack` Pattern)

Sticky vertical progression where each card pins at `top: 76px`, increments `z-index` (`10 + index`), and sets `margin-bottom: 0` on the final card so scrolling transitions cleanly to the next section without empty track height.

### Semantic HTML + Vanilla CSS

```html
<div class="lg-sticky-deck">
  <article class="lg-sticky-slot" style="z-index: 10;">
    <div class="lg-sticky-card">
      <span class="lg-slot-num">01</span>
      <h3>Ingress Gateway</h3>
      <p>Edge TLS termination and token-bucket rate limiting at sub-10ms overhead.</p>
    </div>
  </article>

  <article class="lg-sticky-slot" style="z-index: 11;">
    <div class="lg-sticky-card">
      <span class="lg-slot-num">02</span>
      <h3>Realtime Broker</h3>
      <p>State-synchronized WebSocket rooms with heartbeat recovery and ordered delivery.</p>
    </div>
  </article>

  <article class="lg-sticky-slot is-last" style="z-index: 12;">
    <div class="lg-sticky-card">
      <span class="lg-slot-num">03</span>
      <h3>Persistent Cluster</h3>
      <p>Replicated document clusters indexed for compound low-latency analytical queries.</p>
    </div>
  </article>
</div>

<style>
  .lg-sticky-deck {
    position: relative;
    width: 100%;
    padding: 0 16px;
  }

  .lg-sticky-slot {
    position: sticky;
    top: 76px;
    width: 100%;
    margin-bottom: 28px;
  }
  .lg-sticky-slot.is-last {
    margin-bottom: 0;
  }

  .lg-sticky-card {
    max-width: 448px;
    margin: 0 auto;
    max-height: calc(100svh - 94px);
    padding: 24px;
    border-radius: 24px;
    background: #0D101A;
    border: 1px solid rgba(255, 255, 255, 0.2);
    backdrop-filter: blur(24px);
    box-shadow: 0 -20px 50px rgba(0, 0, 0, 0.95), 0 15px 35px rgba(0, 0, 0, 0.85);
    color: #F5F6FA;
  }

  .lg-slot-num {
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    font-size: 11px;
    color: #60A5FA;
  }
</style>
```

### Tailwind CSS + React Equivalent

```jsx
export function StickyMobileCardStack({ items, topOffset = 76, cardSpacing = 28 }) {
  return (
    <div className="relative w-full">
      {items.map((item, index) => {
        const isLast = index === items.length - 1;
        return (
          <div
            key={item.id}
            className="sticky w-full"
            style={{
              top: `${topOffset}px`,
              zIndex: 10 + index,
              marginBottom: isLast ? '0px' : `${cardSpacing}px`,
            }}
          >
            <div
              className="relative w-full max-w-md mx-auto rounded-3xl bg-[#0D101A] border border-white/20 p-5 shadow-[0_-20px_50px_rgba(0,0,0,0.95),0_15px_35px_rgba(0,0,0,0.85)] backdrop-blur-2xl space-y-3"
              style={{ maxHeight: 'calc(100svh - 94px)' }}
            >
              <div className="text-[11px] font-mono font-bold text-[#60A5FA]">
                {String(index + 1).padStart(2, '0')} / {String(items.length).padStart(2, '0')}
              </div>
              <h3 className="text-lg font-bold text-white">{item.title}</h3>
              <p className="text-xs text-slate-300 leading-relaxed">{item.description}</p>
            </div>
          </div>
        );
      })}
    </div>
  );
}
```

---

## 4. Full-Viewport AI Workspace Shell (`100dvh`)

Matches the `/ai` full-screen split shell: sticky blurred header, flexible scrollable message stream (`flex-1 min-h-0 overflow-y-auto`), and pinned bottom prompt input bar.

### Semantic HTML + Vanilla CSS

```html
<div class="lg-workspace-shell">
  <header class="lg-workspace-header">
    <a href="#system" class="lg-ws-back-btn">← <span>Return to System</span></a>
    <div class="lg-ws-status">
      <span class="lg-ws-dot"></span>
      <span>WORKSPACE READY</span>
    </div>
  </header>

  <main class="lg-workspace-stream">
    <div class="lg-ws-bubble is-assistant">
      System telemetry connected. Query cluster metrics or architecture nodes below.
    </div>
  </main>

  <footer class="lg-workspace-footer">
    <form class="lg-ws-form">
      <span class="lg-ws-search-icon" aria-hidden="true">⌕</span>
      <input
        type="text"
        class="lg-ws-input"
        placeholder="Query architecture, deployments, or logs..."
      />
      <button type="submit" class="lg-ws-send" aria-label="Submit Query">↗</button>
    </form>
  </footer>
</div>

<style>
  .lg-workspace-shell {
    position: fixed;
    inset: 0;
    z-index: 120;
    height: 100dvh;
    width: 100vw;
    display: flex;
    flex-direction: column;
    justify-content: space-between;
    overflow: hidden;
    background: #080A12;
    color: #FFFFFF;
    font-family: 'Inter', system-ui, sans-serif;
  }

  .lg-workspace-header,
  .lg-workspace-footer {
    position: relative;
    z-index: 10;
    padding: 14px 24px;
    background: rgba(16, 19, 29, 0.9);
    backdrop-filter: blur(24px);
    -webkit-backdrop-filter: blur(24px);
    display: flex;
    align-items: center;
    justify-content: space-between;
    flex-shrink: 0;
  }
  .lg-workspace-header { border-bottom: 1px solid #414655; }
  .lg-workspace-footer { border-top: 1px solid #414655; display: block; }

  .lg-ws-back-btn {
    padding: 6px 12px;
    border-radius: 9999px;
    background: #171A25;
    border: 1px solid #414655;
    color: #C6CBD6;
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    font-size: 12px;
    text-decoration: none;
  }
  .lg-ws-back-btn:hover { border-color: #747B8B; color: #FFFFFF; }

  .lg-ws-status {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    padding: 4px 12px;
    border-radius: 9999px;
    background: rgba(8, 51, 68, 0.4);
    border: 1px solid rgba(6, 182, 212, 0.3);
    color: #A5F3FC;
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    font-size: 10px;
    font-weight: 700;
  }
  .lg-ws-dot { width: 6px; height: 6px; border-radius: 9999px; background: #22D3EE; }

  .lg-workspace-stream {
    flex: 1;
    min-height: 0;
    overflow-y: auto;
    width: 100%;
    max-width: 896px;
    margin: 0 auto;
    padding: 32px 16px;
  }

  .lg-ws-bubble {
    max-width: 75%;
    padding: 18px 20px;
    border-radius: 24px;
    border-top-left-radius: 0;
    background: rgba(23, 26, 37, 0.9);
    border: 1px solid #414655;
    color: #C6CBD6;
    font-size: 14px;
    line-height: 1.6;
  }

  .lg-ws-form {
    position: relative;
    max-width: 896px;
    margin: 0 auto;
    display: flex;
    align-items: center;
  }

  .lg-ws-search-icon {
    position: absolute;
    left: 16px;
    color: #949BAA;
    font-size: 18px;
  }

  .lg-ws-input {
    width: 100%;
    padding: 16px 56px 16px 48px;
    border-radius: 16px;
    background: #171A25;
    border: 1px solid #414655;
    color: #FFFFFF;
    font-family: ui-monospace, SFMono-Regular, Menlo, monospace;
    font-size: 14px;
    box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.45);
  }
  .lg-ws-input:focus {
    outline: none;
    border-color: #747B8B;
    box-shadow: 0 0 0 1px #747B8B;
  }

  .lg-ws-send {
    position: absolute;
    right: 10px;
    padding: 10px 12px;
    border-radius: 12px;
    border: none;
    background: #FFFFFF;
    color: #080A12;
    font-weight: 800;
    cursor: pointer;
  }
  .lg-ws-send:hover { background: #C6CBD6; }
</style>
```

### Tailwind CSS + React Equivalent

```jsx
import { ArrowLeft, Search, Send } from 'lucide-react';

export function AIWorkspaceShell({ onBack, children, query, onChangeQuery, onSubmit }) {
  return (
    <div className="fixed inset-0 z-[120] bg-[#080A12] text-white flex flex-col justify-between overflow-hidden h-[100dvh] w-screen">
      {/* Sticky Workspace Header */}
      <header className="px-4 sm:px-6 py-3 sm:py-4 border-b border-[#414655] bg-[#10131D]/90 backdrop-blur-2xl flex items-center justify-between shrink-0">
        <button
          type="button"
          onClick={onBack}
          className="px-3 py-1.5 rounded-full bg-[#171A25] border border-[#414655] hover:border-[#747B8B] text-[#C6CBD6] hover:text-white text-xs font-mono flex items-center gap-1.5 cursor-pointer"
        >
          <ArrowLeft className="w-4 h-4" />
          <span className="hidden sm:inline">Return to System</span>
        </button>

        <div className="px-3 py-1 rounded-full bg-cyan-950/40 border border-cyan-500/30 text-cyan-200 text-[10px] font-mono font-bold flex items-center gap-1.5">
          <span className="w-1.5 h-1.5 rounded-full bg-cyan-400 animate-pulse" />
          <span>WORKSPACE READY</span>
        </div>
      </header>

      {/* Scrollable Conversation Viewport */}
      <main className="flex-1 overflow-y-auto min-h-0 p-4 sm:p-8 max-w-4xl w-full mx-auto space-y-6 overscroll-contain">
        {children}
      </main>

      {/* Pinned Bottom Search Bar */}
      <footer className="p-4 sm:p-6 border-t border-[#414655] bg-[#10131D]/90 backdrop-blur-2xl shrink-0">
        <form onSubmit={onSubmit} className="max-w-4xl mx-auto relative flex items-center">
          <Search className="absolute left-4 w-5 h-5 text-[#949BAA]" />
          <input
            type="text"
            value={query}
            onChange={(e) => onChangeQuery(e.target.value)}
            placeholder="Query architecture, deployments, or logs..."
            className="w-full pl-12 pr-14 py-4 rounded-2xl bg-[#171A25] border border-[#414655] text-white placeholder-[#747B8B] font-mono text-sm focus:outline-none focus:border-[#747B8B] focus:ring-1 focus:ring-[#747B8B]"
          />
          <button
            type="submit"
            disabled={!query?.trim()}
            className="absolute right-2.5 p-2.5 rounded-xl bg-white text-black font-bold disabled:opacity-40 hover:bg-[#C6CBD6] cursor-pointer"
            aria-label="Submit Query"
          >
            <Send className="w-4 h-4" />
          </button>
        </form>
      </footer>
    </div>
  );
}
```
