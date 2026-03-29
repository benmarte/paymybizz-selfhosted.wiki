![Reports page](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/reports-page.png)

## Reports Overview

The Reports page gives you a high-level view of your business finances. It includes a tax report with profit/loss calculations, monthly breakdown charts, and data export tools for external accounting.

## Selecting a Period

![Period selector on reports page](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/reports-page.png)

Use the controls at the top of the page to set the reporting period:

- **Year** — Select from the current year and up to 4 previous years.
- **Quarter** — Choose a specific quarter (Q1, Q2, Q3, Q4) or "All" for the full year.

All data on the page updates automatically when you change the period.

## Tax Report

![Tax report card with financial metrics](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/reports-tax-card.png)

The tax report card displays your key financial metrics for the selected period:

### Revenue

Total revenue from paid invoices. This is the sum of all invoices marked as Paid within the reporting period.

### Expenses

Total business expenses logged during the period. All expense categories are included.

### Net Profit

Revenue minus expenses. This is your pre-tax profit for the period.

### Estimated Tax

PayMyBizz provides tax estimates based on your business location:

**US-based businesses:**
- Federal income tax is calculated using progressive tax brackets applied to your net profit.
- State income tax is calculated using your business state's brackets (set in Settings).
- Both federal and state estimates are shown separately and combined.

**Non-US businesses:**
- The tax estimate uses the country-level VAT, GST, or income tax rate based on your business country setting.
- Rates are pre-loaded for major countries and cover common tax types.

**Note:** Tax estimates are approximations. They do not account for deductions, credits, or complex tax situations. Always consult a qualified accountant.

## Monthly Breakdown Charts

![Monthly breakdown chart](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/reports-chart.png)

Below the tax report, a bar chart shows your monthly financial performance:

- **Revenue bars** — Paid invoice totals by month.
- **Expense bars** — Total expenses by month.
- Hover over any bar to see the exact amount.

This visualization helps you identify seasonal trends and compare month-over-month performance.

## Data Export (CSV)

![Reports export options](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/reports-export.png)

Export your data as CSV files for use in spreadsheets or accounting software:

1. Switch to the **Export** tab on the Reports page.
2. Choose what to export:
   - **Invoices** — All invoice records with client name, number, date, status, and total.
   - **Time Entries** — Complete time tracking data with client, project, description, duration, rate, and amount.
   - **Expenses** — All expense records with category, description, amount, date, and client.
3. Click **Download CSV**.

Each CSV file includes column headers and is formatted for direct import into Excel, Google Sheets, QuickBooks, or similar tools.

## JSON Export

For developers or advanced integrations, you can export your data as JSON:

1. On the Export tab, click **Export JSON**.
2. A JSON file is downloaded containing all your records in a structured format.

This is useful for custom reporting, data migration, or integration with other tools.

## ZIP Export with Attachments

![Export options including ZIP export](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/reports-export.png)

For a complete backup that includes files:

1. On the Export tab, click **Export ZIP**.
2. PayMyBizz generates a ZIP archive containing:
   - CSV files for invoices, time entries, and expenses.
   - All receipt attachment files organized by expense.
   - Invoice PDF files for all invoices.
3. The ZIP file is downloaded to your device.

This is useful for year-end backups, switching accounting tools, or providing records to your accountant.

## ZIP Import

![Import section on export tab](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/reports-export.png)

To restore data from a previous ZIP export:

1. On the Export tab, click **Import ZIP**.
2. Select a ZIP file that was previously exported from PayMyBizz.
3. Choose an import mode:
   - **Clear existing** — Removes all current data before importing. Use this for a full restoration.
   - **Merge** — Adds imported records alongside existing data. Use this to combine data from multiple sources.
4. The import process reads the CSV data and attachment files.
5. Records are restored into your account.

**Note:** ZIP import is designed to work with ZIP files exported from PayMyBizz. Importing files from other sources may not work correctly.

## Printing Reports

Use your browser's print function (**Cmd+P** or **Ctrl+P**) to print the reports page. The layout is optimized for printing with clean formatting — charts render clearly, tables maintain alignment, and unnecessary UI elements (sidebar, buttons) are hidden automatically.

## Understanding the Report Data

A few important things to keep in mind:

- **Revenue** only counts **paid** invoices. Sent or draft invoices are not included in revenue figures.
- **Expenses** include all logged expenses regardless of billable status.
- **Time data** in exports includes both billable and unbillable entries.
- Reports reflect the **date of the transaction**, not when it was entered in PayMyBizz.

**Tip:** Export CSV files at the end of each quarter. This ensures you always have a local backup of your financial data and makes tax preparation straightforward.
