# PizzaHub — Database Design (MongoDB)

> **Audit Note:** All 4 collections and indexes are implemented in `server/src/config/db.js`. Live MongoDB connection and `seedAdmin.js` execution are pending live `MONGODB_URI` configuration.

Better Auth manages its own authentication collections (`user`, `session`, `account`, `verification`, `jwks`).  
The application uses **exactly four business collections**:

---

## 1. `users`
Stores business profile, role, block status, and subscription state.

| Field | Type | Notes |
| --- | --- | --- |
| `_id` | `ObjectId` | Primary key |
| `authUserId` | `String` | Links to Better Auth user ID (unique, indexed) |
| `name` | `String` | Required |
| `email` | `String` | Required, unique, lowercase (indexed) |
| `image` | `String` | Optional profile image URL |
| `role` | `String` | Enum: `'customer' \| 'vendor' \| 'admin'` (default `'customer'`) |
| `isBlocked` | `Boolean` | Default `false` |
| `businessName` | `String` | Vendor only (optional on signup, editable in profile) |
| `subscriptionPlan` | `String` | Enum: `'free' \| 'premium'` (default `'free'`) |
| `subscriptionExpiresAt` | `Date \| null` | Null for free or non-expiring; set on Stripe activation |
| `createdAt` | `Date` | Timestamp |
| `updatedAt` | `Date` | Timestamp |

**Indexes:** `{ email: 1 }` (unique), `{ authUserId: 1 }` (unique), `{ role: 1 }`.

---

## 2. `menuItems`
Stores pizza and menu items submitted by vendors.

| Field | Type | Notes |
| --- | --- | --- |
| `_id` | `ObjectId` | Primary key |
| `vendorId` | `ObjectId` | References `users._id` (indexed) |
| `itemName` | `String` | Required (text/regex searchable) |
| `category` | `String` | One of the 6 PizzaHub categories (indexed) |
| `description` | `String` | Required |
| `price` | `Number` | Positive number (indexed for sorting) |
| `location` | `String` | Required (indexed for filtering) |
| `images` | `Array<String>` | Non-empty array of ImgBB URLs |
| `status` | `String` | Enum: `'pending' \| 'approved' \| 'rejected' \| 'inactive'` (default `'pending'`) |
| `createdAt` | `Date` | Timestamp |
| `updatedAt` | `Date` | Timestamp |

**Indexes:** `{ vendorId: 1, status: 1 }`, `{ status: 1, category: 1, location: 1 }`, `{ price: 1 }`.

---

## 3. `orders`
Stores customer pizza orders and embedded status timeline.

| Field | Type | Notes |
| --- | --- | --- |
| `_id` | `ObjectId` | Primary key |
| `itemId` | `ObjectId` | References `menuItems._id` |
| `vendorId` | `ObjectId` | References `users._id` (derived from item) |
| `customerId` | `ObjectId` | References `users._id` (derived from JWT) |
| `deliveryDate` | `String` | ISO date `YYYY-MM-DD` |
| `deliveryAddress` | `String` | Required |
| `message` | `String` | Optional special instructions |
| `status` | `String` | Enum: `'pending' \| 'accepted' \| 'rejected' \| 'cancelled'` (default `'pending'`) |
| `statusHistory` | `Array<Object>` | Optional feature: `[{ status, timestamp, actorRole, note }]` |
| `createdAt` | `Date` | Timestamp |
| `updatedAt` | `Date` | Timestamp |

**Indexes:** `{ customerId: 1, createdAt: -1 }`, `{ vendorId: 1, status: 1 }`, `{ customerId: 1, itemId: 1, deliveryDate: 1, status: 1 }`.

---

## 4. `transactions`
Stores Stripe subscription payment records (read-only for Admin).

| Field | Type | Notes |
| --- | --- | --- |
| `_id` | `ObjectId` | Primary key |
| `vendorId` | `ObjectId` | References `users._id` (indexed) |
| `plan` | `String` | `'premium'` |
| `amount` | `Number` | Amount in major currency unit (e.g. `19.99`) |
| `currency` | `String` | e.g. `'usd'` |
| `stripeSessionId` | `String` | Unique index for webhook idempotency |
| `stripeSubscriptionId` | `String \| null` | Stripe subscription ID if recurring |
| `status` | `String` | `'paid' \| 'failed' \| 'cancelled' \| 'pending'` |
| `createdAt` | `Date` | Timestamp |

**Indexes:** `{ stripeSessionId: 1 }` (unique), `{ vendorId: 1, createdAt: -1 }`.
