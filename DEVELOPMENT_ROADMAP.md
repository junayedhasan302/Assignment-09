# PizzaHub — Development Roadmap

## Phase 1 — Audit and Planning (Current)
- Initialize separate `client/` and `server/` Git repositories.
- Produce `PROJECT_AUDIT.md`, `REQUIREMENTS_CHECKLIST.md`, `DEVELOPMENT_ROADMAP.md`, `DATABASE_DESIGN.md`, and `API_DOCUMENTATION.md`.

## Phase 2 — Project Foundation
- Scaffold Next.js App Router (`client/`, JavaScript, Tailwind CSS, ShadCN UI).
- Scaffold Express.js (`server/`, MongoDB Native Driver, CORS, Helmet, `jose`).
- Configure `.env.example` and `.gitignore` in both repositories.
- Implement MongoDB connection, collection indexes, and JWT verification middleware.

## Phase 3 — UI Foundation
- Configure PizzaHub design tokens (warm red, orange, cream, dark mode variables).
- Build reusable Navbar (auth-aware + profile dropdown + theme toggle), Footer, and Dashboard Sidebar layout.
- Build custom 404 page and toast notification provider (Sonner).

## Phase 4 — Authentication
- Configure Better Auth in Next.js (`/api/auth/[...all]`) with MongoDB adapter, Email/Password, Google OAuth, and JWT plugin.
- Build Sign Up and Sign In pages with Zod + React Hook Form validation.
- Implement role-based redirects, session persistence, and `server/scripts/seedAdmin.js`.

## Phase 5 — Public Features
- Build Home Page (Hero, Featured Menu Items, 6 Categories, Why Choose PizzaHub, How PizzaHub Works, Framer Motion).
- Build Browse Menu (`/menu`) with API-driven search, category/location filters, price sorting, and pagination.
- Build Item Details (`/menu/[id]`) with image gallery, vendor info, and order access rules.

## Phase 6 — Vendor Features
- Build Vendor Dashboard (Overview, Add Menu Item with ImgBB upload, My Menu Items, Customer Orders, Subscription).
- Enforce Free (3 active items) vs Premium (unlimited) limits on Express backend.

## Phase 7 — Customer Features
- Build Customer Dashboard (Overview, My Orders, Order cancellation).
- Implement Order creation with duplicate-active-order prevention and own-item protection.

## Phase 8 — Admin Features
- Build Admin Dashboard (Overview, Manage Users, Manage Menu Items, Read-only Transactions).

## Phase 9 — Stripe Payment
- Implement Stripe Checkout Session creation, Success/Cancel pages, and verified idempotent Webhook handler.

## Phase 10 — Optional Features
- Finalize Dark/Light Mode across all pages and dashboards.
- Implement Order Status Timeline (`statusHistory`) in Customer & Vendor order views.

## Phase 11 — Testing and Security (P0/P1 Fixes Complete)
- P0 & P1 security/business-logic fixes and all ESLint fixes completed (see [BUG_FIX_REPORT.md](file:///C:/Users/Junayed/.gemini/antigravity/scratch/pizzahub/BUG_FIX_REPORT.md)).
- Mock-based backend test suite (`server/tests/api.test.js`, **11/11 passing**), `client` ESLint (**0 errors**), and Next.js production build (**20 routes passing**) verified.

## Phase 12 — Deployment and Submission
- Configure live MongoDB, Google OAuth, ImgBB, and Stripe Test Mode credentials, and run live E2E tests.
- Complete remaining meaningful commits (20+ client, 12+ server), push to GitHub, deploy Client and Server, verify live URLs, and finalize submission details.
