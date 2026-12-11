# Inputs & Form Controls Reference

Specification of recessed optical glass inputs, contact form controls, command palette search bars, AI chat prompt inputs, and inline CLI inputs in `saquib-sarfaraz-1`.

**Visual References**
- Contact form & recessed `.optical-glass-input` fields: [desktop-contact-footer.png](../../screenshots/desktop-contact-footer.png)
- Command palette search bar: [command-palette-modal.png](../../interactions/command-palette-modal.png)
- AI Search workspace input bar: [desktop-ai-workspace.png](../../screenshots/desktop-ai-workspace.png)

---

## 1. Recessed Optical Glass Input (`.optical-glass-input`)

Unlike raised buttons and cards (which are top-lit with bright top borders and outer shadows), `.optical-glass-input` reverses the light cue to simulate a **recessed cavity etched into dark glass**: a darker top shadow and top border paired with a subtle bottom catchlight rim.

### Original Appearance & Anatomy

```
┌───────────────────────────────────────────────────────────┐
│ Top Border: rgba(255, 255, 255, 0.08) (recessed shadow)   │
│ Inner Top Shadow: inset 0 2px 4px 0 rgba(0, 0, 0, 0.5)    │
│                                                           │
│  [Optional Leading Icon]  [Value / Placeholder Text]      │
│                                                           │
│ Inner Bottom Catchlight: inset 0 -1px 0 white 0.12        │
│ Bottom Border: rgba(255, 255, 255, 0.20) (lower edge rim) │
└───────────────────────────────────────────────────────────┘
```

### Exact Verified Specifications (`src/index.css:235-257`)

| Property | Default State | Focus / `:focus-within` State |
| --- | --- | --- |
| **Background** | `rgba(16, 19, 29, 0.75)` | Inherited (`rgba(16, 19, 29, 0.75)`) |
| **Border** | `1px solid rgba(255, 255, 255, 0.12)` | `border-color: rgba(255, 255, 255, 0.32)` |
| **Top Border** | `rgba(255, 255, 255, 0.08)` | `rgba(255, 255, 255, 0.2)` |
| **Bottom Border** | `rgba(255, 255, 255, 0.2)` | `rgba(255, 255, 255, 0.4)` |
| **Box Shadow** | `inset 0 2px 4px 0 rgba(0, 0, 0, 0.5), inset 0 -1px 0 0 rgba(255, 255, 255, 0.12)` | `inset 0 2px 4px 0 rgba(0, 0, 0, 0.4), 0 0 0 1.5px rgba(255, 255, 255, 0.25), inset 0 -1px 0 0 rgba(255, 255, 255, 0.2)` |
| **Text Color** | `#F5F6FA` | `#F5F6FA` |
| **Outline** | Default | `outline: none` |
| **Transition** | `all 0.2s ease` | `all 0.2s ease` |
| **Hover / Active / Disabled** | `UNKNOWN` (no `:hover`, `:active`, or `:disabled` CSS rules defined on `.optical-glass-input`) | — |

---

## 2. Contact Form Fields (`src/sections/Contact.jsx:84-166`)

### Layout & Hierarchy
- Centered container `max-w-xl mx-auto space-y-4 font-mono text-xs`
- Two-column field row (`grid sm:grid-cols-2 gap-4`) for `name` and `email`, followed by full-width `subject` and 4-row `textarea` (`message`).

### Exact Verified Field Specifications
- **Labels**: `text-slate-300 font-bold uppercase text-[10px]` inside `space-y-1` wrappers.
- **Text Inputs (`text`, `email`)**: `w-full px-4 py-3 rounded-xl optical-glass-input text-white placeholder-slate-500 transition-all`
- **Textarea (`rows={4}`)**: `w-full px-4 py-3 rounded-xl optical-glass-input text-white placeholder-slate-500 transition-all leading-relaxed`
- **Validation & Error Banner**:
  - Uses native HTML `required` on Name, Email, Message.
  - Submission failure renders `p-3 rounded-xl bg-rose-500/20 border border-rose-400/40 text-rose-300 flex items-center gap-2 text-xs` with `AlertCircle` (`w-4 h-4`).
