# Local Project Review — FitTogether

**Reviewed**: 2026-12-22
**Mode**: Local Review Mode (whole-project review; no git repository, no PR)
**Decision**: BLOCK — CRITICAL security findings present

## Summary

The FitTogether codebase is well-structured, type-safe, and well-tested. Type check, ESLint, unit tests (51 passing), and the production build all pass. However, committed secrets in `.env.example` (a real Neon database connection string with credentials, a BETTER_AUTH_SECRET, an HF_TOKEN, and demo account passwords) constitute a CRITICAL security vulnerability that blocks the project from being considered safe.

## Findings

### CRITICAL

**C1 — Committed `.env.example` contains real, working secrets**
- File: `.env.example` (tracked in git; not in `.gitignore`)
- Lines 2–3: `DATABASE_URL` and `TEST_DATABASE_URL` contain a real Neon connection string with username `neondb_owner` and password `npg_dPx1oCkWDq4R` (also present in the local untracked `.env`)
- Line 7: `BETTER_AUTH_SECRET="<REDACTED>"` — a real auth secret
- Line 24: `HF_TOKEN="<HF_TOKEN_REDACTED>"` — a real Hugging Face token
- Lines 12–18: demo account credentials (`CustomerDemo!2026`, `AdminDemo!2026`)
- Impact: anyone with repository access can connect to the production Neon database, forge auth sessions, and access the HF try-on quota. `.env.example` is not gitignored, so these secrets are committed to history.

**Suggested fix:** Remove all real values from `.env.example`, replacing them with placeholders and descriptive comments (e.g., `DATABASE_URL="postgresql://user:password@host:5432/db?sslmode=require"`). Rotate the exposed Neon password, BETTER_AUTH_SECRET, and HF_TOKEN immediately. Add `.env.example` to `.gitignore` or ensure only placeholder values are committed. Ensure `.env` remains gitignored (it already is).

### HIGH

**H1 — Hardcoded dev database credential fallback in `src/lib/prisma.ts:14`**
- `const connectionString = process.env.DATABASE_URL ?? "postgresql://postgres:postgres_dev_password@localhost:5432/fittogether?schema=public";`
- When `DATABASE_URL` is unset, the app silently falls back to a hardcoded dev database with a predictable password (`postgres_dev_password`). In any environment where DATABASE_URL is missing (misconfiguration, new developer, CI), the app connects to this dev DB instead of failing fast.
- Impact: accidental data exposure or writes to an unintended database; predictable credential in source.

**Suggested fix:** Remove the fallback string. Throw a clear error if `DATABASE_URL` is unset, matching the pattern used in `prisma/seed.ts:10–12` (`throw new Error("DATABASE_URL must be set...")`).

### MEDIUM

**M1 — Demo account default passwords in `prisma/seed.ts:212–216`**
- Fallback defaults `"CustomerDemo!2026"` and `"AdminDemo!2026"` are used when `DEMO_CUSTOMER_PASSWORD` / `DEMO_ADMIN_PASSWORD` env vars are unset.
- These are documented in `.env.example` and flagged with "change in any shared environment," but the hardcoded fallbacks mean a seed run without env vars creates predictable admin/customer accounts.
- Impact: predictable demo credentials in any environment where seed runs without explicit passwords.

**Suggested fix:** Remove the fallback passwords and throw if the env vars are missing, or require them explicitly. Keep demo accounts out of any production/staging seed path.

**M2 — Hardcoded seed auth fallback secret in `prisma/seed.ts:20`**
- `secret: process.env.BETTER_AUTH_SECRET ?? "fittogether-seed-secret-change-in-production-32chars"` — a hardcoded fallback used when `BETTER_AUTH_SECRET` is unset.
- Impact: if BETTER_AUTH_SECRET is not set, seed runs with a predictable auth secret, potentially forging sessions in the seeded DB.

