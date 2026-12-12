# PizzaHub — API Documentation (Express REST API)

Base URL: `http://localhost:5000/api`  
All protected endpoints require `Authorization: Bearer <JWT>` issued by Better Auth and verified via `jose` against Better Auth JWKS.

## Middleware Pipeline
1. `verifyJwt`: Verifies Bearer token signature, issuer, audience, and expiration -> attaches `req.auth`. Returns `401` if missing/invalid/expired.
2. `loadCurrentUser`: Looks up user in MongoDB `users` by `authUserId` or `email`, checks `isBlocked` -> attaches `req.user`. Returns `403` if blocked.
3. `requireRole(...roles)`: Verifies `req.user.role` is in allowed roles. Returns `403` otherwise.

---

## 1. Health & Auth Sync
- `GET /api/health` — Public health check.
- `POST /api/users/sync` — Protected (`verifyJwt`). Ensures a Better Auth user has a corresponding `users` document (assigns `customer` or `vendor` only on creation; never `admin`; never overwrites `role` or `subscriptionPlan` on existing users).

## 2. Users & Profile
- `GET /api/users/me` — Protected. Returns current user's business profile.
- `PATCH /api/users/me` — Protected. Updates `name`, `image`, `businessName` (vendors). Rejects/ignores `role`, `isBlocked`, `subscriptionPlan`, `subscriptionExpiresAt`.
- `GET /api/admin/users` — Admin only. Query: `search`, `role`, `page`, `limit`.
- `PATCH /api/admin/users/:id/block` — Admin only. Toggle `isBlocked` (cannot block self).

## 3. Menu Items
- `GET /api/menu` — Public. Returns only `status: 'approved'` items (boosts Premium vendor items). Query: `search`, `category`, `location`, `sort` (`price_asc` | `price_desc` | `newest`), `page`, `limit`.
- `GET /api/menu/featured` — Public. Returns at least 6 approved items (prioritizing Premium vendors).
- `GET /api/menu/:id` — Public item details endpoint. Validates `ObjectId` (`400` on invalid, `404` if missing). *(Audit note: currently returns non-approved items too; P0 fix will restrict public access to `status: 'approved'`.)*
- `GET /api/vendor/menu` — Vendor only. Lists vendor's own items across all statuses.
- `POST /api/vendor/menu` — Vendor only. Validates fields, enforces Free plan limit (max 3 active/approved/pending items), creates item with `status: 'pending'`.
- `PATCH /api/vendor/menu/:id` — Vendor only (owner). Updates item fields or toggles `inactive`/`pending` availability.
- `DELETE /api/vendor/menu/:id` — Vendor only (owner). Deletes vendor's own item.
- `GET /api/admin/menu` — Admin only. Lists all items with `search`, `status`, `category`, `page`, `limit`.
- `PATCH /api/admin/menu/:id/status` — Admin only. Updates status (`approved` | `rejected` | `inactive` | `pending`).
- `DELETE /api/admin/menu/:id` — Admin only. Deletes inappropriate item.

## 4. Orders
- `POST /api/orders` — Customer only. Validates `itemId`, `deliveryDate`, `deliveryAddress`, `message`. Prevents ordering own item and duplicate active orders (`pending`/`accepted` for same `customerId` + `itemId` + `deliveryDate`). Creates order with `status: 'pending'` and initial `statusHistory`.
- `GET /api/orders/customer` — Customer only. Lists customer's own orders with item & vendor info.
- `PATCH /api/orders/:id/cancel` — Customer only (owner). Cancels only `pending` orders.
- `GET /api/orders/vendor` — Vendor only. Lists orders for vendor's items.
- `PATCH /api/orders/:id/decision` — Vendor only (owner). Accepts or rejects only `pending` orders (`accepted` | `rejected`).

## 5. Subscriptions & Stripe
- `POST /api/subscriptions/checkout` — Vendor only. Creates Stripe Checkout Session for the authenticated vendor.
- `POST /api/webhooks/stripe` — Public (Stripe signature verified via `express.raw`). Handles `checkout.session.completed`, `invoice.payment_failed`, `customer.subscription.deleted`. Idempotent via `transactions.stripeSessionId`.
- `GET /api/admin/transactions` — Admin only. Read-only list of transactions with vendor info.

## 6. Dashboard Statistics
- `GET /api/stats/vendor` — Vendor only.
- `GET /api/stats/customer` — Customer only.
- `GET /api/stats/admin` — Admin only.

## 7. Image Upload
- `POST /api/upload/image` — Protected (Vendor/Customer/Admin). Validates image MIME/size and uploads to ImgBB using server-side `IMGBB_API_KEY`.
