![Universal import wizard — Step 1 upload](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/import-wizard-step1.png)

## Overview

The Universal Import wizard migrates your existing data into PayMyBizz from external tools or generic spreadsheets. It accepts exports from **QuickBooks**, **FreshBooks**, and **Harvest**, as well as any generic `.csv`, `.xlsx`, `.xls`, or `.json` file.

To launch the wizard, go to **Settings → Data** and click **Import Data**, or navigate directly to **Settings → Import**.

---

## Step 1 — Upload Your File

Drag your export file onto the upload zone, or click **Browse Files** to select it from your device.

**Supported formats:** `.csv`, `.xlsx`, `.xls`, `.json`

After the file is parsed, PayMyBizz auto-detects the source application:

| Detection result | Meaning |
|-----------------|---------|
| QuickBooks detected | Column headers match a QuickBooks export |
| FreshBooks detected | Column headers match a FreshBooks export |
| Harvest detected | Column headers match a Harvest export |
| Unknown format | Generic file — all entities available for selection |

A green banner confirms a known app was detected. An unknown format shows a neutral banner — you can still import it by mapping fields manually in Step 3.

---

## Step 2 — Select Entities

Choose which data types to import from your file. For detected apps, the most relevant entities are pre-checked automatically.

| Entity | What gets imported |
|--------|-------------------|
| **Clients** | Contact records, email, billing rates |
| **Projects** | Project names and client associations |
| **Invoices** | Invoice headers, line items, amounts |
| **Time Entries** | Tracked hours with client and project links |
| **Expenses** | Expense records with categories and amounts |

You must select at least one entity to proceed.

---

## Step 3 — Map Fields

The field mapping table shows every column from your file alongside the target PayMyBizz field. A **confidence indicator** marks how certain the auto-mapping is:

- **High** — near-exact column name match
- **Medium** — partial or common-alias match
- **Low** — heuristic guess, verify before continuing

Adjust any mapping using the dropdown. You can also mark a column as **Do not import** to skip it entirely.

---

## Step 4 — Preview and Resolve Conflicts

Before importing, PayMyBizz compares your records against existing data:

- **Clients** are matched by email address
- **Invoices** are matched by invoice number

Records with matches are flagged as conflicts. For each conflict, choose an action:

| Action | Result |
|--------|--------|
| **Skip** | Leave the existing record unchanged |
| **Merge** | Update the existing record with values from the import |
| **Replace** | Overwrite the existing record entirely |

The preview also shows total record counts per entity so you know what will be created.

---

## Step 5 — Import Progress

Click **Start Import** to begin. A live progress bar shows completion per entity. When the import finishes:

- A summary table shows **created**, **updated**, and **skipped** counts per entity
- Any rows that failed to import are listed with error messages
- Click **Download Error Log** to save the errors as a `.txt` file for review

After a successful import, click **Go to Dashboard** or navigate to any section to see your imported data.

---

## Tips

- **Test with a small file first.** Export a handful of records from your old tool, import them, and verify the results before importing your full dataset.
- **Clients are imported first.** If your file contains both clients and invoices, the wizard creates clients before linking invoices to them.
- **Duplicate protection.** Records matched by email or invoice number are flagged in Step 4 so you never accidentally create duplicates without knowing.
- **Discounts are client-level.** If your source tool stored discounts per invoice, re-apply them on the client record after import (Settings → Clients → Edit → Billing tab).
