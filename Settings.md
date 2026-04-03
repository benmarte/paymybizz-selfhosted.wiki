![Settings page](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-page.png)

## Settings Overview

The Settings page is where you configure everything about your PayMyBizz account — from business details that appear on invoices to visual themes and security options. Settings are organized into tabs for easy navigation.

## General / Business Info

![General business info settings](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-page.png)

The General tab stores your core business information:

- **Business Name** — Your company or freelance business name. Appears on invoices and emails.
- **Business Email** — The email address shown as the sender on invoice emails.
- **Business Phone** — Optional contact phone number.
- **Street Address, City, State, ZIP** — Your business address, printed on invoices.
- **Country** — Your business country. This determines the default tax rate suggestions and tax estimate calculations.
- **State** — For US businesses, your state is used for state-level tax estimates.

## Invoice Defaults

![Invoice default settings](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-general-defaults.png)

The Invoice Defaults tab consolidates your invoicing configuration:

- **Payment Terms** — Default payment terms text (e.g., "Net 30", "Due on Receipt"). Sets the due date calculation on new invoices.

### Overdue Reminders

PayMyBizz can automatically email clients escalating reminders when their invoices are past due.

#### Enabling Reminders

In the **Invoice Defaults** tab, scroll to the **Overdue Reminders** section:

1. Toggle on **Auto-send Overdue Reminders**.
2. Choose a **Reminder Schedule**:

| Schedule | 1st Reminder | 2nd Reminder | 3rd Reminder |
|----------|-------------|-------------|-------------|
| Aggressive | Day 1 | Day 7 | Day 14 |
| Standard | Day 7 | Day 14 | Day 30 |
| Lenient | Day 14 | Day 30 | Day 60 |

3. Click **Save Invoice Defaults**.

Reminders stop automatically after 3 are sent, after the invoice is paid, or if a payment is received within 7 days of the last reminder.

**Note:** Reminders are sent daily at 9:00 AM UTC. Invoices must be in **Overdue** status before reminders are triggered.

### Tax Rates Management

![Tax rates settings](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-tax.png)

Tax rates are managed directly within the Invoice Defaults tab. The `taxRates` table is the single source of truth for all tax rates used across PayMyBizz.

#### Creating a Tax Rate

![Creating a new tax rate](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-tax.png)

1. In the Tax Rates section, click **Add Tax Rate**.
2. Enter a **Name** (e.g., "State Sales Tax - 8%").
3. Enter the **Rate** as a percentage.
4. Optionally mark it as the **Default** rate.
5. Click **Save**.

#### Pre-loaded Tax Rates

![Pre-loaded tax rates list](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-tax-rates-list.png)

PayMyBizz includes reference tax rates for:

- **US States** — Sales tax rates for all 50 states and territories.
- **Countries** — VAT, GST, and income tax rates for major countries.

These are provided as reference. You can create custom rates that match your specific tax situation.

#### Setting a Default Rate

![Setting a default tax rate](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-tax-rates-list.png)

Mark any tax rate as the default and it will be automatically applied when you create new invoices. You can always override it on individual invoices.

#### Editing and Deleting Tax Rates

![Editing and deleting tax rates](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-tax-rates-list.png)

Use the edit and delete buttons next to each tax rate. Deleting a tax rate does not affect invoices that already use it.

## Payment Method Configuration

![Payment method settings](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-payment.png)

Configure your accepted payment methods and account details:

- **Stripe** — Connect your Stripe account for online card payments (requires API keys in environment settings).
- **PayPal** — Enter your PayPal email address.
- **Zelle** — Enter your Zelle-registered phone or email.
- **Cash App** — Enter your Cash App handle.
- **Venmo** — Enter your Venmo username.
- **Bank Transfer** — Enter wire/ACH details (bank name, routing number, account number).
- **Check** — Enter your mailing address for check payments.

These details can be displayed on invoices so clients know how to pay you.

## Email Setup

![Email settings](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-email.png)

PayMyBizz supports two email providers for sending invoices and notifications:

### Gmail SMTP (Nodemailer)

![Email provider configuration details](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-email-details.png)

Use your Gmail account to send emails:

- Set `EMAIL_PROVIDER=nodemailer` in your environment.
- Provide your `GMAIL_USER` and `GMAIL_APP_PASSWORD`.

### Resend API

![Resend API email configuration details](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-email-details.png)

Use the Resend service for transactional email:

- Set `EMAIL_PROVIDER=resend` in your environment.
- Provide your `RESEND_API_KEY` and `RESEND_FROM` address.

**Note:** Email configuration is done through environment variables, not through the Settings UI. Contact your administrator if you need to change email settings.

## Appearance

![Appearance settings](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-appearance.png)

Customize the look and feel of your PayMyBizz dashboard:

### Theme

![Theme selection options](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-appearance.png)

Choose from three theme options:

- **Light** — Clean white background with dark text.
- **Dark** — Dark background with light text, easy on the eyes.
- **System** — Automatically matches your operating system's light/dark preference.

### Accent Color

![Accent color picker](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-appearance.png)

Pick from 8 accent colors to personalize your dashboard. The accent color is applied to buttons, links, active states, and other interactive elements throughout the app.

### Company Logo

![Company logo upload](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-appearance-logo.png)

