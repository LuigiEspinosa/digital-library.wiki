# Database Schema

- SQLite database at `DATABASE_PATH` (default `/data/library.db`).
- WAL mode is enabled on every connection via `PRAGMA journal_mode=WAL`.
- Schema is applied on startup in `apps/api/src/db/migration.ts`.

## Tables

### users

| Column       | Type    | Notes                               |
| ------------ | ------- | ----------------------------------- |
| id           | TEXT PK | nanoid                              |
| email        | TEXT    | UNIQUE                              |
| password     | TEXT    | Argon2 hash                         |
| is_admin     | INTEGER | 0 / 1                               |
| kindle_email | TEXT    | nullable                            |
| created_at   | TEXT    | ISO 8601, DEFAULT CURRENT_TIMESTAMP |

### sessions

| Column     | Type    | Notes            |
| ---------- | ------- | ---------------- |
| id         | TEXT PK | nanoid           |
| user_id    | TEXT FK | references users |
| expires_at | TEXT    | ISO 8601         |
| created_at | TEXT    | ISO 8601         |

### libraries

| Column      | Type    | Notes    |
| ----------- | ------- | -------- |
| id          | TEXT PK | nanoid   |
| name        | TEXT    |          |
| description | TEXT    | nullable |
| created_at  | TEXT    | ISO 8601 |

### user_libraries (ACL join table)

| Column     | Type | Notes                   |
| ---------- | ---- | ----------------------- |
| user_id    | TEXT | FK references users     |
| library_id | TEXT | FK references libraries |

Primary key is `(user_id, library_id)`.
Admins bypass this table entirely; all libraries are accessible.

### books

| Column       | Type    | Notes                                            |
| ------------ | ------- | ------------------------------------------------ |
| id           | TEXT PK | nanoid                                           |
| library_id   | TEXT FK | references libraries                             |
| title        | TEXT    |                                                  |
| author       | TEXT    | nullable                                         |
| format       | TEXT    | `epub` / `pdf` / `cbz` / `cbr` / `images`        |
| file_path    | TEXT    | UNIQUE, absolute path inside `/data/books/`      |
| cover_path   | TEXT    | nullable, absolute path inside `/data/covers/`   |
| description  | TEXT    | nullable                                         |
| series       | TEXT    | nullable                                         |
| series_idx   | REAL    | nullable                                         |
| tags         | TEXT    | nullable, JSON array e.g. `["fiction","sci-fi"]` |
| isbn         | TEXT    | nullable                                         |
| published_at | TEXT    | nullable, ISO 8601 date                          |
| page_count   | INTEGER | nullable                                         |
| file_size    | INTEGER | nullable, bytes                                  |
| sha256       | TEXT    | UNIQUE, used for deduplication                   |
| language     | TEXT    | nullable, BCP-47 e.g. `en`, `fr`                 |
| created_at   | TEXT    | ISO 8601                                         |

### books_fts (FTS5 virtual table)

Shadow table kept in sync with `books` via three triggers.

```sql
CREATE VIRTUAL TABLE books_fts USING fts5(
  title, author,
  content='books', content_rowid='rowid',
  tokenize='porter ascii'
);
```

Triggers: `books_ai` (after insert), `books_au` (after update), `books_ad` (after delete).

The porter stemmer means searching "robot" also matches "robots", "robotic", etc.
Prefix wildcard \* is appended to every query so "dun" matches "dune".

reading_progress

| Column     | Type    | Notes                                                 |
| ---------- | ------- | ----------------------------------------------------- |
| user_id    | TEXT FK |                                                       |
| book_id    | TEXT FK |                                                       |
| position   | TEXT    | CFI string for EPUB; page number string for PDF/comic |
| updated_at | TEXT    |                                                       |

Primary key is (user_id, book_id).
EPUB positions are always CFI strings, never page numbers. Page numbers do not survive reflow.
