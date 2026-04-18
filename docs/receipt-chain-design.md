# Receipt Chain Design

Every agent action in WESUMN produces a signed, hash-chained receipt. This document explains why and how at a conceptual level. The canonical schema is published in the companion repo, [cognitive-meter](https://github.com/Stray-South/cognitive-meter-public).

## Trust-free verification

The promise we want to make to an operator is simple:

> *If a downstream party — customer, auditor, regulator, insurer — disputes what an agent did, you can prove the record is authentic without asking them to trust us.*

A signed, hash-chained log meets that bar. Trust in us is replaced by math: Ed25519 signatures anyone can verify with a public key, and SHA-256 chaining that makes insertion, deletion, or reordering detectable.

## What a receipt contains

Each receipt carries:

- **Identity** — a stable receipt ID, an issued-at timestamp, and the resource the action targeted.
- **Meter reading** — for API calls, token counts, latency, model name, provider, and the source of the measurement (was it observed server-side, reported by the provider, or read from an OpenTelemetry span?).
- **Pricing** — the pricing model used to compute cost, the currency, and the computed amount. Pricing is computed as exact decimals, rounded once at the end, so anyone can independently recompute and verify the charge.
- **Signature** — an Ed25519 signature over the canonicalized receipt content, a `key_id` to support rotation, and a `verify_keys_url` pointing to the operator's public-key endpoint.
- **Hash chain** — the hash of the previous receipt for this resource, and the hash of the current receipt. The first receipt in a chain points to a sentinel `sha256:0000...0000`.

The schema identifiers (`otel.genai@0.1`, `flat+token@v0`, `ed25519`) contain no brand or product names. A verifier written in a different language produces the same result.

## Three ways the receipt gets built

1. **Wrap mode.** The platform times and measures the agent call. This is the cleanest evidence — observation is server-side and under operator control.
2. **Extract mode.** The agent already made the call; the platform extracts the meter reading from the provider response. Reliable when the provider reports accurate usage.
3. **OTel mode.** The platform reads from OpenTelemetry spans (`gen_ai.usage.*` attributes). Useful when telemetry is already in place.

Each receipt records *which mode produced the measurement*. An auditor can evaluate trust per receipt rather than per platform.

## Chaining, and what it protects against

Every receipt for a given resource links to the previous one by hash. The chain has three useful properties:

- **Insertion detection.** An adversary cannot add a synthetic receipt mid-chain without breaking the link.
- **Deletion detection.** Removing a receipt leaves a hash discontinuity.
- **Reordering detection.** Reordering receipts breaks the sequence of `prev_receipt_hash` links.

None of this depends on a central trusted party. An operator who exports their full receipt log to cold storage can prove the log is intact years later with only the public key.

## What the chain does not claim to do

- It does not prove the **measurement** is correct. If a provider reports wrong token counts, the receipt records the wrong counts and signs them honestly. Wrap mode and OTel mode reduce this risk; they don't eliminate it.
- It does not prove the **content** of the agent conversation is what the operator says it is, unless the receipt includes a hash of that content (which is supported but not required).
- It does not replace a proper SIEM. It complements one — WESUMN integrates with SIEM pipelines so receipts flow alongside whatever else the operator collects.

## Why WESUMN ships this at every plan tier

Verification is always free. An operator who stops paying for WESUMN should still be able to verify every receipt they collected while they were a customer. The CLI that verifies receipts is in a separate open-source repository and has an explicit compatibility pledge: receipts issued today will validate against every future version of the verifier.

That pledge turns the receipt chain from a vendor feature into a durable artifact. It is worth more to the operator because we can't take it away.

## Where to read more

- [cognitive-meter](https://github.com/Stray-South/cognitive-meter-public) — the receipt format, the reference Python implementation, example receipts, and verification code in multiple languages.
- [EU AI Act compliance](./eu-ai-act-compliance.md) — how the receipt chain becomes the evidence backbone for high-risk-system monitoring.
