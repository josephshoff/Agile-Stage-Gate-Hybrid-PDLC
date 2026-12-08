# Phase 02 — Definition  (Gate G1)

**Status:** not started   **Gate G1:** not yet run

The most important gate in the lifecycle. The last place a kill is nearly free. You're proving
two things: the core is good in real use, and the hard parts hold. Build a first working version,
then a thin slice that cuts through every hard part the full build will need.

## Deliverables — produce these

- [ ] A first working version — proof the core works in real use, not on paper  *(must-meet)*
- [ ] A thin slice runs end to end and exercises every hard part the full build will need, at target quality on one cut  *(must-meet)*
- [ ] The core proven good in real use, not just described  *(must-meet)*
- [ ] Key structural decisions recorded (an ADR or equivalent): the approach you're willing to build the rest on, no known wall  *(must-meet)*
- [ ] Riskiest assumption named and actually tested by the slice  *(must-meet)*
- [ ] Measurement plan written and signed off by Business Analytics (and reviewed by Product Analytics): the product signals that prove the core value, the business outcome, a baseline and target for each metric, a named owner, and a data source that can actually be queried. Existing measures and dashboards count if they already cover it  *(must-meet)*
- [ ] Glossary started: the shared vocabulary you and the agent will use
- [ ] Rough build estimate: what doing it all costs, in time

Progress: 0 / 8  (must-meet: 0 / 6)

## Not in this phase — do not start

- Building beyond the one slice. The slice proves the approach; it is not the whole thing.
- Polishing. Target quality on the slice only, not everywhere.

## Gate G1

Eligible once all six must-meets are checked. `/gate-definition` scores the should-meet items
(quality bar, confidence the hard parts hold at full scale, change cost, estimate honesty, whether
the core still holds up after more than one use; floor 15 of 25) and writes the record. Recycle
sends the slice back into the loop with a named change list. Kill is honorable and cheap here. It
stops being cheap at every later gate.
