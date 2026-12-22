# FitTogether — Smart Outfit Builder & Size-Confidence Storefront

A Myntra-inspired 24-hour hackathon storefront that solves two connected shopping problems without any AI dependencies:

1. **Combining individual items into a complete outfit within budget** via the deterministic **Lock & Remix** outfit builder.
2. **Choosing the right size with clarity** via a rule-based, product-specific **Size & Fit Advisor** backed by garment measurements and honest prototype confidence scores.

---

## Implemented Features

- **Module A — Interactive Catalog & Filters (`/catalog`, `/products/[slug]`)**: Real server-side PostgreSQL filtering (category, occasion, min/max price in integer paise, in-stock size, search query), sorting, pagination, URL-synced state, debounced search with `AbortController`, active filter chips, mobile filter drawer, size charts, and explicit size selection.
- **Module B — Outfit Builder, Saved Looks & Sharing (`/builder`, `/lookbook`, `/looks/[shareToken]`)**: Three required slots (`TOP`, `BOTTOM`, `THIRD` as `FOOTWEAR` or `ACCESSORY`), Lock & Remix deterministic combination engine, conflict/no-match diagnostics, sessionStorage draft persistence rehydrated from server prices, PostgreSQL persistence, idempotent bookmarking, public read-only sharing with safe projections, and revocable share tokens.
- **Module C — Rule-Based Size & Fit Advisor**: Measurement-based method (garment measurements + ease + stretch penalty, capped at 85% confidence) and height/weight-only synthetic reference method (capped at 55% confidence). Handles out-of-stock preservation, adjacent-size ambiguity, out-of-range detection, explicit UK shoe sizes (never inferred from weight), and one-size accessories (no fabricated percentages).
- **Module D — Persistent Cart, Mock Checkout, Fit Feedback & Store Insights (`/cart`, `/checkout`, `/orders`, `/orders/[id]`, `/insights`)**: PostgreSQL cart with atomic 3-piece outfit add, transactional mock checkout with conditional atomic stock decrement and DB-backed idempotency keys, immutable order-item snapshots, simulated post-delivery fit feedback (upsert per order item), and admin-only Store Insights dashboard with demo/live separation toggle.
- **Module E — Squad Room, Talk to Squad Room & Squad Group Stylist (`/squad`, `/squad/[code]`)**: Live multi-member outfit coordination room with QR/code invites, rule-based Group Harmony Score (0–100), and strict per-member size privacy. Includes **Talk to Squad Room** (host-only, rate-limited multilingual voice/text command bar using Web Speech API and `POST /api/squad/[code]/command` with Zod-validated LLM intent parsing that sends only member names, roles, and slots) and **Squad Group Stylist** (deterministic coordination chat panel supporting clarifying questions, 2–3 scored look proposals, 1-swap clash fixes, per-member opt-in/opt-out consent, and stale-state fallback when live sync is paused).

---

## Screenshots

| Page | Preview |
|------|---------|
| Catalog & Filters | ![Catalog](docs/screenshots/catalog-live.png) |
| Outfit Builder | ![Builder](docs/screenshots/builder-live.png) |
| Size & Fit Advisor | ![Fit Advisor](docs/screenshots/fit-advisor-live.png) |
| Cart & Checkout | ![Cart & Checkout](docs/screenshots/cart-checkout-live.png) |
| Store Insights | ![Insights](docs/screenshots/insights-live.png) |
| Shared Look | ![Shared Look](docs/screenshots/shared-look-live.png) |
| Squad Room & Group Stylist | ![Squad Room and Group Stylist](docs/screenshots/squad-room-stylist.png) |

---

## Tech Stack

- **Framework**: Next.js 16 (App Router, Node.js runtime handlers) + TypeScript (strict)
- **Styling & UI**: Tailwind CSS 4, customized Radix/shadcn-style primitives, Lucide icons
- **State & Forms**: TanStack Query v5, Zod v4
- **Database & Auth**: PostgreSQL 16 + Prisma 7.10.1 (`@prisma/adapter-pg`), Better Auth 1.7.31 (email/password, cookie sessions, server-assigned `CUSTOMER` / `ADMIN` roles)
- **Testing**: Vitest 5 (unit + DB integration), Playwright 1.66 (desktop + 360px mobile journeys)

---

## Local Setup

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Configure environment**
   ```bash
   cp .env.example .env
   ```
   Set `DATABASE_URL`, `TEST_DATABASE_URL`, `BETTER_AUTH_SECRET` (at least 32 random chars), and optional demo account env vars. To enable **Talk to Squad Room**, also set `LLM_API_KEY` (plus optional `LLM_BASE_URL` and `LLM_MODEL` for OpenAI-compatible providers).

3. **Start PostgreSQL** (via Docker Compose or your own managed/local PostgreSQL instance)
   ```bash
   npm run db:up
   ```
   If using your own PostgreSQL instance instead of Docker, create two databases (`fittogether` and `fittogether_test`) and point `DATABASE_URL` / `TEST_DATABASE_URL` to them.

4. **Apply committed migrations & seed demo data**
   ```bash
   npx prisma migrate deploy
   npm run db:seed
   ```
   The seed script is repeatable and non-destructive: it will not overwrite live inventory or delete user-created outfits, orders, or feedback.

5. **Run the development server**
   ```bash
   npm run dev
   ```
   Open `http://localhost:3000`.

---

## Demo Accounts

Demo accounts are created by `npm run db:seed` using environment variables (never hardcoded as production secrets):

| Role | Env Email Var | Env Password Var | Default Local Example |
|---|---|---|---|
| Customer | `DEMO_CUSTOMER_EMAIL` | `DEMO_CUSTOMER_PASSWORD` | `customer@fittogether.demo` / `CustomerDemo!2026` |
| Admin | `DEMO_ADMIN_EMAIL` | `DEMO_ADMIN_PASSWORD` | `admin@fittogether.demo` / `AdminDemo!2026` |

Change these in `.env` before sharing or deploying any environment. Roles are assigned strictly server-side (`input: false` on Better Auth `role` field).

---

## Verification Commands

```bash
npm run typecheck         # prisma generate && tsc --noEmit
npm run lint              # eslint
npm run test:unit         # pure fit engine & outfit engine domain tests
npm run test:integration  # DB constraint/flow tests (uses TEST_DATABASE_URL)
npm run build             # production build
npm run test:e2e          # Playwright desktop + 360px mobile journeys
```

---

## Known Limitations

- **Prototype fit model**: Ease values, reference height/weight profiles, and confidence coefficients are synthetic demonstration assumptions — not calibrated probabilities of fit.
- **Mock commerce**: Checkout collects no card details, charges free shipping, and simulates immediate post-delivery feedback without shipping carriers.
- **Process-local rate limiting**: `src/lib/rate-limit.ts` uses an in-memory map suitable for single-instance demos; swap for Redis/Upstash in multi-instance production.
- **Optional LLM intent parser**: **Talk to Squad Room** uses `LLM_API_KEY` only to parse voice/text commands into structured JSON (never receiving sizes or personal data), while **Squad Group Stylist**, **Fit Advisor**, and **Harmony Score** remain purely rule-based.

---

## Documentation

- [Product Specification](docs/spec.md)
- [API Contracts](docs/api.md)
- [Architecture & Engineering Decisions](docs/decisions.md)
- [3-Minute Demo Script](docs/demo.md)
