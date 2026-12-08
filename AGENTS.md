# AGENTS.md — Lancarwijaya Pool

Static one-page marketing site. Only `index.html`, `styles.css`, `script.js`; edit them directly.

## Toolchain and deploy
- Tailwind from CDN (`https://cdn.tailwindcss.com`) with inline `tailwind.config` in `index.html`; utilities in HTML, base/components in `styles.css`. No `package.json` or build config — don't add one for ordinary edits.
- Tailwind preflight resets headings and `small`; `styles.css` uses `body`-prefixed selectors (`body h1/h2/h3`, `body small`) to win regardless of load order. Keep those prefixes.
- GitHub Pages serves `main` from `github.com/Gading20/lancarjayapool.git`; no CI workflow, pushing to `main` deploys. Domain pinned by `CNAME` (`lancarwijayapool.web.id`, DNS at Sumopod). Canonical, `og:url`, and JSON-LD `logo` hardcode it — update all if it changes.

## Content and assets
- `DESIGN.md` is the visual spec (Poppins/JetBrains Mono, sky blue/orange/navy, radii 12/24/36, asymmetric grids). Its travel/PT-BR prose is unused; copy stays Indonesian pool-contractor copy. Palette/fonts are duplicated in `styles.css :root`, inline `tailwind.config`, and `meta theme-color` (primary) — update together.
- Display brand is "Lancarwijaya Pool" (renamed from "Lancarjaya Pool"; `assets/logo/logo.png` wordmark regenerated to match). Domain is `lancarwijayapool.web.id` in `CNAME`, canonical, `og:url`, and JSON-LD `logo` — keep in sync. The legal name is `PT Lancarwijaya Pool Indonesia`. The repo URL `github.com/Gading20/lancarjayapool.git` intentionally keeps the old spelling — don't "fix" it without asking.
- No `[GANTI]` markers; don't reintroduce them. Testimonial text ("Isi ulasan pelanggan…"), some `href="#"` links, and "Unduh company profile" are deliberate placeholders — don't invent quotes, names, projects, or destinations for them.
- Stock photos (Unsplash/Pexels) are labeled "Foto referensi · bukan dokumentasi". Real project photos are `assets/kolam-*.jpg`; logos in `assets/logo/` (SVG + PNG).
- `dokumen/` holds raw WhatsApp photos, gitignored on purpose ("sumber lokal, tidak ikut dipublikasi"). Never commit or publish them.
- "30+ tahun" and "garansi 7 tahun" came from trijayapool.com (noted in HTML comments) — verify before treating as fact.
- Primary contact/WhatsApp number is `+62 821-1393-3301`: digits `6282113933301` in `script.js`, `wa.me`/`tel:` links, and JSON-LD `telephone`; displayed as `0821-1393-3301`. Change all together. Email `lancarwijayapool@gmail.com` appears in the footer `mailto:` link and JSON-LD `email`; the old office landline/fax was removed.

## Markup ↔ JS coupling
`script.js` queries fixed hooks; renaming or removing them silently breaks behavior:
- Menu: `.menu-toggle`, `#menu`, `.scrim`; `.open` on the nav, `.locked` on body, and `nav.inert` hold the state. `#menu` needs at least one `<a>` (the first gets focus when opened).
- Gallery: `.lightbox-trigger` buttons need a child `img` and `data-caption`; `#lightbox` (native `<dialog>` via `.showModal()`), `#lightbox-image`, `#lightbox-caption`, `#close-lightbox`.
- Scroll/reveal/footer: `#hero-photo` (JS writes an inline `transform` for parallax — don't set a CSS transform there), `.hero-image`, `#back-top`, `.reveal`, `.logo`, `#year`.
- Inline SVG sprite symbols `#arrow`, `#plus`, `#wa` are used via `<use href="#...">` throughout — keep them.
- Mobile breakpoint `max-width: 1023.98px` in `script.js` must match the CSS media query.
- Form: `#consultation-form`, `#form-status`, fields `nama`, `telepon`, `kota`, `jenis`, `pesan`. Only `nama` and `kota` are explicitly non-empty-checked; the rest rely on native `required`/`pattern`, and `pesan` is optional. It trims values, builds a `wa.me` link, and navigates — no backend or storage; do not add one.
- Reveal content must stay visible without JS/reduced motion: JS adds `motion-ready` only when `IntersectionObserver` exists and motion is allowed. Preserve that.

## Verification
No test, lint, typecheck, or formatter config. Open `index.html` in a browser (check the 1024px menu breakpoint); CDN Tailwind, Google Fonts, and stock images need internet.
