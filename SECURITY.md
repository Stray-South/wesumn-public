# Security Policy

This repository contains public architecture and design documentation for WESUMN. It does not ship runnable code, but the product it describes handles sensitive workloads (AI agent monitoring, compliance exports, audit trails).

## Reporting a vulnerability

If you identify a security issue in the WESUMN platform, a flaw in the public architecture described here, or a concern about the receipt-chain design:

- **Email** — `ljfreeman83@gmail.com` with `[SECURITY: WESUMN]` in the subject.
- **Response time** — I aim to acknowledge within two business days and give a triage assessment within five.

Do not open public GitHub issues for security topics.

## Scope

In scope:

- Architecture flaws, auditability gaps, or misleading claims in the public docs.
- Receipt chain concerns — signature scheme, canonicalization, or key-rotation design.
- Accessibility regressions that would prevent operators from verifying or acting on alerts.

Out of scope (report to the relevant provider instead):

- Issues with third-party dependencies (Clerk, Stripe, Render, Vercel, etc.).
- General product feature requests or feedback.

## Disclosure

Responsible disclosure is welcomed. Reporters are credited on fix notices unless they request otherwise.
