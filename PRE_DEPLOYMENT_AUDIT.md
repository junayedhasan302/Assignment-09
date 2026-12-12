# PizzaHub — Comprehensive Pre-Deployment Audit

**Audit Date:** 2026-12-12  
**Workspace:** `C:\Users\Junayed\.gemini\antigravity\scratch\pizzahub`  
**Repositories:** `client/` (10 commits) & `server/` (9 commits)  
> **Note:** P0 & P1 code fixes and ESLint fixes have been completed and verified in [BUG_FIX_REPORT.md](file:///C:/Users/Junayed/.gemini/antigravity/scratch/pizzahub/BUG_FIX_REPORT.md). Live external integrations and deployment remain pending credentials and hosting setup.

---

## 1. Overall Project Status

**Status:** **NOT READY FOR PRODUCTION DEPLOYMENT (Code-complete MVP with identified bugs, lint errors, unverified external integrations, and incomplete Git commit targets)**

- **What works:** Full-stack architecture (`client/` Next.js App Router + `server/` Express.js), Better Auth + JWT integration design, 4 MongoDB collections, role-based dashboards (Customer, Vendor, Admin), Stripe Checkout + Webhook handler, ImgBB server-side upload route, Dark/Light mode, Order Status Timeline, `npm run build` (20 routes compiled), and `npm test` (6/6 mock-based backend tests passing).
- **Why not ready yet:**
  1. `client` ESLint fails (`npm run lint`: **9 errors, 11 warnings**).
  2. Several backend/frontend security & business-logic edge cases need fixing (see Sections 3 & 4).
  3. Live external integrations (MongoDB Atlas, Better Auth + Google OAuth, ImgBB, Stripe Test Mode) have **not** been tested end-to-end.
  4. Git commit counts are below assignment minimums (`client`: 9/20, `server`: 8/12).
  5. Footer contains configurable placeholder contact details.

---

## 2. Requirement-by-Requirement Compliance Table

| Area / Requirement | Status | Evidence & Notes |
| --- | --- | --- |
| Separate `client` & `server` Git repos | **PARTIAL** | Repos initialized; `client` has 9 commits (needs 20+), `server` has 8 commits (needs 12+). |
| `.env.example` & `.gitignore` | **PASS** | Present in both `client/` and `server/`; no secrets committed. |
| 4 Business MongoDB Collections + Indexes | **PASS** | `users`, `menuItems`, `orders`, `transactions` defined in `server/src/config/db.js`. |
| Better Auth (Email/Password + Google OAuth + JWT) | **NOT TESTED** | Wired in `client/lib/auth.js` & `client/app/api/auth/[...all]/route.js`; requires live MongoDB & Google OAuth credentials to test E2E. |
| Express JWT Verification (`jose` + JWKS) | **PARTIAL** | Middleware in `server/src/middleware/auth.js` verified with mock verifier in `tests/api.test.js`; live JWKS fetch from Next.js not yet tested. |
| Role-Based Authorization (`401`/`403`) & Ownership | **PASS** | Verified in `server/tests/api.test.js` (mock DB) across Customer, Vendor, Admin, and Blocked users. |
| Admin Provisioning (No Public Admin Signup) | **PARTIAL** | `POST /api/users/sync` rejects `admin` (tested). `server/scripts/seedAdmin.js` written, not yet executed against live DB. |
| Public Website (Home, Browse Menu, Item Details, 404) | **PARTIAL** | All pages implemented and build cleanly; `GET /api/menu/:id` lacks `approved`-only public guard; Footer has placeholder contact info. |
| Vendor Dashboard & Free Plan 3-Item Limit | **PASS** | Overview, Add Item, My Items, Orders, Subscription implemented; 3-item limit & ownership verified in `tests/api.test.js`. |
| ImgBB Image Upload | **NOT TESTED** | `POST /api/upload/image` implemented in `server/src/routes/upload.js`; requires `IMGBB_API_KEY` for live test; `multer@1.x` has 1.x advisory. |
| Customer Dashboard & Order Management | **PARTIAL** | Duplicate order prevention, own-item block, pending-only cancel/decision verified in `tests/api.test.js`; `POST /api/orders` lacks server-side past-date check. |
| Admin Dashboard (Users, Menu, Read-Only Transactions) | **PASS** | Implemented across `server/src/routes/admin.js` and `client/app/dashboard/admin/*`; transactions strictly read-only. |
| Stripe Checkout & Verified Idempotent Webhooks | **PARTIAL** | Webhook idempotency & cancellation tested via `handleStripeEvent` in `tests/api.test.js`; live Stripe Checkout & signature verification not yet tested. |
| Profile Management | **PARTIAL** | Server `PATCH /api/users/me` blocks role/subscription edits (tested); client `profile/page.jsx` `useState` may not sync if `user` loads asynchronously. |
| Optional Features (Dark/Light Mode + Order Timeline) | **PASS** | `ThemeToggle.jsx` + `.dark` CSS tokens + `OrderTimeline.jsx` + `statusHistory` implemented. |
| Client ESLint & Production Build | **FAIL** | `npm run build` passes (0 errors), but `npm run lint` fails with 9 `react-hooks/set-state-in-effect` errors. |

---

## 3. Critical & Medium Security Findings

1. **[MEDIUM] Public Item Details Exposes Non-Approved Items (`server/src/routes/menu.js`)**
   - `GET /api/menu/:id` fetches any `menuItems` document by `_id` without checking `status === "approved"`. Anyone with an item ID can view `pending`, `rejected`, or `inactive` items and vendor details.
2. **[MEDIUM] Expired Premium Plan Not Checked in Public Queries or UI (`server/src/routes/menu.js`, `client/app/dashboard/vendor/subscription/page.jsx`)**
   - `buildVendorLookupStages()` checks `vendorDoc.subscriptionPlan === "premium"` without verifying `subscriptionExpiresAt > now`.
3. **[MEDIUM] Missing Server-Side Past Delivery Date Validation (`server/src/routes/orders.js`)**
   - `POST /api/orders` validates `YYYY-MM-DD` format, but allows submitting past delivery dates via direct API calls.
4. **[LOW] Multer `LIMIT_FILE_SIZE` Returns `500` Instead of `400` (`server/src/middleware/errorHandler.js`)**
   - Oversized file uploads throw a `MulterError` without `statusCode`, falling through to `500`.
5. **[LOW] `multer@1.4.5-lts.2` Security Advisory (`server/package.json`)**
   - `npm install` flagged `multer@1.x` vulnerabilities; upgrading to `multer@^2.0.0` is recommended.

---

## 4. Missing and Incomplete Features

1. **Client ESLint Errors (`npm run lint`):** 9 `react-hooks/set-state-in-effect` errors across 9 files and 11 `@next/next/no-img-element` warnings.
2. **Profile Form Sync (`client/app/dashboard/profile/page.jsx`):** `useState(user?.name || "")` does not update if `user` changes/loads after initial mount.
3. **Vendor Edit Re-Approval / Rejected Item Guard (`server/src/routes/vendor.js`):** Rejected items can be toggled to `inactive` if `availability: "inactive"` is sent; editing an approved item keeps `status: "approved"`.
4. **Footer Real Details (`client/components/layout/Footer.jsx`):** Placeholder contact info (`support@pizzahub.example.com`, `Contact number configurable`, `Address configurable`).
5. **Git Commit Minimums:** `client/` needs +11 meaningful commits (9 → 20+); `server/` needs +4 meaningful commits (8 → 12+).

---

## 5. Functional Testing Results

| Test Suite / Command | Result | Scope & Limitations |
| --- | --- | --- |
| `npm.cmd test` (`server/`) | **PASS (6/6)** | **Mock-based only** (`createMemoryCollection` + mocked `setJwtVerifier` + direct `handleStripeEvent`). Does **not** test real MongoDB, real Better Auth JWKS, or real Stripe signatures. |
| `npm.cmd run build` (`client/`) | **PASS (20 routes)** | Compiles Next.js 16.5.1 Turbopack production bundle cleanly (ran outside sandbox due to Windows NTFS junction restriction in sandbox). |
| `npm.cmd run lint` (`client/`) | **FAIL (9 errors, 11 warnings)** | Fails on `react-hooks/set-state-in-effect` in 9 files. |
| Real MongoDB / Auth / Google OAuth / ImgBB / Stripe E2E | **NOT TESTED** | Local `.env` / `.env.local` lack live Atlas URI, Google OAuth, ImgBB, and Stripe Test Mode credentials. |

---

## 6. Production Deployment Blockers

1. **Missing Production/Test Credentials:** `MONGODB_URI`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`, `IMGBB_API_KEY`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`, and Stripe commercial pricing/interval settings.
2. **Client ESLint Failure:** Must resolve the 9 `react-hooks/set-state-in-effect` errors so CI/Vercel lint checks pass.
3. **Public `GET /api/menu/:id` Status Check:** Must hide non-approved items from public access.
4. **Hosting & Remotes:** No GitHub remote URLs or hosting providers (Vercel, Render/Railway, MongoDB Atlas) configured yet.
5. **Admin Provisioning & Seed Data:** `seedAdmin.js` has not been run yet, and at least 6 approved menu items are needed in MongoDB for the Home page Featured section.

---

## 7. Prioritized Bug-Fixing Roadmap

1. **P0 (Critical for Build/CI & Security):**
   - Fix `GET /api/menu/:id` to enforce `status === "approved"` for public callers.
   - Fix all 9 ESLint `react-hooks/set-state-in-effect` errors in `client/`.
   - Add server-side `deliveryDate >= today` validation in `POST /api/orders`.
2. **P1 (Business Logic & Reliability):**
   - Enforce `subscriptionExpiresAt` check in `menu.js` lookup and `subscription/page.jsx`.
   - Prevent `rejected` items from toggling to `inactive` in `vendor.js`.
   - Handle `MulterError` (`400`) in `errorHandler.js` and upgrade `multer` to `2.x`.
   - Sync `profile/page.jsx` form state with `user` via `useEffect` / `reset()`.
3. **P2 (Configuration, Live E2E & Submission):**
   - Configure `.env` / `.env.local` with real MongoDB, Google OAuth, ImgBB, and Stripe Test Mode keys.
   - Replace Footer placeholders with user-supplied contact/social details.
   - Run `npm run seed:admin`, seed 6+ approved menu items, and execute full E2E + Stripe webhook tests.
   - Complete remaining meaningful commits (20+ client, 12+ server), push to GitHub, and deploy.
