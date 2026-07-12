---
name: to-requirements
description: Synthesize the living requirements doc from /gather into a final product requirements document — no interview, just synthesis.
disable-model-invocation: true
---

This skill takes the living requirements doc from `/gather` — plus the conversation and codebase understanding — and crystallizes it into the final product requirements document. Do NOT interview: synthesize what `/gather` already captured.

## Process

1. Load the living requirements doc (`docs/requirements/<effort>.md`) — the primary source; the conversation and code fill gaps. Explore the repo to ground the synthesis, and use the project's domain glossary (`CONTEXT.md`) throughout.
2. Write the requirements document using the template below, saved beside the living doc as `<effort>-PRD.md`. Frame it to the living doc's flavor — for a bug, Problem is the defect and Solution the correct behaviour; for a feature or improvement, Problem is the customer or product need.
3. If open customer questions still sit in the batch, the PRD is a **draft** — list them under Open Items and say so at the top. With the batch empty, it's final.
4. Offer to publish it to the project issue tracker if one is configured (run `/setup-matt-pocock-skills` if it hasn't been).

<template>

## Problem

The problem the customer is facing, in their terms.

## Customer & Context

Who the customer is and the situation the request comes from.

## Solution

The solution from the customer's perspective — what they'll be able to do.

## User Stories

A LONG, numbered list. Each: "As a <actor>, I want <feature>, so that <benefit>." Cover every aspect of the request.

## Requirements

The concrete requirements settled during gathering — one per line, grouped where natural. What the system must do, viewed from the outside. No implementation detail.

## Out of Scope

What was ruled out of this effort.

## Open Items

Anything still awaiting a customer answer — the batch not yet folded in. Empty when the PRD is final.

## Notes

Anything else worth carrying forward.

</template>

Keep it non-technical: this is the requirements document, not the engineering spec. Hand it to `/to-spec` when it's time to design the build.
