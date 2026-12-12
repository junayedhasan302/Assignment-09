# PizzaHub — Requirements Checklist

Statuses: `Not Started` | `In Progress` | `Completed & Tested`

## 1. Project Setup & Architecture
- [x] **Completed & Tested** — Separate `client` (Next.js App Router, JS) and `server` (Express.js) repositories
- [x] **Completed & Tested** — `.env.example` files and `.gitignore` protecting secrets (`client/.env.example`, `server/.env.example`)
- [x] **Completed & Tested** — MongoDB connection & 4 business collections (`users`, `menuItems`, `orders`, `transactions`) (`server/src/config/db.js`)

## 2. Authentication & Authorization (Better Auth + Express JWT)
- [x] **In Progress** — Sign Up (`client/app/sign-up/page.jsx`, `client/lib/auth.js`) — Form, Zod validation, and Better Auth wired; requires live MongoDB & Google OAuth credentials for E2E test
- [x] **In Progress** — Sign In (`client/app/sign-in/page.jsx`, `client/lib/auth.js`) — Email/Password + Google OAuth wired; requires live credentials for E2E test
- [x] **Completed & Tested** — Immediate Navbar auth state update & session persistence (`client/components/providers/AppProviders.jsx`, `client/components/layout/Navbar.jsx`)
- [x] **Completed & Tested** — Public registration blocks `admin` role; secure admin provisioning (`server/src/routes/users.js`, `server/scripts/seedAdmin.js`, tested in `server/tests/api.test.js`)
- [x] **Completed & Tested** — Express JWT verification middleware (`server/src/middleware/auth.js`, tested in `server/tests/api.test.js`)
- [x] **Completed & Tested** — Role-based middleware (`requireRole`, `loadCurrentUser`) returning 401/403 (`server/src/middleware/auth.js`, tested in `server/tests/api.test.js`)
- [x] **Completed & Tested** — Resource ownership verification on update/delete/action endpoints (`server/src/routes/vendor.js`, `server/src/routes/orders.js`, tested in `server/tests/api.test.js`)

## 3. Public Website & UI/UX
- [x] **Completed & Tested** — Pizza-themed design system (`client/app/globals.css`, `client/components/ui/*`, `client/components/layout/Footer.jsx`)
- [x] **Completed & Tested** — Responsive Navbar & Footer (`client/components/layout/Navbar.jsx`, `client/components/layout/Footer.jsx`)
- [x] **Completed & Tested** — Home Page (`client/app/page.jsx`, `server/src/routes/menu.js`)
- [x] **Completed & Tested** — Browse Menu (`client/app/menu/page.jsx`, `server/src/routes/menu.js`)
- [x] **Completed & Tested** — Item Details (`client/app/menu/[id]/page.jsx`)
- [x] **Completed & Tested** — Custom 404 page & toast notifications (`client/app/not-found.jsx`, `sonner`)

## 4. Vendor Dashboard (`/dashboard/vendor`)
- [x] **Completed & Tested** — Overview (`client/app/dashboard/vendor/page.jsx`, `server/src/routes/stats.js`)
- [x] **In Progress** — Add Menu Item with ImgBB upload (`client/app/dashboard/vendor/add-item/page.jsx`, `server/src/routes/upload.js`) — Requires `IMGBB_API_KEY` for live upload test
- [x] **Completed & Tested** — Backend subscription limit enforcement (`server/src/routes/vendor.js`, tested in `server/tests/api.test.js`)
- [x] **Completed & Tested** — My Menu Items (`client/app/dashboard/vendor/my-items/page.jsx`)
- [x] **Completed & Tested** — Customer Orders (`client/app/dashboard/vendor/orders/page.jsx`, `server/src/routes/orders.js`)
- [x] **Completed & Tested** — Subscription page (`client/app/dashboard/vendor/subscription/page.jsx`)

## 5. Customer Dashboard (`/dashboard/customer`)
- [x] **Completed & Tested** — Overview & My Orders (`client/app/dashboard/customer/page.jsx`, `server/src/routes/orders.js`)
- [x] **Completed & Tested** — Cancel pending orders only (`server/src/routes/orders.js`, tested in `server/tests/api.test.js`)

## 6. Admin Dashboard (`/dashboard/admin`)
- [x] **Completed & Tested** — Overview (`client/app/dashboard/admin/page.jsx`, `server/src/routes/stats.js`)
- [x] **Completed & Tested** — Manage Users (`client/app/dashboard/admin/users/page.jsx`, `server/src/routes/admin.js`)
- [x] **Completed & Tested** — Manage Menu Items (`client/app/dashboard/admin/menu/page.jsx`, `server/src/routes/admin.js`)
- [x] **Completed & Tested** — Read-only Transactions (`client/app/dashboard/admin/transactions/page.jsx`, `server/src/routes/admin.js`)

## 7. Order Management System
- [x] **Completed & Tested** — Order creation, own-item prevention, duplicate active order prevention, strict status transitions (`server/src/routes/orders.js`, tested in `server/tests/api.test.js`)

## 8. Stripe Subscription Payment
- [x] **In Progress** — Checkout Session (`server/src/routes/subscriptions.js`) & Payment Success/Cancel pages (`client/app/payment/*`) — Requires live Stripe test keys
- [x] **Completed & Tested** — Verified Stripe Webhook & idempotency (`server/src/routes/webhooks.js`, tested in `server/tests/api.test.js`)

## 9. Profile Management & Optional Features
- [x] **Completed & Tested** — Profile Settings (`client/app/dashboard/profile/page.jsx`, `server/src/routes/users.js`)
- [x] **Completed & Tested** — Optional Feature 1: Dark / Light Mode (`client/components/layout/ThemeToggle.jsx`, `client/app/globals.css`)
- [x] **Completed & Tested** — Optional Feature 2: Order Status Timeline (`client/components/orders/OrderTimeline.jsx`, `server/src/routes/orders.js`)

## 10. Testing, Git, Documentation & Deployment
- [x] **Completed & Tested** — Automated backend tests (`server/tests/api.test.js` — 11/11 passing), client ESLint (`0 errors`), & production Next.js build (`npm run build` passing)
- [ ] **In Progress** — Git commit history (Client: 10 commits so far, Server: 9 commits so far; target: 20+ Client, 12+ Server)
- [x] **Completed & Tested** — Client & Server README files (`client/README.md`, `server/README.md`)
- [ ] **Not Started** — Production deployment & live URL verification (awaiting hosting providers & credentials)
