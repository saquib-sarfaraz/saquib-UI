# Procedural Textures & Optical Surfaces (`assets/textures/`)

The `saquib-ui` design system contains **no static raster noise or glass texture image files** in the reference repository (`public/` or `src/assets/`). All glass, refraction, metal, and grid textures are generated **procedurally at runtime** via CSS, Canvas 2D, and WebGL shaders:

1. **Multi-Stop Optical Glass & Specular Gradients (`src/index.css`)**
   - `.glass-card`, `.glass-panel`, `.apple-glass-pill`, `.optical-modal-card`, `.optical-dropdown`, `.glass-nested-child`, `.optical-glass-input`, `.apple-glass-btn`
   - Built with directional multi-stop `linear-gradient` overlays, `backdrop-filter: blur(20px–32px) saturate(150%–180%) contrast(105%)`, directional `border-top-color` catchlights, inset shadows, `.apple-specular-glare` `140deg` masked sheen, and `.apple-glass-edge::after` `1px` `mask-composite: exclude` prismatic rims.
2. **WebGL Liquid Glass Refraction (`src/components/liquidglass/` & `@ybouane/liquidglass`)**
   - Injects real-time refractive distortion shaders onto `[data-glass="true"]` elements (`Leadership.jsx`), blended over dark glass via `.liquid-glass-element > canvas` (`mix-blend-mode: screen !important; opacity: 0.28 !important;`).
3. **Hero Water Ripple GLSL Shader (`src/components/HeroWaterRipple.jsx`)**
   - Procedural multi-ripple wave interference fragment shader computing perturbed surface normals, Fresnel reflections, and silver/cyan caustics (`MAX_RIPPLES = 28`) without external normal maps.
4. **Ambient Grid & Radial Mesh (`src/components/AuroraBackground.jsx`)**
   - Pure CSS `4.5rem × 4.5rem` hairline linear-gradient coordinate grid (`opacity-[0.04]`) layered behind animated radial charcoal/white blur blooms.
5. **Three.js Procedural Brushed Titanium & Light Streak (`src/components/BootScreen.jsx`)**
   - Synthesizes a `256×256` horizontal brushed-metal `THREE.CanvasTexture` roughness map (`L150-L167`), a `512×64` radial gradient streak `CanvasTexture` (`L240-L251`), and a studio `PMREMGenerator` environment map (`L172-L185`) entirely in memory.

## Verified Backdrop Raster Images

For non-procedural photographic/rendered backdrops copied from the source repository, see:
- [`assets/backgrounds/hero-poster.jpg`](../backgrounds/hero-poster.jpg) (`3840×2160` cyan dot-wave atmospheric backdrop)
- [`assets/backgrounds/boot-poster.jpg`](../backgrounds/boot-poster.jpg) (`720×1280` dark optical light-ray backdrop)
- [`assets/images/ai-logo-poster.webp`](../images/ai-logo-poster.webp) (`720×720` AI emblem poster)
