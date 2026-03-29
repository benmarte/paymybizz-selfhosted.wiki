![Dashboard overview](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/dashboard-overview.png)

## Dashboard Overview

The dashboard is the first screen you see after signing in. It provides a real-time snapshot of your business health through a collection of widgets. All data updates automatically as you create invoices, log time, and record payments.

A **notification bell** in the header alerts you to important events such as overdue invoices, new payments, and pending calendar drafts. Click the bell to view and dismiss notifications.

## Stats Cards

![Dashboard stats cards](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/dashboard-stats-cards.png)

Four summary cards appear at the top of the dashboard:

- **Total Revenue** — The sum of all paid invoices.
- **Outstanding** — Total amount from invoices that have been sent but not yet paid.
- **Overdue** — The portion of outstanding invoices that are past their due date. Displayed in red for quick attention.
- **Hours This Month** — Total hours tracked in the current calendar month.

These cards give you an instant read on cash flow and workload.

## Revenue vs Expenses Chart

![Revenue vs expenses chart](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/dashboard-revenue-chart.png)

A monthly bar chart that plots your revenue alongside your expenses over the past several months. This helps you spot trends in profitability at a glance.

- Green bars represent revenue (paid invoices).
- Red bars represent expenses logged during that month.
- Hover over any bar to see the exact amount.

## Client Hours Remaining

![Client hours remaining progress bars](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/dashboard-client-hours.png)

If you work with retainer clients who have a monthly budget, this widget shows how much of each client's allocated hours have been used.

- A progress bar fills from green to amber to red as hours are consumed.
- When a client exceeds their budget, the bar shows red with the overage amount.
- Below each bar you can see the monthly budget, hourly rate, and percentage used.

**Tip:** Set monthly budgets on the Clients page to activate this widget for specific clients.

## Top Clients by Revenue

![Top clients ranked by revenue](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/dashboard-top-clients.png)

A ranked list of your highest-revenue clients based on paid invoices. Each client is displayed with their color-coded avatar and total revenue earned. This helps you identify your most valuable relationships.

## Aging Receivables

![Aging receivables buckets and overdue invoices](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/dashboard-aging.png)

This widget groups your unpaid invoices into aging buckets:

| Bucket | Meaning |
|--------|---------|
| Current | Not yet past due |
| 1-30 days | 1 to 30 days overdue |
| 31-60 days | 31 to 60 days overdue |
| 61-90 days | 61 to 90 days overdue |
| 90+ days | More than 90 days overdue |

Below the buckets, the most overdue invoices are listed with their invoice number, client name, amount, and days overdue. Use this to prioritize collection follow-ups.

## Recent Invoices

![Recent invoices table with status badges](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/dashboard-recent-invoices.png)

A table showing your latest invoices with:

- Invoice number
- Client name
- Total amount
- Status badge (Draft, Sent, Paid, Overdue, or Cancelled)

Click any invoice number to navigate to its detail page.

## Recent Time Entries

![Recent time tracking entries](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/dashboard-recent-time.png)

Your most recent time tracking sessions, each showing:

- Work description
- Client and project name
- Date
- Duration and calculated dollar amount

This gives you a quick view of what you have been working on.

## Calendar Drafts

If you have Google Calendar sync enabled, this widget shows pending calendar events that have been imported as draft time entries. Each draft displays the event title, date, and duration. You can:

- **Confirm** — Convert the draft into a billable time entry by assigning a client, project, and rate.
- **Dismiss** — Reject the event so it is not tracked.

Review drafts regularly to keep your time records accurate.

## Customizing Your Dashboard

![Customize widgets dialog](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/dashboard-customize-widgets.png)

You can choose which widgets appear on your dashboard:

1. Click the **Customize Widgets** button (gear icon) in the top-right corner.
2. A dialog opens with checkboxes for each widget:
   - Stats Cards
   - Revenue vs Expenses
   - Client Hours Remaining
   - Top Clients
   - Aging Receivables
   - Recent Invoices
   - Recent Time Entries
   - Calendar Drafts
3. Check or uncheck widgets to show or hide them.
4. Click **Save** to apply your preferences.

Your widget preferences are saved to your account and persist across sessions and devices.

**Note:** The Customize Widgets button is only available to users with edit permissions (Owner, Admin, or Accountant roles).
