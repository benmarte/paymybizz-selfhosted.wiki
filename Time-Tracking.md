![Time tracking page](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/time-tracking-page.png)

## Time Tracking Overview

The Time page lets you track every hour you work. You can start a live timer, add entries manually for past work, import entries from Google Calendar, and manage entries in bulk. All billable time flows directly into invoice creation.

## Starting a Timer

![Timer section](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/time-tracking-timer.png)

1. Navigate to **Time** from the sidebar.
2. In the timer section at the top, fill in:
   - **Client** — Select the client you are working for.
   - **Project** — Optionally select a project (only active projects for that client appear).
   - **Description** — What you are working on.
   - **Hourly Rate** — Auto-filled from the client or project settings; you can override it.
3. Click the **Start** button.

The timer begins immediately. You can start as many simultaneous timers as you need — one for each client or project you are working on at the same time.

## Active Timers Panel

All running and paused timers are shown as cards at the top of the Time page. Each card displays:

- **Client and project name**
- **Description** of the work
- **Live elapsed time** (green, updates every second for running timers)
- **Previous session time** shown as "+Xm prev" if the timer has been paused and resumed
- **Pause** and **Stop** buttons

Running timers show a green card with a pulsing clock icon. Paused timers appear greyed out.

## Pausing and Resuming a Timer

You can pause a running timer without losing accumulated time:

1. In the active timers panel, click **Pause** on any running timer card.
2. The timer freezes and the card turns grey — no time is counted while paused.
3. When you are ready to continue, click **Resume** on the paused card.
4. Time accumulates from where it left off. The card shows "+Xm prev" to indicate prior session time.

When you finally click **Stop**, the total duration includes all active sessions (excluding any paused gaps).

**Note:** Stopped timers are finalised and cannot be resumed. Only paused timers can be resumed.

## Manual Time Entry

![Manual time entry form](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/time-tracking-manual-entry.png)

To log time for work you have already completed:

1. Switch to the **Manual** tab in the time entry form.
2. Fill in client, project (optional), description, and hourly rate.
3. Enter the **Date** the work was performed.
4. Enter the **Duration** in minutes.
5. Toggle the **Billable** switch as needed.
6. Click **Add Entry**.

## Google Calendar Entries

Time entries can also come from **Google Calendar sync**. When sync is enabled, calendar events are imported as draft entries with the source marked as `google_calendar`.

### Draft Status

Imported calendar events are not immediately treated as confirmed time entries. Each draft has a status:

| Draft Status | Meaning |
|-------------|---------|
| Pending | Imported but not yet reviewed. Appears in the Calendar Drafts dashboard widget. |
| Confirmed | You reviewed and accepted the entry. It becomes a regular time entry. |
| Dismissed | You rejected the entry. It will not be tracked. |

To confirm a draft, assign a client, project, and hourly rate, then click **Confirm**. Dismissed drafts are hidden from the time entries list.

**Tip:** Set up sync rules on the Calendar page to auto-assign clients and rates to matching events, reducing manual review.

## 15-Minute Rounding

![Manual entry with 15-minute rounding](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/time-tracking-manual-entry.png)

When adding manual entries, durations can be rounded to the nearest 15-minute increment. This is a common freelancer billing practice. For example:

- 22 minutes rounds to 30 minutes
- 37 minutes rounds to 45 minutes
- 8 minutes rounds to 15 minutes

**Note:** Rounding applies to manual entries. Timer-based entries capture exact durations.

## Billable vs. Unbillable Time

![Billable status toggle on time entries](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/time-tracking-billable-status.png)

Each time entry has a billable flag:

- **Billable** entries can be included on invoices and contribute to revenue calculations.
- **Unbillable** entries are tracked for your records (e.g., internal meetings, admin work) but are excluded from invoices.

Toggle the billable status when creating an entry or edit it later.

## Filtering and Viewing Entries

![Time entries table](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/time-tracking-entries-table.png)

The time entries table supports several filters:

### Date Range

By default, the page shows entries for the current month. Adjust the **Start Date** and **End Date** fields to view any date range.

### Client Filter

Use the **Client** dropdown above the table to show entries for a specific client, or select "All" to see everything.

### Table Columns

Each entry in the table shows:

- Description
- Client and project name
- Date
- Duration (formatted as hours and minutes)
- Hourly rate
- Total amount (duration x rate, with any project discount applied)
- Billable status badge

## Project Discount Auto-Apply

![Time entries table showing discounted amounts](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/time-tracking-entries-table.png)

When a time entry is linked to a project that has an active discount, the discount is automatically applied to the calculated amount. The table shows the discounted total, and the discount is reflected when the entry is included on an invoice.

## Editing a Time Entry

![Edit time entry dialog](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/time-tracking-manual-entry.png)

1. Click the pencil icon on any entry row.
2. Update the fields in the edit dialog.
3. Click **Save**.

**Note:** You cannot edit time entries that have already been billed (included on an invoice). They are locked to preserve invoice accuracy. To modify a billed entry, you must first delete the invoice it is attached to.

## Bulk Operations

![Bulk actions toolbar for time entries](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/time-tracking-entries-table.png)

For managing multiple entries at once:

1. Use the checkbox on each row to select entries, or check the header checkbox to select all visible entries.
2. The bulk action bar appears with these options:
   - **Mark as Billable** — Set all selected entries to billable.
   - **Mark as Unbillable** — Set all selected entries to unbillable.
   - **Delete** — Remove all selected unbilled entries.

**Tip:** Bulk operations only affect unbilled entries. Billed entries are protected from bulk changes.

## Deleting Time Entries

![Bulk actions with delete option](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/time-tracking-entries-table.png)

Click the delete icon on an individual entry, or use bulk delete for multiple entries. A confirmation dialog appears before deletion.

Billed entries cannot be deleted. To remove a billed entry, you must first delete the invoice it is attached to.

## How Time Entries Connect to Invoices

When you create an invoice for a client, all unbilled time entries for that client are listed and available for inclusion. Once an entry is added to an invoice:

- It is marked as "billed" and locked.
- It appears as a line item on the invoice with description, hours, rate, and amount.
- It can no longer be edited or deleted independently.

This ensures your invoices always match your tracked time.
