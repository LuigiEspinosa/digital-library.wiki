## How FTS5 full-text search works

The `books_fts` virtual table is a shadow of `books`, kept in sync by three SQLite triggers. It indexes the
`title` and `author` columns using the porter stemmer with ASCII tokenization:

```sql
CREATE VIRTUAL TABLE books_fts USING fts5(
  title, author,
  content='books', content_rowid='rowid',
  tokenize='porter ascii'
);
```

The porter stemmer means searching "robot" also matches "robots" and "robotic". ASCII tokenization means accented
characters are treated as their base ASCII equivalents.

## Query sanitization

User input is sanitized before being passed to FTS5 to avoid query syntax errors:

```ts
  const ftsQuery = filters.q.trim().replace(/["'()*-]/g, '').trim() + '*';
```

The regex strips FTS5 operator characters `(", ', (, ), *, -)`. A prefix wildcard `*` is then appended so "dun"
matches "dune". This means phrase queries and NOT operators are not supported by design. The intent is simple
keyword search, not a query DSL.

## BM25 ranking

When q is present, BookRepository.findByLibrary switches to a JOIN path to access the rank virtual column exposed
by FTS5:

```sql
  SELECT b.*
  FROM books b
  JOIN books_fts ON books_fts.rowid = b.rowid
  WHERE books_fts MATCH ?
    AND b.library_id = ?
    -- ...other filters
  ORDER BY books_fts.rank
```

`books_fts.rank returns BM25 scores where lower (more negative) values = better match. ORDER BY books_fts.rank ASC`
therefore puts the most relevant book first.

The sort and order query parameters are intentionally ignored when `q` is active. BM25 relevance always overrides
manual sorting when the user is searching.

This JOIN approach is required to access rank. Using `rowid IN (SELECT rowid FROM books_fts WHERE ...)` (the
subquery pattern) does not expose the rank column.

### Browse & Filter Flow

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant SvelteKit as SvelteKit<br/>(+page.server.ts)
    participant API as Fastify API
    participant DB as SQLite + FTS5

    User->>Browser: Applies filter (format, tag, search term)
    Browser->>SvelteKit: GET /libraries/:id?format=epub&q=robots&tags=fiction
    Note over SvelteKit: Parses URL params,<br/>builds URLSearchParams for API

    par Parallel fetches
        SvelteKit->>API: GET /api/libraries/:id/books?...
        SvelteKit->>API: GET /api/libraries/:id/books/filters
    end

    API->>DB: SELECT with dynamic WHERE<br/>(format, FTS5 MATCH, json_each tags)
    DB-->>API: Matching rows + COUNT(*)
    API-->>SvelteKit: { data, total, limit, offset }

    API->>DB: SELECT DISTINCT format, author, series...
    DB-->>API: Filter option lists
    API-->>SvelteKit: { formats, authors, series, tags, languages }

    SvelteKit-->>Browser: SSR page with books + filter sidebar
    Browser-->>User: Grid/list renders, GSAP staggers cards in

    User->>Browser: Clicks to book detail
    Browser->>SvelteKit: GET /libraries/:id/books/:bookId
    SvelteKit->>API: GET /api/books/:bookId
    API-->>SvelteKit: { book }
    SvelteKit-->>Browser: Detail page (SSR)
    Browser-->>User: Cover slides in from left,<br/>metadata slides in from right
```

## Combining filters with FTS

All non-FTS filters (format, author, series, language, tags) are collected as WHERE conditions against the books
table (b.\*) and applied as AND conditions on top of the FTS match:

```sql
  WHERE books_fts MATCH ?        -- FTS condition must be first
    AND b.library_id = ?
    AND b.format = ?             -- optional
    AND b.language = ?           -- optional
    AND EXISTS (...)             -- optional tag condition
```

Tag filters use `json_each` with `OR` semantics between tags, `AND` between tags and everything else.

## URL-driven filter state

All filter state lives in the URL. The SvelteKit `+page.server.ts` reads query params on every navigation and passes
them to the API. This makes filter combinations bookmarkable and back-button-safe.

The search input has a 350ms debounce: navigation fires 350ms after the user stops typing, not on every keystroke.
Pressing Enter cancels the pending timer and navigates immediately.

### Full-Text Search Flow

```mermaid
sequenceDiagram
    actor User
    participant Input as Search Input<br/>(350ms debounce)
    participant SK as SvelteKit<br/>+page.server.ts
    participant API as Fastify API<br/>BookRepository
    participant FTS as SQLite FTS5<br/>books_fts

    User->>Input: types "dune"
    Note over Input: waits 350ms
    Input->>SK: goto(?q=dune)
    SK->>API: GET /libraries/:id/books?q=dune
    Note over API: ftsActive = true
    API->>FTS: JOIN books_fts WHERE books_fts MATCH 'dune*'
    FTS-->>API: rows ordered by books_fts.rank (BM25)
    API-->>SK: { data: [...], total: N }
    SK-->>User: cards rendered with highlighted terms
```
