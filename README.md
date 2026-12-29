# NAP Ride 2.0

A fresh, responsive campus mobility interface with Student, Driver and Administrator workspaces.

## Run locally

1. Install Node.js 20 or newer.
2. Open this folder in VS Code.
3. In the terminal run:

```bash
npm install
npm run dev
```

4. Open the local URL printed by Vite (normally http://localhost:5173).

To create a production build:

```bash
npm run build
```

## Included in this MVP

- Three role-specific workspaces, switchable from the top-right role selector.
- Student ride search, booking, booking list and cancellation.
- Driver ride publishing with pickup, destination, time, price and seat count.
- Administrator overview with operational metrics, chart and ride activity table.
- Responsive desktop, tablet and mobile layouts.
- Ride listings and student bookings persist in browser localStorage.

## Important implementation note

This is a functional frontend MVP. It uses local browser storage and sample campus data. It does not yet include production authentication, a shared server/database, payment processing, live GPS, push notifications, driver identity verification or admin authorization. Do not use the demo data or localStorage implementation for real passenger operations. Those production services need a backend, secure deployment and operational policies before launch.
