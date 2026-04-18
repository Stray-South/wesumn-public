# Stack Decisions

A short record of what WESUMN is built on and why. This is the "why these choices" companion to the high-level architecture doc.

## Frontend — React 19, TypeScript, Vite 7, Tailwind 4

React 19 because the concurrent features and the `use` hook simplified the async boundaries between the adapter layer and UI components. Vite 7 because Tauri builds are sensitive to dev-server behavior and Vite's HMR is the least painful path. Tailwind 4 for design-system velocity — the token system in v4 matches how we think about the color / motion / spacing contracts for the AuDHD-first defaults.

TypeScript is non-negotiable: the dual-mode app has enough platform branching that we want the compiler refusing to build if an adapter contract drifts.

## Desktop — Tauri 2, Rust, SQLite, IOTA Stronghold

Tauri 2 over Electron for three reasons:

1. **Binary size and memory footprint.** Operators run this alongside their AI tooling; we can't ship a 200 MB shell for a dashboard.
2. **Rust backend.** The secure-storage, file-export, and native-command surface needs a language where memory safety and auth boundaries are enforced by the compiler.
3. **Stronghold.** IOTA Stronghold is a hardened secret vault designed for exactly this use case — API keys and signing material that must never touch disk unencrypted. Integrating it with Tauri is idiomatic; with Electron it would have been bespoke.

SQLite locally for offline and air-gapped deployments. The cloud persistence story is Postgres; SQLite is strictly for the desktop-only experience.

## Backend API — Hono

Hono over Fastify or Express because:

- It runs identically on Node and on edge runtimes, which keeps the deploy story flexible.
- Its middleware model is narrow and readable. Auth → tenancy → rate limit → handler. Every load-bearing contract is a single composable middleware.
- Small surface area. We want the API to look boring to a reviewer; Hono doesn't hide anything we'd need to audit.

Drizzle ORM over Prisma because Drizzle's query shape stays close to SQL. For a product where compliance exports and audit traces need to be traceable to specific rows, hiding the query plan behind a client-side abstraction is a liability.

## Cognitive engine — FastAPI, Python 3.11

Python for the cognitive work because the library ecosystem (scientific stack, statistical tooling, embedding libraries) is still Python-first and because the team-member-who-writes-this-layer thinks in Python. FastAPI over Flask for the built-in pydantic contracts and OpenAPI generation — those drive the adapter-layer type definitions on the frontend.

Hard rule: **one cognitive engine process.** Not one per feature. Not one for fingerprinting plus one for drift. Every piece of cognitive analysis is a route on the same service so the outputs stay internally consistent.

## Database — Postgres 15

Postgres because:

- The compliance story needs real constraints, real transactions, and real referential integrity. Any NoSQL option would have required reimplementing those in application code.
- Partial indexes, GIN indexes, and JSONB are the right shape for the event / receipt / fingerprint data.
- Drizzle's Postgres dialect is the most mature.

Redis is available for background work (session timeouts, rate-limit counters, queue dispatch) but is not on the critical path for any user-facing flow. If Redis is down, features that depend on it degrade; the core product keeps working.

## Auth — Clerk

Clerk because:

- Tenant isolation, org membership, SSO, and MFA are all off-the-shelf.
- The webhook + JWT story is clean enough that the middleware contract on the API side is short.
- A fresh Clerk instance for this product — not shared with any other project — so the tenant model stays clean and the blast radius of any credential compromise is bounded.

## Billing — Stripe

Stripe for the usual reasons, plus:

- Revenue-recognition-adjacent reporting matters for the compliance export story downstream.
- The plan structure (Free / Pro / Growth / Enterprise) maps cleanly onto Stripe products and metered billing for agents, sessions, and compliance exports.
- Fresh Stripe account for this product for the same blast-radius reason as Clerk.

## Infra — Render + Vercel

**Render** for the API and the cognitive engine because it handles Python + Node services with predictable Postgres provisioning, and private service networking is available without reaching for a separate VPC.

**Vercel** for the web build and the marketing site because deploys are one-click from `main` and the preview-environment story is excellent for design review.

Desktop binaries are produced via `pnpm tauri build` and distributed directly. No App Store sync in the near-term roadmap — the operator audience is comfortable with direct installers.

## What we deliberately don't use

- **Next.js** — the dual-mode app doesn't benefit from SSR, and Next's routing conventions conflict with the adapter pattern.
- **Prisma** — hidden query plans and compliance exports don't mix.
- **Electron** — size, memory, and secret storage story.
- **Fastify** — fine choice generally, but we wanted edge-portability.
