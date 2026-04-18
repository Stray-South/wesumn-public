# WESUMN

**A desktop + web SaaS platform for cognitive AI agent monitoring and governance.**

Live at [wesummonit.com](https://wesummonit.com).

This repository is a **public-facing portfolio mirror**: architecture notes, design rationale, and compliance posture. The source code for WESUMN is proprietary and lives in a private repository owned by Southern Reach Group LLC.

---

## What WESUMN does

You bring your own API keys — Claude, GPT, Gemini, anything. You build agents and run them. WESUMN watches every agent's cognitive health in real time and gives operators the visibility, controls, and audit trail they need to run AI agents responsibly.

- **Behavioral fingerprinting** — every agent gets a captured baseline of how it reasons. Drift from baseline is measured, scored, and surfaced as an alert.
- **Signed receipt chain** — every agent action produces a SHA-256 hash-chained receipt, signed with Ed25519. Tamper-evident export for audits and disputes.
- **Regulatory compliance** — rule engines and exports for the EU AI Act, Colorado SB-205, HIPAA, and education-sector compliance. The same events the UI reads produce the compliance artifacts.
- **Ops Center** — kill switches, band orchestration, session tracking, and a live fleet health grid.
- **Reports** — portfolio exports (JSON / CSV / PDF), drift analysis, compliance dashboards, and SIEM integration.

## Why it exists

Operators running AI agents in production today have two choices: trust a vendor's dashboard, or build their own telemetry stack. Neither scales past a handful of agents, and neither produces an audit trail a regulator will accept.

WESUMN treats agent operations as a first-class, observable, auditable system — the way you'd treat a payment processor or a medical device. That framing was built in from day one, ahead of EU AI Act enforcement on August 2, 2026.

## Architecture at a glance

```
Desktop (Tauri 2) ─┐
                   ├─► adapter layer ─► Warren API (Hono) ─► Cognitive Engine (FastAPI) ─► Postgres
Web (Vercel) ──────┘
```

The same React frontend runs as both a Tauri 2 desktop app and a web SaaS. A runtime-detecting adapter routes calls either to native Rust commands (desktop) or a Hono API (web). See [architecture/ARCHITECTURE.md](./architecture/ARCHITECTURE.md) for the full picture.

## Tech stack

| Layer | Stack |
|---|---|
| Frontend | React 19, TypeScript, Vite 7, Tailwind CSS 4 |
| Desktop | Tauri 2, Rust, SQLite, IOTA Stronghold vault |
| Backend API | Hono, Drizzle ORM, Postgres 15 |
| Cognitive engine | FastAPI, Python 3.11 |
| Auth | Clerk |
| Payments | Stripe |
| Infra | Render (API + cognitive engine), Vercel (web + marketing) |

## What's in this repo

- [`architecture/`](./architecture) — system diagrams and design rationale
  - [ARCHITECTURE.md](./architecture/ARCHITECTURE.md) — the dual-mode desktop/web design and the adapter pattern
  - [STACK.md](./architecture/STACK.md) — what we chose and why
- [`docs/`](./docs) — concept explainers
  - [behavioral-fingerprinting.md](./docs/behavioral-fingerprinting.md) — what we measure and why
  - [receipt-chain-design.md](./docs/receipt-chain-design.md) — the tamper-evident audit trail
  - [eu-ai-act-compliance.md](./docs/eu-ai-act-compliance.md) — how the platform maps to the EU AI Act
  - [audhd-first-design.md](./docs/audhd-first-design.md) — accessibility as a design constraint

## Accessibility

WESUMN is built to WCAG 2.2 AA with an AuDHD-first design bias. Every new interactive surface passes a 15-item checklist before it ships. See [docs/audhd-first-design.md](./docs/audhd-first-design.md).

## Related public work

- [cognitive-meter](https://github.com/Stray-South/cognitive-meter-public) — the open spec for signed receipts on AI API calls (Apache 2.0). The same receipt format is used inside WESUMN.

## Status

Beta hardening in progress as of April 2026. Target alpha with paying users by mid-May 2026. EU AI Act enforcement begins August 2, 2026 — compliance export is a launch feature, not a later release.

## Contact

Logan Freeman — [ljfreeman83@gmail.com](mailto:ljfreeman83@gmail.com)
Southern Reach Group LLC — proprietary product, all rights reserved.
