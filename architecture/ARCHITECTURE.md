# WESUMN Architecture

This document describes the public-facing architecture of WESUMN at a level appropriate for a portfolio. Implementation details, proprietary algorithms, and patent-pending components are summarized at a conceptual level only.

## Core shape

WESUMN is a **dual-mode application**: the same React frontend runs as both a Tauri 2 desktop app and a web SaaS. Operators can run it locally against their own infrastructure, or log in to the hosted version at wesummonit.com.

```
┌────────────────────────┐        ┌────────────────────────┐
│   Desktop (Tauri 2)    │        │      Web (Vercel)      │
│   React + Tailwind     │        │   React + Tailwind     │
└───────────┬────────────┘        └───────────┬────────────┘
            │                                 │
            │   runtime-detecting adapter     │
            └────────────────┬────────────────┘
                             │
              ┌──────────────┴──────────────┐
              │                             │
    ┌─────────▼─────────┐         ┌─────────▼─────────┐
    │   Rust commands   │         │    Warren API     │
    │    (Tauri IPC)    │         │   (Hono on Node)  │
    └─────────┬─────────┘         └─────────┬─────────┘
              │                             │
              │                             │
              └──────────────┬──────────────┘
                             │
                  ┌──────────▼──────────┐
                  │  Cognitive Engine   │
                  │  (FastAPI / Python) │
                  └──────────┬──────────┘
                             │
                  ┌──────────▼──────────┐
                  │   Postgres 15       │
                  │   + Drizzle ORM     │
                  └─────────────────────┘
```

## The adapter pattern

The single hardest architectural question for a dual-mode app is: **how do you share a frontend between a native desktop shell and a web app without forking the codebase?**

WESUMN solves this with a runtime-detecting adapter module. At call sites, UI code calls a single function. The adapter detects the runtime and routes the call to either:

- **Tauri `invoke()`** — when running inside the desktop shell, calls the Rust backend over IPC.
- **`fetch()`** — when running in a browser, calls the Hono API over HTTPS.

No `@tauri-apps/*` imports live in the shared `src/` tree. Platform-specific logic is isolated to the adapter and to `src-tauri/`. The payoff: one UI codebase, two production builds, zero drift.

## Services

### Warren API (Hono)

The cloud API. Responsibilities:

- Agent registration, session management, and event ingestion.
- Receipt chain persistence (every agent action gets a signed, hash-chained receipt).
- Compliance export (EU AI Act, Colorado SB-205, HIPAA, education).
- Billing boundary (Stripe webhooks, plan enforcement).
- Auth boundary (Clerk, tenant isolation).

Chose Hono over Fastify or Express because it runs identically on Node and on edge runtimes, and its middleware model kept the auth / tenancy / rate-limit chain easy to trace end-to-end.

### Cognitive Engine (FastAPI)

A single Python service that owns the cognitive work:

- Fingerprint endpoint — returns the current behavioral baseline for an agent.
- Session analysis — cognitive stability, drift scoring, trust computation.
- ABA-style intervention scoring when constraints are engaged.

**Design rule**: exactly one cognitive engine process. Never two. Every piece of cognitive analysis flows through the same service so the outputs are consistent across the platform.

### Desktop backend (Rust / Tauri 2)

For desktop operators, the Rust backend owns:

- A local SQLite store for session data in offline / air-gapped deployments.
- An **IOTA Stronghold vault** for API keys and signing material. Keys never touch disk unencrypted and never hit the cloud API unless the operator explicitly opts in.
- A small number of native commands for system-level operations (file export, notification, secure storage).

### Database

Postgres 15 with Drizzle ORM. Single tenant-aware schema; row-level isolation enforced in the middleware layer, not just at the query layer. Redis is available for background work but isn't on the critical path for any user-facing flow.

## The receipt chain

Every agent action produces an append-only, tamper-evident receipt:

- **SHA-256 hash-chained** — each receipt carries the hash of the previous one, so insertion, deletion, or reordering is detectable.
- **Ed25519 signed** — the receipt is signed with a key the operator controls. Verification works offline with the public key alone.
- **Language-neutral format** — the schema has no brand-specific identifiers. A verifier written in Go, Rust, or JavaScript produces the same result as the reference Python implementation.

The receipt format is published as an open spec in the companion repo, [cognitive-meter](https://github.com/Stray-South/cognitive-meter-public). The platform's compliance exports are derived from the same event stream.

## Event flow (end-to-end)

1. An agent action is initiated from the UI or programmatically via the SDK.
2. The action hits the Warren API (web) or the Tauri IPC layer (desktop).
3. The API records the event, requests cognitive analysis from the engine, and persists the outcome.
4. A receipt is built, hash-chained to the previous receipt for that agent, signed, and stored.
5. A normalized event is emitted on the event stream (12 event types; SSE for web, Tauri `listen` for desktop) so the UI updates live.
6. Downstream compliance exports and SIEM integrations read from the same event store — no parallel pipeline.

## Architectural rules (enforced in code review)

- **One cognitive engine.** Ever. No second service, no parallel fingerprint endpoint.
- **No silent fallbacks.** Every production-facing flow has a deterministic success path, a deterministic failure path, and observable logs.
- **Contracts before code.** Auth, tenancy, billing, notifications, and audit evidence each have an explicit contract before any feature wires into them.
- **Accessibility is a boundary, not a polish pass.** Every new interactive surface passes a 15-item WCAG 2.2 AA + AuDHD-first checklist before it merges.
- **Spec, code, CI, and deploy config all describe the same system.** Drift between them is treated as a bug.

## Things this doc intentionally does not cover

- The proprietary components of the cognitive engine (behavioral fingerprinting algorithm, drift scoring methodology, context-injection technique). These are patent-pending and are documented separately for internal and legal use.
- Exact schema definitions, endpoint shapes, and credential-management internals.
- Any per-customer configuration, tenant identifiers, or deployment secrets.

If you want to understand the thinking behind a specific subsystem, see the concept explainers in [`../docs/`](../docs).
