# LukeTenn — static rebuild

**Live:** https://luketenn.github.io/luketenn-site/  
**Source:** https://github.com/LukeTenn/luketenn-site

A four-page rebuild of the temporarily published LukeTenn Wix site, laid out to
follow the Wix template: red header, 980px container, hero image, heading, image
strip and footer. No Wix runtime, no Wix ads, no platform lock-in.

## What is here

- `index.html` / `style.css` — the homepage and shared styles, matching the Wix
  template's red header, 980px width, hero, heading and image strip.
- `products.html` — the Wix Products page: the Games and Movies rows.
- `gallery.html` — the Wix Gallery page's full-width image.
- `services.html` — a simple Services page (the Wix page was empty).
- `assets/` — 12 images pulled from the published Wix site (original full-resolution
  files, 12.3 MB total), plus a placeholder favicon.
- `site-data.json` — the extracted site data: source URLs, page titles, headings,
  contact details, social links, and a file-by-file map back to the Wix media IDs.
- `assets.json` — the raw asset manifest (file sizes and source media names).

The six `gallery-*.png` files are the homepage strip; `product-1/2` are the extra
product images. `hero-1920x1080` is the homepage hero, `hero-wide-2500x853` is the
Services banner, and `gallery-header-1920x1080` is the Gallery page image.

## Important: the source text is thin

The published Wix pages carried almost no text — roughly 300–370 visible characters
per page, mostly navigation, the heading "Discover the World of LukeTenn", the
contact email and footer credits. The gallery and services pages had no headings or
body text at all. So the copy in the page templates is a minimal placeholder built
from what was actually published. It is not a full content migration.

If you want the new site to carry the real copy, send the text from the Wix editor
(or paste the page text here) and it can be dropped in.

## Preview locally

From this folder:

```bash
python3 -m http.server 8765
```

Then open `http://localhost:8765/`.

## Update the live site

The site is already published. From this folder:

```bash
git add .
git commit -m "Update site"
git push
```

GitHub Pages rebuilds automatically; the live site updates within a minute.

GitHub Pages serves static files only — no server-side code. Forms need a third
party (for example Formspree) if you add one later.
