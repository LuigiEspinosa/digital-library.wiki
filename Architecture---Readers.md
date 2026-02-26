# Readers

The frontend has three reader components under `apps/web/src/lib/readers`. A single `<Reader>` component receives a `Book` and dispatches to the correct implementation based on `book.format`.

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant SvelteKit as PdfReader.svelte
    participant API as Fastify API
    participant pdfjs as PDF.js Worker

    User->>Browser: Navigate to /read
    Browser->>SvelteKit: onMount fires
    SvelteKit->>API: GET /api/books/:id/file (cookie auth)
    API-->>SvelteKit: ArrayBuffer
    SvelteKit->>pdfjs: getDocument({ data: buffer })
    pdfjs-->>SvelteKit: PDFDocumentProxy
    SvelteKit->>pdfjs: getPage(n) + getViewport()
    pdfjs-->>SvelteKit: PDFPageProxy + ViewPort
    SvelteKit->>Browser: canvas.render() + TextLayer.render()
    Browser-->>User: Page visible, text selectable

    Note over SvelteKit: On navigate / zoom / resize
    SvelteKit->>pdfjs: getPage(n) with new scale
    pdfjs-->>SvelteKit: Re-rendered page
    SvelteKit->>API: PUT /api/books/:id/progress (debounced 1s)
```

## Reader.svelte

Format dispatcher. Passes `book`, `initialCfi` (string), and `onProgress` down.

For PDF, converts the stored CFI string to a page number via `parseStoredPage`.

| Format | Component | Progress Type |
| ---- | ---- | ---- |
| epub | EpubReader.svelte | CFI string |
| pdf | PdfReader.svelte | Page number string ("42") |
| cbz / cbr | ComicReader | - |

## EpubReader.svelte

Uses `epubjs`. Fetches the file as an ArrayBuffer via authenticated `fetch` (epubjs internal XHR does not forward cookies). Registers three themes (light, sepia, dark) and applies font size, font family, and line height via `rendition.themes.override`. Progress is stored as a CFI string.

## PdfReader.svelte

Uses `pdfjs-dist` (client-side only; no `canvas` npm package needed in the browser). The PDF.js worker is loaded via Vite `?url` import so it runs off the main thread.

### Rendering

1. File fetched as ArrayBuffer via authenticated `fetch`.
2. `pdfjs.getDocument({ data: buffer })` parses the PDF in the worker.
3. `pdfDoc.getPage(n)` + `page.getViewport({ scale })` produces a viewport.
4. Canvas width/height attributes are set to the viewport pixel dimensions.
5. `page.render({ canvasContext, viewport })` pains the page.
6. `TextLayer` renders invisible positioned spans above the canvas for text selection.

### Zoom and Fit

Scale is computed by `computeScale` in `pdfUtils.ts`:

- `fit-width`: `(containerWidth - 48) / pageWidth` (48px = p-6 padding both sides)
- `fit-page`: `min(fit-width-scale, (usableHeight - 48) / pageHeight)`
- `custom`: explicit value stepped through `ZOOM_STEPS = [0.5, 0.75, 1.0, 1.25, 1.5, 2.0]`

A `ResizeObserver` on the container re-renders on window resize for fit modes. Custom zoom is not re-fit on resize.

### Render cancellation

`renderGen` is a module-level counter incremented on every `renderPage` call. Each async rennder captures its gen at start and aborts if `gen !== renderGen` after any `await`, preventing stale renders from overwriting newer ones.

### Progress

Stored as a plain page number string (`"42"`) in `reading_progress.position`. Debounced 1 second. Flushed synchronously in `onDestroy`.

## pdfUtils.ts

Pure utility functions with no DOM or Svelte dependency, fully unit-tested:

| Function | Purpose |
| ---- | ---- |
| `clampPage(page, total)` | Clamps a page number to [1, total] |
| `computeScale(fitMode, w, h, pw, ph, custom)` | Returns CSS scale for a given fit mode |
| `zoomOutStep(current)` | Next smaller step in ZOOM_STEPS, or null |
| `zoomInStep(current)` | Next larger step in ZOOM_STEPS, or null |
| `parsedStoredPage(raw)` | Parses a stored position string to a page number |

