![Calendar page](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/calendar-page.png)

## Calendar Overview

The Calendar page provides a visual timeline of your business activity. It combines time entries, invoice due dates, payment records, and recurring invoice schedules into a unified view. You can also sync with Google Calendar to import events and push PayMyBizz data to a dedicated calendar.

## View Modes

![Calendar view mode tabs](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/calendar-page.png)

Switch between two view modes using the tabs at the top:

### Month View

![Calendar month view grid](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/calendar-page.png)

Displays the full month as a grid. Each day cell shows colored dots representing events. Click on a day to open the detail panel.

### Week View

![Calendar week view](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/calendar-week-view.png)

Shows a seven-day view with more detail per day. Events are listed with descriptions and amounts. This is useful for reviewing a busy week.

Navigate between months or weeks using the left and right arrow buttons. The current period is displayed in the header.

## Event Types

![Calendar with color-coded event types](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/calendar-page.png)

The calendar displays four types of events, each with a distinct color:

| Event Type | Color | Description |
|-----------|-------|-------------|
| Time Entries | Blue | Hours tracked on a given date |
| Invoice Due Dates | Orange | Dates when invoices are due for payment |
| Payments | Green | Dates when payments were received |
| Recurring Sends | Purple | Dates when recurring invoices are scheduled to be generated |

## Client Color Coding

![Calendar showing client color coding](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/calendar-page.png)

Events are color-coded by client. Each client is assigned a color (set on the Clients page) that appears as a dot or bar on calendar cells. This makes it easy to see which client dominates a given day or week.

## Day Detail Panel

![Day detail panel](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/calendar-day-detail.png)

Click on any day in the calendar to open the detail panel on the right side. The panel shows all events for that day:

- **Time entries** — Description, client, project, duration, and amount.
- **Invoice due dates** — Invoice number, client, total, and current status. Overdue invoices are highlighted.
- **Payments** — Payment amount, method, and associated invoice.
- **Recurring sends** — Which recurring template is scheduled.
- **Draft entries** — Google Calendar events pending review (see below).

## Client Filtering

![Client filter dropdown on calendar](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/calendar-client-filter.png)

Use the **Client** dropdown at the top of the calendar to filter events by client. Select "All" to see everything, or choose a specific client to focus on their activity.

## Google Calendar Sync

PayMyBizz provides two-way integration with Google Calendar: pulling events in as time entry drafts, and pushing PayMyBizz data out to a dedicated calendar.

### Connecting Your Google Account

1. Ensure Google Calendar integration is configured by your administrator (requires Google OAuth credentials in environment settings).
2. On the Calendar page, click **Connect Google Calendar**.
3. Authorize PayMyBizz to access your Google Calendar.
4. Once connected, a sync status indicator appears in the header.

### Pulling Events In

When Google Calendar sync is active:

1. Events from your Google Calendar are imported periodically.
2. Imported events appear as **drafts** on the Calendar Drafts dashboard widget and in the day detail panel.
3. Drafts are not yet time entries — they need to be reviewed and confirmed.

### Pushing Data Out

PayMyBizz can push your time entries, invoice due dates, and recurring invoice schedules to a dedicated **PayMyBizz** calendar in your Google Calendar account. This gives you a consolidated view of your business schedule alongside personal events in Google Calendar.

### Draft Confirmation Workflow

![Day detail panel showing draft review options](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/calendar-day-detail.png)

For each imported Google Calendar event, the draft goes through a review workflow:

1. The event appears with a **Pending** status in the Calendar Drafts widget and day detail panel.
2. You review the event and choose one of two actions:
   - **Confirm** — Convert the event into a time entry. You are prompted to assign a client, project, and hourly rate. The draft status changes to **Confirmed**.
   - **Dismiss** — Reject the event. The draft status changes to **Dismissed** and it will not appear again.

This review step ensures you only track time for relevant calendar events.

### Sync Rules

Sync rules let you automate draft handling for specific types of events. Instead of manually confirming each event, you can create rules that auto-assign clients and rates.

1. Click the **Sync Rules** button on the Calendar page.
2. Create rules based on event properties:

| Rule Type | Matches On | Example |
|-----------|-----------|---------|
| Title Contains | Keywords in event title | "Design Review" matches any event with those words |
| Email Domain | Organizer or attendee email domain | "acme.com" matches events from Acme employees |
| Email Exact | Specific email address | "jane@acme.com" matches events organized by Jane |
| Calendar Name | The Google Calendar the event belongs to | "Client X Meetings" matches all events from that calendar |
| Title Regex | Regular expression against the event title | "^Weekly.*standup$" for precise pattern matching |

3. For each rule, set a default **Client**, **Project**, and **Hourly Rate**.
4. Choose whether matching events are auto-confirmed or auto-dismissed.

**Tip:** Create a sync rule for each client-specific calendar. For example, if you have a "Client X Meetings" calendar in Google, set a rule to auto-assign those events to Client X with their hourly rate.

### Disconnecting Google Calendar

To stop syncing:

1. Go to **Settings** or the Calendar page.
2. Click **Disconnect Google Calendar**.
3. Existing drafts and confirmed time entries are not affected.

## Best Practices

- **Check the calendar weekly** — A quick review of the week view helps you catch missed time entries or upcoming due dates.
- **Use client filtering** — When preparing a client report or catching up on billing, filter to that client to see all their activity.
- **Set up sync rules early** — If you use Google Calendar heavily, sync rules save significant time by pre-assigning clients and rates.
- **Review drafts promptly** — Unreviewed drafts pile up. Make it a habit to confirm or dismiss them daily.
