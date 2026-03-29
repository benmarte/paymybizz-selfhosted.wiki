## Overview

PayMyBizz sends emails for invoices, payment reminders, and team invitations. Two email providers are supported: **Gmail SMTP** and **Resend API**.

## Configuration Methods

Email can be configured in two places:

- **Setup Wizard (Step 4)** — during initial setup
- **Settings > Email** — after setup is complete

Both methods store credentials in the database with a `secret:` prefix for security.

## Gmail SMTP

### Prerequisites

- A Gmail account
- **Two-Factor Authentication (2FA)** enabled on the account
- A 16-character **App Password** (not your regular Gmail password)

### Generate an App Password

1. Go to [Google Account Security](https://myaccount.google.com/security)
2. Ensure **2-Step Verification** is turned on
3. Go to [App Passwords](https://myaccount.google.com/apppasswords)
4. Select **Mail** as the app and your device
5. Click **Generate**
6. Copy the 16-character password (spaces are ignored)

### Configure in PayMyBizz

1. Go to **Settings > Email**
2. Select **Gmail** as the provider
3. Enter your Gmail address and the app password
4. Click **Send Test Email** to verify
5. Save the configuration

## Resend API

### Prerequisites

- A [Resend](https://resend.com) account
- A verified sending domain or use `onboarding@resend.dev` for testing

### Get Your API Key

1. Log in to [Resend](https://resend.com/api-keys)
2. Click **Create API Key**
3. Copy the key (starts with `re_`)

### Configure in PayMyBizz

1. Go to **Settings > Email**
2. Select **Resend** as the provider
3. Enter your API key and the "from" email address
4. Click **Send Test Email** to verify
5. Save the configuration

## Email Types

PayMyBizz sends the following email types:

| Type | Trigger | Includes |
|------|---------|----------|
| Invoice | Sending an invoice to a client | PDF attachment, payment link (if Stripe configured) |
| Payment Reminder | Manual or automatic reminder for overdue invoices | Invoice details, payment link |
| Team Invitation | Inviting a new team member | Invitation link (expires in 7 days) |
| Test Email | Clicking "Send Test Email" in settings | Confirmation message |

## Troubleshooting

- **Gmail "Less secure apps" error:** Gmail requires app passwords, not your regular password. Ensure 2FA is enabled first.
- **Resend 403 error:** Verify your sending domain is verified in Resend, or use `onboarding@resend.dev` for testing.
- **Emails not arriving:** Check spam folders. For Gmail, ensure the app password is correct (16 characters, no spaces). For Resend, verify the API key is active.
- **Test email works but invoices fail:** Ensure the client has a valid email address set.
