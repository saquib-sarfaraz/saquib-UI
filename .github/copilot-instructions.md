# GitHub Copilot Instructions — `saquib-ui`

Use these repository-wide guidelines whenever GitHub Copilot generates, refactors, or styles UI components with `saquib-ui`. Read [`../AGENTS.md`](../AGENTS.md) and [`../instructions/00-master-instructions.md`](../instructions/00-master-instructions.md) before making substantial changes.

---

## Reference Stack & Visual Architecture

- **Source Stack:** `React 19`, `Vite 8`, `Tailwind CSS 3.4`, `Framer Motion 12`, `Lenis 1.3`, `Three.js 0.185`, `@ybouane/liquidglass 1.0.3`, `lucide-react`, `react-icons`
- **Target Scope:** Framework-agnostic design system. Adapt patterns cleanly to the user's stack (Next.js, React, Vue, Svelte, Astro, Tailwind v3/v4, or plain CSS) without forcing extra runtime packages.

## Verified Core Tokens

- **Backgrounds & Surfaces:** `--deep-bg: #080A12` (`void: #0B0D12`), `--secondary-bg: #10131D`, `--graphite-surface: #171A25`, `--raised-surface: #222633`
- **Borders:** `--neutral-border: #414655`, `--highlight-border: #747B8B`, `border: rgba(255, 255, 255, 0.08)`
- **Text:** `--primary-text: #F5F6FA`, `--silver-text: #C6CBD6`, `--muted-text: #949BAA`, `--white-highlight: #FFFFFF`
- **Interactive & Status Accents:** Cobalt `#2563EB` (`hover: #1D4ED8`), border/focus `#3B82F6` / `#60A5FA` / `#93C5FD`, live status emerald (`emerald-400`), high-contrast white CTA (`!bg-white/95 !text-black`)
- **Typography:** `Inter` (`font-sans`), `Space Grotesk` (`font-display`), system monospace (`font-mono`) for eyebrows, pills, badges, shortcuts, and nav links
- **Motion Curve:** `cubic-bezier(0.16, 1, 0.3, 1)` (`.ease-out-expo`)
- **Theme State:** `ThemeContext` manages `'aurora' | 'midnight' | 'frost'` via `data-theme`, while reference CSS defines only the dark `#080A12` `:root` palette.

## 3-Level Liquid Glass Rules

1. **Level 1 (`.glass-card` / `.glass-panel`):** Base cards & panels (`blur(24px) saturate(160%)`, `-4px` hover lift).
2. **Level 2 (`.apple-glass-pill` / `.glass-surface-2`):** Floating nav capsules & elevated pills (`blur(28px) saturate(180%) contrast(105%)`).
3. **Level 3 (`.optical-modal-card` / `.glass-surface-3` / `.optical-dropdown`):** Modals, command palettes (`⌘K`), and mobile drawers (`blur(32px) saturate(180%) contrast(105%)`).
4. **Nested Children:** Always use `.glass-nested-child` inside glass parents (avoid nested `backdrop-filter` muddiness).
5. **Inputs:** Always use recessed `.optical-glass-input`.
6. **Specular & Edge Highlights:** Include `.apple-specular-glare` and `.apple-glass-edge` on primary glass surfaces.
7. **WebGL Canvases:** Keep `.liquid-glass-element > canvas` at `mix-blend-mode: screen !important`, `opacity: 0.28 !important`, and `pointer-events: none !important`.

## Hard Do & Don't Rules

- **DO** preserve all existing target application business logic, APIs, routes, and state contracts.
- **DO** verify against `references/` (`screenshots/`, `interactions/`, `mobile/`) and honor `prefers-reduced-motion: reduce`, `:focus-visible`, `Escape` modal close, and `44px` mobile tap targets.
- **DON'T** invent tokens, colors, or class names — mark unverified details as `UNKNOWN`.
- **DON'T** copy Saquib Sarfaraz's personal bio, resume, portfolio project copy, or `Saquib OS` branding into user apps.
