![Projects page](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/projects-page.png)

## Project Management Overview

Projects help you organize work for your clients into discrete units with their own billing terms, budgets, and discounts. Every project is linked to a client and can be referenced when tracking time or creating invoices.

## Creating a Project

![Add project dialog](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/projects-add-dialog.png)

1. Navigate to **Projects** from the sidebar.
2. Click **Add Project**.
3. Fill in the project details:
   - **Client** — Select the client this project belongs to.
   - **Name** — A descriptive project name (e.g., "Website Redesign Q2").
   - **Description** — Optional notes about the project scope or deliverables.
4. Configure billing settings (see below).
5. Click **Create** to save.

## Billing Types

![Project billing type options](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/projects-billing-types.png)

Each project uses one of four billing models:

### Hourly

Bill based on tracked hours. When you log time against this project, the hourly rate is used to calculate the billable amount.

- **Hourly Rate** — Defaults to the client's rate but can be overridden per project.

### Retainer

A recurring monthly arrangement where the client pays a fixed amount for a set number of hours.

- **Monthly Budget** — The retainer amount per month.
- **Hourly Rate** — Used to calculate how many hours the budget covers.
- Hours remaining are tracked on the dashboard's Client Hours Remaining widget.

### Fixed Price

A single fixed fee for the entire project regardless of hours worked.

- **Budget** — The total project price.
- Time tracking is still available for your own records but does not affect the billed amount.

## Project Discounts

![Project dialog showing discount field](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/projects-add-dialog.png)

You can apply a percentage discount to any project:

1. In the project creation or edit dialog, enter a **Discount** percentage (e.g., 10).
2. Optionally set a **Discount End Date** — the discount automatically stops applying after this date.

When time entries are logged against a project with an active discount, the discount is applied automatically to the calculated amount. This is useful for promotional rates or introductory pricing.

**Tip:** If you set a discount end date, the discount will not apply to time entries logged after that date. The rate reverts to the standard project or client rate.

## Project Statuses

![Projects table showing status badges](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/projects-page.png)

Projects move through four statuses:

| Status | Meaning |
|--------|---------|
| Active | Currently in progress; appears in time tracking dropdowns |
| On Hold | Temporarily paused; hidden from active lists |
| Completed | Finished; kept for records but no longer active |
| Cancelled | Abandoned; kept for records |

To change a project's status:

1. Click the three-dot menu on the project row.
2. Select **Edit**.
3. Update the **Status** dropdown.
4. Save.

**Note:** Only Active projects appear in the project dropdown when tracking time or creating invoices.

## Budget Tracking

![Projects table showing budget column](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/projects-page.png)

For projects with budgets (retainer or fixed), PayMyBizz tracks spending against the budget:

- The projects table shows the budget amount for each project.
- For retainer projects, the dashboard displays hours used vs. hours available.
- For fixed-price projects, you can compare total billed time value against the fixed budget.

## Editing a Project

![Project row menu with edit option](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/projects-row-menu.png)

1. Click the three-dot menu on the project row.
2. Select **Edit**.
3. Update any fields.
4. Click **Save**.

All existing time entries linked to the project retain their original rates. New entries will use the updated rate.

## Deleting a Project

![Project row menu showing delete option](https://raw.githubusercontent.com/benmarte/paymybizz-selfhosted/main/docs/images/projects-row-menu.png)

Click the three-dot menu and select **Delete**. A confirmation dialog appears before the project is permanently removed.

**Note:** Deleting a project does not delete time entries that were logged against it. Those entries remain and simply lose their project association.

## Best Practices

- **Use projects for every engagement** — Even small jobs benefit from project-level tracking so you can see profitability per project.
- **Set budgets early** — Configure the budget when creating the project so you can monitor spending from the start.
- **Use discounts with end dates** — For trial rates or introductory pricing, always set an end date so billing automatically reverts to normal.
- **Mark projects as Completed** — When work is done, update the status rather than deleting. This preserves historical data for reports.
