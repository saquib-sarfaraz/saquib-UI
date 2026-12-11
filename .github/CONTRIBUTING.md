# Contributing to `saquib-ui`

Thank you for helping improve **Saquib UI** — an open-source, AI-first, framework-agnostic **Liquid Glass Design System**.

Every documentation file, token spec, CSS class, screenshot, and code example in this repository is designed to be read directly by both human engineers and AI coding agents. High factual accuracy and visual precision keep the system reliable across tools.

---

## How You Can Contribute

1. **Framework Adapters (`examples/`):** Add clean, idiomatic Liquid Glass implementations for React, Next.js, Vue, Svelte, Astro, or vanilla HTML/CSS without bloating dependencies.
2. **Design System Specs (`instructions/`):** Clarify token usage, accessibility rules, layout patterns, or responsive ergonomics in [`instructions/`](../instructions/).
3. **Visual References (`references/`):** Update screenshots (`1440px` desktop, interactive states, `390px` mobile) whenever optical surfaces or component geometry improve.
4. **Instruction Parity:** Keep [`AGENTS.md`](../AGENTS.md), [`CLAUDE.md`](../CLAUDE.md), [`GEMINI.md`](../GEMINI.md), [`.github/copilot-instructions.md`](copilot-instructions.md), and [`instructions/00-master-instructions.md`](../instructions/00-master-instructions.md) strictly aligned.

---

## Contribution Standards

### 1. Verified Tokens Only (No Guessing)
- Never invent CSS custom properties, utility classes, hex/rgba values, blur radii, or library behaviors.
- Every token documented in `instructions/` or `examples/` must be directly verified in the reference styles or runnable example code. Mark any unimplemented or target-defined value explicitly as `UNKNOWN`.

### 2. Zero Personal Data Leakage
- Keep all reusable examples, instructions, and tokens **domain-neutral**.
- Never commit personal resumes, private API keys, personal biographies, or portfolio-specific branding into reusable templates or examples.

### 3. Accessibility & Reduced Motion Parity
- All interactive Liquid Glass controls must support keyboard navigation, visible `:focus-visible` states, `Escape` closing for dialogs/drawers, and `44px` minimum mobile touch targets.
- WebGL shaders (`@ybouane/liquidglass`, `Three.js`) and smooth-scroll integrations (`Lenis`) must gracefully degrade under `prefers-reduced-motion: reduce` and missing WebGL contexts.

### 4. Visual QA Before Submitting a PR
- Verify desktop (`1440px`), interactive states (hover lift, focus rings, command palette, detail modal), and mobile (`390px`, zero horizontal overflow) against [`references/`](../references/).
- Confirm `.liquid-glass-element > canvas` retains `mix-blend-mode: screen` (`opacity: 0.28`, `pointer-events: none`) and nested surfaces use `.glass-nested-child` rather than compounding `backdrop-filter` blur.

---

## Pull Request Checklist

- [ ] Changes stay scoped to design system docs, styles, examples, assets, or visual references.
- [ ] All documented tokens, classes, and package versions are 100% verified.
- [ ] No personal portfolio content or secrets are introduced into reusable files.
- [ ] Agent instruction files (`AGENTS.md`, `CLAUDE.md`, `GEMINI.md`, `.github/copilot-instructions.md`, `instructions/00-master-instructions.md`) remain consistent.
- [ ] Visual examples and accessibility fallbacks (`prefers-reduced-motion`, keyboard focus) were tested.

---

## License, Third-Party Packages & Brand Policy

- **MIT License:** Original documentation, instruction specs, CSS optical glass patterns, examples, and SVG assets authored in `saquib-ui` are released under the [MIT License](../LICENSE) (`Copyright (c) 2026 Saquib Sarfaraz`).
- **Third-Party Packages & Fonts:** Upstream packages referenced or optionally paired with `saquib-ui` — including `@ybouane/liquidglass`, `three`, `framer-motion`, `lenis`, `lucide-react`, `react-icons`, `tailwindcss`, `clsx`, `tailwind-merge`, and Google Fonts (`Inter`, `Space Grotesk`) — remain subject to their respective upstream open-source licenses.
- **Brand Policy:** When building applications with `saquib-ui`, replace reference brand marks (`assets/logo/favicon.svg`) and `Saquib OS` identifiers with your own product identity unless explicitly crediting the upstream reference architecture.
