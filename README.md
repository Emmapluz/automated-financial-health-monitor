# Automated Financial Health Monitor

An n8n workflow that monitors income and expenses from Google Sheets, calculates key financial metrics, sends alerts when problems are detected, and delivers a weekly summary every Monday.

## Problem

Small business owners and freelancers often track income and expenses in spreadsheets and only notice cash flow issues after money is already tight.

## Solution

The workflow runs daily and:
- Reads transaction data from Google Sheets
- Calculates total income, total expenses, net cash flow, expense ratio, and top spending categories for the last 7 days
- Sends an alert when the status changes (for example, from Healthy to Risky). Status is Risky when cash flow is negative or the expense ratio exceeds 80%
- Sends a weekly summary email every Monday with the numbers and a short insight

## What's New in v2

v2 fixes three problems found while testing v1:

| Problem in v1 | Fix in v2 |
|---|---|
| The same alert was emailed every morning while spending stayed risky | The last status is stored in a **Status** tab. An alert is sent **only when the status changes** |
| "Last 7 days" totals counted every row in the sheet, with recent rows counted twice | A single loop with a 7-day date filter, so each row is counted once |
| The status tracker added a new row on every run, so it never remembered its last state | The Google Sheets node now uses **Append or Update Row**, matching on the `Key` column |

Result on sample data: a risky month produces one alert, then stays silent until the status changes. The Status row also stores the time of the last status change.

## Workflow Overview
```
Daily Trigger (8:00 AM)
↓
Read Last Status (Google Sheets: Status tab)
↓
Read Transactions (Google Sheets)
↓
Calculate Metrics (Code Node)
├── Check Alert Needed (status changed?) → Send Alert Email → Update Last Status
└── Check If Monday → Send Weekly Summary
```

![Workflow diagram](screenshots/workflow-v2.png)

## Google Sheet Structure

**Transactions tab**

| Column      | Description              | Example      |
|-------------|--------------------------|--------------|
| Date        | Transaction date (yyyy-mm-dd or d/M/yyyy) | 2026-12-10 |
| Type        | Income or Expense        | Expense      |
| Category    | Spending/income category | Rent, Food   |
| Amount      | Numeric amount           | 120000       |
| Description | Optional notes           | December rent|

Only rows from the last 7 days are counted. Rows with older or invalid dates are skipped.

**Status tab** (keep exactly one `lastStatus` row)

| Key | Value | ChangedAt |
|---|---|---|
| lastStatus | Healthy | 2026-12-18 08:41 |

![Status tab](screenshots/status-tab-new.png)

## Setup Instructions

1. Create a Google Sheet with a transactions tab and a Status tab as shown above, and add sample data dated within the last 7 days.
2. Import the workflow JSON into n8n.
3. Connect credentials:
   - Google Sheets (OAuth2)
   - Gmail (OAuth2)
4. In each Google Sheets node, select your spreadsheet and the right tab (Read Last Status and Update Last Status use the Status tab).
5. Update the recipient email addresses in both Gmail nodes.
6. Test the workflow, then activate it.

### Testing the alert logic

1. Set the Status tab to `Healthy` and use risky sample data. Run the workflow. You should get one alert, and the status should change to `Risky` in the same row.
2. Run again with the same data. No email is sent.
3. Switch to healthy data and run. The status changes back to `Healthy`.

If `rowsCounted` in the Calculate Metrics output is `0`, your dates are older than 7 days or are in an unsupported format.

## Sample Output

**Alert Email** (sent when the status changes):

![Alert email example](screenshots/alert-email-v2.png)

**No repeat alert** (same status as the last run, so nothing is sent):

![Status unchanged](screenshots/status-unchanged.png)

**Weekly Summary** (sent every Monday):

![Weekly summary example](screenshots/weekly-summary.png)

## Configuration

| Setting | Where | Default |
|---|---|---|
| Risk threshold (expense ratio) | Calculate Metrics code, `expenseRatio > 0.8` | 80% |
| Time window | Calculate Metrics code, `$now.minus({ days: 7 })` | 7 days |
| Schedule | Daily Trigger node | 8:00 AM |

## Known Limitations and Next Steps

- Built and tested on sample data. Currency is Naira.
- Alerts fire on change only. If you ignore an alert there is no daily reminder, but the Monday summary still reports the current picture.
- Next improvements: separate wording for "back to healthy" emails, per-category thresholds, and a spending-spike alert.

## Technologies Used

- **n8n** — Workflow automation
- **Google Sheets** — Data source and status storage
- **Gmail** — Email notifications
- **JavaScript** — Metrics and status logic (Code node)

## Portfolio Notes

This project combines financial analysis with practical automation. It solves a real problem for freelancers and small business owners.

## Files

- `automated-financial-health-monitor-v2.json` — Current version (alerts only on status change)
- `automated-financial-health-monitor-v1.json` — Original version

---

**Created by** Emmanuel Nwankwo  
[GitHub](https://github.com/Emmapluz)
