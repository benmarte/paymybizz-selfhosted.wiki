## Environment File Reference

**Note:** Most configuration is now handled through the **Setup Wizard** on first visit. The environment file only contains infrastructure settings (ports, internal URLs). Business settings like email, payments, and branding are configured through the wizard and stored in the database.

All configuration is managed through the `.env` file in the project root. Below is a complete reference of every variable.

### Convex CLI

| Variable | Default | Description |
|----------|---------|-------------|
| `CONVEX_SELF_HOSTED_URL` | `http://backend:3210` | Internal Docker hostname for the Convex CLI to reach the backend |
| `CONVEX_SELF_HOSTED_ADMIN_KEY` | Auto-generated | Admin key for authenticating with the backend. Generated automatically by the `convex-init` container |

**Warning:** Never share or commit your admin key. It grants full access to your Convex backend.

### Convex Backend

| Variable | Default | Description |
|----------|---------|-------------|
| `CONVEX_PORT` | `3210` | Host port for the Convex API (WebSocket connections) |
| `SITE_PROXY_PORT` | `3211` | Host port for file uploads, downloads, and HTTP actions |
| `CONVEX_CLOUD_ORIGIN` | `http://localhost:3210` | Public URL for the Convex API. Change when using tunnels or a reverse proxy |
| `CONVEX_SITE_ORIGIN` | `http://localhost:3211` | Public URL for the Convex site proxy. Change when using tunnels or a reverse proxy |
| `RUST_LOG` | `info` | Backend log level. Use `debug` or `trace` for troubleshooting |
| `DOCUMENT_RETENTION_DELAY` | `172800` | Seconds before deleted documents are purged (default: 48 hours) |

### Convex Dashboard

| Variable | Default | Description |
|----------|---------|-------------|
| `DASHBOARD_PORT` | `6791` | Host port for the Convex admin dashboard |
| `NEXT_PUBLIC_DEPLOYMENT_URL` | `http://localhost:3210` | URL the dashboard uses to connect to the backend |

### Frontend (Next.js)

| Variable | Default | Description |
|----------|---------|-------------|
| `FRONTEND_PORT` | `8177` | Host port for the PayMyBizz web application |
| `NEXT_PUBLIC_CONVEX_URL` | `http://localhost:3210` | Convex API URL used by the browser client |
| `NEXT_PUBLIC_CONVEX_SITE_URL` | `http://localhost:3211` | Convex site URL used by the browser for file operations |
| `WATCHPACK_POLLING` | `true` | Enable filesystem polling for hot-reload inside Docker |

### Google OAuth (Optional)

| Variable | Default | Description |
|----------|---------|-------------|
| `GOOGLE_CLIENT_ID` | — | Google OAuth client ID for sign-in and Calendar sync |
| `GOOGLE_CLIENT_SECRET` | — | Google OAuth client secret |

These are automatically pushed to the Convex backend on startup. Without them, only email/password authentication is available.

### Cloudflare Tunnel (Optional)

| Variable | Default | Description |
|----------|---------|-------------|
| `TUNNEL_TOKEN` | — | Cloudflare named tunnel token for stable public URLs |

## Port Configuration

All ports can be customized in `.env`. The defaults are:

```
CONVEX_PORT=3210
SITE_PROXY_PORT=3211
DASHBOARD_PORT=6791
FRONTEND_PORT=8177
```

**Tip:** If port 3210 is already in use, change `CONVEX_PORT` and update `CONVEX_CLOUD_ORIGIN`, `NEXT_PUBLIC_CONVEX_URL`, and `NEXT_PUBLIC_DEPLOYMENT_URL` to match.

## Admin Key Auto-Generation

The `convex-init` container handles admin key management automatically:

1. On first run, it calls `generate_admin_key.sh` inside the backend container
2. The generated key is saved to `CONVEX_SELF_HOSTED_ADMIN_KEY` in `.env`
3. On subsequent runs, the init container verifies the existing key against the backend
4. If the backend data volume was recreated, the old key becomes invalid and a new one is generated

## Development vs Production

PayMyBizz includes two Docker Compose files for different environments:

### docker-compose.dev.yml (Development)

- Frontend runs `next dev` with hot-reloading
- Source code is bind-mounted into the container (`volumes: .:/app`)
- File changes are reflected immediately via `WATCHPACK_POLLING=true`
- Uses a separate `dev_node_modules` volume to avoid conflicts with host

```bash
docker compose -f docker-compose.dev.yml up -d
```

### docker-compose.yml (Production)

- Frontend is built as a multi-stage Docker image using the `Dockerfile`
- Runs the optimized `next start` standalone server
- No source code bind-mount — the image is self-contained
- Includes a `cloudflared` service (activated with `--profile tunnel`)

```bash
docker compose up -d
```

**Note:** Both compose files share the same backend, dashboard, and convex-push services. The only difference is how the frontend is built and run.

## Data Storage

Backend data is persisted in a Docker volume mounted at `.convex_data:/convex/data`. This volume contains all your database records, file storage, and authentication state.

**Warning:** Deleting this volume (`docker compose down -v`) will erase all data. Always export your data first using Settings > Data > Export.
