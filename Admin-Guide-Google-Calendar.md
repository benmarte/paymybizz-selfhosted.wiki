## Overview

Google Calendar integration lets you pull calendar events into PayMyBizz as time entry drafts. Events are matched to clients and projects using sync rules, then appear for review before becoming billable time entries.

## Prerequisites

- Google OAuth must be configured (see **Google OAuth**)
- The Google Calendar API must be enabled in your Google Cloud project

## Enable the Google Calendar API

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Select your project
3. Navigate to **APIs & Services > Library**
4. Search for **Google Calendar API**
5. Click **Enable**

## Add Required Scopes

If you did not add calendar scopes during OAuth setup:

1. Go to **APIs & Services > OAuth consent screen**
2. Click **Edit App**
3. On the **Scopes** page, add:
   - `https://www.googleapis.com/auth/calendar`
   - `https://www.googleapis.com/auth/calendar.events`
4. Save changes

## Connect Your Calendar

1. Open PayMyBizz and go to **Settings > Integrations**
2. Click **Connect Google Calendar**
3. Sign in with your Google account and grant calendar permissions
4. PayMyBizz creates a dedicated **PayMyBizz** calendar in your Google account

## Sync Settings

Configure sync behavior in **Settings > Integrations > Calendar Sync**:

| Setting | Default | Description |
|---------|---------|-------------|
| Push to Google | On | Create Google Calendar events when you log time in PayMyBizz |
| Pull from Google | On | Import Google Calendar events as time entry drafts |
| Pull interval | 15 minutes | How often to check for new Google Calendar events |

## Sync Rules

Sync rules determine which Google Calendar events are imported and how they are mapped to clients and projects. Configure rules in **Settings > Integrations > Sync Rules**.

### Match Types

| Match Type | Example | Description |
|------------|---------|-------------|
| `title_contains` | `"Acme"` | Event title contains the specified text |
| `email_domain` | `"acme.com"` | Any attendee has an email from this domain |
| `email_exact` | `"john@acme.com"` | A specific attendee email is present |
| `calendar_name` | `"Work"` | Event is from a calendar with this name |
| `title_regex` | `"^PROJ-\d+"` | Event title matches a regular expression |

### Priority Ordering

Rules are evaluated in priority order (lowest number first). The first matching rule determines the client and project assignment. If no rule matches, the event is not imported.

### Example Rules

| Priority | Match Type | Match Value | Client | Project |
|----------|------------|-------------|--------|---------|
| 1 | `email_exact` | `jane@bigcorp.com` | BigCorp | Retainer |
| 2 | `email_domain` | `bigcorp.com` | BigCorp | General |
| 3 | `title_contains` | `Design Review` | Acme Inc | Design |

## Draft Workflow

Imported events become time entry drafts with `draftStatus: pending`. They appear in the **Time** page with a draft indicator.

For each draft, you can:

- **Confirm** — converts the draft into a regular time entry (billable, ready for invoicing)
- **Dismiss** — hides the draft without creating a time entry

Drafts are never automatically billed. You must confirm them first.

## Troubleshooting

- **No events appearing:** Check that sync rules exist and match your calendar events. Verify the pull interval has elapsed since connecting.
- **Token expired:** Reconnect your Google account in Settings > Integrations. PayMyBizz auto-refreshes tokens, but revoked permissions require reconnection.
- **Wrong client/project:** Adjust sync rule priorities. Rules are evaluated top-to-bottom; the first match wins.
