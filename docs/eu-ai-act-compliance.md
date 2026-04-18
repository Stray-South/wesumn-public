# EU AI Act Compliance

WESUMN is built to help operators meet the monitoring, logging, and transparency obligations of the EU AI Act for high-risk AI systems. Enforcement begins **August 2, 2026**.

This document is not legal advice. It explains how the platform's capabilities map to the obligations your legal team will be interpreting for your specific deployment.

## What the Act requires that WESUMN addresses

The EU AI Act places specific obligations on providers and deployers of high-risk AI systems. Among them:

- **Automatic logging** of events over the lifetime of the system, sufficient to enable traceability of the system's functioning.
- **Monitoring** of the operation of the AI system after it has been placed on the market, with a documented post-market monitoring system.
- **Human oversight** measures that allow the system to be interpreted and intervened in by natural persons.
- **Accuracy, robustness, and cybersecurity** that are appropriate to the intended purpose.
- **Transparency** and provision of information to users, including the system's capabilities and limitations.
- **Technical documentation** sufficient for a supervisory authority to assess compliance.

WESUMN's feature set is organized around these obligations.

## How WESUMN maps to the obligations

### Automatic logging → receipt chain

Every agent action produces a signed, hash-chained receipt. The log is append-only, tamper-evident, and verifiable offline by any party with the public key. An operator can export the full receipt history for any agent at any time; a supervisory authority can verify the export without trusting WESUMN or the operator.

### Post-market monitoring → behavioral fingerprinting + drift alerts

An operator who places an AI system on the market needs a documented way to detect when the system's behavior changes. WESUMN's behavioral fingerprinting captures a baseline per agent and scores drift on a cadence. Drift alerts are first-class events in the audit log.

### Human oversight → Ops Center

The Ops Center provides live fleet health, per-agent session timelines, and a kill switch. The kill switch is a two-step confirm with a short safety delay so an operator can stop a misbehaving agent quickly without triggering an accidental shutdown.

### Accuracy, robustness, cybersecurity → platform hardening

- Auth and tenant isolation enforced in middleware, with every load-bearing flow defined by an explicit contract.
- Secrets (API keys, signing material) held in IOTA Stronghold on desktop and in a managed vault on the cloud side.
- Environment variables validated at boot; the production API refuses to start without its required configuration.
- Deterministic success paths, deterministic failure paths, and observable logs for every user-facing flow.

### Transparency → compliance export

The platform generates compliance exports in JSON at every plan tier, with PDF and API-accessible formats at higher tiers. The export is derived from the same event stream that powers the UI — there is no parallel data pipeline that could produce a different story.

### Technical documentation → this portfolio repo plus internal docs

Operators deploying WESUMN receive the internal technical documentation appropriate for their deployment tier. This public repository contains the architecture and design rationale at a level appropriate for an external reviewer to understand how the system is put together.

## Other frameworks the platform supports

WESUMN's compliance engine is multi-framework. In addition to the EU AI Act, it supports:

- **Colorado SB-205** (AI discrimination in consequential decisions).
- **HIPAA** (for deployments in healthcare-adjacent contexts).
- **Education-sector compliance** rules for AI tools used with students.

Each framework produces its own assessment and its own violation log per agent. The same receipt chain underpins all of them.

## What WESUMN does not do

- It does not act as a legal conformity assessor. Conformity assessment under the EU AI Act is a regulated process; WESUMN produces evidence that feeds into that process.
- It does not replace your DPIA, your risk management system, or your incident reporting workflow. It produces the audit trail those processes reference.
- It does not guarantee compliance. Compliance is a property of your deployment, not a property of any tool you buy.

## Why August 2, 2026 matters

EU AI Act enforcement for high-risk systems begins August 2, 2026. Operators without a working post-market monitoring system, logging regime, and human-oversight mechanism on that date are exposed. WESUMN was built with that date as a hard deadline: the platform is production-ready well in advance, and the compliance export is a launch feature, not a later release.

## Further reading

- [Receipt chain design](./receipt-chain-design.md) — the tamper-evident audit trail.
- [Behavioral fingerprinting](./behavioral-fingerprinting.md) — the post-market monitoring signal.
- [AuDHD-first design](./audhd-first-design.md) — human oversight needs an interface a human can actually use.
