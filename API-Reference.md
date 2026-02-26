- Base URL (local): `http://localhost:4000`
- Base URL (production): `https://library.cuatro.dev`

All endpoints require a valid session cookie unless marked public. Cookie name: `session` (HttpOnly, SameSite=Lax).

## Auth

### POST `/api/auth/login`

```json
{ "email": "user@example.com", "password": "secret" }
```

Returns 200 with Set-Cookie: session=... on success. 401 on bad credentials.

### POST `/api/auth/logout`

Clears the session. Returns 204.

### GET `/api/auth/me`

Returns the current user object or 401.

```json
{ "id": "...", "email": "...", "is_admin": false, "created_at": "..." }
```

### POST `/api/auth/register`

```json
{ "email": "user@example.com", "password": "secret" }
```

Returns 201 with the new user. Registration may be restricted to admins depending on config.

## Libraries

### GET `/api/libraries`

Returns libraries the current user has access to (admins get all).

```json
[{ "id": "...", "name": "...", "description": "...", "created_at": "..." }]
```

### GET `/api/libraries/:id`

Returns a single library. 403 if the user has no access.

## Books

### GET `/api/libraries/:id/books`

Returns a paginated, filterable list of books in a library.

Query parameters:

| Parameter | Type   | Description                                                                     |
| --------- | ------ | ------------------------------------------------------------------------------- |
| q         | string | Full-text search across title and author. Results are BM25-ranked when present. |
| format    | string | epub, pdf, cbz, cbr, or images                                                  |
| author    | string | Exact match                                                                     |
| series    | string | Exact match                                                                     |
| language  | string | BCP-47 code, e.g. en                                                            |
| tags      | string | Comma-separated. OR semantics within tags; AND with all other filters.          |
| sort      | string | title (default) / author / created_at / published_at. Ignored when q is set.    |
| order     | string | asc (default) / desc. Ignored when q is set.                                    |
| limit     | number | Default 20, max 100                                                             |
| offset    | number | Default 0                                                                       |

Response:

```json
{
  "data": [ ...Book ],
  "total": 42,
  "limit": 20,
  "offset": 0
}
```

When `q` is present: results are ordered by BM25 relevance (most relevant first). sort and order have no effect.

### GET `/api/libraries/:id/books/filters`

Returns distinct sorted values for all filterable fields scoped to the library.

```json
{
  "formats": ["epub", "pdf"],
  "authors": ["Asimov, Isaac", "Herbert, Frank"],
  "series": ["Foundation"],
  "languages": ["en", "fr"],
  "tags": ["classic", "sci-fi"]
}
```

### GET `/api/libraries/:id/books/:bookId`

Returns a single book. 404 if not found, 403 if no access to the library.

### POST `/api/libraries/:id/books`

Multipart upload. Field file is the book file. Returns 201 with the created book.
Returns 409 if a file with the same SHA-256 hash already exists (with the existing book record).
Returns 415 for unsupported file formats.

## Admin - Libraries

All routes require is_admin = true.

| Method | Route                          | Description             |
| ------ | ------------------------------ | ----------------------- |
| GET    | /api/admin/libraries           | List all libraries      |
| POST   | /api/admin/libraries           | Create a library        |
| PATCH  | /api/admin/libraries/:id       | Update name/description |
| DELETE | /api/admin/libraries/:id       | Delete library          |
| GET    | /api/admin/libraries/:id/users | List users with access  |

## Admin - Users

| Method | Route                                         | Description           |
| ------ | --------------------------------------------- | --------------------- |
| GET    | /api/admin/users                              | List all users        |
| POST   | /api/admin/users                              | Create a user         |
| DELETE | /api/admin/users/:userId                      | Delete a user         |
| PUT    | /api/admin/users/:userId/libraries/:libraryId | Grant library access  |
| DELETE | /api/admin/users/:userId/libraries/:libraryId | Revoke library access |

## Health

### GET `/api/health`

Public. Returns uptime and book count.

```json
{ "status": "ok", "version": "...", "uptime": 42.3, "book_count": 150 }
```

## Static files

Book covers are served directly by the API:

### GET `/files/covers/:filename`

No auth required (filenames are non-guessable nanoid-based names).

## Reading Progress

```mermaid
sequenceDiagram
 actor User
 participant Page as Reader Page (SvelteKit SSR)
 participant API as Fastify API
 participant DB as SQLite

 User->>Page: GET /libraries/:id/books/:bookId/read
 Page->>API: GET /api/books/:id/progress (parallel)
 Page->>API: GET /api/books/:id (parallel)
 API->>DB: SELECT position FROM reading_progress WHERE user_id AND book_id
 DB-->>API: { position: "epubcfi(...)" } or null
 API-->>Page: book + initialCfi
 Page-->>User: SSR page with Reader pre-seeded at saved position

 Note over User,DB: While reading

 User->>Page: Navigate to next page
 Page->>Page: epub.js fires "relocated" event
 Page->>Page: scheduleSave(cfi) -- 2s debounce
 Page->>API: PUT /api/books/:id/progress { position }
 API->>DB: INSERT OR REPLACE INTO reading_progress

 Note over User,DB: On page leave

 Page->>Page: onDestroy fires flushSave()
 Page->>API: PUT /api/books/:id/progress { position } (immediate)
```

Progress is stored per user per book using a CFI string (Canon Fragment Identifier).

CFI strings survive EPUB reflow and must always be used instead of page numbers.

### GET /api/books/:id/progress

Returns the saved reading position for the authenticated user.

- Auth required: yes (session cookie)
- ACL: user must have access to the library the book belongs to
- Response 200

```json
{ "position": "epubcfi(/6/4[chap01]!/4/2/2/1:0)" }
```

Returns `{ "position": null }` when no position has been saved yet.

#### Errors

| Code | Reason                                          |
| ---- | ----------------------------------------------- |
| 401  | No valid session cookie                         |
| 403  | User does not have access to the book's library |
| 404  | Book not found                                  |

### PUT /api/books/:id/progress

Upserts the reading position. Second call for the same user + book overwrites the first (INSERT OR REPLACE semantics).

- Auth required: yes (session cookie)
- ACL: user must have access to the library the book belongs to

Request body

```json
{ "position": "epubcfi(/6/4[chap01]!/4/2/2/1:0)" }
```

- position is required. An empty body or a missing field returns 400.
- Response: 204 No Content

#### Errors

| Code | Reason                                          |
| ---- | ----------------------------------------------- |
| 400  | position field missing from body                |
| 401  | No valid session cookie                         |
| 403  | User does not have access to the book's library |
| 404  | Book not found                                  |

