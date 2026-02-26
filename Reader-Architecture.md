## Component hierarchy

```md
  +page.svelte (reader route)
    SSR: loads book + initialCfi in parallel
    |
    Reader.svelte (format dispatcher)
      book.format === "epub"  -> EpubReader.svelte
      book.format === "pdf"   -> placeholder (Phase 8)
      book.format === "cbz"   -> placeholder (Phase 9)
```

## EpubReader internals

epub.js is imported dynamically inside `onMount` because it accesses `window` and `document` on module load, making it incompatible with SSR.

The EPUB file is fetched manually via `fetch('/api/books/:id/file', { credentials: 'include' })`. epub.js's internal XHR does not forward cookies, so the pre-fetched `ArrayBuffer` is passed directly to `ePub(buffer)`.

Theme CSS is injected into the epub.js iframe via `rendition.themes.register()` + `rendition.themes.select()`. The `!important` flag is required on every property because EPUB stylesheets often use high-specificity inline rules that would otherwise win the cascade.

## Progress save lifecycle

1. epub.js fires `relocated` on every page turn.
2. `scheduleSave(cfi)` starts a 2-second debounce timer (resets on rapid turns).
3. After 2 seconds, `onProgress(cfi)` is called, which is the `saveProgress` function in `+page.svelte`.
4. `saveProgress` sends `PUT /api/books/:id/progress` with the CFI.
5. On component destroy (navigation away), `flushSave()` cancels the timer and calls `onProgress` immediately with the last known CFI so no progress is lost.

## Settings persistence

`userSettings` is a custom Svelte store backed by `localStorage`. On store creation it reads the saved JSON blob (falling back to defaults if absent or malformed). Each `set(key, value)` call writes only the changed key into the store and persists the full updated object back to `localStorage`.

## Known limitations (open issues)

- **Theme flash**: CSS injection into the cross-origin iframe is asynchronous. Switching themes shows a brief mismatch between the outer shell and the iframe while epub.js repaints. Tracked as a bug; fix will use `rendition.hooks.content` to inject `<style>` directly into each chapter document.
- **Line width on wide screens**: single-column paginated layout has no max-width cap. Text spans the full viewport on large monitors. Tracked as a feature; fix will add a max-width setting and a double-page spread toggle.
