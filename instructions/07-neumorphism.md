# 07 — Neumorphism & Tactile Optical Bevels

> **Source Reference**: Verified from `src/index.css#L9,50-80,118-126,141-152,169-179,191-198,209-274,340-409`, `tailwind.config.js#L17`, `src/components/ArchitectureVisualizer.jsx#L130`, `src/components/LivePreviewModal.jsx#L86`, and `src/sections/Projects.jsx#L91`.

---

## 1. Architectural Reality: No Traditional Opaque Clay Neumorphism

**Traditional opaque light-mode, pastel, or soft-clay neumorphism is NOT used in this design system.**

Any conventional clay/soft-UI neumorphic token should be treated as **`NOT USED / UNKNOWN`**:

| Traditional Neumorphic Token | Status in SAQUIB UI | Notes |
| :--- | :--- | :--- |
| Light/pastel surface base (`#E0E5EC`, etc.) | **`NOT USED / UNKNOWN`** | System is obsidian dark (`#080A12`) only. |
| Opposed symmetric dual outer shadows (`-6px -6px 12px #fff, 6px 6px 12px #000`) | **`NOT USED / UNKNOWN`** | Surfaces use dark drop shadows paired with **inner edge bevels**, never bright negative-offset outer light shadows. |
| Soft extruded opaque clay cards | **`NOT USED / UNKNOWN`** | Replaced by translucent directional optical glass slabs and high-contrast `#171A25` / `#222633` dark surfaces. |

Instead, **SAQUIB UI** achieves physical three-dimensional tactility through **Optical Glass Beveling**—a directional inner-shadow lighting model where top/left edges catch studio light (`inset` white alphas + bright `border-top-color`), bottom/right edges cast shadow (`inset` black alphas + dark `border-bottom-color`), and depressed/input states physically invert that lighting polarity.

---

## 2. Verified Tactile Depth Tokens & Lighting Geometry

### A. Raised Tactile Glass Slabs (Overhead Top-Lit Bevel)
Every interactive glass slab (`glass-card`, `glass-panel`, `apple-glass-pill`, `optical-modal-card`, `optical-dropdown`, `glass-nested-child`, `apple-glass-btn`) shares the same physical bevel signature:

1. **Bright Top Rim + Dimmer Bottom Rim**:
   - `border-top-color` is `2.5×` to `5×` brighter than `border-bottom-color` (e.g., `rgba(255, 255, 255, 0.32–0.60)` top vs. `rgba(255, 255, 255, 0.05–0.14)` bottom).
2. **Top Specular Inner Highlight + Left Catch-Light**:
   - `inset 0 1px 1px 0 rgba(255, 255, 255, 0.26–0.58)` (1px–1.5px top inner bevel)
   - `inset 1px 0 1px 0 rgba(255, 255, 255, 0.08–0.14)` (left inner bevel on Level 1/2/3 & buttons)
3. **Bottom & Right Inner Occlusion Shadow**:
   - `inset 0 -1px 1.5px 0 rgba(0, 0, 0, 0.50–0.75)`
   - `inset -1px 0 1px 0 rgba(0, 0, 0, 0.30–0.40)` (on Level 2 `.apple-glass-pill` and Level 3 `.optical-modal-card`)

### B. Pressed / Active Physical Depression (`.apple-glass-btn:active` / `.optical-glass-btn:active`)
Verified from `src/index.css#L340-L409`, `.apple-glass-btn` demonstrates full **raised → hovered → pressed → focused → disabled** tactile state physics:

| State | Transform | Top Border / Bottom Border | Inner Bevel Shadow | Outer Shadow |
| :--- | :--- | :--- | :--- | :--- |
| **Rest** (`#L340-L363`) | `none` | Top `0.42` / Bottom `0.08` | Top `rgba(255,255,255,0.38)`, Left `0.08`, Bottom `rgba(0,0,0,0.45)` | `0 4px 14px -2px rgba(0,0,0,0.48)` |
| **Hover** (`#L365-L383`) | `translateY(-1.5px)` | Top `0.60` / Bottom `0.14` | Top `rgba(255,255,255,0.58)`, Left `0.14`, Bottom `rgba(0,0,0,0.45)` | `0 8px 24px -4px rgba(0,0,0,0.6)`, `0 0 14px rgba(255,255,255,0.06)` |
| **Pressed (`:active`)** (`#L385-L392`) | `translateY(0.5px) scale(0.985)` | Inherited | **Top flips dark**: `inset 0 2px 4px 0 rgba(0,0,0,0.55)`; **Bottom flips light**: `inset 0 -1px 0 0 rgba(255,255,255,0.12)` | Collapses to `0 2px 6px -1px rgba(0,0,0,0.5)` |
| **Focus Visible** (`#L394-L401`) | Inherited | Inherited | Top `rgba(255,255,255,0.45)` | `0 0 0 1.5px rgba(255,255,255,0.7)`, `0 4px 14px -2px rgba(0,0,0,0.48)` |
| **Disabled** (`#L403-L409`) | `none` | Inherited | `inset 0 1px 0 0 rgba(255,255,255,0.15)` | Removed (`opacity: 0.35`, `cursor: not-allowed`) |

### C. Recessed / Sunken Wells (`.optical-glass-input`)
Verified from `src/index.css#L235-L257`, text inputs and URL/CLI bars invert top/bottom lighting polarity to carve an indented well into the glass surface:

