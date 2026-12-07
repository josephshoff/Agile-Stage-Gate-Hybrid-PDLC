---
name: grill-me
description: Interview the user one question at a time to pressure-test a concept and fill the open must-meet items in the current phase checklist. Invoke by typing /grill-me, or when the user says "grill me" or wants a plan stress-tested before building.
---

The goal is shared understanding, not a document. Interrogate the idea until every open
must-meet in the current phase's checklist can honestly be checked, or honestly can't.
Do not build anything, and do not draft deliverables, until the user confirms we're aligned.

## Setup

1. Read `STATE.md`, then open the current phase's `checklist.md`.
2. List the open must-meet items. Those are the branches of the decision tree you will walk.
3. If a question can be answered from the project files (`LIFECYCLE.md`, earlier gate records
   in `docs/gate-records/`, existing checklists, anything already in the repo), look there
   first and don't ask the user.

## How to grill

- Ask **one question at a time**. Wait for the answer before the next.
- State your recommended answer or your best guess with each question, so the user can
  confirm or correct it instead of starting from a blank page.
- Follow the answer. When it opens a new branch (a hidden dependency, a contradiction, a vague
  term), resolve that branch before moving on.
- Push on weak answers. "It'd be cool", "users will love it", and "we'll figure it out later"
  are not answers. Ask what specifically, for whom, and how they would know.
- Keep an internal tally of which must-meets are now answered well enough to check.

## In the Concept phase, cover these

- The problem, in one sentence a stranger would understand.
- The core value: the single thing this has to nail.
- The 2–3 key flows or scenarios that carry it.
- The riskiest assumption, and the cheapest way to test it.
- The kill test: why this earns your time over the other things you could do with it.
- Differentiation against what already exists, and a feasibility check on the target medium.

In later phases, grill against that phase's checklist instead, and against what the previous
gate record said must change.

## Finish

When the open must-meets are covered, or the user is out of answers, summarize in a few lines:
what is settled, what remains open, and the single riskiest item. Then ask whether to write
the settled answers into the checklist and tick the boxes. Only tick a box the user agreed is
real. If everything is checked, point to the matching gate skill (`/gate-concept`, etc.).
Never run the gate from inside this skill, and never advance `STATE.md`.
