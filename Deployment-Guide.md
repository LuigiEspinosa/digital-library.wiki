## Prerequisites

- Hetzner VPS (Ubuntu 22.04 or Debian 12)
- Domain managed in Cloudflare (proxy OFF, grey cloud / DNS only)
- Hetzner DNS token (for Let's Encrypt DNS-01 challenge)
- GitHub repository with Actions enabled

## First deploy

SSH into your VPS and run:

```bash
git clone https://github.com/your-username/digital-library.git /opt/digital-library
cd /opt/digital-library
cp .env.example .env
# edit .env with production values
mkdir -p data/books data/covers data/inbox
docker compose up -d --build
```

Check logs:

```bash
docker compose logs -f
```

The API seeds the admin user on first run using `ADMIN_EMAIL` and `ADMIN_PASSWORD`.

### Subsequent deploys

GitHub Actions handles this automatically on every push to main that passes tests. See
`.github/workflows/deploy.yml`.

```mermaid
flowchart TD
    Push[Push to branch] --> PR[Open Pull Request]
    PR --> CI[GitHub Actions: CI job]
    CI --> Test[pnpm test]
    CI --> TC[pnpm typecheck]
    Test & TC --> Gate{All pass?}
    Gate -->|No| Blocked[Merge blocked]
    Gate -->|Yes| Merge[Merge to main]
    Merge --> Deploy[GitHub Actions: Deploy job]
    Deploy --> SSH[SSH into Hetzner VPS]
    SSH --> Pull[git pull origin main]
    Pull --> Up[docker compose up -d --build]
    Up --> Live[Live at library.cuatro.dev]
```

### Manual redeploy

```bash
cd /opt/digital-library
git pull
docker compose up -d --build
```

## Caddy and TLS

Caddy uses a custom image built with the Hetzner DNS plugin (`Dockerfile.caddy`).
TLS certificates are issued automatically via Let's Encrypt DNS-01 using `HETZNER_DNS_API_TOKEN`.

Caddy config (Caddyfile) routes:

- `<your_domain>` to the SvelteKit frontend on port 3000
- `<your_domain>/api/*` to the Fastify API on port 4000
- `<your_domain>/files/*` served as static files from the API

## Cloudflare configuration

1. Add an A record pointing `<your_domain>` to your VPS IP.
2. Set proxy status to DNS only (grey cloud). Cloudflare proxying breaks the Let's Encrypt DNS-01 challenge.

### GitHub Actions secrets

Set these in your repository Settings > Secrets and variables > Actions:

| Secret      | Value                                                                               |
| ----------- | ----------------------------------------------------------------------------------- |
| VPS_HOST    | Your VPS IP address                                                                 |
| VPS_USER    | SSH user (e.g. root or deploy)                                                      |
| VPS_SSH_KEY | Private SSH key (the VPS must have the corresponding public key in authorized_keys) |
| SERVER_PORT | SSH port (default 22)                                                               |

### Data volume

All runtime data is stored in ./data/ on the VPS and mounted into containers:

```txt
  /opt/digital-library/data/
    library.db       (SQLite database)
    books/           (uploaded book files)
    covers/          (generated cover thumbnails)
    inbox/           (watched folder for auto-import)
```

Back up this directory to keep your library safe.
