![Payments page](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/payments-page.png)

## Payments Overview

The Payments page provides a central view of all payment records across your invoices. You can record manual payments, view Stripe transactions, and generate payment links for clients to pay online.

## Payment Methods

![Payment methods column on payments page](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/payments-page.png)

PayMyBizz supports 8 payment methods, giving your clients flexibility in how they pay:

| Method | Description |
|--------|-------------|
| Stripe | Online card payments with automatic tracking |
| PayPal | Record PayPal transaction IDs |
| Zelle | Track Zelle bank transfers |
| Cash App | Record Cash App payments |
| Venmo | Track Venmo payments |
| Bank Transfer | Wire transfers or ACH payments |
| Check | Paper check tracking |
| Cash | Cash payment records |

## Recording a Payment

![Record payment dialog](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/payments-record-dialog.png)

To manually record a payment:

1. Navigate to **Payments** and click **Record Payment**.
2. Select the **Invoice** the payment applies to.
3. Enter the payment details:
   - **Amount** — The payment amount (pre-filled from the invoice total).
   - **Payment Method** — Select from the 8 available methods.
   - **Transaction ID** — Reference number from the payment processor (optional but recommended).
4. Click **Save**.

The payment is recorded and the associated invoice status is updated to **Paid**.

## Partial Payments

You can record multiple payments against a single invoice — useful when clients pay in instalments.

### Recording a Partial Payment

1. Open the invoice detail page for an unpaid or partially paid invoice.
2. Click **Record Payment**.
3. Enter an amount less than the invoice total.
4. The dialog shows the current balance: **Paid so far**, **Total withheld**, and **Remaining**.
5. Click **Record Payment** to save.

The invoice status automatically updates to **Partially Paid** once any payment is recorded, and back to **Paid** when the balance reaches zero.

### Withholding Tax

If a client has a withholding rate configured (set on the Client page), the payment dialog calculates and displays:

- **Withholding deducted** — The amount withheld at the client's rate.
- **Net payment** — What you actually receive after withholding.

The withholding amount is stored with the payment and shown in the payment history table on the invoice.

### Viewing Payment History

On any invoice detail page, a **Payment History** table shows all recorded payments for that invoice, including:

- Date, method, and amount
- Withholding deducted (if applicable)
- Transaction ID
- Status

## Payment Summary Cards

![Payment summary cards](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/payments-summary-cards.png)

At the top of the Payments page, summary cards display:

- **Total Payments** — Sum of all completed payments.
- **Pending Payments** — Payments that have been initiated but not yet confirmed.
- **Recent Activity** — Count of payments in the current period.

## Stripe Integration

PayMyBizz integrates with Stripe for online card payments:

### How It Works

1. When you send an invoice, the email includes a **Pay Now** link.
2. The client clicks the link and is taken to the payment portal.
3. They enter their card details through Stripe's secure checkout.
4. Once payment is processed, the invoice is automatically marked as Paid and a payment record is created.

### Setting Up Stripe

Configure your Stripe keys in the environment variables:

- `STRIPE_SECRET_KEY` — Your Stripe secret key.
- `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` — Your Stripe publishable key.

**Note:** For testing, use Stripe's test mode keys. Switch to live keys when you are ready to accept real payments.

## Client Payment Portal

Each invoice has a unique payment URL at `/pay/[token]`. This is a public page that does not require the client to sign in.

The payment portal shows:

- Your business name and logo
- Invoice number and date
- All line items with descriptions and amounts
- Subtotal, tax, and total
- Due date
- A **Pay with Stripe** button for online payment

When you send an invoice by email, the payment portal link is automatically included.

### Sharing Payment Links

![Payment link dialog](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/payments-link-dialog.png)

You can also share payment links directly:

1. Find the invoice on the Payments or Invoices page.
2. Click the **Copy Link** button to copy the payment URL to your clipboard.
3. Send it via any channel — email, text message, chat, etc.

## Payment Statuses

![Payment status badges on payments page](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/payments-page.png)

Each payment record has a status:

| Status | Meaning |
|--------|---------|
| Pending | Payment initiated but not confirmed |
| Completed | Payment successfully received |
| Failed | Payment attempt failed |
| Refunded | Payment was refunded to the client |

Stripe payments update their status automatically. For manual payments, the status is set to Completed when recorded.

## Viewing Payment Details

![Payments table with details](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/payments-page.png)

The payments table shows:

- Invoice number (linked to the invoice)
- Client name
- Amount and currency
- Payment method
- Transaction ID
- Status badge
- Date

## Configuring Payment Methods in Settings

![Payment methods settings](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/settings-payment.png)

You can configure which payment methods are available and set up your account details for each:

1. Go to **Settings**.
2. Under the payment configuration section, enter your account details for each method (e.g., PayPal email, Zelle phone number, Venmo handle).
3. These details can be displayed on invoices so clients know how to pay.

**Tip:** Even if you primarily use Stripe, configure at least one alternative payment method. Some clients prefer to pay via bank transfer or check.
