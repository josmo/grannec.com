# grannec.com

Personal brand / portfolio site for Joachim Hill-Grannec. Static HTML deployed to S3 via GitHub Actions.

## Architecture

- **Static site** -- no build step, no SSG, just HTML/CSS/JS served from S3
- **Template base**: Mamba v4.3.0 (BootstrapMade) -- must keep attribution in footer per free license
- **Deployment**: Push to `main` triggers `.github/workflows/main.yml` which syncs to S3 bucket `grannec.com`. The sync is an allowlist (`*.html`, `favicon.ico`, `robots.txt`, `sitemap.xml` and `assets/`, minus `*-old.*`); a new top-level file type must be added there to be published
- **Tooling**: nix flake + direnv dev shell, prek hooks (`.pre-commit-config.yaml`) run locally and in `.github/workflows/pre-commit.yaml`; agent packs via `apm install` (`apm.yml`)
- **Design**: Story-driven scroll layout with full-bleed photography integrated into narrative

## Key Files

| File | Purpose |
|------|---------|
| `index.html` | Main story page (hero, 4 narrative beats, proof strip, field notes, connect) |
| `faq.html` | Recruiter FAQ (separate page) |
| `assets/css/redesign.css` | All styles, uses CSS custom properties |
| `assets/js/redesign.js` | Nav scroll, mobile toggle, back-to-top |
| `assets/img/portfolio/` | Photography (1-18.webp), used in story beats and photo breaks |
| `assets/img/slide/` | Hero and story beat background images |
| `assets/img/team/` | Profile photo (used in the Roots beat and JSON-LD) |
| `favicon.ico`, `assets/img/favicon-32.png`, `assets/img/apple-touch-icon.png` | JH monogram icons (ink + sea-glass) |
| `assets/img/og-card.jpg` | 1200x630 link preview card; rename the file when it changes so LinkedIn/Slack refetch |
| `.github/workflows/main.yml` | S3 deploy on push to main |
| `.github/workflows/pre-commit.yaml` | prek lint on push/PR |
| `flake.nix` / `.envrc` | Dev shell (direnv `use flake`) |
| `index-old.html` | Archived previous template-based layout |
| `assets/css/style-old.css` | Archived previous stylesheet |
| `assets/js/main-old.js` | Archived previous JS |

## Color System (CSS Custom Properties)

All colors are defined as custom properties in `:root` in `redesign.css`:

```css
--color-primary: #37726c;      /* Sea-glass: links, labels (AA contrast) */
--color-primary-dark: #2c5f59; /* Hover */
--color-primary-light: #9cc3bd;/* Footer links */
--color-text: #0f2a3a;         /* Deep-water ink: body text, headings */
--color-text-light: #4e6370;   /* Secondary text */
--color-bg: #f6f8f7;           /* Salt white background */
--color-bg-alt: #eef2f0;       /* Alternating section background */
--color-rule: #d9d1c1;         /* Wet sand: rules and borders only */
--color-secondary: #0f2a3a;    /* Footer */
--font-heading: 'Newsreader';  /* Serif headings */
--font-body: 'Inter';          /* Body */
```

Design direction "Low tide" (2026-12): light and editorial, photography carries the surf feel, the serif carries authority. Sentence-case labels, no tracked caps, no scroll animations.

To change the color scheme, update these properties -- all styles reference them.

## Page Structure

### index.html
Hero -> Story (4 beats with photo breaks: Scale, Range, Roots, Now) -> Proof Strip (proof by industry) -> Field notes (3 LinkedIn posts + Pelotech Kubernetes self-assessment) -> Connect -> Footer

### faq.html
Nav (scrolled) -> FAQ content -> Footer

## Common Updates

### Change a story beat photo
Update the `background-image` URL in the `.story-beat-image` div for that beat in `index.html`.

### Change a photo break image
Update the `background-image` URL in the `.photo-break` div in `index.html`.

### Update social links
Social links appear in the Connect section of `index.html` and in the JSON-LD `sameAs` list in its head. Update both.

### Add a page
Add it to `sitemap.xml` too.

### Update FAQ content
Edit `faq.html` directly -- each question is a `.faq-item` div with h3 and p.

## Dependencies

None at runtime: no CSS framework, icon font or animation library. Fonts (Inter, Newsreader, SIL OFL) are self-hosted Latin subsets in `assets/fonts/`, preloaded from each page.

## Conventions

- Bump the `?v=` query on `redesign.css` and `redesign.js` links (both pages) whenever those files change, so browsers refetch
- Icons are inline SVG (class `icon`); there is no icon font. The mobile menu shows `.icon-menu`/`.icon-close` from `aria-expanded`

- Use `rel="noopener noreferrer"` on external links with `target="_blank"`
- Twitter/X links point to `x.com`
- No physical mailing address (privacy)
- Photo breaks use `role="img"` and `aria-label` for accessibility
- Story beats alternate layout using `.reverse` class