Upload your business logo:

1. Click the **Upload Logo** button.
2. Select an image file from your device.
3. The logo appears on:
   - The invoice PDF header
   - Email templates sent to clients
   - The client payment portal

**Tip:** Use a logo with a transparent background (PNG format) for the best results across light and dark themes.

## Language Selection

![Language settings](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-language.png)

PayMyBizz supports 8 languages:

- English (default)
- Spanish (Espanol)
- French (Francais)
- Portuguese
- German
- Japanese
- Korean
- Chinese

To change your language:

1. Open the language selector in Settings or the sidebar.
2. Choose your preferred language.
3. The interface updates immediately.

Translation coverage includes navigation, form labels, buttons, dashboard text, and activity log messages.

## Two-Factor Authentication (2FA)

![Two-factor authentication security settings](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-security.png)

Add an extra layer of security to your account with TOTP-based two-factor authentication.

### Setting Up 2FA

![Setting up two-factor authentication](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-security.png)

1. Open the **2FA** tab in Settings.
2. Click **Set Up 2FA**.
3. A QR code is displayed.
4. Open your authenticator app (Google Authenticator, Authy, 1Password, etc.) and scan the QR code.
5. Enter the 6-digit verification code from your authenticator app.
6. 2FA is now active on your account.

### Recovery Codes

![2FA recovery codes](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-security.png)

After enabling 2FA, you receive a set of recovery codes. These are one-time-use codes that let you access your account if you lose your authenticator device.

- **Save your recovery codes immediately** — Store them in a password manager or print them.
- Each code can only be used once.
- If you run out of recovery codes, disable and re-enable 2FA to generate new ones.

### Disabling 2FA

![Disabling two-factor authentication](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-security.png)

1. Go to the 2FA tab in Settings.
2. Click **Disable 2FA**.
3. Enter your authenticator code to confirm.

## Data Import and Export

![Data management settings](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-data.png)

The **Data** tab in Settings provides tools to export and import your organization's data.

### Exporting Data

Click **Export Database** to download a ZIP archive containing all your data and file attachments. After the export completes, a dialog prompts you to back up your **encryption key**:

![Export encryption key backup dialog](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-data-export-key-password.png)

Your encryption key protects sensitive data at rest (OAuth tokens, payment credentials, API keys). To reveal and copy it:

1. Enter your account password to verify your identity.
2. Copy the displayed key and store it securely (password manager, offline backup).
3. Click **Got it** to dismiss.

**Important:** If you ever restore this export on a different server, you will need this key to decrypt the imported data. Without it, sensitive settings will be unreadable.

You can skip the key backup dialog if you already have your key saved.

### Importing Data (Legacy — same-format restore)

Click **Import Data** and select a `.zip` or `.json` export file. An import dialog appears:

![Import dialog with merge/replace and migration key](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-data-import-dialog.png)

Choose your import mode:

- **Merge** — Adds imported records alongside existing data. Safe for partial restores or migrating data between organizations.
- **Replace** — Clears all existing records first, then imports. Use for full restores.

If you are importing an export from a **different server** (one with a different encryption key), enter the **source server's encryption key** in the migration key field. PayMyBizz will use it to decrypt the imported secrets and re-encrypt them with your current key.

Leave the migration key blank if importing from the same server.

**Tip:** Schedule regular exports (e.g., monthly or quarterly) as a backup strategy. This ensures you always have a copy of your data outside of PayMyBizz.

### Universal Import (from QuickBooks, FreshBooks, Harvest, or CSV)

The **Universal Import** wizard lets you migrate data from external tools into PayMyBizz without manual data entry. It accepts CSV, Excel (`.xlsx`/`.xls`), and JSON files.

![Import wizard — Step 1 upload](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/import-wizard-step1.png)

To launch it, click **Import Data** → **Universal Import** from the Data tab, or navigate directly to **Settings → Import**.

#### Step 1 — Upload

Drag-and-drop your file onto the upload zone, or click **Browse Files** to select it. Supported formats: `.csv`, `.xlsx`, `.xls`, `.json`.

PayMyBizz automatically detects whether your file came from **QuickBooks**, **FreshBooks**, or **Harvest** and shows a confirmation banner. Unknown formats are also accepted.

#### Step 2 — Select Entities

Choose which data types to import:

| Entity | Description |
|--------|-------------|
| Clients | Contact records and billing rates |
| Projects | Project definitions linked to clients |
| Invoices | Invoice headers and line items |
| Time Entries | Tracked time records |
| Expenses | Expense records |

For detected apps, relevant entities are pre-checked automatically.

#### Step 3 — Map Fields

Review the column-to-field mapping table. Each row shows your source column, the target PayMyBizz field, and a confidence indicator. Adjust any mapping that needs correction before proceeding.

#### Step 4 — Preview and Conflict Resolution

See a summary of how many records will be imported per entity. Records that already exist in your org (matched by client email or invoice number) are flagged as conflicts. For each conflict you can choose to:

- **Skip** — leave the existing record unchanged
- **Merge** — update the existing record with imported values
- **Replace** — overwrite the existing record entirely

#### Step 5 — Progress

The import runs and shows live progress. When complete, a summary shows records created, updated, and skipped. Any errors are listed and can be downloaded as a `.txt` log file for review.
