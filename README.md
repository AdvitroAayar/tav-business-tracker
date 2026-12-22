# TAV Business Tracker

TAV is a mobile-friendly shared workspace for business expenses, inventory, team follow-ups, sales invoices, customer details, payment tracking, audit history, and CSV export.

## Team roles

- **Owner:** manages people and roles, sees all workspace records, and exports business data.
- **Manager:** reviews expenses, inventory, team work, customers, and sales; can create invoices and record payments.
- **Stock:** records stock expenses. Inventory details are limited to the owner and manager.
- **Marketing:** records marketing expenses.
- **Accountant:** reviews expenses, invoices, customers, and payment balances.

Each business is isolated in its own workspace. The owner shares an invite code; new teammates join with the code and wait for the owner to assign a role.

## Run locally

Serve this folder with any static web server and open `index.html`. Sign-in and shared data use the connected Supabase project.

## Publish

The app is hosted on GitHub Pages at `https://advitroaayar.github.io/tav-business-tracker/`. Changes to `index.html` publish through the repository's Pages setup.
