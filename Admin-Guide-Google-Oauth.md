## Overview

Google OAuth enables "Sign in with Google" for your PayMyBizz instance. Without it, only email/password authentication is available. Google OAuth is also required for Google Calendar integration.

## Create a Google Cloud Project

1. Go to the [Google Cloud Console](https://console.cloud.google.com/)
2. Create a new project or select an existing one
3. Navigate to **APIs & Services > OAuth consent screen**
4. Select **External** user type and click **Create**
5. Fill in the required fields:
   - App name: `PayMyBizz`
   - User support email: your email
   - Developer contact email: your email
6. Click **Save and Continue**

## Configure the OAuth Consent Screen

1. On the **Scopes** page, click **Add or Remove Scopes**
2. Add the following scopes:
   - `openid`
   - `email`
   - `profile`
3. If you plan to use Google Calendar sync, also add:
   - `https://www.googleapis.com/auth/calendar`
   - `https://www.googleapis.com/auth/calendar.events`
4. Click **Save and Continue**

## Create OAuth Credentials

1. Navigate to **APIs & Services > Credentials**
2. Click **Create Credentials > OAuth client ID**
3. Select **Web application** as the application type
4. Set the name to `PayMyBizz`
5. Under **Authorized JavaScript origins**, add:

```
http://localhost:8177
```

6. Under **Authorized redirect URIs**, add:

```
{CONVEX_SITE_ORIGIN}/api/auth/callback/google
```

For a default local setup, this is:

```
http://localhost:3211/api/auth/callback/google
```

If using Cloudflare tunnels, replace with your tunnel site URL (e.g., `https://site.yourdomain.com/api/auth/callback/google`).

7. Click **Create** and copy the **Client ID** and **Client Secret**

## Configure PayMyBizz

You can configure Google OAuth in two ways:

### Option A: Setup Wizard (Step 5)

Enter your Client ID and Client Secret in the Google OAuth step of the setup wizard. The values are saved to the database and pushed to the Convex backend automatically.

### Option B: Environment Variables

Add the credentials to `.env`:

```env
GOOGLE_CLIENT_ID=your-client-id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your-client-secret
```

Restart the stack to apply:

```bash
docker compose down && bash scripts/start.sh
```

The init container pushes these values to the Convex backend as environment variables on startup.

## Verify Setup

1. Open your PayMyBizz instance
2. On the sign-in page, you should see a **Sign in with Google** button
3. Click it and complete the Google sign-in flow
4. You should be redirected back to PayMyBizz and signed in

## Troubleshooting

- **Redirect URI mismatch:** Ensure the redirect URI in Google Cloud Console exactly matches `{CONVEX_SITE_ORIGIN}/api/auth/callback/google`. The site origin is port 3211 by default, not 8177.
- **OAuth not appearing:** Check that `GOOGLE_CLIENT_ID` and `GOOGLE_CLIENT_SECRET` are set as Convex environment variables. View them in the Convex dashboard at `http://localhost:6791`.
- **Tunnel URLs:** When using Cloudflare tunnels, update both the redirect URI and JavaScript origins in Google Cloud Console to use your tunnel URLs. Quick tunnel URLs change on every restart.
