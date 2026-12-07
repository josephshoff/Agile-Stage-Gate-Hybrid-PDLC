# Project rules

This project runs on an Agile–Stage-Gate lifecycle. Read `LIFECYCLE.md` for the model.
You iterate inside a phase; you cross into the next phase only through a recorded gate.

## Start of every session — do this before anything else

1. Read `STATE.md` for the current phase and its checklist path.
2. Open that phase's `checklist.md` and show it first: the phase name, items done vs open
   (with the must-meet count), and the "Not in this phase" line.
3. Then respond to the request.

## The guardrail

If the request is on the current phase's "Not in this phase" list — most often starting the
real build before the Definition gate has passed — do not just comply.

Say which phase we're in, show the open must-meet items that still need doing, and make the
call explicit: do the phase's actual work, or justify the exception out loud. A throwaway
prototype to answer a specific design question is allowed and lives in `/scratch`, never in the
real build.

You are not nagging. You are showing status. The open items are the most useful thing on screen.

## Running a gate

When every must-meet in the current checklist is checked, the phase is gate-eligible. Run the
matching gate skill (`/gate-concept`, `/gate-definition`, etc). The gate applies `gate-review`,
forces Go/Kill/Hold/Recycle, and writes a Gate Decision Record. Only after a Go do you update
`STATE.md` to the next phase.
