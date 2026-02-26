- SQLite database at `DATABASE_PATH` (default `/data/library.db`).
- WAL mode is enabled on every connection via `PRAGMA journal_mode=WAL`.
- Schema is applied on startup in `apps/api/src/db/migration.ts`.

```mermaid
erDiagram
    users {
        text id PK
        text email UK
        text password_hash
        boolean is_admin
        text created_at
    }
    sessions {
        text id PK
        text user_id FK
        text expires_at
    }
    libraries {
        text id PK
        text name
        text description
        text created_at
    }
    user_libraries {
        text user_id FK
        text library_id FK
    }
    books {
        text id PK
        text library_id FK
        text title
        text author
        text format
        text sha256 UK
        text file_path UK
        text language
        text tags
        text created_at
    }
    books_fts {
        text title
        text author
        text description
    }

    users ||--o{ sessions : has
    users ||--o{ user_libraries : accesses
    libraries ||--o{ user_libraries : grants
    libraries ||--o{ books : contains
    books ||--|| books_fts : "synced by triggers"
```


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

## reading_progress

Stores the last-known reading position per user per book. Primary key is the composite `(user_id, book_id)` pair, so INSERT OR REPLACE naturally upserts without needing a separate UPDATE path.

```sql
CREATE TABLE IF NOT EXISTS reading_progress (
  user_id    TEXT NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  book_id    TEXT NOT NULL REFERENCES books(id) ON DELETE CASCADE,
  position   TEXT NOT NULL,
  updated_at TEXT NOT NULL DEFAULT (datetime('now')),
  PRIMARY KEY (user_id, book_id)
);
```

| Column     | Type | Notes                                                           |
| ---------- | ---- | --------------------------------------------------------------- |
| user_id    | TEXT | FK to users.id, cascades on user delete                         |
| book_id    | TEXT | FK to books.id, cascades on book delete                         |
| position   | TEXT | CFI string for EPUB; page number string for PDF/comics (future) |
| updated_at | TEXT | ISO-8601 datetime, set by SQLite default on every upsert        |

