# 🍕 P For Pizza (PFP)

**Full-stack, role-based pizza ordering & local pizzeria marketplace built with Next.js App Router, Express.js, MongoDB, Better Auth + JWKS JWT, Stripe Recurring Subscriptions, and ImgBB.**

[![Live Frontend](https://img.shields.io/badge/Frontend-pforpizza.vercel.app-F47B20?style=flat-square&logo=vercel&logoColor=white)](https://pforpizza.vercel.app)
[![Live Backend](https://img.shields.io/badge/Backend-pforpizza--server.vercel.app-111827?style=flat-square&logo=vercel&logoColor=white)](https://pforpizza-server.vercel.app)
[![Next.js](https://img.shields.io/badge/Next.js-16.5-000000?style=flat-square&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![Express.js](https://img.shields.io/badge/Express.js-4.21-000000?style=flat-square&logo=express&logoColor=white)](https://expressjs.com/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Atlas-47A248?style=flat-square&logo=mongodb&logoColor=white)](https://www.mongodb.com/)
[![Stripe](https://img.shields.io/badge/Stripe-Test_Mode-635BFF?style=flat-square&logo=stripe&logoColor=white)](https://stripe.com/)

- **Live Frontend:** https://pforpizza.vercel.app
- **Live Backend API:** https://pforpizza-server.vercel.app
- **Parent Repository (Submodules):** https://github.com/junayedhasan302/Assignment-09
- **Client Repository:** https://github.com/junayedhasan302/Assignment-09-client
- **Server Repository:** https://github.com/junayedhasan302/Assignment-09-server

---

## Homepage Preview

![P For Pizza Deployed Homepage](docs/screenshots/homepage.png)

*Deployed P For Pizza homepage running in dark mode at [pforpizza.vercel.app](https://pforpizza.vercel.app).*

---

## Project Overview

**P For Pizza (PFP)** connects local pizzerias (**Vendors**) with hungry customers (**Customers**), backed by platform moderation (**Admins**). Vendors publish pizza items with ImgBB-hosted photos under a Free (3-item) or Stripe-billed **Vendor Premium** recurring subscription, Customers browse and place scheduled orders with live status tracking, and Admins moderate menu listings, manage users, and inspect payment transactions.

---

## Core Features

### Customer
- **Authentication:** Email/Password registration & sign-in plus Google OAuth (`Continue with Google`) with persistent sessions.
- **Public Storefront & Browse Menu:** Hero showcase, Featured Menu Items (prioritizing Premium vendors), 6 pizza categories, search, category/location filters, price sorting, and pagination (`/menu`).
- **Private Item Details (`/menu/[id]`):** Multi-image gallery, vendor/location details, and scheduled order placement (redirects unauthenticated visitors to `/sign-in`).
- **Customer Dashboard (`/dashboard/customer`):** Order statistics, Order Status Timeline (`pending` → `accepted` → `completed` / `rejected` / `cancelled`), and pending-only order cancellation.

### Vendor
- **Vendor Dashboard (`/dashboard/vendor`):** Sales/order overview and item distribution chart.
- **Menu & Image Management (`/dashboard/vendor/add-item`, `/dashboard/vendor/my-items`):** Client-side image compression + ImgBB upload (up to 5 images per item), Free plan 3-active-item limit enforcement, item editing **including adding/removing item images**, availability toggling (`active`/`inactive`), and deletion.
- **Order Management (`/dashboard/vendor/orders`):** Accept, reject, or complete customer orders with strict status transitions and ownership checks.
- **Vendor Premium Subscription (`/dashboard/vendor/subscription`):** Recurring `$19.99/month` Stripe subscription checkout (`mode: "subscription"`), server-side session verification on return, and Cancel at Period End (`cancel_at_period_end: true`).

### Admin
- **Admin Dashboard (`/dashboard/admin`):** Platform-wide metrics and activity overview.
- **User Management (`/dashboard/admin/users`):** Search/filter users and block/unblock accounts.
- **Menu Moderation (`/dashboard/admin/menu`):** Approve, reject, deactivate, or delete vendor menu items.
- **Transactions Log (`/dashboard/admin/transactions`):** Read-only audit log of Stripe subscription transactions.

### Cross-Cutting UI & UX
- **Dark / Light Theme:** Persistent theme switcher (`next-themes`) across all public and dashboard pages.
- **Responsive Design:** Mobile, tablet, and desktop layouts with custom `404` page and `sonner` toast feedback.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | Next.js 16.5 (App Router, Turbopack), React 19, Tailwind CSS v4, Framer Motion, Lucide Icons, React Hook Form, Zod, Sonner, `next-themes` |
| **Backend** | Node.js (ESM), Express.js 4.21, Zod, Helmet, CORS, Multer |
| **Database** | MongoDB Native Driver (`mongodb`) + MongoDB Atlas (`user`, `account`, `session`, `jwks`, `users`, `menuItems`, `orders`, `transactions`) |
| **Authentication** | Better Auth 1.7 (`emailAndPassword`, Google OAuth, `jwt` plugin) + `jose` JWKS verification on Express |
| **Payments** | Stripe Checkout (`mode: "subscription"`), Server Session Verification, Stripe Webhooks |
| **Image Hosting** | ImgBB API (`/api/upload/image` with Multer 5 MB limit & client-side compression) |
| **Deployment** | Vercel (`pforpizza` Next.js frontend & `pforpizza-server` Express API) |

---

## Architecture

```mermaid
flowchart LR
    Browser["Browser (Next.js App)"]
    AuthAPI["Next.js /api/auth/* (Better Auth + JWKS)"]
    ExpressAPI["Express API (pforpizza-server)"]
    MongoDB[("MongoDB Atlas")]
    Google["Google OAuth"]
    Stripe["Stripe Subscriptions"]
    ImgBB["ImgBB CDN"]

    Browser -->|Session / JWT| AuthAPI
    AuthAPI -->|OAuth| Google
    AuthAPI -->|Auth Collections| MongoDB
    Browser -->|Bearer JWT + REST| ExpressAPI
    ExpressAPI -->|Verify JWKS| AuthAPI
    ExpressAPI -->|App Collections| MongoDB
    ExpressAPI -->|Checkout & Verify| Stripe
    ExpressAPI -->|Upload Image| ImgBB
```

---

## Repository Structure

```text
Assignment-09/                     # Parent repository (documentation, screenshots & submodules)
├── Assignment-09-client/          # Next.js App Router frontend (Git submodule)
│   ├── app/                       # Routes: /, /menu, /menu/[id], /sign-in, /sign-up, /payment/*, /dashboard/*
│   ├── components/                # UI primitives, Navbar, Footer, ThemeToggle, OrderTimeline, ProtectedRoute
│   ├── lib/                       # Better Auth config, API client, image compression, constants
│   └── tests/                     # Better Auth account-linking & duplicate prevention tests
├── Assignment-09-server/          # Express.js REST API backend (Git submodule)
│   ├── scripts/                   # Admin provisioning script (seedAdmin.js)
│   ├── src/                       # config/, middleware/, routes/, utils/, app.js, server.js
│   └── tests/                     # Backend security, RBAC, concurrency & Stripe tests
├── docs/screenshots/homepage.png  # Deployed homepage preview
├── REQUIREMENTS_CHECKLIST.md      # Detailed verified requirements status
└── README.md
```

---

## Authentication & Authorization

- **Better Auth (`Assignment-09-client/lib/auth.js`):** Handles Email/Password and Google OAuth (`https://pforpizza.vercel.app/api/auth/callback/google`) and issues EdDSA JWTs via the `jwt()` plugin (`issuer` & `audience` bound to `BETTER_AUTH_URL`).
- **JWKS Verification (`Assignment-09-server/src/middleware/auth.js`):** Express verifies every `Bearer` token against `${BETTER_AUTH_URL}/api/auth/jwks` using `jose`, then loads the user's current role and blocked status from MongoDB.
- **Role & Ownership Guards:** `requireRole("customer" | "vendor" | "admin")` restricts dashboard APIs; vendor menu mutations verify `item.vendorId.equals(req.user._id)`; public registration strips/blocks `admin` role assignment (`seedAdmin.js` provisions admins).
- **Same-Email Google OAuth Account Linking:** Configured with `enabled: true`, `disableImplicitLinking: false`, `trustedProviders: ["google"]`, `allowDifferentEmails: false`, and `requireLocalEmailVerified: false` (because email verification is intentionally omitted in this assignment, existing `credential` accounts have `emailVerified: false` and link automatically when Google returns a matching verified email). **Security trade-off:** disabling `requireLocalEmailVerified` carries a known pre-registration account takeover risk if an attacker pre-registers an unverified password account with a victim's email before the victim signs in with Google.

---

## Order Lifecycle

1. **Creation (`POST /api/orders`):** Customer schedules an order for an `approved` menu item (own-item ordering, past/invalid calendar dates, and duplicate active orders on the same item & delivery date are blocked).
2. **Vendor Fulfillment (`PATCH /api/orders/:id/status`):** Owning vendor can transition `pending` → `accepted` or `rejected`, and `accepted` → `completed`.
3. **Customer Cancellation (`PATCH /api/orders/:id/cancel`):** Owning customer can cancel only while `status === "pending"`.
4. **Timeline:** All state transitions are rendered chronologically in `OrderTimeline`.

---

## Stripe Subscription Workflow

1. **Recurring Checkout (`POST /api/subscriptions/checkout`):** Strictly uses `mode: "subscription"` with `STRIPE_PRICE_ID` and attaches `metadata: { vendorId, plan: "premium" }`. Returns `503` if `STRIPE_PRICE_ID` is missing or invalid (no one-time `payment` fallback).
2. **Immediate Post-Checkout Verification (`POST /api/subscriptions/verify-session`):** When Stripe redirects to `/payment/success?session_id=...`, the backend retrieves the session directly from Stripe, verifies `session.mode === "subscription"`, `session.status === "complete"`, `session.payment_status === "paid"`, `session.metadata.plan === "premium"`, and vendor ownership, then activates Premium idempotently via `handleStripeEvent()`.
3. **Cancellation (`POST /api/subscriptions/cancel`):** Schedules `cancel_at_period_end: true` on Stripe so the vendor retains Premium until `subscriptionExpiresAt`.
4. **Webhook Status (`POST /api/webhooks/stripe`):** `handleStripeEvent()` enforces `session.mode === "subscription"` and idempotently handles `checkout.session.completed`, `customer.subscription.updated`, `invoice.payment_succeeded`, `invoice.payment_failed`, and `customer.subscription.deleted`.
   - **Production Disclosure:** `STRIPE_WEBHOOK_SECRET` is **not yet configured** in the `pforpizza-server` Vercel Production environment. Immediate upgrades work via `verify-session`; to enable background renewal/payment-failure/deletion sync in production, add the webhook endpoint `https://pforpizza-server.vercel.app/api/webhooks/stripe` in **Stripe Dashboard → Developers → Webhooks** and set `STRIPE_WEBHOOK_SECRET` in Vercel.

---

## Image Upload

- **Upload Endpoint (`POST /api/upload/image`):** Uses `Multer` memory storage (5 MB max, JPEG/PNG/WebP/GIF) and uploads to ImgBB using `IMGBB_API_KEY`.
- **Client Compression & Editing:** Both `add-item` and `my-items` (Edit modal) compress images client-side via `prepareImageForUpload()` before uploading, allowing vendors to upload up to 5 images per item and add/remove images while keeping at least 1 image.

---

## Installation & Local Development

1. **Clone with submodules:**
   ```bash
   git clone --recurse-submodules https://github.com/junayedhasan302/Assignment-09.git
   cd Assignment-09
   ```
2. **Setup & run Server (`Assignment-09-server`):**
   ```bash
   cd Assignment-09-server
   cp .env.example .env
   npm install
   npm run dev
   ```
3. **Setup & run Client (`Assignment-09-client`):**
   ```bash
   cd Assignment-09-client
   cp .env.example .env.local
   npm install
   npm run dev
   ```
4. **Provision Admin (with MongoDB & Client running):**
   ```bash
   cd Assignment-09-server
   npm run seed:admin
   ```

---

## Environment Variables

Use placeholders only (see `Assignment-09-client/.env.example` and `Assignment-09-server/.env.example`):

- **Client (`Assignment-09-client/.env.local`):**
  `NEXT_PUBLIC_APP_URL`, `NEXT_PUBLIC_API_URL`, `BETTER_AUTH_SECRET`, `BETTER_AUTH_URL`, `MONGODB_URI`, `MONGODB_DB_NAME`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`
- **Server (`Assignment-09-server/.env`):**
  `PORT`, `NODE_ENV`, `MONGODB_URI`, `MONGODB_DB_NAME`, `FRONTEND_URL`, `CORS_ORIGINS`, `BETTER_AUTH_URL`, `JWT_ISSUER`, `JWT_AUDIENCE`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `STRIPE_PRICE_ID`, `PREMIUM_PLAN_AMOUNT`, `PREMIUM_PLAN_CURRENCY`, `IMGBB_API_KEY`, `ADMIN_NAME`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`

---

## API Overview

| Group | Base Path | Highlights |
| :--- | :--- | :--- |
| **Health** | `/api/health` | Service health check |
| **Users** | `/api/users` | `POST /sync`, `GET /me`, `PATCH /me` |
| **Menu** | `/api/menu` | Public `GET /`, `GET /featured`, private `GET /:id` |
| **Upload** | `/api/upload` | `POST /image` (vendor ImgBB upload) |
| **Vendor** | `/api/vendor` | `GET /menu`, `POST /menu`, `PATCH /menu/:id`, `DELETE /menu/:id` |
| **Orders** | `/api/orders` | Customer & vendor order creation, listing, cancel, status updates |
| **Stats** | `/api/stats` | Role-scoped dashboard analytics |
| **Admin** | `/api/admin` | User block/unblock, menu moderation, read-only transactions |
| **Subscriptions** | `/api/subscriptions` | `POST /checkout`, `POST /verify-session`, `POST /cancel` |
| **Webhooks** | `/api/webhooks/stripe` | Signature-verified Stripe event handler |

---

## Testing

```bash
# Backend security, RBAC, concurrency & Stripe tests (14/14 passing)
cd Assignment-09-server && npm test

# Client Better Auth account-linking tests (6/6 passing)
cd Assignment-09-client && npm test

# Client ESLint & production build
cd Assignment-09-client && npm run lint && npm run build
```

---

## Deployment

- **Frontend (`pforpizza`):** Deployed on Vercel at https://pforpizza.vercel.app
- **Backend (`pforpizza-server`):** Deployed on Vercel at https://pforpizza-server.vercel.app (CORS restricted to `https://pforpizza.vercel.app`)

---

## Assignment Requirements

All core functional, security, UI, testing, Git, and deployment requirements are tracked with exact verification evidence in [REQUIREMENTS_CHECKLIST.md](REQUIREMENTS_CHECKLIST.md).

---

## Commit History

| Repository | Actual Commits | Target Minimum | Status |
| :--- | :---: | :---: | :--- |
| `Assignment-09-client` | 42+ | 20+ | Met |
| `Assignment-09-server` | 22+ | 12+ | Met |

---

## Known Limitations

- **Stripe Production Webhook Secret:** `STRIPE_WEBHOOK_SECRET` is not yet set in Vercel `pforpizza-server`, so background recurring renewal/payment-failure/deletion webhooks are not active in production until configured in Stripe Dashboard + Vercel.
- **Email Verification Omitted:** `emailAndPassword` registration does not send verification emails, and `requireLocalEmailVerified: false` is enabled for same-email Google OAuth linking (see Authentication & Authorization above).

---

## Author

**Junayed Hasan** ([@junayedhasan302](https://github.com/junayedhasan302))
