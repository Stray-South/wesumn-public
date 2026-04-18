# AuDHD-First Design

WESUMN's interface is designed to be operable under conditions where attention, working memory, and sensory load are constrained. We call this *AuDHD-first* — a design posture that treats the cognitive demands of operators with autism and ADHD as a primary design constraint rather than an accessibility afterthought.

This is not a diagnosis claim about any user. It is a design framework. Operators running AI agents under deadline pressure, across time zones, in complex tooling environments benefit from these defaults whether they identify as neurodivergent or not.

## Why this posture, specifically for this product

Operating AI agents in production is a high-stakes, high-interruption job. An operator might:

- Watch a fleet health grid while on a call.
- Respond to a drift alert in the middle of another task.
- Make a kill-switch decision in seconds.
- Trace a compliance question back through a week of logs.

Every one of those flows is worse when the UI is visually busy, when state is ambiguous, when critical controls are buried, or when you have to hold more than one thing in your head.

WCAG 2.2 AA is our baseline. AuDHD-first is our design posture on top of it.

## The 15-item checklist

Every new interactive surface passes a 15-item checklist before it merges. The specifics live in the internal `CLAUDE.md` and design-system docs, but the themes are:

### Visual hierarchy

1. **One primary action per surface.** If two things compete for attention, operators hesitate. Hesitation is expensive under alert conditions.
2. **State is visible at a glance.** Not "read the third paragraph to understand what's happening." A badge, a color, a position.
3. **Reduced motion by default.** Motion is available as enhancement, never as affordance. Parallax, subtle float, and auto-animate are off unless explicitly enabled.

### Information density

4. **Progressive disclosure.** Surfaces show what's needed now; detail expands on demand. The inverse — dumping everything up front — is a failure mode, not a feature.
5. **Consistent spatial layout.** Controls and status live in the same place across similar surfaces. Muscle memory is a feature.
6. **Grouping before labeling.** If a section needs a label to be understood, its boundaries probably need work first.

### Interaction

7. **Keyboard-first.** Every critical path works from the keyboard. Every focus state is visible and unambiguous.
8. **Two-step confirm on destructive actions.** Plus a short safety delay on the kill switch. No double-tap muscle-memory disasters.
9. **Undo where feasible.** Where undo isn't possible, the confirm affordance makes the asymmetry obvious.

### Language

10. **Short sentences. One idea per sentence.** Especially in error messages, empty states, and confirmation dialogs.
11. **Plain language for technical concepts.** The compliance export UI does not require a legal degree to navigate. The behavioral fingerprint summary does not require a stats degree to interpret.
12. **No ambiguous iconography.** Icons always have labels. Tooltips are redundancy, not the primary signal.

### Sensory load

13. **Sanctum theme** — a calibrated dark palette. Deep background (`#0f0f1a`), a specific primary (`#7c5cff`). Color is meaningful; decoration is not.
14. **Sound is opt-in.** No default audio. The kill switch doesn't play a buzzer.
15. **Notification density is capped.** Twelve event types drive the UI; an operator can disable any category and the interface still works.

## What this looks like in practice

Two examples from the product:

**Fleet health grid.** Every agent is a card. Color encodes health (green / yellow / red / gray). Position is stable — an agent does not visually jump because a neighbor got busy. Drift alerts appear as a clearly-distinct banner on the affected card, never as a toast that disappears before you can read it.

**Kill switch.** A distinct location in the per-agent panel. Two-step confirm with a 3-second safety delay. The delay is visible so you know the command is queued; it's interruptible until it fires. After firing, the agent's state shows unambiguously terminated and the receipt chain records the operator, the timestamp, and the reason.

## What AuDHD-first *isn't*

It is not "make things easier." Operators handling compliance, drift, and kill-switch decisions need a serious interface. AuDHD-first is about reducing *gratuitous* cognitive load so the operator's attention is available for the actual decision.

It is also not a marketing veneer. Every one of these decisions shows up in code review. A PR that ships a new interactive surface without walking the checklist gets sent back.

## Why we say it out loud

The usual industry pattern is to ship an inaccessible product and bolt accessibility on later under threat of lawsuit. The usual industry result is a product that is technically WCAG-compliant and still miserable to use.

Calling the posture by its name — AuDHD-first — is a commitment. It gives our team and our operators a clear standard to evaluate against. It makes it easy to notice when a new feature is drifting toward noisy, dense, or ambiguous, and to push it back toward the posture.

And it turns out that when you design for the hardest case, the easy case gets better for free.
