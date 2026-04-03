![Clients page](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/clients-page.png)

## Client Management Overview

The Clients page is where you manage everyone you do business with. Each client record stores contact information, billing rates, and budget settings that flow through to time tracking, invoicing, and reporting.

## Adding a New Client

![Add client dialog](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/clients-add-dialog.png)

1. Navigate to **Clients** from the sidebar.
2. Click the **Add Client** button.
3. Fill in the client details in the dialog that appears.
4. Click **Create** to save.

### Required Fields

- **Name** — The client's full name or company name.
- **Email** — Used for sending invoices and payment links.

### Optional Fields

- **Phone** — Client phone number for your reference.
- **Address** — Street address, city, state/province, ZIP/postal code.
- **Country** — Select from the full list of countries. Used for automatic tax rate detection — PayMyBizz suggests the appropriate VAT, GST, or sales tax rate based on the client's country.
- **State** — For US clients, select from all 50 states plus territories. The state is used to auto-suggest the applicable state sales tax rate.
- **Color** — Assign a color to the client. This color is used on calendar events and charts to visually distinguish clients at a glance.
- **Notes** — Internal notes about the client (not visible to the client).

### Billing Settings

![Client billing settings](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/client-edit-billing.png)

- **Hourly Rate** — The default rate used when you track time for this client. Individual projects can override this rate.
- **Monthly Budget** — Set a retainer amount. PayMyBizz calculates available hours based on this budget and the hourly rate, and tracks usage on the dashboard.
- **Currency** — Choose from 25+ supported currencies (USD, EUR, GBP, CAD, AUD, JPY, CHF, CNY, KRW, BRL, MXN, INR, and more).
- **Discount (%)** — A percentage discount applied automatically to retainer invoices for this client. For example, entering `39.3` gives a 39.3% discount. The invoice shows the full-rate tracked work as the subtotal, deducts the discount, and floors the total at the monthly retainer amount.
- **Discount Expires** — An optional date (YYYY-MM-DD) after which the discount no longer applies. Leave blank for no expiry. The discount is automatically removed from invoice calculations after this date.

![Client edit dialog with discount field](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/client-edit-discount.png)

> **Note:** The discount is a client-level setting — it applies across all retainer invoices for this client. It is no longer set per-project.

![Edit client dialog](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/client-edit-dialog.png)

## Editing a Client

![Client row menu with edit and delete options](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/clients-row-menu.png)

1. Find the client in the table.
2. Click the three-dot menu on the right side of their row.
3. Select **Edit**.
4. Update any fields in the dialog.
5. Click **Save** to apply changes.

## Client Notes and Activity

![Client notes tab](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/client-notes-tab.png)

Each client has an Activity tab where you can keep a running log of interactions:

1. Open the client edit dialog.
2. Switch to the **Activity** tab.
3. Type a note in the text area (e.g., "Discussed Q2 project scope on call").
4. Click **Add Note**.

Notes are displayed in reverse chronological order with timestamps. Use them to track meeting outcomes, project decisions, and follow-up items.

**Tip:** Client notes are visible only to your team, never to the client.

## Activating and Deactivating Clients

![Client edit dialog showing status dropdown](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/client-edit-dialog.png)

Clients can be set to **Active** or **Inactive** status:

- **Active** clients appear in dropdown menus when creating time entries, invoices, and projects.
- **Inactive** clients are hidden from dropdowns but their historical data (invoices, time entries, etc.) is preserved.

To change a client's status:

1. Edit the client.
2. Change the **Status** dropdown to Active or Inactive.
3. Save.

**Note:** Deactivating a client does not delete any data. You can reactivate them at any time.

## Client Table Features

![Clients table with search, filters, and status badges](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/clients-page.png)

The clients table displays all your clients with key information at a glance:

- Name and email
- Phone number
- Status badge (Active or Inactive)
- Hourly rate
- Monthly budget

Use the search and filter options to find clients quickly when your list grows.

## How Clients Connect to Other Features

Client records are referenced throughout PayMyBizz:

- **Time Tracking** — Select a client when starting a timer or adding a manual entry. The client's hourly rate is auto-filled.
- **Invoices** — Choose a client to pull in their unbilled time entries. Tax rate is auto-suggested based on the client's state or country.
- **Projects** — Every project is linked to a client.
- **Expenses** — Optionally associate expenses with a client for billable tracking.
- **Calendar** — Client-specific events are color-coded using the client's assigned color.
- **Reports** — Revenue and time data can be filtered by client.

## Deleting a Client

![Client row menu showing delete option](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/clients-row-menu.png)

To delete a client, click the three-dot menu and select **Delete**. A confirmation dialog will appear. Deleting a client is permanent and removes all associated notes.

**Note:** You cannot delete a client that has invoices, time entries, or other linked records. Deactivate them instead.
