# CONTEXT.md

Shared language for the gather skills — the vocabulary `/gather` and `/to-requirements` use. Consistent terms keep questions sharp and docs readable.

## Language

**Product manager (PM)**:
The person gathering requirements — holds product knowledge and the customer relationship, but doesn't read code. The human who runs `/gather`.
_Avoid_: BA, requirements analyst, user

**Customer**:
The person or organization the request ultimately serves. Not present in the session; the PM relays questions to them between sessions.
_Avoid_: client, stakeholder, end user

**Flavor**:
Which kind of request is being gathered — **feature**, **bug**, or **improvement**. Named first; it fixes the destination and where the truth lives.
_Avoid_: type, category, kind

**The ground**:
What the system does today, read from the codebase and provided materials. The agent reads the ground so every question is grounded in it.
_Avoid_: context, current state, background

**Grounded question**:
A question in two halves — what the system does today (in plain language) and the decision the request now forces. Anchored to a concrete finding, never asked in the abstract.
_Avoid_: clarifying question, follow-up

**The batch**:
The set of questions only the customer can answer, collected as a send-ready numbered list. The PM sends the whole batch at once, then folds the answers back in next session.
_Avoid_: open questions, customer queue, backlog

**Fog of war**:
The decisions you can tell are coming but can't phrase until earlier ones resolve. Each answer clears the fog ahead of it, surfacing the next questions.
_Avoid_: unknowns, open items

**Destination**:
What "requirements gathered" looks like for this effort — the doc you're heading toward. Named once, per flavor.
_Avoid_: goal, outcome, deliverable

**Living doc**:
The single markdown file (`docs/requirements/<effort>.md`) that holds everything gathered — the resumable source of truth. An index of what's decided and what's open, not a transcript.
_Avoid_: notes, scratch doc, spec

**PRD**:
The final product requirements document `/to-requirements` produces from the living doc — the customer-and-PM view of the requirement, not the engineering spec.
_Avoid_: spec (that is `/to-spec`'s output)

## Relationships

- A **flavor** fixes a **destination** and where the truth lives
- The agent reads **the ground** to build **grounded questions**
- A grounded question routes to the **PM** (answer now) or the **customer** (into the **batch**)
- Answers clear the **fog of war**, surfacing more questions
- Everything lands in the **living doc**; `/to-requirements` crystallizes it into the **PRD**
