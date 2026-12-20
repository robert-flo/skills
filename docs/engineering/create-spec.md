## What it does

`create-spec` turns an agreed idea into a design-only specification under `specs/YYYY-MM-DD-<topic>.md`. It reads prior `research/` documents and the live codebase, then writes a numbered RFC with problems, alternatives, typed contracts, file ownership, and vertical TDD slices.

The defining constraint: it designs around the program's **entrypoints** (its *doors*) instead of around its features. The door set is the spine, so a reviewer can reconstruct what the system is for from the boundary alone before reading any mechanism. It does not implement code: the deliverable is the reviewed spec.

## When to reach for it

Type `/create-spec`, or the agent reaches for it automatically before a non-trivial feature, refactor, or boundary change whenever a written design belongs in the repo.

Reach for this when the spec should be a file you review and keep next to the code. For a spec published to the issue tracker instead, use [to-spec](https://aihero.dev/skills-to-spec). For neutral codebase findings that feed the spec, start with [research](https://aihero.dev/skills-research).

## Prerequisites

A `specs/` directory to write into, and ideally some `research/` documents already gathered. The skill delegates discovery to research subagents when there are several documents.

## Doors first

An entrypoint is where untrusted input enters and irreversible effects happen, so it is also where the code states meaning instead of mechanism. The skill names each door for a domain joint (`authorize_charge`, `publish_draft`), not for an internal step (`run_query`), and audits every one with a rubric: honest name, single declarative guarantee, real refusals, one trust transition, one chokepoint for irreversible effects.

Two paths keep it honest. **Path A** drafts directly when the conversation already establishes the problem, constraints, affected code, and acceptance criteria. **Path B** asks first, with contrastive options, when any of those is missing, rather than inventing architectural decisions.

## Common questions

**Does it interview me again?**
Only when something is genuinely missing: the compatibility posture, the problem, or a design direction. If the context already answers it, it goes straight to Path A.

**Where does the spec live?**
In the repo, under `specs/`, dated and named by topic. It is a design document, not a ticket.

**Does it write code?**
No. It plans TDD slices, but the implementation is a separate skill's job.

## It's working if

- The door set reads as a list of domain boundaries, and each name suggests what it promises.
- Alternatives are compared by shape, not by naming preference.
- Open questions are collected and settled with you before the spec is called done.

## Where it fits

A chain step before implementation: `research → create-spec → implement`. It is the repo-document sibling of [to-spec](https://aihero.dev/skills-to-spec), which publishes to the tracker, and it feeds [implement](https://aihero.dev/skills-implement) or [implement-spec](https://aihero.dev/skills-implement-spec). See [ask-matt](https://aihero.dev/skills-ask-matt) for the whole map.
