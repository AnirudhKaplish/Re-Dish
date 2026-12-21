# Re-Dish

**Live demo:** https://anirudhkaplish.github.io/Re-Dish/

Re-Dish connects restaurants and hotels that have surplus food with NGOs that can serve it before it expires. Donors list what they have, NGOs claim it, and every donation earns the donor **GoldenGrain tokens** they can redeem later.

It is the Next.js rebuild of [Annapoorna](https://github.com/AnirudhKaplish/Annapoorna), my earlier plain HTML/CSS/JS version of the same idea. Re-Dish adds role-based dashboards, typed data models and the token reward system.

## How it works

| Role | What they can do |
|---|---|
| **Donor** | List surplus food (items, quantities, expiry date, pickup window and instructions), track past donations and see their GoldenGrain balance |
| **NGO** | Browse available donations, claim them and track claims against distributions |
| **Admin** | See platform-wide numbers: donations by category, claims, estimated meals provided, and download a report |

A donation moves through three states: `available` → `claimed`, or `expired` if no one claims it before its expiry date.

## Tech stack

- **Next.js 15** (App Router) with **React 19** and **TypeScript**
- **Tailwind CSS** with **shadcn/ui** (Radix UI) components
- **React Hook Form** and **Zod** for form validation
- **Recharts** for the admin charts
- Static export deployed to **GitHub Pages** through GitHub Actions

> **Note:** authentication and data storage are mocked in `lib/firebase.ts`, so the demo runs with no backend. The interfaces match Firebase Auth and Firestore, so swapping in the real SDK only touches that file.

## Project structure

```text
app/
├── page.tsx              # Landing page
├── auth/, login/         # Sign in and sign up (email or Google, mocked)
├── donor/                # Donor dashboard and donation form
├── ngo/dashboard/        # Browse and claim donations
├── admin/dashboard/      # Platform stats and reports
├── collect/              # Redeem GoldenGrain rewards
└── about/, contact/
lib/firebase.ts           # Mock auth and data layer
components/ui/            # shadcn/ui components
```

## Run it locally

```bash
git clone https://github.com/AnirudhKaplish/Re-Dish.git
cd Re-Dish
npm install
npm run dev
```

Open http://localhost:3000/Re-Dish/ (the app uses a `/Re-Dish` base path for GitHub Pages). Pick a role on the sign-in page to see each dashboard.
