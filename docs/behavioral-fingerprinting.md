# Behavioral Fingerprinting (Concept)

> **Scope note.** This is a conceptual explainer suitable for a portfolio reader. The underlying algorithm and parameterization are patent-pending and are intentionally not described here.

## The problem

Large language model behavior drifts. The same model version, given the same prompt, does not produce identical outputs across time, across providers, or across infrastructure changes. For most consumer use cases this is fine. For operators running AI agents in regulated environments — legal, medical, education, finance — it is a live compliance problem.

An operator running an agent for a bank wants to answer a simple question: *has this agent changed since the last time it passed review?* The answer should be repeatable, evidence-based, and auditable.

## The idea

A **behavioral fingerprint** is a captured baseline of how a specific agent reasons on a controlled probe set. You take a fixed battery of inputs, run them through the agent, and extract signals across dimensions like response structure, reasoning pattern, refusal behavior, tool-use shape, and timing. Those signals are reduced to a compact vector that represents the agent at that moment.

When you run the same probe battery again later, you get a new vector. Distance between the two vectors is a measure of **drift**. Drift is scored, thresholded, and surfaced to operators as an alert.

## Why this matters more than anomaly detection on outputs

Output-level anomaly detection tells you *something is different about this response*. That's too noisy for production — language models are supposed to vary by the nature of sampling.

Fingerprinting asks a different question: *is the agent's underlying behavior distribution different?* You answer that with a statistical test against a baseline, not a per-response filter. The false-positive rate is a design parameter, not an accident.

## What WESUMN does with fingerprints

- **Baseline capture.** Every registered agent gets a baseline fingerprint at onboarding. That baseline is what regulators will reference when the operator asserts "this agent passed review."
- **Continuous comparison.** The fingerprint is recomputed on an operator-defined cadence or triggered by significant events (model version changes, provider switches, system-prompt updates). Each recomputation is scored against the baseline.
- **Drift alerts.** When the distance crosses a threshold, the operator gets a drift alert. The alert includes the probe subset that contributed most, so the operator can narrow the investigation.
- **Audit trail.** Every fingerprint computation is logged to the receipt chain. An auditor can request the sequence of fingerprints and independently verify that no event was inserted, modified, or removed.

## What fingerprinting does *not* claim

- It does not claim to detect every problem. A model behaving badly within the distribution of the probe set will still look fine.
- It does not evaluate truthfulness, safety, or alignment directly. Those are separate concerns with their own tooling.
- It does not replace red-teaming. It complements it with a stable, repeatable drift signal.

## The overclaim we refuse to make

WESUMN's context-injection technique prepends a system message to the agent's `messages` array. That is what it does. It is not "injection before tokenization" and it is not "modification of the model's internal synthesis." Those phrasings overclaim. Documentation, marketing, and support conversations all use the accurate phrasing.

This matters because regulators and sophisticated buyers will check. An honest, precise description holds up under scrutiny. An overclaim doesn't, and the cost of getting caught is worse than the cost of being boring.

## Further reading

- The [EU AI Act compliance doc](./eu-ai-act-compliance.md) explains how fingerprint baselines and drift alerts map to high-risk-system monitoring obligations.
- The [receipt chain doc](./receipt-chain-design.md) explains how fingerprint computations become tamper-evident audit evidence.
