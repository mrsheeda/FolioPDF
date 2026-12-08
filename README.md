# FolioPDF

A private PDF toolkit that runs entirely in your browser. Files are processed on your device and are never uploaded to a server.

## Tools

| Tool | What it does |
|------|--------------|
| **Merge PDFs** | Combine two or more PDFs in any order (drag or arrow buttons). Optional page ranges per file, e.g. `1-3, 7`. Password-protected inputs can be unlocked inline. |
| **Images to PDF** | JPG, PNG, WebP, GIF and BMP to PDF, one image per page. Page size (A4, Letter, fit to image), orientation (auto, portrait, landscape) and margins. Phone photos keep their EXIF rotation. |
| **Unlock PDF** | Removes the open password and any print, copy or edit restrictions, given the correct password. Supports RC4, AES-128 and AES-256 encryption. It does not guess or crack passwords. |

## Run locally

It's a single static file with no build step.

```bash
# any static server works
python3 -m http.server 8080
# then open http://localhost:8080
```

Opening `index.html` directly from disk also works.

## Deploy

**Cloudflare Pages:** Create a project, connect this repo, leave the build command empty and set the output directory to `/`.

**GitHub Pages:** Settings → Pages → Deploy from a branch → `main` / root. On a free GitHub plan, the repo must be public to use Pages.

## How it works

| Part | Library |
|------|---------|
| PDF reading, writing, merging and decryption | [@cantoo/pdf-lib](https://www.npmjs.com/package/@cantoo/pdf-lib) 2.11.1 (a pdf-lib fork with encryption support) |
| First-page previews | [PDF.js](https://mozilla.github.io/pdf.js/) 3.11.174, loaded on demand |
| Fonts | Archivo from Google Fonts |

Libraries load from jsDelivr and cdnjs. After the page has loaded, everything works offline.

## Browser support

Current Chrome, Edge, Firefox and Safari, on desktop and mobile. Drag-to-reorder needs a mouse; on touch screens, use the arrow buttons.
