# P For Pizza (PFP) — Requirements Checklist

Statuses: `Completed` | `Partially Completed` | `Pending` | `Not Applicable`

## 1. Project Setup & Architecture
- [x] **Completed** *(Deployed & Production Verified)* — Separate `Assignment-09-client` (Next.js App Router) and `Assignment-09-server` (Express.js) repositories linked as Git submodules.
- [x] **Completed** *(Committed & Verified)* — `.env.example` files and `.gitignore` protecting secrets, `.env*`, and `.vercel`.
- [x] **Completed** *(Production Verified)* — MongoDB Atlas connection & collections (`user`, `account`, `session`, `jwks`, `users`, `menuItems`, `orders`, `transactions`).

## 2. Authentication & Authorization (Better Auth + Express JWT)
- [x] **Completed** *(Production Verified)* — Email/Password Sign Up & Sign In (`client/app/sign-up/page.jsx`, `client/app/sign-in/page.jsx`, `client/lib/auth.js`).
- [x] **Completed** *(Locally Tested & Deployed)* — Google OAuth & same-email account linking (`client/lib/auth.js`, 6/6 tests passing in `client/tests/auth-account-linking.test.js`; `requireLocalEmailVerified: false` trade-off documented).
- [x] **Completed** *(Production Verified)* — Immediate Navbar auth state update & session persistence (`client/components/providers/AppProviders.jsx`, `client/components/layout/Navbar.jsx`).
- [x] **Completed** *(Locally Tested & Deployed)* — Public registration blocks `admin` role; secure admin provisioning (`server/src/routes/users.js`, `server/scripts/seedAdmin.js`).
- [x] **Completed** *(Production Verified)* — Express JWKS JWT verification (`server/src/middleware/auth.js`) and role/ownership middleware (`401`/`403`, tested in `server/tests/api.test.js`).

## 3. Public Website & UI/UX
- [x] **Completed** *(Production Verified)* — Pizza-themed design system, responsive Navbar & Footer, custom 404 page, and toast notifications.
- [x] **Completed** *(Production Verified)* — Home Page (`/`), Browse Menu (`/menu` with search/filters/pagination), and Private Item Details (`/menu/[id]`).
- [x] **Completed** *(Production Verified)* — Direct route reload works across `/`, `/menu`, `/sign-in`, `/payment/success`, and `/dashboard/*`.

## 4. Vendor Dashboard (`/dashboard/vendor`)
- [x] **Completed** *(Deployed & Locally Tested)* — Overview, Add Menu Item with ImgBB upload (`client/app/dashboard/vendor/add-item/page.jsx`, `server/src/routes/upload.js`), and Free plan 3-item limit enforcement.
- [x] **Completed** *(Deployed & Production Route Verified)* — My Menu Items (`client/app/dashboard/vendor/my-items/page.jsx`) with full item editing including adding/removing item images, availability toggle, and deletion.
- [x] **Completed** *(Deployed & Locally Tested)* — Customer Orders management (`client/app/dashboard/vendor/orders/page.jsx`) & Subscription page (`client/app/dashboard/vendor/subscription/page.jsx`).

## 5. Customer & Admin Dashboards
- [x] **Completed** *(Deployed & Locally Tested)* — Customer Dashboard (`/dashboard/customer`) with Order Status Timeline and pending-only order cancellation.
- [x] **Completed** *(Deployed & Locally Tested)* — Admin Dashboard (`/dashboard/admin`), Manage Users, Manage Menu Items, and Read-Only Transactions.

## 6. Order Management System
- [x] **Completed** *(Locally Tested & Deployed)* — Order creation, own-item prevention, duplicate active order prevention, date validation, and strict status transitions (`server/tests/api.test.js`).

## 7. Stripe Subscription Payment
- [x] **Completed** *(Locally Tested & Production Verified)* — Recurring Checkout (`mode: "subscription"` only, returns `503` if `STRIPE_PRICE_ID` missing) & `POST /api/subscriptions/verify-session` (`server/src/routes/subscriptions.js`, `client/app/payment/success/page.jsx`).
- [x] **Completed** *(Production Verified)* — Stripe Webhook (`https://pforpizza-server.vercel.app/api/webhooks/stripe`, `server/src/routes/webhooks.js`): verifies `stripe-signature` (rejects missing/invalid signatures with `400`), enforces `session.mode === "subscription"`, handles duplicates idempotently, and is production-verified for `checkout.session.completed`, `customer.subscription.updated`, `invoice.payment_succeeded`, `invoice.payment_failed`, and `customer.subscription.deleted`.

## 8. Profile & Optional Features
- [x] **Completed** *(Deployed & Locally Tested)* — Profile Settings (`/dashboard/profile`), Dark / Light Mode (`ThemeToggle`), and Order Status Timeline (`OrderTimeline`).

## 9. Testing, Git, Documentation & Deployment
- [x] **Completed** *(Verified)* — Server tests: **14/14 passing** (`npm test`); Client tests: **6/6 passing** (`npm test`); Client ESLint: **0 errors**; Client Next.js build: **21/21 routes built**.
- [x] **Completed** *(Verified)* — Commit counts exceed assignment minimums (Client: 42+ commits vs 20+ target; Server: 22+ commits vs 12+ target).
- [x] **Completed** *(Verified)* — Root `README.md` with deployed homepage screenshot (`docs/screenshots/homepage.png`), live URLs, architecture, setup, and API docs.
- [x] **Completed** *(Production Verified)* — Live deployment on Vercel:
  - Frontend: `https://pforpizza.vercel.app`
  - Backend: `https://pforpizza-server.vercel.app`
