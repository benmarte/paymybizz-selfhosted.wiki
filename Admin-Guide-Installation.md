## Prerequisites

- **Docker** and **Docker Compose** (v2+)

No Node.js required — everything runs inside containers.

**Tip:** On macOS, install [Docker Desktop](https://www.docker.com/products/docker-desktop/) which includes Docker Compose. On Linux, install Docker Engine and the Compose plugin separately.

## Quick Start

1. Clone the self-hosted repository:

```bash
git clone https://github.com/benmarte/paymybizz-selfhosted.git
cd paymybizz-selfhosted
```

2. Copy the environment template:

```bash
cp .env.example .env
```

3. Start the application:

```bash
docker compose up -d
```

4. Open `http://localhost:8177` in your browser.

## Access URLs

| Service          | URL                        |
|------------------|----------------------------|
| App              | http://localhost:8177      |
| Convex Backend   | http://localhost:3210      |
| Convex Dashboard | http://localhost:6791      |

## Remote Access (Cloudflare Tunnel)

To expose the app to the internet, add your Cloudflare tunnel token to `.env`:

```bash
TUNNEL_TOKEN=your_cloudflare_tunnel_token
```

Then start with the tunnel profile:

```bash
docker compose --profile tunnel up -d
```

## Convex Dashboard

The Convex Dashboard (`:6791`) requires an admin key for login. Retrieve it with:

```bash
docker run --rm \
  -v "$(pwd)/.convex_data/keys:/keys" \
  alpine cat /keys/admin-key
```

For remote servers, create an SSH tunnel first:

```bash
ssh -L 6791:localhost:6791 user@your-server
```

Then visit `http://localhost:6791` in your browser.

## Data Persistence

By default, all data is stored in the `convex_data` Docker volume. To persist data to a local directory instead, create a `docker-compose.override.yml`:

```yaml
services:
  backend:
    volumes:
      - ./data:/convex_data
```

## Updating

Pull the latest images and restart:

```bash
docker compose pull && docker compose up -d
```

## Complete the Setup Wizard

1. Open `http://localhost:8177` in your browser
2. The **Setup Wizard** appears automatically on first visit
3. Follow the 8-step wizard to configure:
   - Business information (name, email, address)
   - Invoice defaults (currency, tax rate, payment terms)
   - Email provider (Gmail or Resend — optional)
   - Google OAuth (optional)
   - Payment methods (optional)
   - Appearance (optional)
4. Click **Launch Dashboard** to complete setup
5. Create your first user account on the sign-in page

![Sign in page](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/signin-page.png)

The first user to sign up automatically receives the **owner** role with full admin access.

All settings configured in the wizard can be changed later in **Settings**:

![Settings — general configuration](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-general-defaults.png)

## Setting Up Field-Level Encryption (Required)

PayMyBizz encrypts sensitive values (OAuth tokens, Stripe API keys) stored in
the database. Before deploying, you must set an encryption key:

1. Generate a key:
   ```bash
   openssl rand -hex 32
   ```
2. Copy the output (a 64-character hex string).
3. In your Convex dashboard → Settings → Environment Variables, add:
   - Key: `CONVEX_ENCRYPTION_KEY`
   - Value: the 64-character hex string from step 1

**Keep this key secret and back it up.** If lost, all stored OAuth tokens and
API keys will be unrecoverable and users will need to reconnect their integrations.

After deploying with the key set, run the back-fill migrations from the Convex
dashboard (Functions → `migrations/encryptExistingSecrets`):
1. `migrateGoogleTokens`
2. `migrateSettingsSecrets`
3. `migrateTokenHashes` *(note: this invalidates existing payment share links — regenerate them from the invoice detail page)*

## Troubleshooting

- **Backend won't start:** `docker compose logs backend`
- **Port conflicts:** Edit port variables in `.env`
- **Clean slate (wipes all data):** `docker compose down -v --remove-orphans`
