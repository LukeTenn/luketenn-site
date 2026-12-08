# LukeTenn — static test build

**Live:** https://luketenn.github.io/luketenn-site/  
**Source:** https://github.com/LukeTenn/luketenn-site

A static rebuild of the temporarily published LukeTenn Wix site, made to test the
move from Wix to GitHub Pages. No Wix runtime, no Wix ads, no platform lock-in.

## What is here

- `index.html` / `style.css` — a one-page test build using the real site assets.
- `assets/` — 12 images pulled from the published Wix site (original full-resolution
  files, 12.3 MB total), plus a placeholder favicon.
- `site-data.json` — the extracted site data: source URLs, page titles, headings,
  contact details, social links, and a file-by-file map back to the Wix media IDs.
- `assets.json` — the raw asset manifest (file sizes and source media names).

The six `gallery-*.png` files and the two `product-*.png` files are the images
published on the site. The two `hero-*.png` files are additional homepage banners.

## Important: the source text is thin

The published Wix pages carried almost no text — roughly 300–370 visible characters
per page, mostly navigation, the heading "Discover the World of LukeTenn", the
contact email and footer credits. The gallery and services pages had no headings or
body text at all. So the copy in `index.html` is a minimal placeholder built from
what was actually published. It is not a full content migration.

If you want the new site to carry the real copy, send the text from the Wix editor
(or paste the page text here) and it can be dropped in.

## Preview locally

From this folder:

```bash
python3 -m http.server 8765
```

Then open `http://localhost:8765/`.

## Publish to GitHub Pages

1. Create a new public repository (for example `luketenn.github.io` for a
   username site, or any repo for a project site).
2. Push this folder to the repo root:
   ```bash
   git init
   git add .
   git commit -m "Static LukeTenn test build"
   git branch -M main
   git remote add origin <repo-url>
   git push -u origin main
   ```
3. In the repo: **Settings → Pages**, choose **Deploy from a branch**, branch
   `main`, folder `/ (root)`, then **Save**.
4. The site goes live at `https://<username>.github.io/<repo>/` (or
   `https://<username>.github.io/` for the special repo name).

GitHub Pages serves static files only — no server-side code. Forms need a third
party (for example Formspree) if you add one later.
