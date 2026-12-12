# PizzaHub — Project Audit

**Date:** 2026-12-12  
**Project Location:** `C:\Users\Junayed\.gemini\antigravity\scratch\pizzahub`  
**Source of Truth:** Master Instruction (Assignment 9 — Category 009 specification)  
> **Note:** The 14-page `Assignment 9 — Category 009` PDF was not attached in the workspace or conversation uploads; this audit and the accompanying checklist are derived strictly from the full specification provided in the master instruction. See [PRE_DEPLOYMENT_AUDIT.md](file:///C:/Users/Junayed/.gemini/antigravity/scratch/pizzahub/PRE_DEPLOYMENT_AUDIT.md) for the full pre-deployment findings.

---

## 1. Existing Repository & Environment Audit

| Area | Current State | Findings |
| --- | --- | --- |
| **Workspace** | Implemented (Pre-Deployment Audit) | `pizzahub/client` (9 commits) and `pizzahub/server` (8 commits) initialized as separate Git repositories. |
| **Node.js & npm** | `node v24.18.0`, `npm 11.16.0`, `git 2.51.0` | `npm.ps1` is restricted by Windows execution policy; use `npm.cmd` and `npx.cmd` in PowerShell, or `npm` in Git Bash. |
| **Frontend (`client/`)** | Implemented; `build` passes, `lint` has 9 errors | Next.js 16.5.1 App Router, JS, Tailwind v4, Better Auth, ShadCN-style UI. `npm run lint` reports 9 `react-hooks/set-state-in-effect` errors. |
| **Backend (`server/`)** | Implemented; 6/6 mock tests pass | Express.js, MongoDB Native Driver, `jose`, `stripe`, `zod`, `multer@1.x` (upgrade to `2.x` recommended). |
| **Database** | Schema & indexes implemented; not live-tested | 4 business collections (`users`, `menuItems`, `orders`, `transactions`) + Better Auth collections. |
| **Environment Variables** | `.env.example` & local `.env` templates created | Live credentials (MongoDB Atlas URI, Google OAuth, Stripe, ImgBB, Admin seed) still required for E2E & deployment. |

---

## 2. Architectural Decisions

### 2.1 Decoupled Client & Server Repositories
- `client/` and `server/` are initialized as separate Git repositories to satisfy the assignment requirement of separate GitHub repositories with at least 20 meaningful client commits and 12 meaningful server commits.

### 2.2 Authentication & Express JWT Integration
- **Better Auth** runs in Next.js App Router (`/api/auth/[...all]`) with the **MongoDB Adapter** and **JWT plugin** (`better-auth/plugins`).
- Next.js handles Email/Password and Google OAuth sign-in on the same origin as the frontend, avoiding third-party cookie issues in production.
- For every protected Express API call, the frontend obtains a signed JWT from Better Auth (`/api/auth/token`) and sends it in the `Authorization: Bearer <token>` header.
- The Express backend verifies the JWT signature, issuer, audience, and expiration using `jose` (`createRemoteJWKSet` pointing to Better Auth's `/api/auth/jwks` endpoint), then loads the authoritative user record from the MongoDB `users` collection to enforce `role`, `isBlocked`, and `subscriptionPlan`.

### 2.3 Security Boundaries
- Public registration only allows `customer` or `vendor` roles; `admin` accounts are provisioned via a secure server-side seed script (`server/scripts/seedAdmin.js`).
- Users cannot modify their own `role`, `isBlocked`, `subscriptionPlan`, or `subscriptionExpiresAt`.
- Vendor Premium subscriptions are activated **only** via verified Stripe webhook events (`stripe.webhooks.constructEvent`) with idempotency checks against `transactions`.
- Image uploads go through ImgBB API; file type/size validation is enforced before upload.

### 2.4 Optional Features Selected
1. **Dark / Light Mode:** Theme toggle in Navbar using `next-themes` and Tailwind CSS variables.
2. **Order Status Timeline:** Embedded `statusHistory` array inside each `orders` document recording `{ status, timestamp, actorRole, note }` without creating extra collections.

---

## 3. Items Requiring User Input Later
Before configuring live external integrations, we will ask for:
1. **MongoDB Connection URI** (local or Atlas).
2. **Google OAuth Credentials** (`GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`).
3. **Stripe Test Mode Keys & Commercial Settings** (`STRIPE_SECRET_KEY`, `STRIPE_PUBLISHABLE_KEY`, `STRIPE_WEBHOOK_SECRET`, subscription price & billing interval).
4. **ImgBB API Key** (`IMGBB_API_KEY`).
5. **Footer Contact & Social Links** (real details to display in Footer).
6. **Admin Provisioning Credentials** (email/password for the seeded admin account).
7. **Hosting Providers** for Client and Server deployment.
