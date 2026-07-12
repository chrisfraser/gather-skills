# Requirements Doc Format

The living document a `/gather` session builds — one markdown file per effort at `docs/requirements/<effort>.md`. An index of what's decided and what's still open, not a transcript.

```markdown
# <Effort name>

## Destination

<what "requirements gathered" looks like for this effort — the doc you're heading toward. One or two lines; every session orients to it.>

## The request

<the ask in its original terms — the customer's words for a feature, the report for a bug, your note for an improvement — kept as stated, tagged with the flavor.>

## What exists today

<the agent's plain-language read of the ground: what the system does now everywhere the request touches. Low resolution — the code holds the detail. Every question is grounded in this.>

## Decided

<!-- one line per resolved question: the answer, and who gave it -->

- <question, gisted> — <answer> (PM)
- <question, gisted> — <answer> (customer)

## Open — for the customer

<!-- the batch: plain-language questions only the customer can answer, numbered so they can be sent and answered in one pass -->

1. <plain-language question>
2. <plain-language question>
```

Glossary terms live in `CONTEXT.md` via `/domain-modeling`, not here.

## Rules

- **The batch is send-ready.** Every question under "Open — for the customer" is phrased so the customer can answer it without seeing the code or this doc. Number them; the PM sends the whole set at once.
- **Decided is an index.** One line each — enough to see what was settled, not the whole discussion.
- **Keep it non-technical.** This is the customer's and PM's view. Implementation lives in the code and, later, the PRD from `/to-requirements`.
