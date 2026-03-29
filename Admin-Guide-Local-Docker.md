## Prerequisites

- **Docker** and **Docker Compose** (v2+)
- **Git**
- At least **2 GB of free disk space**

## Local Docker Deployment

### Start the Stack

```bash
git clone https://gitlab.com/your-org/paymybizz.com.git
cd paymybizz.com
cp .env.example .env
docker compose up -d
```

The init container auto-configures everything in 6 steps: install dependencies, wait for backend, resolve admin key, setup authentication (RSA keys), push Convex functions, and sync environment variables.

### URLs

| Service | URL |
|---------|-----|
| App | http://localhost:8177 |
| Backend API | http://localhost:3210 |
| Dashboard | http://localhost:6791 |

### Stopping

```bash
docker compose down
```

### Data Persistence

All data is stored in the `convex_data` Docker volume. Stopping containers preserves your data. Only `docker compose down -v` deletes volumes.

## Docker Dev Mode (Hot Reload)

For development with live code changes inside Docker:

### Step 1: Run Initial Setup

Start the production stack first to set up auth and push functions:

```bash
docker compose up -d
```

Wait for the init container to complete:

```bash
docker compose logs -f convex-init
```

### Step 2: Switch to Dev Mode

```bash
docker compose -f docker-compose.dev.yml up
```

Dev mode differences:

- Frontend runs `next dev` with hot-reloading instead of a production build
- Source code is bind-mounted into the container (changes reflected immediately)
- `WATCHPACK_POLLING=true` enables file watching inside the container
- `convex-push` service watches for Convex function changes and deploys automatically
- Uses separate `dev_node_modules` and `push_node_modules` volumes to avoid host conflicts

## Remote Access with Quick Tunnels

Quick tunnels create temporary public URLs for testing remote access. No Cloudflare account needed.

### Prerequisites

Install `cloudflared`:

```bash
# macOS
brew install cloudflared

# Linux
curl -fsSL https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-amd64 -o /usr/local/bin/cloudflared
chmod +x /usr/local/bin/cloudflared
```

### Start Tunnels

Docker must be running first:

```bash
docker compose up -d
npm run tunnel:start
```

This creates 3 tunnels with random `*.trycloudflare.com` URLs:

| Tunnel | Port | Purpose |
|--------|------|---------|
| Frontend | 8177 | Web application |
| API | 3210 | Convex WebSocket connections |
| Site | 3211 | File uploads and HTTP actions |

The script automatically writes `.env.tunnel`, restarts the backend with tunnel URLs, and rebuilds the frontend.

### Stop Tunnels

```bash
npm run tunnel:stop
```

### Limitations

- URLs change on every restart
- Google OAuth redirect URIs must be updated in Google Cloud Console after each restart
- Not suitable for production

## Remote Access with Named Tunnels

Named tunnels provide persistent URLs under your own domain.

### Step 1: Create the Tunnel

1. Log in to [Cloudflare Zero Trust](https://one.dash.cloudflare.com/)
2. Go to **Access > Tunnels**
3. Click **Create a tunnel** and name it
4. Copy the **Tunnel Token**

### Step 2: Add Public Hostnames

Add 3 hostnames to the tunnel:

| Subdomain | Service |
|-----------|---------|
| `app.yourdomain.com` | `http://frontend:3000` |
| `api.yourdomain.com` | `http://backend:3210` |
| `site.yourdomain.com` | `http://backend:3211` |

### Step 3: Configure Environment

Update `.env`:

```env
TUNNEL_TOKEN=your-tunnel-token

CONVEX_CLOUD_ORIGIN=https://api.yourdomain.com
CONVEX_SITE_ORIGIN=https://site.yourdomain.com
NEXT_PUBLIC_CONVEX_URL=https://api.yourdomain.com
NEXT_PUBLIC_CONVEX_SITE_URL=https://site.yourdomain.com
```

Set the SITE_URL:

```bash
npx convex env set SITE_URL https://app.yourdomain.com --env-file .env
```

### Step 4: Start with Tunnel Profile

```bash
docker compose --profile tunnel up -d
```

## Production / VPS Deployment

### Server Requirements

- 2+ CPU cores
- 2+ GB RAM
- Docker and Docker Compose installed
- A domain name (for HTTPS)

### Security Checklist

- **Firewall:** Only expose ports 80 and 443. Block direct access to 3210, 3211, 6791, and 8177.
- **Admin key:** Generated automatically on first run. Never commit it to version control.
- **Dashboard:** Do not expose port 6791 publicly. Access it via SSH tunnel or VPN.
- **HTTPS:** Use a reverse proxy with TLS termination.

### Reverse Proxy with Caddy

Caddy provides automatic HTTPS with Let's Encrypt. Add it to your `docker-compose.yml`:

```yaml
  caddy:
    image: caddy:latest
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile
      - caddy_data:/data
    depends_on:
      - frontend
      - backend
    restart: unless-stopped
```

Create a `Caddyfile`:

```
app.yourdomain.com {
    reverse_proxy frontend:3000
}

api.yourdomain.com {
    reverse_proxy backend:3210
}

site.yourdomain.com {
    reverse_proxy backend:3211
}
```

Add `caddy_data` to the volumes section, then update `.env` with your domain URLs:

```env
CONVEX_CLOUD_ORIGIN=https://api.yourdomain.com
CONVEX_SITE_ORIGIN=https://site.yourdomain.com
NEXT_PUBLIC_CONVEX_URL=https://api.yourdomain.com
NEXT_PUBLIC_CONVEX_SITE_URL=https://site.yourdomain.com
```

### SSH Tunnel for Dashboard Access

Access the Convex dashboard without exposing it publicly:

```bash
ssh -L 6791:localhost:6791 user@your-server
```

Then open http://localhost:6791 in your local browser.

### Backups

Set up automated backups:

```bash
# Convex CLI export
npx convex export --env-file .env

# Docker volume backup
docker run --rm \
  -v paymybizzcom_convex_data:/data \
  -v $(pwd)/backups:/backup \
  alpine tar czf /backup/convex-$(date +%Y%m%d).tar.gz -C /data .
```

## Troubleshooting

- **Backend won't start:** Check `docker compose logs backend`. Ensure the `convex_data` volume is not corrupted. Try `docker compose down -v` for a clean start (destroys data).
- **Init container fails:** Run `docker compose logs convex-init`. Common causes: network issues during npm install, backend not reachable at `http://backend:3210`.
- **Admin key errors:** The key is tied to the backend data volume. If you recreated the volume, restart with `bash scripts/start.sh` to generate a new key.
- **Port conflicts:** Change ports in `.env` and update the corresponding `CONVEX_CLOUD_ORIGIN`, `NEXT_PUBLIC_CONVEX_URL`, etc.
- **Container rebuild:** After code changes, rebuild with `docker compose up -d --build`. To force a full rebuild: `docker compose build --no-cache frontend`.
