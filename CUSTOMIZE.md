# Customizing the framework for your domain

The scaffold ships **domain-neutral**. The engine works for a game, a service, a research
program, a book, a piece of software. To make it *yours*, you tailor three layers — everything
else stays as-is.

## What you customize vs. what stays generic

| Layer | Stays generic | You customize |
|---|---|---|
| **Engine** | Gate mechanics, the four legal outcomes, the Gate Decision Record, the `gate-review` panel machinery | — |
| **Phase pack** | The 5-stage shape (Concept → Definition → Build → Hardening → Release) and the gate cadence | The phase *names* and each checklist's *exit artifact + must-meets*, in your domain's terms |
| **Committees** | The six lenses and the build/attack pairing | Which chairs and support teams you staff, their names, and their concrete vetoes (`RED-TEAM.md` / `SUPPORT-TEAMS.md`) |

The neutral phase names fit most projects unchanged. Rename them only when your domain has
sharper language that earns its keep.

## The steps

1. **Set the phases.** Keep the neutral pack, or rename each phase to your domain and adjust the
   directory names under `phases/` to match. Update the phase-order line in `STATE.md`.
2. **Rewrite each checklist.** For every phase, replace the deliverables with *your* real exit
   artifact and must-meets — the concrete things that prove that phase is done in your world.
   Keep the format (must-meet knockouts, a "Not in this phase" list, the gate block).
3. **Set the gate criteria.** The gate skills (`gate-concept`, `gate-definition`, …) hold the
   must-meet reads and the should-meet scorecard with its floor. Adjust them to your checklists.
   For the later gates, copy `gate-definition` and swap the criteria block.
4. **Build the committees.** Run `/setup-teams` — it interviews you and writes `RED-TEAM.md`
   (the panel that attacks at each gate) and `SUPPORT-TEAMS.md` (the teams that build across the
   phases). Or fill the two `*.template.md` files by hand.
5. **Start.** Set `STATE.md` to Phase 01 and begin the Concept loop.

## Worked example A — a game

Rename the phases to game-production language and re-specialize the exit artifacts:

| Neutral phase | Game phase | Exit artifact becomes |
|---|---|---|
| Concept | Concept | Concept brief + storyboards of the carrying flows |
| Definition | Pre-production | First playable + vertical slice through every pipeline (data, UI, persistence, net, build) |
| Build / Functional | Production / Alpha | Feature-complete; nothing stubbed |
| Build / Complete | Production / Beta | Content-complete; no placeholder assets |
| Hardening | Finaling | Gold: cert-ready, store requirements met |
| Release | Release / Live | Submitted to the store, launch monitoring live |

Committees: an Engineering & Delivery chair that attacks scope against a solo/small-team reality;
an Art + Storyboard *support team* that builds the look and the flows. Full pack:
[`examples/game-pack.md`](examples/game-pack.md). The `Altar` project is a complete worked example
of this instantiation, one gate deep.

## Worked example B — a service (e.g. a training or consulting operation)

Same shape, different exit artifacts — no code, but the same "prove it before you scale it" logic:

| Neutral phase | Service phase | Exit artifact becomes |
|---|---|---|
| Concept | Concept | Offer defined: who it's for, what they get, why you |
| Definition | Pilot design | One real session/engagement delivered end to end to a real client |
| Build / Functional | Build-out | Full curriculum/playbook delivered; every session runs |
| Build / Complete | Ready | Materials, scheduling, intake, and staffing all in place |
| Hardening | Dry-run | Full rehearsal; safety/compliance and rollback checked |
| Release | Launch / Operate | Open for booking; day-one intake monitored |

Committees: a Counsel chair that attacks licensing, liability, and duty-of-care exposure (sharp
for anything with safety or regulation); a Range/Delivery Operations *support team* that builds
the schedule, staffing, and safety protocol. Full pack:
[`examples/service-pack.md`](examples/service-pack.md).

## Let the agent do it — a sample prompt

Paste this into a session opened in the fresh scaffold, filling in the two brackets:

> I'm customizing this Agile–Stage-Gate scaffold for a specific domain: **<your domain, e.g.
> "a firearms-training service" or "a mobile puzzle game">**.
>
> 1. Read `LIFECYCLE.md`, every `phases/*/checklist.md`, `CUSTOMIZE.md`, and the two committee
>    templates (`RED-TEAM.template.md`, `SUPPORT-TEAMS.template.md`).
> 2. Propose a phase pack for my domain: keep the 5-stage shape and gate cadence, but rename each
>    phase and rewrite each checklist's exit artifact and must-meets in my domain's real terms.
>    Show me the proposed phase table first and wait for my OK before writing files.
> 3. On my OK, rewrite the `phases/*/checklist.md` files, rename the phase directories to match,
>    update the phase-order line in `STATE.md`, and adjust the gate skills' criteria blocks.
> 4. Then run `/setup-teams` to build my red-team panel and support teams by interview.
>
> Keep the engine (gate mechanics, the four outcomes, the Gate Decision Record, the `gate-review`
> machinery) untouched. Ask me before anything you're unsure about — don't invent domain facts.
