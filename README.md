# Grok Guitar

A clean, bookmarkable static GitHub Pages site for Fabio's guitar practice sheets.

🎸 **Live site**: [fbvilela.github.io/grok-guitar](https://fbvilela.github.io/grok-guitar/)

## Practice Guides

### 1. C Major Pentatonic · Five Boxes & CAGED Shapes

Interactive practice sheet featuring all five A minor pentatonic boxes re-read from C major. Includes:
- Nashville degrees (1 2 3 5 6) and note names (C D E G A)
- Troy Downward's ascending Position 1–5 numbering
- Interactive toggles for display mode and octave placement
- Full-neck map (frets 0–17) with box spotlight selector
- Quick reference table with all C roots and A roots

[**Open Interactive Page**](c-major-pentatonic.html) · [**Download PDF**](pdfs/C-Major-Pentatonic-CAGED-Practice-Sheet.pdf)

### 2. Worship Two-Note Shapes – Key of A

Complete guide to two-note 6ths and triads in A major. Companion to *Guitarra no Louvor 2.0*. Features:
- Two-note dyads (6ths and 3rds) in standard tuning
- Nashville numbers (1 = A, 2 = Bm, 3 = C#m, 4 = D, 5 = E, 6 = F#m, no 7)
- The 1/6 relationship: shared A + C# shapes for A and F#m
- CAGED tags for each shape
- Complete fretboard diagrams with inline SVG

[**Open Interactive Page**](worship-shapes-a.html) · [**Download PDF**](pdfs/Worship-Two-Note-Shapes-Key-of-A.pdf)

### 3. GP-200 Blues Patches

Three blues patches for the Valeton GP-200: full settings, links to the TONE3000 captures, build steps, and settings data an AI agent can read.

[**Open Patch Guide**](gp200-blues-patches.html)

## Setup

This is a static site — no build step required. All pages use relative paths and work identically at:
- `https://fbvilela.github.io/grok-guitar/`
- A custom domain root (`/`)

### Enabling GitHub Pages

1. Go to **Settings** → **Pages** in this repository
2. Under **Source**, select **GitHub Actions**
3. Push to `main` to deploy automatically

**Note**: Free GitHub plans require a **public repository** to use GitHub Pages. Private repositories need a paid plan.

The site deploys automatically on every push to `main` via the [Pages workflow](.github/workflows/pages.yml).

### Custom Domain

To use a custom domain (e.g., `guitar.fabio.com`):

1. Go to **Settings** → **Pages**
2. Under **Custom domain**, enter your domain
3. Configure DNS at your domain registrar:
   - For apex domain (`fabio.com`): Add `A` records pointing to GitHub's IPs
   - For subdomain (`guitar.fabio.com`): Add a `CNAME` record pointing to `fbvilela.github.io`
4. Enable **Enforce HTTPS** after DNS propagates

See [GitHub's custom domain documentation](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site) for detailed instructions.

## Adding New Guides

To add a new practice guide:

1. **Add the PDF** to the `pdfs/` directory
2. **Create the HTML page** (e.g., `new-guide.html`) with:
   - A top bar: `<a href="index.html">← Back to Home</a>` and `<a href="pdfs/your-pdf.pdf" download>Download PDF</a>`
   - Your content (interactive diagrams, text, etc.)
   - Responsive CSS with light/dark mode support
3. **Update `index.html`** by adding a new card in the `.cards` section:

```html
<div class="card">
  <h2>Your Guide Title</h2>
  <p>Brief description of what this guide covers.</p>
  <div class="card-links">
    <a href="new-guide.html" class="btn btn-primary">Open Interactive Page</a>
    <a href="pdfs/your-pdf.pdf" class="btn btn-secondary" download>Download PDF</a>
  </div>
</div>
```

4. Commit and push to deploy

## Local Development

Serve the site locally to test changes:

```bash
# Python 3
python3 -m http.server 8000

# Or use any static file server
npx serve .
```

Then open `http://localhost:8000` in your browser.

## Design Features

- 🎨 **Clean, modern UI** with crisp typography and spacing
- 🌓 **Light and dark mode** via `prefers-color-scheme`
- 📱 **Fully responsive** for desktop, tablet, and mobile
- 🎸 **Interactive features** (toggles, selectors, fretboard diagrams)
- 📄 **Direct PDF downloads** with no external hosting
- 🔗 **Relative paths** for seamless custom domain support

## License

Practice sheets and guides created for Fabio.
