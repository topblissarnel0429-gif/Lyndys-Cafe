[README.md](https://github.com/user-attachments/files/29784653/README.md)
# Lydys Cafe — Admin Dashboard

A live, simulated admin dashboard for **Lydys Cafe**, built as a static single-page app (no build step, no backend). Ships with a full desktop layout and a dedicated mobile layout with bottom tab navigation.

## What's inside

| File | Description |
|---|---|
| `index.html` | Desktop dashboard (sidebar navigation) |
| `mobile.html` | Mobile dashboard (bottom tab bar), also served to small screens automatically |
| `netlify.toml` | Netlify build & redirect configuration |

## Features

- **Home** — live stat cards (orders, new customers, sales ₱), animated sales chart, trending coffee, recent orders
- **Menu** — categorized menu grid (Hot Coffee, Iced Coffee, Non-Coffee, Pastries) with PHP pricing and live stock bars, auto-flagging low stock
- **Order List** — live order feed with status progression (New → Preparing → Served)
- **Favorite** — best-selling items ranked by units sold
- **Payment** — GCash / Maya / Cash split with live totals and a transaction log
- **Settings** — store info, operating hours, inventory thresholds, payment methods, VAT rate, notifications, staff accounts

Everything updates on its own: a simulated order arrives every 5 seconds, deducting stock from a random menu item, updating totals, and showing a toast notification (plus a low-stock warning when relevant). No backend or database — all state lives in memory and resets on page reload.

## Running locally

No build step required. Just open the file directly, or serve it with any static server:

```bash
npx serve .
# or
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Deploying to GitHub + Netlify

1. **Push to GitHub**
   ```bash
   git init
   git add .
   git commit -m "Initial commit: Lydys Cafe dashboard"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```

2. **Connect to Netlify**
   - Go to [app.netlify.com](https://app.netlify.com) → **Add new site → Import an existing project**
   - Choose your GitHub repo
   - Build settings are already defined in `netlify.toml`:
     - Build command: *(none)*
     - Publish directory: `.`
   - Click **Deploy site**

3. Netlify will give you a live URL (e.g. `lydys-cafe.netlify.app`). Every push to `main` auto-deploys.

## Notes

- Visiting on a screen narrower than 760px automatically redirects to `mobile.html`. A small "Desktop View" / "Mobile View" link lets you switch manually at any time.
- All data (menu, orders, payments) is sample data for demonstration — swap in a real backend/API when you're ready to go live.