- **Top rim is shadowed** (`border-top-color: rgba(255, 255, 255, 0.08)` + `inset 0 2px 4px 0 rgba(0, 0, 0, 0.5)`) — simulating an overhanging upper lip casting shadow into the slot.
- **Bottom rim catches bounce light** (`border-bottom-color: rgba(255, 255, 255, 0.2)` + `inset 0 -1px 0 0 rgba(255, 255, 255, 0.12)`).
- **Focus state** lightens the inner well shadow slightly (`0.5` → `0.4`), doubles bottom catch-light (`0.2` → `0.4` border / `0.12` → `0.2` inset), and adds a crisp `0 0 0 1.5px rgba(255, 255, 255, 0.25)` halo.

### D. Active Blue-Refractive Tactile Pill (`.optical-active-pill`)
Verified from `src/index.css#L260-L274`:
- Combines maximum top specular edge sharpness (`inset 0 1px 1px 0 rgba(255, 255, 255, 0.6)` + `border-top-color: rgba(147, 197, 253, 0.65)`) with subtle bottom shadow (`inset 0 -1px 1px 0 rgba(0, 0, 0, 0.3)`) and a soft blue refractive shadow (`0 2px 12px -1px rgba(37, 99, 235, 0.35)`).

### E. Opaque Stepped Surface & `shadow-inner` Tokens
Where opaque dark-slate tactile contrast is used without glass gradients:
- **`raisedSurface` (`#222633`, `src/index.css#L9`, `tailwind.config.js#L17`)**: Steps one elevation level above `--graphite-surface` (`#171A25`) and two levels above `--secondary-bg` (`#10131D`).
- **Selected/Well `shadow-inner`**:
  - `ArchitectureVisualizer.jsx#L130`: Selected node icon container applies `bg-[#222633] scale-105 shadow-inner` vs. resting `bg-[#171A25]`.
  - `LivePreviewModal.jsx#L86`: URL bar combines `.optical-glass-input` with `shadow-inner`.
  - `Projects.jsx#L91`: Visual preview frame uses `border border-white/10 shadow-inner`.

---

## 3. Exact Verified CSS for Tactile Interactive & Recessed Controls

```css
/* Tactile Optical Button — Raised -> Hover -> Depressed (src/index.css#L340-L409) */
.apple-glass-btn,
.optical-glass-btn {
  position: relative;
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
  transition: all 0.22s cubic-bezier(0.16, 1, 0.3, 1);
  color: #F5F6FA;
  overflow: hidden;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.5);
}

.apple-glass-btn:hover,
.optical-glass-btn:hover {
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

.apple-glass-btn:active,
.optical-glass-btn:active {
  transform: translateY(0.5px) scale(0.985);
  box-shadow:
    0 2px 6px -1px rgba(0, 0, 0, 0.5),
    inset 0 2px 4px 0 rgba(0, 0, 0, 0.55),
    inset 0 -1px 0 0 rgba(255, 255, 255, 0.12);
}

.apple-glass-btn:focus-visible,
.optical-glass-btn:focus-visible {
  outline: none;
  box-shadow:
    0 0 0 1.5px rgba(255, 255, 255, 0.7),
    0 4px 14px -2px rgba(0, 0, 0, 0.48),
    inset 0 1px 0 0 rgba(255, 255, 255, 0.45);
}

.apple-glass-btn:disabled,
.optical-glass-btn:disabled {
  opacity: 0.35;
  cursor: not-allowed;
  transform: none;
  box-shadow: inset 0 1px 0 0 rgba(255, 255, 255, 0.15);
}

/* Recessed Glass Input Well — Inverted Lighting Polarity (src/index.css#L235-L257) */
.optical-glass-input {
  background: rgba(16, 19, 29, 0.75);
  border: 1px solid rgba(255, 255, 255, 0.12);
  border-top-color: rgba(255, 255, 255, 0.08);
  border-bottom-color: rgba(255, 255, 255, 0.2);
  box-shadow:
    inset 0 2px 4px 0 rgba(0, 0, 0, 0.5),
    inset 0 -1px 0 0 rgba(255, 255, 255, 0.12);
  transition: all 0.2s ease;
  color: #F5F6FA;
}

.optical-glass-input:focus,
.optical-glass-input:focus-within {
  border-color: rgba(255, 255, 255, 0.32);
  border-top-color: rgba(255, 255, 255, 0.2);
  border-bottom-color: rgba(255, 255, 255, 0.4);
  box-shadow:
    inset 0 2px 4px 0 rgba(0, 0, 0, 0.4),
    0 0 0 1.5px rgba(255, 255, 255, 0.25),
    inset 0 -1px 0 0 rgba(255, 255, 255, 0.2);
  outline: none;
}
```

---

## 4. Implementation Rules for AI Agents

1. **Never generate soft pastel/light clay neumorphism** when building components for this design system.
2. **Always preserve asymmetric vertical lighting**: raised surfaces keep brighter `border-top-color` + top white `inset` highlight + bottom dark `inset` shadow; recessed inputs invert to darker top `inset` shadow + brighter bottom catch-light.
3. **Provide physical feedback on press**: interactive controls must shift from raised (`translateY(-1.5px)` hover) to depressed (`translateY(0.5px) scale(0.985)` + `inset 0 2px 4px rgba(0,0,0,0.55)` active).
