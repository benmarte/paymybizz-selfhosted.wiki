## Stripe Credentials

PayMyBizz uses Stripe in two distinct ways, and credentials are stored differently for each:

| Credential | Where to configure | Purpose |
|---|---|---|
| `STRIPE_SECRET_KEY` | Convex environment variable | Platform billing — charges your users for the PayMyBizz subscription |
| Per-org Stripe secret key | Settings → Payments (in-app) | Accepts invoice payments on behalf of your org |
| Per-org Stripe publishable key | Settings → Payments (in-app) | Client-side payment form for your customers |
| Per-org Stripe webhook secret | Settings → Payments (in-app) | Verifies webhook events from your org's Stripe account |

> **Important:** Do **not** put per-org Stripe credentials in your `.env` file.
> They belong in the app's Settings UI and are stored encrypted in the database.
> Each organization manages their own Stripe account independently through the app.

## Overview

Stripe integration lets your clients pay invoices online via credit card. When a client clicks the payment link in an invoice email, they are taken to a Stripe Checkout page. After payment, the invoice is automatically marked as paid.

## Get Your API Keys

1. Log in to [Stripe Dashboard](https://dashboard.stripe.com/)
2. Navigate to **Developers > API keys**
3. Copy your keys:
   - **Publishable key** — starts with `pk_test_` (test) or `pk_live_` (production)
   - **Secret key** — starts with `sk_test_` (test) or `sk_live_` (production)

**Tip:** Use test keys during setup. Switch to live keys when you are ready to accept real payments.

## Configure PayMyBizz

You can configure Stripe in two places:

### Option A: Setup Wizard (Step 6)

Enter your Publishable Key and Secret Key in the Stripe step of the setup wizard.

### Option B: Settings Page

1. Go to **Settings > Payments**
2. Enter your Stripe Publishable Key and Secret Key
3. Save the configuration

## Set Up the Webhook

Stripe uses webhooks to notify PayMyBizz when a payment completes. This is required for automatic invoice status updates.

1. In Stripe Dashboard, go to **Developers > Webhooks**
2. Click **Add endpoint**
3. Set the endpoint URL to:

```
{CONVEX_SITE_ORIGIN}/stripe-webhook
```

For a default local setup:

```
http://localhost:3211/stripe-webhook
```

For tunnel/production setups, use your public site URL (e.g., `https://site.yourdomain.com/stripe-webhook`).

4. Under **Events to send**, select:
   - `checkout.session.completed`
5. Click **Add endpoint**
6. Copy the **Signing secret** (starts with `whsec_`)
7. Enter the signing secret in **Settings > Payments > Webhook Secret**

PayMyBizz uses timing-safe signature verification to validate webhook requests, preventing replay attacks and request forgery.

## Test the Integration

1. Create a test invoice and send it to a client
2. Open the payment link from the invoice email
3. On the Stripe Checkout page, use the test card:

```
Card number: 4242 4242 4242 4242
Expiry: any future date
CVC: any 3 digits
```

4. Complete the payment
5. Verify the invoice status changes to **Paid** in PayMyBizz

## Go Live

When ready for production:

1. Replace test keys (`pk_test_`, `sk_test_`) with live keys (`pk_live_`, `sk_live_`) in Settings
2. Create a new webhook endpoint in Stripe using your production URL
3. Update the webhook signing secret in Settings

## Troubleshooting

- **Payment completes but invoice stays "sent":** Check that the webhook is configured correctly. The endpoint must be reachable from the internet (not `localhost` in production). Verify the signing secret matches.
- **Webhook errors in Stripe Dashboard:** Check the Convex logs for errors. The webhook handler is at the site proxy URL (port 3211), not the frontend port (8177).
- **"No such checkout session" error:** Ensure you are using matching key pairs (both test or both live). Mixing test and live keys causes this error.
