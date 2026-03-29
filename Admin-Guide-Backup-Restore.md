## Overview

PayMyBizz provides multiple ways to back up and restore your data: in-app exports, Docker volume backups, and Convex CLI exports.

## In-App Export

### ZIP Export (Full Backup)

The ZIP export includes all 16 application tables plus file attachments (expense receipts, company logo).

1. Go to **Settings > Data**
2. Click **Export All Data (ZIP)**
3. A ZIP file downloads containing:
   - JSON files for each table (clients, invoices, expenses, etc.)
   - File attachments in an `attachments/` directory

Tables included: clients, projects, timeEntries, invoices, expenses, recurringInvoices, settings, taxRates, invitations, payments, activityLog, notifications, invoiceTemplates, clientNotes, dashboardPrefs.

### JSON-Only Export

For a lightweight backup without file attachments:

1. Go to **Settings > Data**
2. Click **Export Database (JSON)**
3. A single JSON file downloads with all table data

### CSV Exports

Individual pages offer CSV export for their data:

- **Invoices** page — export invoice list
- **Expenses** page — export expense list
- **Time** page — export time entries
- **Reports** page — export filtered report data

CSV exports support date range filtering.

## In-App Import

### ZIP Import

1. Go to **Settings > Data**
2. Click **Import Data**
3. Select your ZIP or JSON export file
4. Choose an import mode:
   - **Clear & Replace** — deletes all existing data before importing
   - **Merge** — adds imported records alongside existing data

The import process:

- Follows dependency order (settings and clients first, then invoices, then payments)
- Remaps foreign key references (e.g., client IDs) to new IDs in the target database
- Skips records that fail validation (counted as "skipped" in the result)
- Logs the import in the activity log

**Warning:** Clear & Replace is destructive. Export your current data first.

## Docker Volume Backup

Back up the Convex data volume directly:

```bash
docker run --rm \
  -v paymybizzcom_convex_data:/data \
  -v $(pwd)/backups:/backup \
  alpine tar czf /backup/convex-backup-$(date +%Y%m%d).tar.gz -C /data .
```

Restore from a volume backup:

```bash
docker compose down
docker run --rm \
  -v paymybizzcom_convex_data:/data \
  -v $(pwd)/backups:/backup \
  alpine sh -c "rm -rf /data/* && tar xzf /backup/convex-backup-20240101.tar.gz -C /data"
docker compose up -d
```

**Note:** Volume names may vary. Check with `docker volume ls | grep convex`.

## Convex CLI Export

Export using the Convex CLI directly:

```bash
npx convex export --env-file .env
```

This creates a Convex-native export that can be imported into any Convex deployment.

## Backup Strategy

For production deployments, consider:

- **Daily:** Automated Docker volume backup via cron
- **Weekly:** In-app ZIP export stored offsite
- **Before updates:** Always export before running `git pull` and rebuilding

Example cron job for daily backups (keeps 7 days):

```bash
0 2 * * * cd /opt/paymybizz && docker run --rm -v paymybizzcom_convex_data:/data -v /opt/paymybizz/backups:/backup alpine tar czf /backup/convex-$(date +\%Y\%m\%d).tar.gz -C /data . && find /opt/paymybizz/backups -name "convex-*.tar.gz" -mtime +7 -delete
```
