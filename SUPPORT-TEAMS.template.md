# Support Teams — <PROJECT NAME>

This file defines the **build-side committees** — the teams that *produce* the work across the
phases, then hand it to the gate. It is the mirror of `RED-TEAM.md`:

- `RED-TEAM.md` sits at the **gate** and **attacks** the work (judges, doesn't build).
- `SUPPORT-TEAMS.md` (this file) works **through the phases** and **builds** it (produces, then
  gets judged).

They pair on the same six lenses (Sponsor · Customer · Market · Counsel · Delivery · Finance). The
**Marketing** support team *builds* the positioning; the **Market** red-team chair *attacks* it at
the gate. A support team's job includes predicting and defusing what its adversarial twin will
bring — that's the **Anticipates** line in each block.

**You do not staff every lens here.** Every lens gets a red-team chair (attacking is cheap). A
*standing support team* is worth writing only where you need real help **producing** the deliverable
— not merely judging it. A solo service might staff only Marketing; a visual product staffs Art and
Marketing; a lens with no build work gets no team here at all.

## How to set up your own

1. **Copy this file to `SUPPORT-TEAMS.md`** at the repo root. (Delete everything above the
   `— CUT LINE —` once you've written your own.)
2. **Add one block per team you're staffing**, tagged with the lens it builds toward.
3. **Personas are optional.** A named persona (background, taste, standing) gives the team a
   consistent voice across phases — useful for craft-heavy work like art or copy. Skip it when a
   plain role is enough.
4. **Fill the per-gate deliverables table** — *this is the point of the file.* What does this team
   produce at each gate, and which checklist item or gate criterion does it feed?
5. **Write the Anticipates line** — copy the likely vetoes from the paired chair in `RED-TEAM.md`.
   The team builds *toward passing* exactly those attacks.

**Or let the interview do it for you:** run `/setup-teams`. It walks each lens once and asks for
both sides — who *builds* it and who *attacks* it — then writes both `RED-TEAM.md` and this file.

---

## Example A — Marketing (lens: Market)

> `## Marketing & Growth`   *(lens: Market — builds what the Market chair attacks)*
> **Mandate:** make someone care, and never let the product get ahead of a claim we can defend.
> **Owns:** positioning, audience definition, the pitch, channel/acquisition plan, brand-safety watch.
>
> **Per-gate deliverables**
> | Gate          | Produces                                                        | Feeds                                    |
> |---------------|-----------------------------------------------------------------|------------------------------------------|
> | G0 Concept    | one-line pitch · target audience · differentiation scan · named brand-safety risks | "differentiation" must-meet; preloads the Market chair |
> | G1 Pre-prod   | messaging for the vertical slice · channel hypotheses · name/brand check | slice review; acquisition-cost assumption in the money model |
> | G2 Production | go-to-market plan · landing/store copy · beta & community plan  | launch-readiness criteria                |
> | G3 Finaling   | launch campaign · announcement/press · day-one monitoring for the risks flagged at G0 | ship criteria         |
>
> **Anticipates:** "you can't make anyone care" · "positioning invites an offense blowup" ·
> "acquisition cost sinks the unit economics."

## Example B — Art (lens: Customer / craft)

> `## Art Direction`   *(lens: Customer — builds what the Creative/Customer chair attacks)*
> **Persona:** *Mara Delacroix* — vis-dev at Disney then Riot; owns mood, palette, light, and the
> emotional register. Trusts patina over polish; if it looks like a candy-shelf casual game, she's
> failed. *(Persona optional — included here because taste needs a consistent owner across phases.)*
> **Mandate:** make the space feel tended and quiet, never gamey. Light is the whole job.
> **Owns:** palette and light model · the reference canon and its breadth · the register line
> between reverent and playful.
>
> **Per-gate deliverables**
> | Gate          | Produces                                                    | Feeds                             |
> |---------------|-------------------------------------------------------------|-----------------------------------|
> | G0 Concept    | mood boards · palette · reference canon · the register line | "core value" must-meet; art-direction doc |
> | G1 Pre-prod   | hero frames for the vertical slice · the live-render fidelity target | slice look-and-feel review     |
> | G2 Production | production art bible · asset pipeline · human-finishing plan | content-complete criteria         |
> | G3 Finaling   | final polish pass · marketing stills at hero fidelity        | ship criteria                     |
>
> **Anticipates:** "the look reads as one tradition, not neutral" · "bright flat UI kills the mood" ·
> "photoreal fidelity the solo build can't sustain."

*(Note: not every lens has a block here. Sponsor, Counsel, Delivery, and Finance had no standing
build team on this project — their work was the builder's directly — so they appear only in
`RED-TEAM.md`, as attackers.)*

---

— CUT LINE — delete everything above this line in your own `SUPPORT-TEAMS.md` —

# Support Teams — <PROJECT NAME>

Build-side committees that produce the work across the phases. Each pairs to a lens and to its
attacker in `RED-TEAM.md`. Staff only the lenses where producing the deliverable needs a standing
team.

## <Team name>   *(lens: <Sponsor / Customer / Market / Counsel / Delivery / Finance>)*

Persona (optional): <name + background + standing, if the work needs a consistent voice>
Mandate: <what "good" looks like for this discipline on this project>
Owns:    <the standing outputs this team is responsible for>

Per-gate deliverables
| Gate          | Produces | Feeds (checklist item / gate criterion) |
|---------------|----------|------------------------------------------|
| G0 Concept     | <…>      | <…>                                      |
| G1 Definition  | <…>      | <…>                                      |
| G2 Build       | <…>      | <…>                                      |
| G3 Hardening   | <…>      | <…>                                      |

Anticipates: <the paired red-team chair's likely vetoes — build toward passing these>

## <Team name>   *(lens: …)*

<repeat the block for each team you staff>
