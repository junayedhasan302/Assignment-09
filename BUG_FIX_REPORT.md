# PizzaHub — P0 & P1 Bug Fix Report

**Date:** 2026-12-12  
**Workspace:** `C:\Users\Junayed\.gemini\antigravity\scratch\pizzahub`  
**Commits:**
- `server/` (`91a142e`): `fix(security): enforce menu item visibility, subscription expiration, order date validation, and multer 2.x`
- `client/` (`9906fb8`): `fix(ui): resolve ESLint effect/image issues, sync profile form state, and pass auth token to item details`

---

## 1. Identified Issues, Root Causes, Files Modified & Fixes Implemented

### P0-1: Public Menu Item Access (`GET /api/menu/:id`)
- **Root Cause:** `GET /api/menu/:id` queried `menuItems` by `_id` without checking `item.status === "approved"`, allowing unauthenticated users or customers to view `pending`, `rejected`, or `inactive` items via direct ID.
- **Files Modified:**
  - `server/src/middleware/auth.js` (added `optionalAuth` middleware)
  - `server/src/routes/menu.js` (applied `optionalAuth` and status check)
  - `client/app/menu/[id]/page.jsx` (passed `token` to `/api/menu/${id}` when logged in)
- **Fix Implemented:** Public callers and customers receive `404` for non-approved items; owning vendors and admins retain access for management previews.

### P0-2: Premium Subscription Expiration Enforcement
- **Root Cause:** `buildVendorLookupStages()` in `menu.js` checked `subscriptionPlan === "premium"` without verifying `subscriptionExpiresAt > now`, and `loadCurrentUser`/`/users/sync` did not automatically downgrade expired Premium accounts.
- **Files Modified:**
  - `server/src/utils/subscription.js` (added `getEffectiveSubscriptionPlan`)
  - `server/src/middleware/auth.js` (`loadCurrentUser` auto-downgrades expired Premium users in DB)
  - `server/src/routes/users.js` (`/sync` auto-downgrades expired Premium users)
  - `server/src/routes/menu.js` (`buildVendorLookupStages()` checks `subscriptionExpiresAt > now`)
  - `client/app/dashboard/vendor/subscription/page.jsx` (relies on server-normalized `subscriptionPlan`)
- **Fix Implemented:** Expired Premium vendors are automatically downgraded to `free`, lose featured placement, and are restricted to the Free plan 3-item limit.

### P1-1: Past & Invalid Order Delivery Dates
- **Root Cause:** `POST /api/orders` validated `YYYY-MM-DD` format with regex only, allowing past dates or invalid calendar dates (e.g. `2026-02-30`) via direct API requests.
- **Files Modified:** `server/src/routes/orders.js`
- **Fix Implemented:** Added server-side calendar date validation and `deliveryDate < today` rejection returning HTTP `400`.

### P1-2: Rejected Menu Item State Transitions
- **Root Cause:** `PATCH /api/vendor/menu/:id` did not block `availability: "inactive"` when `item.status === "rejected"`.
- **Files Modified:** `server/src/routes/vendor.js`
- **Fix Implemented:** Rejected items return HTTP `400` if a vendor attempts to toggle availability to `inactive` or `active`.

### P1-3: Multer File Size Error Handling & Upgrade to 2.x
- **Root Cause:** `multer@1.x` had 1.x advisories, and `MulterError` (`LIMIT_FILE_SIZE`) lacked `statusCode`, causing `errorHandler.js` to return `500` instead of `400`.
- **Files Modified:**
  - `server/package.json` & `server/package-lock.json` (upgraded `multer` to `^2.0.0`)
  - `server/src/middleware/errorHandler.js`
- **Fix Implemented:** Upgraded `multer` to `2.x` and mapped `MulterError` (`LIMIT_FILE_SIZE` and validation errors) to HTTP `400`.

### P1-4: Profile Form Synchronization
- **Root Cause:** `ProfileSettingsPage` initialized `useState(user?.name || "")` once on mount without syncing if `user` loaded or refreshed later.
- **Files Modified:** `client/app/dashboard/profile/page.jsx`
- **Fix Implemented:** Extracted `ProfileForm` keyed by `${user?._id}-${user?.updatedAt}` so form inputs initialize cleanly whenever `user` loads or updates, without `useEffect` loops.

### Phase 3: Frontend Code Quality (ESLint & Images)
- **Root Cause:** 9 `react-hooks/set-state-in-effect` errors and 11 `@next/next/no-img-element` warnings across client pages/components.
- **Files Modified:** `ThemeToggle.jsx`, `Navbar.jsx`, `AppProviders.jsx`, `DashboardShell.jsx`, `MenuCard.jsx`, `app/page.jsx`, `app/menu/page.jsx`, `app/menu/[id]/page.jsx`, `app/dashboard/admin/menu/page.jsx`, `app/dashboard/admin/users/page.jsx`, `app/dashboard/customer/page.jsx`, `app/dashboard/vendor/add-item/page.jsx`, `app/dashboard/vendor/my-items/page.jsx`, `app/dashboard/vendor/orders/page.jsx`.
- **Fix Implemented:** Replaced `setMounted` effect with `useSyncExternalStore` in `ThemeToggle.jsx`, moved menu closing to link `onClick` handlers in `Navbar.jsx`, deferred async effect triggers cleanly in data-fetching pages and `AppProviders.jsx`, and upgraded `<img>` tags to `next/image` `<Image>`.

---

## 2. Tests Added & Regression Results

- **Added in `server/tests/api.test.js` (5 new tests, 11 total):**
  1. Direct access to non-approved items (`404` for public/customer/other vendor; `200` for owner/admin).
  2. Expired Premium auto-downgrade and Free 3-item limit enforcement.
  3. Past and invalid calendar delivery date rejection (`400`).
  4. Rejected menu item availability toggle prevention (`400`).
  5. Multer oversized file upload returning HTTP `400`.
- **Backend (`npm.cmd test` in `server/`):** **11/11 PASS** *(mock-based: in-memory MongoDB mock + mocked JWT verifier)*.
- **Frontend ESLint (`npm.cmd run lint` in `client/`):** **PASS (0 errors, 1 React Compiler `watch()` warning in `sign-up/page.jsx`)**.
- **Frontend Production Build (`npm.cmd run build` in `client/`):** **PASS (20 routes compiled)**.

---

## 3. Remaining Known Issues / Non-Code Blockers
1. **Live External Integrations Not Yet Tested:** MongoDB Atlas, Better Auth + Google OAuth, ImgBB live upload, and Stripe Test Mode Checkout/Webhooks require live credentials in `.env` / `.env.local`.
2. **Git Commit Minimums:** `client/` currently has **10 commits** (target: 20+) and `server/` has **9 commits** (target: 12+).
3. **Footer Contact Placeholders:** `client/components/layout/Footer.jsx` awaits real contact/social details from the user.
4. **Official PDF (`Assignment 9 — Category 009`):** Not attached in the workspace/conversation; compliance remains evaluated against the master instruction.
