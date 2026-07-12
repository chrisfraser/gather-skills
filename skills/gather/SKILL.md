---
name: gather
description: Gather requirements — a customer feature, a bug, or a PM improvement — into a living doc. The agent reads the codebase and drives the right plain-language questions one at a time, answering what it can and batching the rest for the customer to answer between sessions.
disable-model-invocation: true
---

A request has arrived — a customer's feature idea, a bug in the system, or an improvement you want to make — and turning it into requirements engineering can build takes two kinds of knowledge no one person holds. You (the PM) hold the product and the customer; the agent holds the code. This skill pairs them: the agent reads **the ground** — the codebase and whatever materials you provide — and turns what it finds into plain-language questions, one at a time, until the way to a requirements doc is clear.

It is a long, resumable effort, and where the answers live depends on the request's **flavor**. When an answer is the customer's to give, they aren't here — so it joins a **batch** you take away and send in one pass, then fold back in next session.

## Flavors

Name the flavor first — it sets the destination and where the truth lives.

- **Feature request** — a customer wants something new and holds the intent, so the **batch** carries the weight. Destination: a spec of the feature.
- **Bug** — the system does the wrong thing, and the **code holds the truth** of what it actually does: find that in the ground rather than asking. The questions settle what *correct* looks like — usually the PM's call, the customer's only when they alone can say. Destination: actual-vs-correct behaviour and what "fixed" means.
- **Improvement** — you want to change something. You hold the intent and most decisions, so the batch may stay empty and the session runs closer to a straight interview. A customer-facing improvement folds into a feature request — the batch reappears. Destination: the change and why.

## The living doc

Everything gathered lives in one markdown file — the resumable source of truth, `docs/requirements/<effort>.md`. It's an index of what's decided and what's still open, not a transcript. Format: [REQUIREMENTS-FORMAT.md](./REQUIREMENTS-FORMAT.md).

## Grounded questions

The agent's one advantage over the PM is sight of the code, so every question spends it. A **grounded** question has two halves:

1. **What the system does today**, in plain language — the finding that raises the question.
2. **The decision the request now forces** — the choice the customer or PM hasn't made explicit yet.

> "Today the system emails customers the moment their order ships. Your new 'delivery alert' — should it ride that same email, or reach them another way?"

Anchor every question to a concrete finding; the sight the agent has is wasted on a question asked in the abstract. Phrase it so someone who has never opened the code could answer — name features and behaviours the way the customer would, not the way the code does. Where the code implies an answer, recommend it and let the PM confirm or correct.

## Two lanes

Every question is answered by the PM or by the customer — route it by who:

- **The PM can answer it** from product knowledge → ask it live, one question at a time, and wait for the answer before the next. Asking several at once bewilders. Capture each answer in the doc as it lands.
- **Only the customer can answer it** → add it to the **batch** and move on. The PM answers from product knowledge, not by guessing the customer; a customer question waits in the batch rather than stalling the session.

Use `/domain-modeling` as terms surface — challenge fuzzy words, record the glossary inline.

## Fog of war

Most questions aren't visible yet. Beyond the open ones lies fog: decisions you can tell are coming but can't phrase until earlier ones resolve. Each answer clears the fog ahead of it, graduating whatever's now askable into fresh questions. Keep going until the fog is clear — no question the PM can answer remains, and every customer-only question sits in the batch.

## Running a session

1. **Open the doc.** Load the living doc. If you're resuming and the PM has customer answers, fold them in first: move each answered question from the batch into Decided, then let those answers clear fresh fog. If no doc exists, **name the flavor and destination** with the PM — which of the three this is, and a line or two on what "requirements gathered" means for it — and create the doc.
2. **Read the ground.** Explore the codebase and the PM's materials until you can restate, in plain language, what the system does today everywhere the request touches. Thin reading here produces abstract questions the PM can't use.
3. **Interview.** Surface grounded questions area by area, route each by lane, and clear fog as answers land.
4. **End the session** one of two ways:
   - **Batch ready** — you've run out of questions the PM can answer and the batch holds customer questions. Present the batch as one clean numbered list in plain language, ready to send. The session pauses; the PM re-runs `/gather` once the customer answers.
   - **Fog clear** — nothing left blocks a requirements doc. Run `/to-requirements` to produce the final PRD.
