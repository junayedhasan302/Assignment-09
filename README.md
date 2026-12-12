# P For Pizza (PFP) — Pizza Ordering & Delivery Platform (Assignment 09)

Full-stack role-based pizza ordering & delivery platform built with **Next.js App Router**, **Express.js**, **MongoDB**, **Better Auth + JWT (JWKS)**, **Stripe Recurring Subscriptions & Webhooks**, and **ImgBB**.

## Links
- **Live Website:** *Pending production deployment*
- **Parent Repository (Submodules):** https://github.com/junayedhasan302/Assignment-09
- **Client Repository:** https://github.com/junayedhasan302/Assignment-09-client
- **Server Repository:** https://github.com/junayedhasan302/Assignment-09-server

## Repository Architecture
```text
Assignment-09/                     # Parent repository (documentation & Git submodules)
├── Assignment-09-client/          # Next.js App Router frontend (Git submodule)
├── Assignment-09-server/          # Express.js REST API backend (Git submodule)
├── .gitmodules
└── README.md
```

## Key Features
- **Public Storefront:** Hero banner with Framer Motion animations, Featured Menu Items (6+ items, Premium vendors prioritized), 6 Pizza Categories, Why Choose P For Pizza, How It Works, and Browse Menu (`/menu`) with search, category/location filters, price sorting, and pagination.
- **Private Item Details (`/menu/[id]`):** Redirects unauthenticated users to `/sign-in`, multi-image gallery, vendor/location details, and scheduled order placement (customers only).
- **Authentication & RBAC:** Better Auth (Email/Password + Google OAuth + JWT plugin) with `jose` JWKS verification on Express, `customer` / `vendor` / `admin` role guards, resource ownership checks, and secure admin provisioning (`npm run seed:admin`).
- **Customer Dashboard (`/dashboard/customer`):** Order stats & status chart, Order Status Timeline, and pending-only order cancellation.
- **Vendor Dashboard (`/dashboard/vendor`):** Stats & distribution chart, Add Menu Item (ImgBB upload + client-side compression), Free plan 3-active-item limit, My Menu Items CRUD & availability toggle, Customer Orders (accept/reject pending once), and Stripe recurring `$19.99/month` Premium Subscription with Cancel at Period End.
- **Admin Dashboard (`/dashboard/admin`):** Platform stats & chart, user search/filter & optional block/unblock, menu moderation (`approved`/`rejected`/`inactive`/`delete`), and read-only Stripe transactions log.
- **Optional Features:** Dark / Light Mode (`next-themes`) and Order Status Timeline.

## Tech Stack
- **Client:** Next.js 16 (App Router), React 19, Tailwind CSS v4, ShadCN-style UI, Framer Motion, Lucide Icons, React Hook Form, Zod, Sonner, Better Auth.
- **Server:** Node.js (ESM), Express.js, MongoDB Native Driver, `jose` (JWKS JWT verification), `zod`, `helmet`, `cors`, `multer`, `stripe`, ImgBB API.

## Local Setup
1. **Clone with submodules:**
   ```bash
   git clone --recurse-submodules https://github.com/junayedhasan302/Assignment-09.git
   cd Assignment-09
   ```
2. **Server (`Assignment-09-server/`):**
   ```bash
   cd Assignment-09-server
   cp .env.example .env
   npm install
   npm run dev
   ```
3. **Client (`Assignment-09-client/`):**
   ```bash
   cd Assignment-09-client
   cp .env.example .env.local
   npm install
   npm run dev
   ```
4. **Provision Admin (while Client & MongoDB are running):**
   ```bash
   cd Assignment-09-server
   npm run seed:admin
   ```

## Required Environment Variable Names
- **Client (`Assignment-09-client/.env.example`):** `NEXT_PUBLIC_APP_URL`, `NEXT_PUBLIC_API_URL`, `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL`, `MONGODB_URI`, `MONGODB_DB_NAME`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`
- **Server (`Assignment-09-server/.env.example`):** `PORT`, `NODE_ENV`, `MONGODB_URI`, `MONGODB_DB_NAME`, `FRONTEND_URL`, `CORS_ORIGINS`, `BETTER_AUTH_URL`, `JWT_ISSUER`, `JWT_AUDIENCE`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_PRICE_ID`, `PREMIUM_PLAN_AMOUNT`, `PREMIUM_PLAN_CURRENCY`, `IMGBB_API_KEY`, `ADMIN_NAME`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`

## Testing Instructions
- **Automated Server Tests:** `cd Assignment-09-server && npm test`
- **Client Lint & Build:** `cd Assignment-09-client && npm run lint && npm run build`
- **Stripe Test Mode Checkout:** Use Stripe test card `4242 4242 4242 4242` with any future expiry date and any 3-digit CVC. Forward webhooks locally via `stripe listen --forward-to http://localhost:5000/api/webhooks/stripe`.
