## Overview

Cloudflare Tunnels let you access your PayMyBizz instance from anywhere without opening ports on your firewall or configuring a reverse proxy. Two options are available:

- **Quick tunnels** — no account required, random `*.trycloudflare.com` URLs, good for testing
- **Named tunnels** — persistent custom domain URLs, requires a Cloudflare account

## Option 1: Quick Tunnels

Quick tunnels create temporary public URLs with no Cloudflare account. URLs change every time you restart.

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

Docker services must be running first:

```bash
docker compose up -d
```

Then start the tunnels:

```bash
npm run tunnel:start
```

The `tunnel-start.sh` script creates 3 tunnels:

| Tunnel | Local Port | Purpose |
|--------|-----------|---------|
| Frontend | 8177 | Web application |
| API | 3210 | Convex WebSocket connections |
| Site | 3211 | File uploads/downloads and HTTP actions |

The script then:

1. Writes the tunnel URLs to `.env.tunnel`
2. Sets `SITE_URL` on the Convex backend to the frontend tunnel URL
3. Restarts the backend with tunnel URLs for `CONVEX_CLOUD_ORIGIN` and `CONVEX_SITE_ORIGIN`
4. Rebuilds the frontend with the tunnel URLs baked in as `NEXT_PUBLIC_CONVEX_URL` and `NEXT_PUBLIC_CONVEX_SITE_URL`

### Stop Tunnels

```bash
npm run tunnel:stop
```

This kills the tunnel processes and removes `.env.tunnel`.

### Limitations

- URLs change every time you restart tunnels
- Google OAuth redirect URIs must be updated in Google Cloud Console after each restart
- Not suitable for production use

## Option 2: Named Tunnels

Named tunnels provide persistent URLs under your own domain. They require a Cloudflare account with a domain.

### Create the Tunnel

1. Log in to [Cloudflare Zero Trust](https://one.dash.cloudflare.com/)
2. Go to **Access > Tunnels**
3. Click **Create a tunnel**
4. Name it (e.g., `paymybizz`)
5. Copy the **Tunnel Token**

### Add Public Hostnames

Add 3 public hostnames to the tunnel:

| Subdomain | Service | Port |
|-----------|---------|------|
| `app.yourdomain.com` | `http://frontend:3000` | Frontend |
| `api.yourdomain.com` | `http://backend:3210` | Convex API |
| `site.yourdomain.com` | `http://backend:3211` | Site proxy |

### Configure Environment

Set the tunnel token and update URLs in `.env`:

```env
TUNNEL_TOKEN=your-tunnel-token-here

CONVEX_CLOUD_ORIGIN=https://api.yourdomain.com
CONVEX_SITE_ORIGIN=https://site.yourdomain.com
NEXT_PUBLIC_CONVEX_URL=https://api.yourdomain.com
NEXT_PUBLIC_CONVEX_SITE_URL=https://site.yourdomain.com
```

Set the `SITE_URL` on the Convex backend:

```bash
npx convex env set SITE_URL https://app.yourdomain.com --env-file .env
```

### Start with Tunnel Profile

```bash
docker compose --profile tunnel up -d
```

The `cloudflared` container starts alongside the other services and connects to the named tunnel automatically.

### Update OAuth Redirect URI

If using Google OAuth, update the redirect URI in Google Cloud Console to:

```
https://site.yourdomain.com/api/auth/callback/google
```

And add `https://app.yourdomain.com` to the authorized JavaScript origins.

## Troubleshooting

- **Tunnel URL not appearing (quick tunnels):** Check `cloudflared` logs in `.tunnel-pids/`. Ensure no firewall is blocking outbound connections.
- **502 Bad Gateway:** The local service is not running. Check that all Docker containers are healthy with `docker compose ps`.
- **WebSocket errors:** Ensure the API tunnel points to port 3210, not 8177. The browser connects to the Convex API directly via WebSocket.
