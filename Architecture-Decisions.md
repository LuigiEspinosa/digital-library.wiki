### High-level Diagram

```mermaid
graph TB
    Caddy[Caddy<br/>Reverse Proxy + Auto HTTPS]
    SvelteKit[SvelteKit]
    FastifyAPI[Fastify API]
    SQLite[SQLite + FTS5]
    BooksData["/data/<br/>books/"]
    Redis["Redis<br/>(jobs)"]

    Caddy -->|Port 3000| SvelteKit
    Caddy -->|Port 4000| FastifyAPI
    FastifyAPI -->SQLite
    FastifyAPI -->BooksData
    FastifyAPI -->Redis
```

## ADR-001: SQLite instead of PostgreSQL

**Decision:** Use SQLite with `better-sqlite3` as the only database.

**Reason:** This app is designed to run on a single VPS or Raspberry Pi. PostgreSQL would require a separate
container, a connection pool, and additional ops overhead. SQLite in WAL mode handles concurrent reads well and
its FTS5 extension covers all search requirements. Zero infra, ACID, and fast enough for a single-user or
small-group library.

**Trade-off:** Cannot scale horizontally across multiple nodes. Acceptable for the target use case.

## ADR-002: Session cookies instead of JWT

**Decision:** Server-side sessions stored in SQLite. HttpOnly cookie contains only the session ID.

**Reason:** JWTs cannot be individually revoked without maintaining a denylist, which defeats their main
advantage. For a self-hosted app with a small user count, server-side sessions are simpler and safer. Instant
revocation on logout is a hard requirement.

## ADR-003: BM25 ranking via JOIN instead of rowid subquery

**Decision:** When FTS search is active, use `JOIN books_fts ON books_fts.rowid = b.rowid` instead of `b.rowid IN (SELECT rowid FROM books_fts WHERE ...)`.

**Reason:** The `rank` virtual column (BM25 score) is only accessible when the FTS5 table appears directly in the
FROM clause or is joined. The subquery pattern hides the virtual table from the outer query, making `ORDER BY books_fts.rank` impossible.

## ADR-004: SHA-256 deduplication at upload time

**Decision:** Compute SHA-256 of the uploaded file before inserting. Return 409 with the existing book if the hash
already exists.

**Reason:** Prevents the library from accumulating duplicate files when users re-upload the same book. The hash is
stored and indexed (UNIQUE constraint) so lookups are O(1).

## ADR-005: Shared types package instead of cross-app imports

**Decision:** All TypeScript types shared between the API and the web app live in `packages/shared` and are
imported as `@digital-library/shared`.

**Reason:** Prevents circular dependencies and makes the monorepo build order explicit. The shared package
compiles first; both apps depend on it as a build artifact.

## ADR-006: Repository pattern for all database access

**Decision:** All SQL is written inside repository classes in `apps/api/src/db/repositories/`. Route handlers and
services call repository methods only.

**Reason:** Keeps SQL in one place per domain, makes unit testing straightforward (pass an in-memory
`better-sqlite3` instance), and prevents ad-hoc queries from spreading across the codebase.

## ADR-007: URL-driven filter state in the browse UI

**Decision:** All filter and pagination state is encoded in URL query parameters. SvelteKit `goto()` triggers
server-side data re-fetching on every filter change.

**Reason:** Bookmarkable URLs, working back button, shareable filtered views. No client-side state management
library needed. The trade-off is a full server round-trip per filter change, which is acceptable given SQLite's
read speed and the app's network locality (self-hosted).
