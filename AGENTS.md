# AGENTS.md — Lancarjaya Pool

Static one-page marketing site. No build step, no package manager, no framework. Three source files: `index.html`, `styles.css`, `script.js`. Edit directly; nothing to install or compile.

## Toolchain and deploy
- Tailwind loads from CDN (`https://cdn.tailwindcss.com`) with `tailwind.config` inline in `index.html`. Utility classes in HTML; base and components in `styles.css`. No `package.json`, `tailwind.config.js`, or build script exists — do not add one for ordinary edits.
- Tailwind CDN preflight overrides headings and `small`. `styles.css` prefixes `body` on `h1/h2/h3` and `small` to win without depending on load order. Keep those prefixes.
- Live site: `https://lancarjayapool.web.id/` (custom domain) served by GitHub Pages from `github.com/Gading20/lancarjayapool.git`, branch `main`. `CNAME` pins the domain. No CI or deploy workflow in repo. Canonical, `og:url`, and JSON-LD `logo` hardcode the domain — update all if it changes. DNS lives at Sumopod, outside this repo.

## Content conventions
- `DESIGN.md` is the visual spec (Poppins/JetBrains Mono, sky blue/orange/navy palette, 12/24/36 radii, asymmetric grids). Its travel copy and PT-BR tone are not used; content stays Indonesian pool-contractor copy. Palette/fonts are duplicated in `styles.css` `:root`, the inline `tailwind.config`, and `meta theme-color` — update all three together.
- No `[GANTI]` markers remain in `index.html`; user asked to delete them. Do not reintroduce placeholder tags in copy or comments.
- Stock photos (Unsplash/Pexels) are labeled "Foto referensi · bukan dokumentasi" — not real projects. Real project photos are `assets/kolam-*.jpg`; logos in `assets/logo/` (SVG and PNG variants).
- `dokumen/` holds raw WhatsApp photos and is gitignored on purpose ("sumber lokal, tidak ikut dipublikasi"). Never commit or publish these.
- "30+ tahun" and "garansi 7 tahun" were adapted from another contractor (trijayapool.com), noted in HTML comments. Verify before treating as fact.

## Markup to JS coupling
`script.js` queries fixed selectors. Renaming or removing them silently breaks behavior:
- Menu and gallery: `.menu-toggle`, `#menu`, `.scrim`, `.lightbox-trigger` (needs child `img` + `data-caption`), `#lightbox`, `#lightbox-image`, `#lightbox-caption`, `#close-lightbox`.
- Scroll, reveal, footer: `#hero-photo`, `.hero-image`, `#back-top`, `.reveal`, `#year`.
- Mobile menu breakpoint `max-width: 1023.98px` must stay in sync with the CSS media queries.
- Form fields `nama`, `telepon`, `kota`, `jenis`, `pesan` are required by the submit handler. It trims values, builds a `wa.me/6281380332211` link, and navigates. No backend, no data storage — do not add one.
- Reveal animations degrade gracefully: content stays visible without JS or with reduced motion. Preserve that.

## Verification
No test, lint, typecheck, or formatter config. Open `index.html` in a browser to check changes; internet is needed for CDN Tailwind, fonts, and stock images.
