![Recurring invoices page](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/recurring-page.png)

## Recurring Invoices Overview

Recurring invoices let you automate billing for retainer clients or subscription-based work. Set up a template once, and PayMyBizz generates invoices automatically on your chosen schedule.

## Creating a Recurring Invoice

![Add recurring invoice dialog](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/recurring-add-dialog.png)

1. Navigate to **Recurring** from the sidebar.
2. Click **Create Recurring Invoice**.
3. Configure the template:
   - **Client** — Select the client to bill.
   - **Frequency** — How often the invoice should be generated.
   - **Day of Month** (Monthly, Quarterly, Yearly) — Select which day of the month to send the invoice (1st–31st, or "Last day of month"). If the selected day doesn't exist in a given month (e.g., 31st in February), the invoice is sent on the last day of that month.
   - **Start Date** (Weekly, Biweekly) — Pick the date for the first invoice. Future invoices advance by 7 or 14 days.
   - **Send Time** — The time of day the invoice should be generated (e.g., 9:00 AM).
   - **Timezone** — The timezone used to determine when the send time occurs (e.g., America/New_York).
4. Add billing details (see sections below).
5. Click **Create**.

## Frequency Options

![Frequency dropdown in recurring invoice dialog](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/recurring-add-dialog.png)

Choose how often invoices are generated:

| Frequency | Schedule |
|-----------|----------|
| Weekly | Every 7 days |
| Biweekly | Every 14 days |
| Monthly | Same day each month |
| Quarterly | Every 3 months |
| Yearly | Once per year |

**Tip:** For most retainer clients, Monthly is the most common frequency. Use Weekly or Biweekly for short-term projects with frequent billing cycles.

## Fixed Line Items

![Line items section in recurring invoice dialog](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/recurring-dialog-options.png)

Add line items that appear on every generated invoice:

1. Click **Add Line Item** in the recurring invoice form.
2. Enter a **Description** (e.g., "Monthly retainer fee").
3. Set the **Quantity** and **Rate**.
4. Repeat for additional line items.

These items are copied to each generated invoice exactly as configured.

## Including Unbilled Time and Expenses

![Unbilled time and expenses checkboxes](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/recurring-dialog-options.png)

Recurring invoices can automatically pull in unbilled work:

### Unbilled Time Entries

Enable **Include Unbilled Time** to add all unbilled time entries for the client to each generated invoice. This is ideal for retainer clients where you track hours and bill monthly.

### Bill All Unbilled

Enable **Bill All Unbilled** to include all unbilled time entries regardless of date range. When disabled, only entries from the current billing period are included. This is useful when you want to catch up on any previously missed entries.

### Unbilled Expenses

Enable **Include Unbilled Expenses** to add billable expenses for the client. Only expenses marked as billable and not yet invoiced are included.

**Note:** When both fixed line items and unbilled time/expenses are included, the generated invoice contains all of them combined.

## Tax, Notes, and Payment Terms

![Tax, notes, and payment terms fields](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/recurring-dialog-bottom.png)

Configure these settings on the recurring template:

- **Tax Rate** — Applied to each generated invoice.
- **Notes** — Default notes included on every invoice (e.g., "Thank you for your continued business").
- **Payment Terms** — Sets the due date on each generated invoice (e.g., "Net 15").

## Auto-Send

![Auto-send toggle in recurring invoice dialog](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/recurring-dialog-bottom.png)

Toggle the **Auto-Send** switch to control what happens when an invoice is generated:

- **Enabled** — The invoice is created and immediately emailed to the client. The status is set to Sent.
- **Disabled** — The invoice is created in Draft status. You can review, edit, and send it manually.

**Tip:** Start with auto-send disabled until you are confident the template produces the correct invoices. Then enable it to save time.

## Generating an Invoice Now

![Recurring invoice row menu with Generate Now option](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/recurring-row-menu.png)

You do not have to wait for the schedule. To generate an invoice immediately:

1. Click the three-dot menu on the recurring invoice row.
2. Select **Generate Now**.
3. An invoice is created for the client using the current template settings.

This is useful for testing your template or when a client requests an early invoice.

## Activating and Deactivating

![Row menu with activate and deactivate options](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/recurring-row-menu.png)

Recurring invoices can be toggled between Active and Inactive:

- **Active** — Invoices are generated automatically on schedule.
- **Inactive** — No invoices are generated. The template is preserved for future use.

To change the status:

1. Click the three-dot menu on the recurring invoice row.
2. Select **Activate** or **Deactivate**.

**Note:** Deactivating a recurring invoice does not affect invoices that have already been generated. Those invoices remain in your records.

## Editing a Recurring Invoice

![Row menu with edit option](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/recurring-row-menu.png)

1. Click the three-dot menu and select **Edit**.
2. Update the frequency, line items, auto-send toggle, or any other settings.
3. Click **Save**.

Changes take effect on the next scheduled generation. Previously generated invoices are not modified.

## Deleting a Recurring Invoice

![Row menu with delete option](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/recurring-row-menu.png)

1. Click the three-dot menu and select **Delete**.
2. Confirm the deletion.

This removes the recurring template only. All invoices previously generated from this template remain in your records.

## How Recurring Invoices Work Behind the Scenes

PayMyBizz uses a scheduled background process (cron job) to check for recurring invoices that are due. When an invoice is due:

1. A new invoice is created from the template.
2. Unbilled time entries and expenses are attached if configured.
3. The next send date is advanced based on the frequency.
4. If auto-send is enabled, the invoice is emailed.
5. The activity is logged in the Activity Log.

The send time and timezone settings ensure invoices are generated at a predictable hour in your local time, rather than at an arbitrary server time.

All of this happens automatically and reliably, even if you are not logged in.
