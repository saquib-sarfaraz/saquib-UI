# Icons Reference (`assets/icons/`)

## Copied SVG Assets

- **`icons.svg`** (`5,031` bytes, copied from `public/icons.svg` in `saquib-sarfaraz-1`)
  - Contains six `<symbol>` definitions (`bluesky-icon`, `discord-icon`, `documentation-icon`, `github-icon`, `social-icon`, `x-icon`).
  - Retained in the source repository from Vite starter scaffolding and not actively referenced in `src/`; preserved here as a lightweight vector sprite reference.

## Production Icon Architecture (`TechBrandIcon.jsx`, `lucide-react`, `react-icons`)

In the running `saquib-ui` reference application, UI icons are rendered via tree-shakable vector icon components rather than raster sprites:

1. **System & Action UI Icons (`lucide-react` v1.27.0):**
   - Navigation, modals, inputs, and status controls use 1.5–2px stroke icons (`Search`, `Menu`, `X`, `ArrowLeft`, `ArrowUpRight`, `ExternalLink`, `Eye`, `FolderGit2`, `FileText`, `Terminal`, `Sparkles`, `Send`, `CheckCircle2`, `RefreshCw`, `LayoutGrid`, `RotateCw`, `Code2`, `Layers`).
2. **Social & Brand Marks (`react-icons/fa6` & `react-icons/si` via `src/components/TechBrandIcon.jsx`):**
   - Maps technology labels (e.g. `React`, `TypeScript`, `JavaScript`, `Tailwind CSS`, `HTML5 & CSS3`, `Framer Motion`, `Node.js`, `Express.js`, `Socket.io`, `PHP`, `Python`, `MongoDB Atlas`, `Cloudinary CDN`, `Vercel`, `Git & GitHub`, `Figma`, `Vite`, `Next.js`, `Postman`) to official brand icons (`SiReact`, `SiTypescript`, `SiTailwindcss`, `SiNodedotjs`, `SiMongodb`, `FaGithub`, `FaLinkedin`, etc.) with brand hex tints, falling back to `Code2` (`#FFFFFF`) for unrecognized labels.