**Suggested fix:** Remove the fallback and require `BETTER_AUTH_SECRET` (validate via `getServerEnv()` or throw if missing).

### LOW

**L1 — In-memory fixed-window rate limiter (single-instance limitation)**
- Documented in AGENTS.md as a process-local `Map`; single-instance demo limitation.
- Impact: rate limits reset across serverless instances / restarts; not a bug for the current single-instance deployment but worth noting for horizontal scaling.

**Suggested fix:** Note as a known limitation; consider Redis-backed rate limiting if deploying to multiple instances.

**L2 — `console.log` in `prisma/seed.ts` (line 67, 659–661)**
- Seed script logging is acceptable for a seed tool, but could leak data if run inappropriately.
- Impact: minimal; seed-only.

**Suggested fix:** None required; keep as-is for a seed script.

## Validation Results

| Check | Result |
|---|---|
| Type check (`npm run typecheck`) | Pass |
| Lint (`npm run lint`) | Pass |
| Unit tests (`npm run test:unit`) | Pass (51 tests, 9 files) |
| Production build (`npm run build`) | Pass |

## Files Reviewed (representative sample)

Configuration & lib: `AGENTS.md`, `.env`, `.env.example`, `.gitignore`, `package.json`, `tsconfig.json`, `next.config.ts`, `prisma/schema.prisma`, `prisma.config.ts`, `src/lib/api-response.ts`, `src/lib/auth.ts`, `src/lib/env.ts`, `src/lib/prisma.ts`, `src/lib/session.ts`, `src/lib/rate-limit.ts`, `src/lib/guest-session.ts`, `src/lib/constants.ts`

Services: `src/server/services/outfit.service.ts`, `src/server/services/order.service.ts`, `src/server/services/insights.service.ts`, `src/server/services/fit.service.ts`, `src/server/services/fitvision-tryon.service.ts`, `src/server/services/catalog.service.ts`, `src/server/services/cart.service.ts`, `src/server/services/checkout.service.ts`, `src/server/services/profile.service.ts`, `src/server/services/squad.service.ts`, `src/server/services/fit-learning.service.ts`

Domain: `src/server/domain/fit-engine.ts`, `src/server/domain/outfit-engine.ts`, `src/server/domain/fit-learning.ts`, `src/server/domain/fitvision-engine.ts`, `src/server/domain/outfit-confidence.ts`

API routes: `src/app/api/outfits/route.ts`, `src/app/api/outfits/[id]/route.ts`, `src/app/api/outfits/[id]/share/route.ts`, `src/app/api/shared-outfits/[token]/route.ts`, `src/app/api/orders/route.ts`, `src/app/api/orders/[id]/route.ts`, `src/app/api/order-items/[id]/feedback/route.ts`, `src/app/api/cart/route.ts`, `src/app/api/checkout/route.ts`, `src/app/api/me/route.ts`, `src/app/api/products/route.ts`, `src/app/api/squad/route.ts`, `src/app/api/squad/[code]/route.ts`, `src/app/api/insights/route.ts`, `src/app/api/auth/[...all]/route.ts`, and related routes

Seeds & tests: `prisma/seed.ts`, `tests/unit/*`, `tests/integration/db-flows.test.ts`, `tests/e2e/*.spec.ts`

## Next Steps (required before the project is safe)

1. Rotate the exposed Neon database password, BETTER_AUTH_SECRET, and HF_TOKEN immediately.
2. Strip real values from `.env.example`; replace with placeholders only.
3. Remove the hardcoded DB fallback in `src/lib/prisma.ts` and fail fast if `DATABASE_URL` is unset.
4. Remove hardcoded demo-password and seed-auth-secret fallbacks in `prisma/seed.ts`.
5. Re-run validation (typecheck, lint, tests, build) after changes.

## Decision

**BLOCK** — CRITICAL security finding (committed secrets in `.env.example`) must be fixed before the project can be considered safe. All quality/validation checks pass; the only blocker is the secret exposure.
