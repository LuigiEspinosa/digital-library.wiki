Copy `.env.example` to `.env` before first run.

| Variable                | Required   | Local value example     | Production value example Notes                                                                                               |
| ----------------------- | ---------- | ----------------------- | ---------------------------------------------------------------------------------------------------------------------------- |
| `DATABASE_PATH`         | yes        | `/data/library.db`      | `/data/library.db` Path inside the container. Mapped to the `data/` volume.                                                  |
| `WEB_ORIGIN`            | yes        | `http://localhost:3000` | `https://library.cuatro.dev` CORS allowlist. Must match the frontend URL exactly.                                            |
| `REDIS_URL`             | yes        | `redis://redis:6379`    | `redis://redis:6379` Container service name resolves inside Docker Compose.                                                  |
| `ADMIN_EMAIL`           | yes        | `admin@local.dev`       | your real email Seeded once on first run. Ignored if admin already exists.                                                   |
| `ADMIN_PASSWORD`        | yes        | `changeme`              | strong password Seeded once on first run. Change after first login.                                                          |
| `MAX_UPLOAD_BYTES`      | no         | `524288000`             | `524288000` Default 500 MB. Used by both the API and the SvelteKit adapter.                                                  |
| `BOOKS_PATH`            | no         | `/data/books`           | `/data/books` Where uploaded book files are stored.                                                                          |
| `COVERS_PATH`           | no         | `/data/covers`          | `/data/covers` Where generated cover thumbnails are stored.                                                                  |
| `TEMP_PATH`             | no         | `/tmp`                  | `/tmp` Temp dir for upload streaming before SHA-256 check.                                                                   |
| `SMTP_HOST`             | no         | `smtp.gmail.com`        | `smtp.gmail.com` Required for Kindle send feature.                                                                           |
| `SMTP_PORT`             | no         | `587`                   | `587`                                                                                                                        |
| `SMTP_USER`             | no         | `you@gmail.com`         | `you@gmail.com`                                                                                                              |
| `SMTP_PASS`             | no         | Gmail App Password      | Gmail App Password Use an App Password, not your account password.                                                           |
| `COMICVINE_API_KEY`     | no         | your key                | your key Free at comicvine.gamespot.com. Required for comic metadata.                                                        |
| `HETZNER_DNS_API_TOKEN` | yes (prod) | not needed locally      | Hetzner DNS API token Used only for Let's Encrypt DNS-01 ACME challenge via Caddy. Not a Cloudflare token. (see note below). |

### Note on DNS tokens

The domain `library.cuatro.dev` is managed in Cloudflare but Cloudflare proxy must be **disabled** (grey cloud /
DNS only). The `HETZNER_DNS_API_TOKEN` is only used by Caddy to pass the ACME DNS-01 challenge; it writes a
`_acme-challenge` TXT record via the Hetzner DNS API. Once the cert is issued, Hetzner DNS is no longer involved
in serving traffic.
