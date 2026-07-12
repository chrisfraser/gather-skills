# Gather Skills

Turn a fuzzy request — a customer feature, a bug, or an improvement — into engineering-ready requirements, driven by the codebase.

Two [agent skills](https://github.com/vercel-labs/skills) for the person who gathers requirements but doesn't read code: a product manager who knows the product and the customer, paired with an agent that knows the codebase. The agent does the technical legwork and drives the right questions in plain language; the PM answers what they can and takes the rest to the customer.

Built to sit at the front of the [Matt Pocock skills](https://github.com/mattpocock/skills) pipeline — `/gather` feeds `/to-requirements`, which feeds `/to-spec`.

## Quickstart

```bash
npx skills@latest add chrisfraser/gather-skills
```

Pick the skills and the agents to install them on. Both are **user-invoked** — you run them by name: `/gather`, `/to-requirements`.

## The idea

A requirement is fuzzy because it hides decisions no one has made yet. The agent's advantage is that it can read the code — so every question it asks is **grounded**: here's what the system does today, here's the choice your request now forces. Each one phrased so someone who has never opened the code could answer it.

Three **flavors** of request, one process:

- **Feature** — a customer wants something new. The customer holds the intent, so questions only they can answer collect into a **batch** you send in one pass.
- **Bug** — the system does the wrong thing. The code holds the truth of what actually happens; the questions settle what *correct* looks like.
- **Improvement** — you want to change something. You hold most of the answers, so the session runs closer to a straight interview.

Everything gathered lands in a **living doc** (`docs/requirements/<effort>.md`) — the resumable source of truth. Gathering a big requirement takes several sessions as customer answers come back; the doc carries the state between them.

## Skills

- **[/gather](./skills/gather/SKILL.md)** — Read the codebase and drive plain-language requirement questions one at a time, answering what the PM can and batching the rest for the customer. Grows a living requirements doc across sessions.
- **[/to-requirements](./skills/to-requirements/SKILL.md)** — Synthesize the living doc into the final product requirements document. No interview — just synthesis. Hands off to `/to-spec` for the engineering spec.

## Shared language

[`CONTEXT.md`](./CONTEXT.md) documents the vocabulary these skills use — *the ground*, *grounded question*, *flavor*, *the batch*, *fog of war*, *destination*, *living doc*. Consistent terms keep the questions sharp and the docs readable, and let `/domain-modeling` build on them.

## License

MIT — see [LICENSE](./LICENSE).
