# Automated Financial Health Monitor

An n8n workflow that monitors income and expenses from Google Sheets, calculates key financial metrics, sends alerts when problems are detected, and delivers a weekly summary every Monday.

## Problem

Small business owners and freelancers often track income and expenses in spreadsheets and only notice cash flow issues after money is already tight.

## Solution

The workflow runs daily and:
- Reads transaction data from Google Sheets
- Calculates total income, total expenses, net cash flow, expense ratio, and top spending categories
- Sends an immediate alert when cash flow is negative or the expense ratio exceeds 80%
- Sends a weekly summary email every Monday with the numbers and a short insight

## Workflow Overview
```
Daily Trigger (8:00 AM)
↓
Read Transactions (Google Sheets)
↓
Calculate Metrics (Code Node)
├── Check Alert Needed → Send Alert Email
└── Check If Monday    → Send Weekly Summary
```

![Workflow diagram](screenshots/workflow.png)

## Google Sheet Structure

| Column      | Description              | Example      |
|-------------|--------------------------|--------------|
| Date        | Transaction date         | 2026-11-15   |
| Type        | Income or Expense        | Expense      |
| Category    | Spending/income category | Rent, Food   |
| Amount      | Numeric amount           | 120000       |
| Description | Optional notes           | November rent|

## Setup Instructions

1. Create a Google Sheet with the columns above and add your data.
2. Import the workflow JSON into n8n.
3. Connect credentials:
   - Google Sheets (OAuth2)
   - Gmail (OAuth2)
4. In the Google Sheets node, select your spreadsheet and sheet.
5. Update the recipient email addresses in both Gmail nodes.
6. Test the workflow, then activate it.

## Sample Output

**Alert Email** (sent when a problem is detected):

![Alert email example](screenshots/alert-email.png)

**Weekly Summary** (sent every Monday):

![Weekly summary example](screenshots/weekly-summary.png)

## Technologies Used

- **n8n** — Workflow automation
- **Google Sheets** — Data source
- **Gmail** — Email notifications

## Portfolio Notes

This project combines financial analysis with practical automation. It solves a real problem for freelancers and small business owners.

---

**Created by** Emmanuel Nwankwo  
[GitHub](https://github.com/Emmapluz)

