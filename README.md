# TallyBook — web-based Tally-style accounting

A single-file double-entry bookkeeping app. Open `index.html` in any modern browser; it works offline and saves everything in the browser's localStorage.

## What's inside

- **Dashboard** — cash & bank, receivables, payables, net profit, sales vs purchases chart, recent vouchers.
- **Vouchers** — Payment, Receipt, Contra, Sales, Purchase, Journal, Credit Note and Debit Note. Entry must balance before it can be saved.
- **Masters** — ledgers with opening Dr/Cr balances, and groups with an asset/liability/income/expense nature.
- **Reports** — Day Book, Trial Balance, Profit & Loss, Balance Sheet, Outstanding receivables/payables, and a Ledger Book statement.
- **Tools** — company name and financial year, JSON export/import, sample company, and reset.

## First run

The demo company **Sharma Traders** is loaded first so every screen has data. Use **Start my own books** on the dashboard (or Tools → Clear & start fresh) to begin empty with the standard Tally groups and no ledgers.

## Notes

- Amounts are shown in Indian rupees with lakh/crore grouping.
- Opening balances are as on the first day of the financial year.
- Data never leaves the device. Use **Backup & Settings → Export backup** before clearing browser data or changing devices.
- Print styles are included for all reports (use the Print button).

Built as one `index.html` with no dependencies or build step.
