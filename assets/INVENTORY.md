# Asset Inventory & Curation Audit (`saquib-sarfaraz-1` → `saquib-ui/assets/`)

Complete audit of every static asset inside `public/` and `src/assets/` of the source repository (`saquib-sarfaraz-1`), documenting file size, SHA-256 hash, usage in code, curation decision, and rationale.

---

## 1. Copied Assets (Permitted, Lightweight, Non-Personal)

| Source Path (`saquib-sarfaraz-1`) | Size | Dimensions / Type | SHA-256 (prefix) | Source Usage | Copied Target (`saquib-ui`) | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `public/favicon.svg` | `655 B` | `64×64` SVG | `8b5d9503` | `index.html:5` (`<link rel="icon">`) | [`assets/logo/favicon.svg`](logo/favicon.svg) | Reference monogram SVG; replace with your own brand mark in downstream apps. |
| `public/assets/ai/ai-logo.png` | `404,491 B` | `740×740` PNG | `4ed3118d` | `AIChat.jsx`, `AIMessage.jsx`, `AIAnimatedEmblem.jsx`, `AIPage.jsx` | [`assets/logo/ai-logo.png`](logo/ai-logo.png) | Non-personal neural AI emblem. Deduplicated from byte-identical `public/ai-search-logo.png` and `public/assets/ai/ai-logo-source.png`. |
| `public/icons.svg` | `5,031 B` | SVG Sprite (6 symbols) | `b45fa506` | Starter SVG sprite (not imported in `src/`) | [`assets/icons/icons.svg`](icons/icons.svg) | Preserved as lightweight vector sprite reference; see [`assets/icons/README.md`](icons/README.md). |
| `public/hero-poster.jpg` | `1,157,965 B` | `3840×2160` JPEG | `add506a5` | `Hero.jsx:119` (`poster="/hero-poster.jpg"`) | [`assets/backgrounds/hero-poster.jpg`](backgrounds/hero-poster.jpg) | 4K cyan dot-wave dark atmospheric backdrop. Deduplicated from byte-identical `src/assets/hero-poster.jpg`. |
| `public/boot-poster.jpg` | `17,692 B` | `720×1280` JPEG | `0a9a5b1b` | Dark optical flare backdrop | [`assets/backgrounds/boot-poster.jpg`](backgrounds/boot-poster.jpg) | Lightweight dark optical light-streak backdrop. |
| `public/assets/ai/ai-logo-poster.webp` | `114,426 B` | `720×720` WebP | `d8f415ec` | `AIAnimatedEmblem.jsx:74` (`poster`) | [`assets/images/ai-logo-poster.webp`](images/ai-logo-poster.webp) | Lightweight WebP poster fallback for the AI emblem video. |

---

## 2. Excluded Assets (Personal, Heavy Media, Duplicates, Third-Party, or Site-Specific)

