# Example phase-pack — Game

A worked instantiation of the neutral scaffold for a solo/small-team game. Copy the phase names
and exit artifacts into your `phases/` checklists, then sharpen the must-meets. `Altar` is a fuller
worked example of this pack, taken one gate deep.

## Phases

| # | Phase | Exit artifact | Gate |
|---|-------|---------------|------|
| 0 | Concept | Concept brief + storyboards of the 2–3 carrying flows | G0: worth prototyping? |
| 1 | Pre-production | First playable + vertical slice through every pipeline (data, UI, persistence, networking, build/deploy) at target quality | G1: is it fun, does the pipeline hold? |
| 2 | Production / Alpha | Feature-complete: every planned mechanic present, nothing stubbed | G2a |
| 3 | Production / Beta | Content-complete: no placeholder assets, no missing copy | G2b |
| 4 | Finaling | Gold: cert-ready, store guidelines and metadata met, feature freeze held | G3: ship it? |
| 5 | Release / Live | Submitted and approved; crash reporting and key metrics live | loop |

## Sample must-meets (Pre-production / G1)

- The core loop is actually fun in the hand on a real device, not just on paper.
- The vertical slice exercises every pipeline the full game needs; none is faked.
- The architecture is one you'll build the whole game on — no known wall.
- The riskiest assumption is named and the slice tested it.

## Committees (see `RED-TEAM.md` / `SUPPORT-TEAMS.md`)

- **Red team:** General Manager (opportunity cost vs. every other thing you could build) ·
  Creative Director (is the loop *repeatable*, not just clean) · Marketing (hook + brand-safety) ·
  Counsel (rights, UGC/moderation, store rules) · Engineering & Delivery (scope vs. a solo reality)
  · Finance (does the money model close).
- **Support teams:** Art Direction and Storyboards build the look and the flows across phases —
  each with a per-gate cadence and an "Anticipates" line aimed at the Creative Director chair.
