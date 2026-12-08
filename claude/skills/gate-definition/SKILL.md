---
name: gate-definition
description: Run G1, the definition gate. Decides whether the first working version and the end-to-end slice are good enough to enter full build, or whether to recycle or kill. Invoke by typing /gate-definition when you believe the Definition phase is done.
---

This is G1, the most important gate in the lifecycle. It is the last place a kill is nearly free.
Load the reusable engine in `gate-review` and apply the criteria below to the slice.

The exit artifact under review: a first working version plus a thin slice that runs end to end
and exercises every hard part the full build will need — the layers, the integrations, the risky
mechanisms — at target quality on one thin cut.

## Must-meet (any FAIL kills or recycles)

- The core is actually good in real use, not just on paper. If it isn't good in real use,
  nothing downstream fixes that.
- The slice runs end to end and touches every hard part the full build will need. No hard part
  is faked or stubbed past the point of proving it works.
- The approach the slice revealed is one you're willing to build the whole thing on. No known
  wall you're already planning to route around.
- You can state the single riskiest remaining assumption and the slice tested it.
- A measurement plan exists and Business Analytics has signed it off. Confirm it is real, not just
  checked: every metric has a baseline, a target, a named owner, and a data source that can be
  queried today; the product signals (Product Analytics review) tie to the core value and the
  business outcome ties to the money or mission case. Existing measures and dashboards satisfy
  this if they already cover the plan. "We'll figure out measurement later" is a FAIL: nothing
  can be proven after launch without a baseline set before build.

## Should-meet (score 1–5 each; floor = 15 of 25)

- Quality bar: how close is the slice to the quality you'd release?
- Confidence at scale: how sure are you the hard parts hold at full size, not just in the slice?
- Change cost: how cheaply can you change direction from here if the build reveals a problem?
- Estimate honesty: how well do you actually understand what the full build will cost in time?
- Durability: does the core still hold up after you've used it more than once or twice?

## Decision

Run the four legal outcomes from `gate-review`. Recycle sends the slice back into the Definition
loop with a named change list. Kill is a legitimate, honorable outcome here and costs less now
than at any later gate. Record it either way.
