![Invoices page](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/invoices-page.png)

## Invoice Management Overview

Invoices are the core of PayMyBizz. You can create them from tracked time entries, build them manually with custom line items, apply taxes and discounts, and send them to clients via email with a payment link.

## Creating an Invoice from Time Entries

![Create invoice dialog — Time Entries tab](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/invoices-create-dialog.png)

This is the most common workflow for freelancers who track their hours:

1. Navigate to **Invoices** and click **Create Invoice**.
2. Select a **Client** — a list of their unbilled time entries appears.
3. Check the entries you want to include on this invoice.
4. The subtotal is calculated automatically from the selected entries.
5. Set the **Tax Rate** — auto-filled from your default settings or the client's state/country. You can adjust it.
6. Add optional **Notes** (e.g., "Thank you for your business").
7. Set **Payment Terms** (e.g., "Net 30") — the due date is calculated from today plus the term days.
8. Optionally apply a **Discount** (percentage or fixed amount).
9. Click **Create Invoice**.

The invoice is created in **Draft** status. Time entries included on the invoice are locked and marked as billed.

## Creating a Manual Invoice

![Create invoice dialog — Manual tab](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/invoices-manual-tab.png)

For fixed-price work or custom billing:

1. Click **Create Invoice** and switch to the **Manual** tab.
2. Select a **Client**.
3. Add line items by clicking **Add Line Item**:
   - **Description** — What the charge is for.
   - **Quantity** — Number of units.
   - **Rate** — Price per unit.
4. The line item total (quantity x rate) is calculated automatically.
5. Add as many line items as needed.
6. Configure tax rate, notes, payment terms, and discount.
7. Click **Create Invoice**.

## Retainer Invoices — Subtotal, Discount, and Total

When creating an invoice for a client who has a **Discount (%)** set on their record, the invoice totals section uses a three-line layout:

| Line | Description |
|------|-------------|
| **Subtotal** | Full-rate value of all tracked work included on the invoice |
| **Discount** | The client's discount percentage applied to the subtotal (e.g., −39.3%) |
| **Total** | Subtotal minus discount — always floored at the client's monthly retainer amount |

This means a client on a $5,000/month retainer with a 39.3% discount will never receive an invoice below $5,000, even if the discount would bring the calculated total lower.

The discount is sourced from the client record (`discountPercent` field) and is applied automatically when the invoice is created. If the client's discount has expired (past the **Discount Expires** date), it will not appear.

![Invoice detail — subtotal, discount, and total](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/invoice-detail-discount-totals.png)

## Tax Rate Auto-Detection

![Create invoice dialog showing tax rate field](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/invoices-create-dialog.png)

When you select a client, PayMyBizz checks the client's location and suggests an appropriate tax rate:

- **US clients** — The client's state is matched against pre-loaded state sales tax rates. Both state and combined local rates are available for reference.
- **Non-US clients** — The client's country is matched against VAT, GST, or standard tax rates for that country.

The suggested rate is auto-filled but you can always override it. Tax rates are managed in the **Invoice Defaults** tab under Settings.

## Invoice Templates

![Invoice template buttons](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/invoices-template-buttons.png)

Save time on recurring billing by using templates:

### Saving a Template

1. Set up your invoice with line items, tax rate, and terms.
2. Click **Save as Template**.
3. Enter a template name (e.g., "Monthly Retainer - Client X").

### Loading a Template

1. When creating a new invoice, select a template from the **Template** dropdown.
2. The line items, tax rate, and terms are pre-filled.
3. Adjust as needed and create the invoice.

## Invoice Status Flow

![Invoice status tabs](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/invoices-status-tabs.png)

Invoices move through these statuses:

| Status | Description |
|--------|-------------|
| Draft | Created but not sent. Can be edited or deleted. |
| Sent | Emailed to the client. Awaiting payment. |
| Paid | Payment has been received and recorded. |
| Overdue | Past the due date with no payment. |
| Cancelled | Voided. No further action needed. |

## Sending an Invoice

![Invoice row menu with send option](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/invoices-row-menu.png)

1. Find the invoice in the table.
2. Click the three-dot menu and select **Send**.
3. The invoice is emailed to the client's email address.
4. The email includes a summary of the invoice and a **Pay Now** link that takes the client to the payment portal.
5. The invoice status changes from Draft to **Sent**.

**Note:** Email sending requires that you configure an email provider in Settings (Gmail SMTP or Resend API).

## Viewing Invoice Details

![Invoice detail page](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/invoice-detail.png)

Click the **eye icon** or the invoice number to open the full invoice detail page. This page shows:

- Client information and invoice number
- All line items with descriptions, quantities, rates, and amounts

![Invoice detail — line items and totals](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/invoice-detail-items.png)

- Subtotal, tax, discount, and grand total
- Payment terms and due date
- Current status
- Actions (Send, Mark as Paid, Download PDF)

## Downloading a PDF

![Invoice detail totals and PDF download area](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/invoice-detail-totals.png)

From the invoice detail page or the three-dot menu, click **Download PDF**. A professionally formatted PDF is generated and downloaded to your device. The PDF includes:

- Your business logo (if uploaded in Settings)
- Business name and address
- Client name and address
- Invoice number, date, and due date
- All line items with amounts
- Subtotal, tax, discount, and grand total
- Payment terms and notes

## Client Payment Portal

Each invoice has a unique public payment URL at `/pay/[token]`. This page does not require the client to sign in. It displays:

- Your business name and logo
- Invoice number and all line items
- Subtotal, tax, and total
- Due date
- A **Pay with Stripe** button for online card payment

When you send an invoice by email, the payment portal link is automatically included. You can also copy the link manually and share it via any channel.

When a client pays through Stripe checkout, the invoice status is automatically updated to Paid and a payment record is created.

## Marking an Invoice as Paid

![Invoice row menu with mark as paid option](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/invoices-row-menu.png)

When you receive payment outside of Stripe:

1. Click the three-dot menu on the invoice.
2. Select **Mark as Paid**.
3. The invoice status updates to Paid.

For Stripe payments, the status updates automatically when the client pays through the payment portal.

## Bulk Actions

![Invoices page with bulk selection checkboxes](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/invoices-page.png)

Select multiple invoices using the checkboxes and perform bulk operations:

- **Send** — Send all selected draft invoices at once.
- **Delete** — Remove selected draft invoices.

## Deleting an Invoice

![Invoice row menu with delete option](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/invoices-row-menu.png)

Only **Draft** invoices can be deleted. Deleting an invoice unlocks any time entries that were included, making them available for future invoices.