- **Submit State Machine**:
  - Default: `"Send Direct Message"` (`Send` icon)
  - Sending (`isSending`): `disabled={isSending}`, `Loader2` spinning + `"Sending Message..."`
  - Success (`submitted`): `CheckCircle2` (`text-emerald-600`) + `"Message Delivered Successfully!"` (resets after `5000ms`)

---

## 3. Specialized Search, Chat & Terminal Inputs

### A. Command Palette Search Input (`src/components/CommandPalette.jsx:207-224`)
- **Container**: `flex items-center px-4 py-3.5 border-b border-white/15 gap-3 bg-white/[0.02]` inside `.optical-modal-card`
- **Icon**: `Search` (`w-4 h-4 text-white shrink-0`)
- **Input**: `type="text" autoFocus`, `w-full bg-transparent text-white placeholder-slate-400 focus:outline-none text-sm font-medium`
- **Close Trigger**: Right-aligned `.apple-glass-btn p-1.5 rounded-lg`
- **States**: Auto-focused on modal open; real-time case-insensitive filter across `label` and `category`.

### B. AI Workspace Prompt Bar (`src/ai/pages/AIPage.jsx:302-341`)
- **Sticky Footer Bar**: `p-4 sm:p-6 border-t border-[#414655] bg-[#10131D]/90 backdrop-blur-2xl`
- **Input Container**: `max-w-4xl mx-auto` -> `form.relative.flex.items-center`
- **Leading Icon**: `Search` (`absolute left-4 w-5 h-5 text-[#949BAA]`)
- **Input Field**:
  - `w-full pl-12 pr-14 py-4 rounded-2xl bg-[#171A25] border border-[#414655] text-white placeholder-[#747B8B] font-mono text-sm shadow-xl transition-all`
  - **Focus**: `focus:outline-none focus:border-[#747B8B] focus:ring-1 focus:ring-[#747B8B]`; on mobile soft-keyboard focus, calls `scrollIntoView({ block: 'nearest', behavior: 'smooth' })` after `300ms` and tracks `window.visualViewport.height` via `--vvh`.
  - **Disabled**: `disabled={isThinking}` (no explicit opacity class on the input itself; submit button shows `disabled:opacity-40 disabled:bg-[#222633] disabled:text-[#747B8B]`).
  - **Rotating Placeholders**: Cycles through 6 prompts every `3500ms`.
- **Submit Button**: `absolute right-2.5 p-2.5 rounded-xl bg-white text-black font-bold hover:bg-[#C6CBD6] cursor-pointer shadow-md`

### C. Browser Address Display Pill (`src/components/LivePreviewModal.jsx:86-89`)
- Read-only input chrome using `.optical-glass-input` inside the preview header:
  - `flex-1 max-w-xl hidden sm:flex items-center gap-2 px-4 py-1.5 rounded-full optical-glass-input text-slate-300 text-[11px] truncate shadow-inner`
  - Displays a `Lock` icon (`w-3.5 h-3.5 text-white`) + truncated preview URL.

### D. Interactive CLI Prompt (`src/components/TerminalConsole.jsx:140-151`)
- Standalone terminal prompt bar docked to the bottom of a `.glass-card` window (`border-t border-white/10`):
  - Wrapper: `px-4 py-2.5 optical-glass-input border-t border-white/10 flex items-center gap-2`
  - Prompt sigil: `<span className="text-white font-bold">$</span>`
  - Input: `w-full bg-transparent text-white placeholder-[#747B8B] focus:outline-none font-mono text-xs md:text-sm`
  - Trailing indicator: `CornerDownLeft` (`w-3.5 h-3.5 text-[#747B8B]`)

---

## 4. Source File Index
- `src/index.css` (`L234-L257`)
- `src/sections/Contact.jsx` (`L7-L171`)
- `src/components/CommandPalette.jsx` (`L206-L224`)
- `src/ai/pages/AIPage.jsx` (`L36-L73`, `L301-L341`)
- `src/components/LivePreviewModal.jsx` (`L85-L90`)
- `src/components/TerminalConsole.jsx` (`L139-L152`)
