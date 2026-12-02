# VEC LoanTrack

A frontend-only, interactive demonstration of a branch-based member, loan, and repayment management workspace for Victory Empowerment Centre.

## Demo safety and data

This project uses fictional member identities and sample financial figures. It does not include a backend, API, database, authentication provider, payment gateway, banking integration, or messaging service. Payment recording, verification, rejection, reminders, and reports are simulated in browser state. Confirmed demo payments update sample loan balances; awaiting verification payments do not. Changes persist in this browser using `localStorage`.

The default business demo date is **December 1, 2026**, intended for the **Africa/Lagos** timezone. Use the date picker to show due-date status changes. Reset sample state from **Settings → Reset demo data**.

## Run locally

```sh
npm install
npm run dev
```

Create a production build with:

```sh
npm run build
```

Preview the built site using `npm run preview`.

## Deploy to Vercel

Import this repository into Vercel and keep the detected Vite defaults:

- Build command: `npm run build`
- Output directory: `dist`
- Install command: `npm install`

`vercel.json` includes an SPA rewrite to `index.html` for browser routes. No environment variables or server-side services are required.

## Technology

React, TypeScript, Vite, Tailwind CSS, Lucide React, Recharts, and React Router DOM.
