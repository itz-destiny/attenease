# AttendEase

Location-based attendance for small teams and classrooms. Staff check in from their phone,
and a check-in only counts if they're inside the workplace's radius.

**Live:** https://attendease-zeta.vercel.app

<!-- Add screenshots before publishing:
![Check-in screen](docs/check-in.png) ![Admin reports](docs/reports.png)
-->

## Features

- Geofenced check-in using the browser's location and a haversine distance check (`src/lib/geo.ts`)
- QR codes for check-in points
- Bulk import of employees from Excel
- Admin dashboard: locations, employees, announcements and attendance reports
- Employee view with check-in history
- Paystack checkout and webhook for paid plans

## Stack

Next.js · TypeScript · Prisma (MongoDB) · JWT sessions (jose) · Framer Motion · GSAP

## Run it locally

```bash
npm install
cp .env.example .env   # fill in the values
npx prisma db push     # MongoDB uses db push, not migrations
npm run dev
```

Open http://localhost:3000.
