# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A static, no-build document scanner and word search tool. No framework, no dependencies, no build step — a single `index.html` file served via GitHub Pages at `https://userlog000.github.io/doc-word-scanner/`.

## Deployment

Push to `master` — GitHub Pages auto-deploys. No build step needed.

## Architecture

Everything lives in `index.html`. Three external libraries loaded from CDN:

- **PDF.js 3.11.174** (`cdnjs.cloudflare.com`) — renders PDF pages to a `<canvas>` and extracts text items via `page.getTextContent()`
- **Tesseract.js v5** (`unpkg.com`) — client-side OCR; recognizes text and returns word bounding boxes

### Two canvases, always stacked

```
#docBox (position: relative)
  #mc   — main canvas: image or rendered PDF page
  #hc   — highlight overlay canvas (transparent, pointer-events: none)
  #tl   — text layer div (unused for search; kept for potential future use)
```

All yellow highlights are drawn on `#hc` via the 2D canvas API. Both image and PDF search use the same `drawHL(bboxes)` function.

### File type handling

| File type | Detection | Search data source |
|-----------|-----------|-------------------|
| Image (JPG/PNG/WEBP) | `file.type.startsWith('image/')` | Tesseract.js OCR on a contrast-enhanced off-screen canvas → `ocrWords` (word-level) with `ocrLines` fallback |
| Text-based PDF | `pdfTextItems.length > 0` after `getTextContent()` | `pdfTextItems` array built from `page.getTextContent()` using `Util.transform` for pixel positions |
| Scanned PDF (image inside PDF) | `pdfTextItems.length === 0` after `getTextContent()` | Auto-triggers `runPdfOcr()` → same Tesseract pipeline as images, stored in `pdfOcrWords`/`pdfOcrLines` |

### Search flow

1. `doSearch()` → `searchImg()` or `searchPdf()` depending on `mode`
2. Both functions filter their respective data arrays with `.toLowerCase().includes(query)`
3. Word-level match first; if zero hits, falls back to line-level (`ocrLines` / `pdfOcrLines`)
4. Matched bboxes passed to `drawHL()` which paints yellow fills + orange strokes on `#hc`

### OCR preprocessing

Before passing to Tesseract, an off-screen canvas applies `grayscale(1) contrast(1.6) brightness(1.05)` via CSS filter. The display canvas (`#mc`) is never modified.

### Key state variables

```js
mode          // 'img' | 'pdf'
ocrWords      // image OCR word results [{text, bbox}]
ocrLines      // image OCR line results (fallback)
ocrDone       // bool — unlocks search input
pdfTextItems  // text-PDF: [{str, x0,y0,x1,y1}] for current page
pdfOcrWords   // scanned-PDF OCR word results
pdfOcrLines   // scanned-PDF OCR line results (fallback)
pdfOcrDone    // bool — unlocks search input for scanned PDFs
```

Page navigation (`bPrev`/`bNext`) calls `renderPg(n)` which resets all PDF state and re-runs text extraction or OCR for the new page.
