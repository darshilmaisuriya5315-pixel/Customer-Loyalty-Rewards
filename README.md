# Loyalbox Industries Loyalty Rewards

A responsive frontend prototype for a factory loyalty programme. Customers prove possession of a product-box code to earn points, then browse rewards. Factory administrators can review sample programme activity and customers, manage product/reward information, and create or deactivate rewards.

> **Prototype notice:** this is a browser-only demo with sample data. It has no real registration/login, backend, camera scanning, reward-claim processing, or authoritative fraud protection. Do not use it to issue real points. Production security and scope assumptions are described in [ASSUMPTIONS.md](./ASSUMPTIONS.md) and [ARCHITECTURE.md](./ARCHITECTURE.md).

## Features

- Switch between customer and administrator demo views from the sidebar.
- Enter sample box codes manually; unknown codes are rejected and redeemed codes cannot be reused in the demo browser.
- Review a sample customer points balance, featured rewards, redemption dashboard, product catalogue, customers, and activity.
- Create rewards and activate/deactivate them in the admin view.
- Responsive layouts for desktop and smaller screens.

The demo codes are `FTR-75A2-3C1` (available) and `FTR-84X2-7Q9` (already used). The first code becomes used after redemption and its status is stored in browser local storage.

## Tech stack

- React 19 for reusable customer/admin views and local interaction state.
- Vite 8 for development and production bundling.
- Lucide React for interface icons.
- Plain CSS for responsive styling.
- Oxlint for linting.

No backend service or environment variable is needed to run the current demo.

## Setup and run

Requirements: Node.js and npm.

```powershell
npm install
npm run dev
```

Open the local URL printed by Vite (typically `http://localhost:5173`). If that port is in use, Vite selects and prints another available port.

## Validation

```powershell
npm run lint
npm run build
```

See [TEST_PLAN.md](./TEST_PLAN.md) for manual acceptance cases and the observed results.

## Deployment

There is no deployed public URL. The app has been run locally at `http://127.0.0.1:5174/`; that address is only available while the local development server is running.

## Project notes

- [ASSUMPTIONS.md](./ASSUMPTIONS.md) records requirement gaps and chosen defaults.
- [ARCHITECTURE.md](./ARCHITECTURE.md) describes the design, data model, and production redemption flow.
- [AI LOG.md](./AI%20LOG.md) records AI interactions, mistakes, and corrections.
