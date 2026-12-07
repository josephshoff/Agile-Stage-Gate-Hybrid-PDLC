# ASG Hybrid Scaffold

A stage-gate wrapper for solo, AI-assisted work. You iterate agilely inside each phase and cross
into the next only through a recorded gate. The governance is a per-phase checklist that surfaces
every session: it's your TODO, your progress meter, and the gate evidence in one file.

**Domain-neutral by default.** The engine, the phase shape, and the committees work for a game, a
service, a research program, software, a book. You tailor it to your domain in three small moves —
see `CUSTOMIZE.md`. Built to be adapted, not adopted.

## What's here

```
LIFECYCLE.md                          # the process spine — read first
STATE.md                              # single source of truth: which phase you're in
CUSTOMIZE.md                          # how to tailor the scaffold to your domain (game & service examples)
CLAUDE.md                             # rename target for .claude rules; renders the checklist every session
RED-TEAM.template.md                  # copy to RED-TEAM.md — the panel that ATTACKS at each gate
SUPPORT-TEAMS.template.md             # copy to SUPPORT-TEAMS.md — the teams that BUILD across phases
claude/                               # rename to .claude/ when you drop this in a repo
  skills/
    gate-review/SKILL.md              # reusable gate engine (model-invoked)
    grill-me/SKILL.md                 # one-question-at-a-time interview against the open must-meets (/grill-me)
    setup-teams/SKILL.md              # interview to build both committees (/setup-teams)
    gate-concept/SKILL.md             # G0  (/gate-concept)
    gate-definition/SKILL.md          # G1  (/gate-definition)
phases/                               # neutral phase pack — rename per domain (see CUSTOMIZE.md)
  01-concept/checklist.md             # G0
  02-definition/checklist.md          # G1  — the end-to-end slice
  03-build-functional/checklist.md    # G2a — functionally complete
  04-build-complete/checklist.md      # G2b — complete, no placeholders
  05-hardening/checklist.md           # G3  — release-ready / ship
  06-release/checklist.md             # release + loop back to Concept
examples/
  game-pack.md                        # the neutral pack instantiated for a game
  service-pack.md                     # the neutral pack instantiated for a service
templates/
  gate-decision-record.md            # what every gate writes
docs/gate-records/                    # (created on first gate) append-only decision log
```

## How the governance works

`STATE.md` names the current phase. `CLAUDE.md` tells the agent to open that phase's checklist
at the start of every session and show it before doing anything. The open must-meet items are the
guardrail: if you drift into the real build during Concept, the checklist is right there showing
that building isn't on the list and what is. No hook, no block. You look at it because it's useful.

When every must-meet is checked, the phase is gate-eligible. Run the matching gate skill. It
applies `gate-review`, forces Go/Kill/Hold/Recycle, writes a Gate Decision Record, and only a Go
advances `STATE.md`.

## Tailoring it to your domain

The scaffold ships neutral. To make it yours you customize three layers — the phase pack (names +
each checklist's exit artifact), the gate criteria, and the committees — while the engine stays
untouched. `CUSTOMIZE.md` has the steps, worked game and service examples, and a paste-ready prompt
that has the agent do the tailoring for you. `examples/` holds the two packs in full.

## The gate committees — who attacks, who builds

Each discipline gets two committees, paired on the same six lenses (Sponsor · Customer · Market ·
Counsel · Delivery · Finance):

- **Red team — attacks at the gate.** Independent chairs, each hunting the reason to kill or
  recycle, run in fresh contexts so they can't cheerlead each other. Defined in `RED-TEAM.md`.
- **Support teams — build across the phases.** Named teams that produce the deliverable, then hand
  it to the gate. Defined in `SUPPORT-TEAMS.md`. A support team's "Anticipates" line is its plan to
  defuse its attacker before the gate sees it.

Both are defined in two layers:

- **Generic (built in):** `gate-review/SKILL.md` ships the six reusable *lenses* — functions every
  venture must satisfy, stated as kill-mandates, not job titles. They travel to any project unchanged.
- **Yours (you write it):** `RED-TEAM.md` and `SUPPORT-TEAMS.md` instantiate those lenses — keep the
  ones with real surface, rename them to your domain (Delivery → "Range Operations"; Customer →
  "Head Instructor"), drop what doesn't apply, and write the concrete vetoes and per-gate
  deliverables. Every lens gets a chair; you staff a *support team* only where producing needs one.

Two ways to create them: run `/setup-teams` and answer the interview, or copy the two `*.template.md`
files by hand. If `RED-TEAM.md` is missing, gates still run on the six generic lenses and note the
gap; `SUPPORT-TEAMS.md` is optional.

## Still to build (same pattern)

- Gate skills for G2a, G2b, G3 — copy `gate-definition` and swap the criteria block. The checklists
  already hold the criteria, so these stay thin.
- The phase-work skills you pull in for your domain (a spec/prototype tool for the slice, review and
  bug-diagnosis tools for the build). What fills each phase is domain-specific — see `CUSTOMIZE.md`.

## Team expansion later

The bones are already team-shaped; Cooper's model is native to teams and was scaled down here.
When you add people: rename the single gatekeeper to a role or board, externalize each gate's
criteria so others can own them, keep the Gate Decision Records append-only, and add parallel-work
isolation (branches/worktrees) and tracer-bullet tasks. The migration is a weekend of restructuring;
the real cost is the coordination discipline, not the files.
