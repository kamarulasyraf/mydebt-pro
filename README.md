# MyDebt Pro

A personal debt tracker: accounts, due-date calendar, payoff estimates, progress bars, and an installable PWA shell.

## Setup

```bash
npm install
npm run dev
```

Open the printed local URL. To try installability and offline support (which require HTTPS or localhost), also run:

```bash
npm run build
npm run preview
```

## What's real here, and what isn't

Being upfront about a couple of things this app can't fully deliver on, so you're not caught out later:

- **Installable PWA — real.** `public/manifest.json` and `public/sw.js` give you a genuine installable app once deployed over HTTPS (Vercel, Netlify, etc.) or run via `npm run preview` on localhost. Your browser will offer "Install" / "Add to Home Screen."
- **Login / PIN lock — a local screen lock, not real security.** There's no backend, so `AuthContext` just gates the UI behind a PIN stored (lightly obscured, not encrypted) in this browser's `localStorage`. It stops a casual glance at your phone; it will not stop anyone with browser dev tools or file system access. If you need real authentication and encryption, that requires a backend service — happy to help you add one (e.g. Supabase, Firebase Auth) if you want that later.
- **Cloud sync — not included.** All data lives in this browser's IndexedDB (via Dexie). It will not appear on another device or browser automatically. Use **Settings → Export backup** to download a `.json` file and **Import backup** on another device to move data across. True multi-device sync needs a backend + accounts system.
- **Reminders — in-app only.** The dashboard shows an "Upcoming payments" list based on each account's due day. There's no push notification system, since that also needs a backend to deliver notifications when the app isn't open.

## Project structure

```
mydebt-pro/
├── public/
│   ├── icons/            generated placeholder PWA icons — swap in your own art
│   ├── manifest.json
│   └── sw.js
├── src/
│   ├── components/       Navbar, Sidebar, DebtCard, DashboardCard, AddDebtModal, Charts, ProgressBar
│   ├── pages/             Login, Dashboard, Debts, Settings
│   ├── database/db.js     Dexie (IndexedDB) persistence
│   ├── context/AuthContext.jsx   local PIN lock state
│   ├── utils/helpers.js   money/date formatting, payoff math, category list
│   ├── App.jsx            routing + top-level data state
│   ├── main.jsx           entry point, registers the service worker
│   └── index.css          Tailwind + fonts + base theme
├── package.json
├── vite.config.js
├── tailwind.config.js
└── postcss.config.js
```

## Categories

Credit card, car loan, home loan, personal loan, PTPTN, medical, other — each with its own color, editable per account.

## Icons

The icons in `public/icons/` are simple generated placeholders (a ledger-book motif). Replace them with your own 192×192 / 512×512 / maskable 512×512 PNGs before shipping.
