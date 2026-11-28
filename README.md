# Cool Care: Shop POS & Inventory System

A point-of-sale, inventory and customer-credit (khata) app built for a real **AC & refrigerator spare-parts shop**, and used there every day.
It is an installable PWA that runs on laptops and phones, with a Supabase (PostgreSQL) backend.

> Screenshots use sample data only.

![Dashboard](screenshots/dashboard.png)

![POS / Billing](screenshots/pos.png)

![Mobile views](screenshots/mobile.png)

## Features

**POS / Billing**
- Search products, build a cart, apply a discount, and take payment as cash or credit (udhaar).
- Printable and shareable receipts.

**Returns**
- Return items against a bill or a customer.
- Refunds are prorated when the bill had a discount.
- You cannot return more than was sold.

**Customers & Khata**
- Credit balances, full statements and payment collection.
- WhatsApp payment reminders.

**Products & Inventory**
- Stock levels, stock adjustments and a stock-movement history.
- Low-stock list, exported as an image (canvas PNG) or as text.

**Purchases**
- Record supplier bills.
- Import a supplier bill from Excel, with automatic column detection and item matching.

**Sales History & Dashboard**
- Daily and period sales, profit, and top-selling items (net of discounts and returns).

**Roles**
- Owner and Cashier logins.
- Cashiers never see cost price or profit.
- Enforced in the database with Row Level Security, not only in the UI.

**Backup**
- One-click Excel backup inside the app.
- Nightly `pg_dump` backup through GitHub Actions.

**Responsive UI**
- Sidebar layout on desktop, bottom tabs on mobile.
- Animated login screen.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Vanilla JavaScript, HTML, CSS (no framework, no build step) |
| Offline / install | PWA: service worker and web manifest |
| Backend | Supabase: Auth, PostgreSQL, Row Level Security |
| Business logic | PostgreSQL `security definer` functions (`create_sale`, `create_return`, `add_purchase`, `adjust_stock`, `customer_statement`, …), run as atomic transactions |
| Excel | SheetJS (import and export) |
| Hosting / CI | GitHub Pages, GitHub Actions |

## Design notes

- **Security in the database.** Every table has RLS policies.
  - Staff can only read their own sales.
  - Cost prices sit in a separate owner-only table.
  - Stock-changing operations go only through validated RPC functions.
- **Idempotent schema.** `database.sql` can be re-run safely (`if not exists`, `create or replace`) to migrate an existing database without data loss.
- **Large datasets.** The app pages through results to get past the API's 1000-row limit.

## Run it yourself

1. Create a free project at [supabase.com](https://supabase.com).
2. Open the SQL Editor, paste `database.sql`, and click **Run**.
3. Copy `config.example.js` to `config.js` and add your project URL and publishable key.
4. Serve the folder, for example with `python -m http.server 8080`. Then open http://localhost:8080.
5. Create a user in Supabase Auth and set that user's role to `owner` in the `profiles` table.

## Project structure

```
index.html          app shell
app.js              all screens and logic
style.css           design system and components
database.sql        schema, RLS policies and RPC functions
sw.js               service worker (offline cache)
manifest.json       PWA manifest
config.example.js   configuration template
```

---
Built by **Ibrar Ul Haque**.

## License

© 2026 Ibrar Ul Haque. All rights reserved. The code is shared for portfolio review only; commercial use, resale or redistribution is not permitted without written permission. See [LICENSE](LICENSE).
