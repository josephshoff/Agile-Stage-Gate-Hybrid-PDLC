# Agile–Stage-Gate Lifecycle — Solo, AI-Assisted Work

This is the process spine. Every phase and every gate reads from this file.
The rule that makes it a stage-gate system and not vibe work: you iterate freely
*inside* a stage, but you cannot cross into the next stage without a recorded gate decision.

## The model

Work agilely inside a stage: loop with the agent in make-test-feedback cycles until the
stage's exit artifact is real. Decide strategically at the gate: apply pre-written criteria,
pick one of four outcomes, record it. Gates are cheap early and expensive late. Kill cheap.

Adapted from Cooper's Agile–Stage-Gate hybrid (Cooper & Sommer, JPIM 2016). You are the
gatekeeper. The agent is the team. A subagent in a fresh context is the independent auditor,
because the thread that did the work is the worst judge of whether the work is good enough.

The phase names below are the **neutral default** — they fit most projects as they stand. When
your domain has sharper language, rename them (a game's "vertical slice," a service's "pilot").
`CUSTOMIZE.md` shows how, with worked game and service examples.

## Phases and gates

| # | Phase | Iterate until (exit artifact) | Gate decision |
|---|-------|-------------------------------|---------------|
| 0 | Concept | Concept brief + the key flows or scenarios worked out | G0: worth prototyping? |
| 1 | Definition | A thin slice that exercises the riskiest parts end to end, at target quality | G1: is it good, and does the approach hold? |
| 2 | Build | Functionally complete, then fully complete (no placeholders) | G2a functionally complete, G2b complete |
| 3 | Hardening | Release-ready: fixed, verified, no new scope | G3: ship it? |
| 4 | Release | Shipped; post-launch review | Loop back to Concept for the next cycle |

G1 is your most important gate. It is the cheapest place to kill and the last place a kill
costs almost nothing.

## Gate mechanics (every gate)

Each gate takes three inputs and emits three outputs.

**Inputs:** the phase's exit artifact, the must-meet checklist, the should-meet scorecard.

**Must-meet (knockout, binary).** Any single NO kills or recycles the project. These weed out
non-starters instantly. Write them before you build the phase, while you're still honest.

**Should-meet (scorecard, 1–5).** The judgment calls. Scored and summed. Sets the proceed /
recycle / prioritize decision and names the quality bar.

**Outputs:** the decision, the action plan for the next stage, and the deliverables the *next*
gate will demand. You leave each gate already knowing what the next one asks for.

## The four legal outcomes

- **Go** — criteria clear. Proceed to the next stage.
- **Kill** — a must-meet failed, or the scorecard is below floor with no cheap fix. Stop. Record why.
- **Hold** — passes, but something external blocks it (dependency, unknown). Park with a trigger to revisit.
- **Recycle** — close but not clear. Send back into the *same* stage's loop with a specific list of what must change.

"Keep going" is not an outcome. If Go is the only realistic answer, you didn't build a gate.

## The artifact trail (this is your visibility layer)

Every gate produces a dated Gate Decision Record: criteria, scores, outcome, rationale.
Append-only. This is the difference between a managed process and a hopeful one. It's also
the raw material if you ever write this up.
