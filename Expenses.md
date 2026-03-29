![Expenses page](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/expenses-page.png)

## Expense Tracking Overview

The Expenses page helps you log every business expense, attach receipt files, and optionally bill expenses to clients. All expense data feeds into your tax reports and profit/loss calculations.

## Adding an Expense

![Add expense dialog](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/expenses-add-dialog.png)

1. Navigate to **Expenses** from the sidebar.
2. Click **Add Expense**.
3. Fill in the expense details:
   - **Category** — Select from the predefined list (see categories below).
   - **Description** — A brief note about what the expense was for.
   - **Amount** — The cost in your currency.
   - **Date** — When the expense was incurred.
4. Optionally associate it with a **Client** and/or **Project**.
5. Toggle the **Billable** switch if you plan to pass this expense to a client.
6. Click **Create**.

## Expense Categories

PayMyBizz provides 10 built-in categories to organize your spending:

| Category | Common Uses |
|----------|-------------|
| Software | Subscriptions, licenses, SaaS tools |
| Hardware | Computers, peripherals, equipment |
| Office Supplies | Paper, ink, desk accessories |
| Travel | Flights, hotels, rental cars |
| Meals | Client lunches, team meals |
| Communication | Phone plans, internet, postage |
| Hosting | Web hosting, cloud services, domains |
| Marketing | Ads, promotions, business cards |
| Insurance | Business insurance, liability coverage |
| Other | Anything that does not fit above |

![Editing an expense](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/expense-edit-dialog.png)

## Receipt Attachments

![Expense edit dialog showing attachment area](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/expense-edit-dialog.png)

Keep your receipts organized by attaching them directly to expense records:

1. After creating an expense (or editing an existing one), click the **Attach Receipt** button (paperclip icon).
2. Select one or more files from your device. You can attach multiple files to a single expense.
3. Supported file types include images (PNG, JPG) and PDFs.
4. Files are uploaded and stored securely.

To view an attachment, click the file icon on the expense row. To remove an attachment, click the X button next to the file name.

**Tip:** Attach receipts as you go. Having receipts linked to expenses makes tax time significantly easier.

## Billable Expenses

![Add expense dialog showing billable toggle](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/expenses-add-dialog.png)

When an expense is marked as billable and associated with a client:

- It can be included on a recurring invoice if the "include unbilled expenses" option is enabled.
- It appears in client-specific financial reports.
- The amount contributes to the client's total cost of engagement.

To mark an expense as billable:

1. Toggle the **Billable** switch when creating or editing the expense.
2. Select the relevant **Client** (required for billable expenses).
3. Optionally select a **Project** for more granular tracking.

## Editing an Expense

![Expense row menu with edit option](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/expenses-row-menu.png)

1. Click the three-dot menu on the expense row.
2. Select **Edit**.
3. Update any fields in the dialog.
4. Click **Save**.

You can change the category, amount, billable status, client/project association, or description at any time.

## Deleting an Expense

![Expense row menu with delete option](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/expenses-row-menu.png)

1. Click the three-dot menu on the expense row.
2. Select **Delete**.
3. Confirm the deletion in the dialog that appears.

Deleting an expense also removes any attached receipt files.

**Note:** Deleted expenses cannot be recovered. If you need to keep a record of cancelled expenses, consider adding a note to the description instead of deleting.

## Viewing Expense Summary

![Expense summary cards](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/expenses-summary-cards.png)

At the top of the Expenses page, summary cards show:

- **Total Expenses** — Sum of all expenses in the selected period.
- **Billable Expenses** — Total of expenses flagged as billable.
- **Category Breakdown** — Spending by category for quick analysis.

## How Expenses Connect to Reports

All expenses appear in the Reports section:

- **Tax Report** — Expenses are subtracted from revenue to calculate net profit and estimated tax liability.
- **Monthly Charts** — Expense totals are plotted alongside revenue.
- **CSV Export** — You can download all expense records for external accounting tools.
- **ZIP Export** — Export expenses with their attached receipt files included.
