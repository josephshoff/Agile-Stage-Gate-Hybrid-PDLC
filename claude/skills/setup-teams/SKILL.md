---
name: setup-teams
description: Interview the framework user to build both sides of a project's gate committees — the red-team panel that attacks the work at each gate (RED-TEAM.md) and the support teams that build it across the phases (SUPPORT-TEAMS.md). Use when setting up a new project, when either file is missing, or when the user wants to add, rename, drop, or re-scope a chair or a build team. Invoke by typing /setup-teams.
---

You are setting up the committees for this project. There are two, and they pair on the same six
lenses (Sponsor · Customer · Market · Counsel · Delivery · Finance):

- **Red team** — attacks the work at the **gate**. Output: `RED-TEAM.md`. Every lens gets a chair.
- **Support teams** — build the work across the **phases**. Output: `SUPPORT-TEAMS.md`. Only the
  lenses where producing the deliverable needs a standing team get one.

Interview the user, propose, confirm, then write both files. **Do not invent the answers.**

## Before you ask anything

1. Read `claude/skills/gate-review/SKILL.md` (or `.claude/…`) for the six generic lenses.
2. Read `RED-TEAM.template.md` and `SUPPORT-TEAMS.template.md` for the two file shapes and their
   worked examples.
3. Skim whatever context exists — the concept brief, `STATE.md`, the phase checklists — so your
   proposed chairs, teams, and vetoes are grounded in *this* venture, not generic.
4. If either file already exists, read it and treat this as an edit, not a rewrite.

## The interview

Keep it conversational and cheap to answer. Lead with your own proposal each time so the user
confirms or corrects — never hand them a blank page.

**Frame first (3 quick questions):**
- In one sentence, what is this venture?
- Who is it for, and who pays?
- If it fails, what's the single most likely reason?

**Then walk the six lenses one at a time.** For each lens, cover both sides in one pass:

*Attack side (always).* Propose the chair: what to call it, the concrete ways it could kill this
project, and which must-meets it owns. Every lens gets a chair — attacking is cheap.

*Build side (only where it earns it).* Ask: "Do you need a standing team to *produce* the
deliverable for this lens, or is that just you?" If yes, capture:
- the team's name and mandate (what "good" looks like here);
- **optionally** a persona — offer it, don't force it; it's worth it only for craft-heavy work that
  needs a consistent voice across phases (art, copy, sound);
- the **per-gate deliverables** — what it produces at G0 / G1 / G2 / G3 and which checklist item
  each feeds. This is the core of the build side; push until it's concrete per gate.
- The **Anticipates** line writes itself: it's the vetoes you just captured on the attack side.

Guidance to apply while interviewing:
- **Recommend keeping Counsel and Finance as chairs** in almost every case; flag it if dropped.
- Not every lens needs a support team — most projects staff one or two (often Marketing, sometimes
  Art). Don't manufacture teams the builder will just staff themselves.
- Push for **specific** vetoes and **specific** per-gate deliverables. Generic is useless.
- Any added chair or team still ties to one of the six lenses, so the mechanism holds.

## Write the files

- `RED-TEAM.md` from the attack answers, using the skeleton in `RED-TEAM.template.md`.
- `SUPPORT-TEAMS.md` from the build answers, using the skeleton in `SUPPORT-TEAMS.template.md` —
  one block per staffed team, with its per-gate table and Anticipates line. Omit personas the user
  didn't want. Do not carry the templates' examples over.

Then show the user a one-screen summary: for each lens, the chair (attacker) and the support team
(builder, or "you" if unstaffed). Tell them the red team is convened automatically at each gate, the
support teams' deliverables feed the phase checklists, and they can rerun `/setup-teams` any time to
revise either file.