| Source Path (`saquib-sarfaraz-1`) | Size | SHA-256 (prefix) | Source Usage | Exclusion Category & Rationale |
| :--- | :--- | :--- | :--- | :--- |
| `public/hero-video.mp4` | `68,042,268 B` (~65 MB) | `e53fe5b2` | `Hero.jsx:122` | **Heavy Video:** 65 MB video file unsuitable for a lightweight design system repo; replaced by `hero-poster.jpg` reference. |
| `public/graphic-poster.pdf` | `37,460,123 B` (~36 MB) | `faac2521` | Unreferenced static PDF | **Heavy Personal Portfolio File:** 36 MB personal graphic design poster PDF. |
| `src/assets/graphic-thumbnail.png` | `2,441,136 B` | `db89fec6` | Unreferenced thumbnail | **Personal Branding:** Displays `"PORTFOLIO BY SAQUIB SARFARAZ"` text. |
| `src/assets/profile-pic.jpeg` | `198,164 B` | `c9c7c1a3` | `About.jsx:1`, `AboutMe.jsx:5` | **Personal Identity:** Personal portrait photograph. |
| `public/Saquib_Sarfaraz_FullStack_Resume.pdf` | `58,112 B` | `53c8e975` | `profile.js:12` (`resumeUrl`) | **Personal Identity:** Personal resume PDF. |
| `src/assets/Saquib_Sarfaraz_FullStack_Resume.pdf` | `58,112 B` | `53c8e975` | Duplicate of `public/` resume | **Personal Identity / Duplicate:** Identical SHA-256 to `public/Saquib_Sarfaraz_FullStack_Resume.pdf`. |
| `src/assets/amazon-clone.png` | `1,646,673 B` | `6a991ba7` | `content/projects.js:1,152` | **Third-Party / Project-Specific:** Screenshot of an Amazon storefront replica alongside a VS Code window. |
| `src/assets/tic-tac-toe.png` | `141,521 B` | `7edce83c` | `content/projects.js:2,162` | **Project-Specific Exercise:** Legacy pastel Tic-Tac-Toe UI screenshot unrelated to the Liquid Glass design system. |
| `src/assets/boot animation.mp4` | `1,908,474 B` | `eaacb4f5` | Legacy boot video (replaced by Three.js `BootScreen.jsx`) | **Heavy / Superseded Video:** `BootScreen.jsx` is 100% procedural Three.js and no longer loads this `.mp4`. |
| `public/boot-sound.mp3` | `115,299 B` | `cc7217ce` | `BootScreen.jsx:76` | **Audio / Personal OS Boot:** Proprietary boot chime for `Saquib OS` boot sequence. |
| `public/ai-search-logo.png` | `404,491 B` | `4ed3118d` | `index.html:31,41,54` (`og:image`) | **Byte-Identical Duplicate:** Identical to `public/assets/ai/ai-logo.png` (copied once as `assets/logo/ai-logo.png`). |
| `public/assets/ai/ai-logo-source.png` | `404,491 B` | `4ed3118d` | Unused source copy | **Byte-Identical Duplicate:** Identical to `public/assets/ai/ai-logo.png`. |
| `public/assets/ai/ai-logo-poster.jpg` | `152,521 B` | `f2de4608` | Unreferenced JPG poster | **Redundant Format:** Lighter WebP version (`ai-logo-poster.webp`, 114 KB) copied instead. |
| `public/assets/ai/ai-logo-idle.mp4` | `653,302 B` | `45e0c7f7` | Unused video variant | **Heavy Video:** Optional motion loop omitted to keep `assets/` lightweight. |
| `public/assets/ai/ai-logo-idle.webm` | `604,503 B` | `82bbdf7a` | Unused video variant | **Heavy Video:** Optional motion loop omitted. |
| `public/assets/ai/ai-logo-reveal.mp4` | `2,240,877 B` | `d5e7026b` | `AIAnimatedEmblem.jsx:82` | **Heavy Video:** 2.2 MB reveal animation; static `ai-logo.png` / `ai-logo-poster.webp` fallback is provided. |
| `public/assets/ai/ai-logo-reveal.webm` | `2,124,964 B` | `8facc49e` | `AIAnimatedEmblem.jsx:81` | **Heavy Video:** 2.1 MB reveal animation; static fallback provided. |
| `public/assets/ai/ai-logo-reveal-16x9.mp4` | `3,379,999 B` | `61af1ad4` | Unused 16:9 variant | **Heavy Video:** 3.3 MB video variant omitted. |
| `public/assets/ai/ai-logo-reveal-16x9.webm` | `3,023,057 B` | `f76398b9` | Unused 16:9 variant | **Heavy Video:** 3.0 MB video variant omitted. |
| `src/assets/hero-poster.jpg` | `1,157,965 B` | `add506a5` | Duplicate of `public/hero-poster.jpg` | **Byte-Identical Duplicate:** Copied once as `assets/backgrounds/hero-poster.jpg`. |
| `public/robots.txt` | `80 B` | `a416bbc4` | Deployment crawler config | **Site-Specific Deployment Config:** Points to `https://saquib-sarfaraz.vercel.app/sitemap.xml`. |
| `public/sitemap.xml` | `621 B` | `bf9f100a` | Deployment sitemap | **Site-Specific Deployment Config:** Hardcodes `saquib-sarfaraz.vercel.app` URLs. |
| `public/googled0b291da0dcbce6f.html` | `54 B` | `e95695bf` | Google Search Console verification | **Site-Specific Verification Token:** Tied to personal domain property. |

---

## 3. Procedural Assets (No Static Files Required)

Glass surfaces, optical lighting gradients, specular edge reflections, water ripples, coordinate grid textures, and Three.js brushed titanium textures are synthesized procedurally at runtime via CSS and WebGL. See [`assets/textures/README.md`](textures/README.md).
