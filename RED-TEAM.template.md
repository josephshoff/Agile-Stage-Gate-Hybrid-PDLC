# Red-Team Roster — <PROJECT NAME>

This file defines the panel that every gate review convenes. The `gate-review` skill reads it,
then convenes **exactly the chairs listed here** — each one attacking the work from its angle,
trying to find the reason to kill or recycle.

**The council is not a fixed cast.** The `gate-review` skill ships with six *generic lenses*
(Sponsor · Customer · Market · Counsel · Delivery · Finance). This file is where you turn those
lenses into *your project's* chairs: keep the ones with real surface, rename them to your domain,
drop any that don't apply, and write the concrete ways each could kill *this* venture.

## How to set up your own

1. **Copy this file to `RED-TEAM.md`** at the repo root. (Everything above the `— CUT LINE —`
   below is instructions and examples — delete it once you've written your own.)
2. **Keep, rename, or drop each lens.** Rename it to whatever the role is called in your world
   (Delivery → "Range Operations", "Head Chef", "Site Super"; Customer → "Head Instructor",
   "Editor"). Drop a lens only if it has genuinely zero surface here — but think hard before
   cutting **Counsel** or **Finance**, which almost every venture is exposed on.
3. **Write each chair's concrete vetoes** — the 3–6 specific ways *this* chair could kill *this*
   thing. Generic ("is it good?") is useless; specific ("can one person run the safety brief for a
   12-lane range?") is what does the work.
4. **Assign ownership** — which must-meets from your phase checklists each chair attacks.

**Or let the interview do it for you:** run `/setup-teams` and answer its questions. It reads your
concept brief, proposes a roster with draft vetoes, and writes `RED-TEAM.md` from your answers (and
`SUPPORT-TEAMS.md`, its build-side mirror). See `SUPPORT-TEAMS.template.md` for the team that
*builds* what each chair attacks.

---

## Example A — a software product (mobile app)

> `## General Manager`  *(lens: Sponsor)*
> Owns: kill-test · differentiation · scope-vs-reward
> Attack whether it earns the only budget that matters: the builder's nights and weekends.
> - Opportunity cost is against every other thing one person could build, not against zero.
> - The kill-test must beat "it'd be cool." Demand a specific reason this beats the alternatives.
>
> `## Creative Director`  *(lens: Customer)*
> Owns: core value · engagement / retention
> Attack whether it's repeatable, not just usable. Is the core loop worth reopening, or a one-time
> novelty that dies after the first session?
> - Measurement plan, product side: do the signals show repeat use of the core value, or just activity?
>
> `## Marketing & PR`  *(lens: Market)*
> Owns: positioning · brand-safety veto
> Attack whether anyone can be made to care, and whether it survives its audience without an offense
> blowup.
>
> `## Counsel`  *(lens: Counsel)*
> Owns: riskiest assumption · won't-get-sued feasibility
> Attack the legal / trust-&-safety exposure: user-content moderation duties, rights and licensing,
> privacy.
>
> `## Engineering & Delivery`  *(lens: Delivery)*
> Owns: buildable / operable feasibility · scope honesty
> Attack whether it can be built and operated solo: retention levers actually deliverable, moderation
> operable by one person, scope honest for nights-and-weekends.
> - Measurement plan, instrumentation: can the data it calls for actually be collected at launch?
>
> `## Finance`  *(lens: Finance)*
> Owns: money model · scope-vs-reward
> Attack whether the revenue math closes at a scale a solo launch can actually reach.
> - Measurement plan, business side: is there a baseline, a target, and an owner for the outcome
>   metric, and is the sign-off real?

## Example B — a physical service (firearms-training operation)

> `## Owner`  *(lens: Sponsor)*
> Owns: kill-test · differentiation · scope-vs-reward
> Attack whether this is worth the founder's capital and time versus other businesses they could run.
> - Why this over the range down the road, and over doing nothing?
>
> `## Head Instructor`  *(lens: Customer)*
> Owns: core value · repeat bookings
> Attack whether students book *and rebook*. Is the course good enough to refer a friend, or a
> one-and-done checkbox (permit class taken once, never again)?
>
> `## Marketing & Reputation`  *(lens: Market)*
> Owns: positioning · reputation/safety veto
> Attack acquisition **and** reputation. One negligent-discharge headline or a tone-deaf ad ends the
> business. Does the positioning survive the most hostile local reading?
>
> `## Counsel`  *(lens: Counsel)*
> Owns: riskiest assumption · won't-get-sued feasibility
> Attack the legal exposure, which is the sharpest lens here:
> - Instructor certification and state licensing actually in hand?
> - Liability waivers enforceable; insurance written for live-fire instruction?
> - Duty of care on a live range — is the safety protocol a real, followed procedure?
>
> `## Range Operations`  *(lens: Delivery)*
> Owns: operable feasibility · scope honesty
> Attack whether the service can be delivered with the resources on hand:
> - Range access secured, or assumed? Certified instructors available at the promised cadence?
> - Can the safety brief and lane supervision be run by the staff you actually have?
>
> `## Finance`  *(lens: Finance)*
> Owns: money model · scope-vs-reward
> Attack the per-class economics: range rent, ammo, instructor pay, and insurance against seat price
> and realistic fill rate.

*(Note how Example B kept all six lenses but renamed "Engineering & Delivery" to "Range Operations"
— the *lens* survives, the *title* changes. It also sharpened Counsel and Market, which carry the
most weight for a live-fire business.)*

---

— CUT LINE — delete everything above this line in your own `RED-TEAM.md` —

# Red-Team Roster — <PROJECT NAME>

Instantiation of the six generic gate-review lenses for this project. Each chair fans out
independently at gate time, tries to kill from its angle, and reports PASS/FAIL with evidence on
the must-meets it owns. A must-meet stands only if it survives every chair that owns it.

## <Chair name>  *(lens: Sponsor)*

Owns: <must-meets this chair attacks>

Attack whether…
- <concrete kill argument for this project>
- <concrete kill argument for this project>

## <Chair name>  *(lens: Customer)*

Owns: <must-meets>

Attack whether…
- <…>

## <Chair name>  *(lens: Market)*

Owns: <must-meets>

Attack whether…
- <…>

## <Chair name>  *(lens: Counsel)*

Owns: <must-meets>

Attack whether…
- <…>

## <Chair name>  *(lens: Delivery)*

Owns: <must-meets>

Attack whether…
- <…>

## <Chair name>  *(lens: Finance)*

Owns: <must-meets>

Attack whether…
- <…>
