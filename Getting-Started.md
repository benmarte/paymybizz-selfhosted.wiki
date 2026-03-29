## Welcome to PayMyBizz

PayMyBizz is a freelancer and small business invoicing platform that helps you manage clients, track time, create invoices, and process payments — all in one place. This guide walks you through your first steps.

## First-Time Setup

When you visit PayMyBizz for the first time, a **Setup Wizard** guides you through initial configuration. The wizard only appears once — before any user accounts exist.

The wizard walks you through:
1. **Business Information** — Your company name, email, and address
2. **Invoice Defaults** — Currency, tax rate, and payment terms
3. **Email Provider** — Configure Gmail or Resend for sending invoices (optional)
4. **Authentication** — Enable Google sign-in (optional)
5. **Payment Methods** — Set up Stripe, Zelle, and other payment options (optional)
6. **Appearance** — Choose your accent color (optional)

After completing the wizard, you are redirected to the sign-in page to create your first account.

![Settings page — configure business info anytime](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-general-defaults.png)

**Note:** All settings configured in the wizard can be changed later in **Settings**.

## Creating Your Account

You can sign up for PayMyBizz using one of two methods:

1. **Email and Password** — Enter your email and choose a password (minimum 8 characters).
2. **Google Sign-In** — Click "Sign in with Google" for one-click account creation.

After signing in for the first time, you are taken directly to the dashboard.

![Sign in page](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/signin-page.png)

## Onboarding Wizard

![Onboarding wizard — Step 1, add your first client](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/e2e/onboarding/step-1-client.png)

The first time you reach the dashboard with no clients yet, a **two-step wizard** appears automatically to help you get started quickly:

1. **Add your first client** — Enter a name, email address, and optional company name.
2. **Create your first project** — Give the project a name and choose a billing type (Hourly, Retainer, or Fixed).

![Onboarding wizard — Step 2, create your first project](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/e2e/onboarding/step-2-project.png)

The wizard creates both records and dismisses itself. If you want to skip it, click **Skip for now** — the wizard will reappear the next time you open the app until you have at least one client.

Once a client exists the wizard never appears again. All clients and projects can be managed in full detail from the **Clients** and **Projects** sections in the sidebar.

## Setting Up Your Business Profile

![Settings page — General tab](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-page.png)

If you completed the Setup Wizard, your business profile is already configured. You can make changes at any time in Settings.

Before you send your first invoice, configure your business details so they appear correctly on every document you send.

1. Navigate to **Settings** from the sidebar.
2. Fill in the **General** tab:
   - Business name
   - Business email (used as the "from" address on invoice emails)
   - Street address, city, state, ZIP, and country
3. Set your **default tax rate** and **payment terms** (e.g., "Net 30").
4. Click **Save**.

**Tip:** You can also upload your company logo under the Appearance tab. The logo appears on invoices and email notifications.

## Quick Tour of the Dashboard

![Dashboard overview showing widgets and business summary](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/dashboard-overview.png)

Your dashboard is the home screen of PayMyBizz. It shows real-time business data across customizable widgets:

- **Stats Cards** — Total revenue, outstanding balance, overdue amount, and hours tracked this month.
- **Revenue vs Expenses** — A monthly bar chart comparing income and spending.
- **Client Hours Remaining** — Progress bars for retainer clients showing budget usage.
- **Top Clients** — Your highest-revenue clients ranked by paid invoices.
- **Aging Receivables** — Unpaid invoices grouped by how many days overdue.
- **Recent Invoices** — The latest invoices with status badges.
- **Recent Time Entries** — Your most recent tracked work sessions.
- **Calendar Drafts** — Pending Google Calendar events waiting for review.

You can hide or show any widget by clicking the **Customize Widgets** button in the top-right corner.

## Navigating the Sidebar

![Sidebar navigation](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/sidebar-navigation.png)

The sidebar provides quick access to every section of the app:

| Section | What It Does |
|---------|-------------|
| Dashboard | Business overview and widgets |
| Clients | Manage your client list |
| Projects | Organize work by project |
| Time | Track billable hours |
| Invoices | Create and send invoices |
| Expenses | Log business expenses |
| Payments | View payment records |
| Recurring | Automate invoice generation |
| Calendar | Visual timeline of events |
| Reports | Financial summaries and exports |
| Settings | Account and business configuration |

## Using Global Search

![Global search command palette](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/search-palette.png)

Press **Cmd+K** (Mac) or **Ctrl+K** (Windows/Linux) to open the command palette. From here you can:

- Navigate to any page by typing its name
- Search for clients by name
- Find invoices by number
- Jump to recent items

This is the fastest way to move around PayMyBizz.

## Keyboard Shortcuts

Press **Cmd+/** or **Ctrl+/** to view all available keyboard shortcuts at any time.

## Securing Your Account

![Settings security and two-factor authentication](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-security.png)

For added security, enable two-factor authentication:

1. Go to **Settings** and open the **2FA** tab.
2. Click **Set Up 2FA**.
3. Scan the QR code with an authenticator app (Google Authenticator, Authy, or similar).
4. Enter the 6-digit verification code to confirm setup.

**Note:** Save your recovery codes in a safe place. You will need them if you lose access to your authenticator app.

## Next Steps

Now that your account is set up, here is a recommended workflow to get started:

1. **Add your first client** — The onboarding wizard handles this automatically on first login, or go to Clients and click "Add Client".
2. **Create a project** — The wizard creates one alongside the client, or go to Projects and click "New Project".
3. **Track your time** — Start a timer or log hours manually.
4. **Send an invoice** — Create an invoice from your tracked time and email it to your client.
5. **Record a payment** — Log the payment once your client pays.

Each of these steps is covered in detail in the guides that follow.
