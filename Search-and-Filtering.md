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
