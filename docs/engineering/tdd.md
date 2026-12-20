## What it does

`tdd` builds a feature or fixes a bug test-first: one failing test, then just enough code to pass it, then the next behaviour. It is the reference that makes that loop produce tests worth keeping: what a good test is, where tests go, what mocks are for, the anti-patterns that make a suite worthless, and the value gate every new or changed test has to pass.

The defining constraint: a test has to be able to disagree with the code. It asserts behaviour through a public interface, at a seam you agreed to first, with an expected value that comes from somewhere other than the implementation. A test that recomputes the answer the way the code does passes by construction and protects nothing.

`tdd` is a **reference**, not a driver. It contains the rules of the loop, and something else (you, or [implement](https://aihero.dev/skills-implement)) runs the [session](https://www.aihero.dev/ai-coding-dictionary/session) that applies them.

## When to reach for it

Type `/tdd`, or the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) reaches for it automatically when a task fits: building a feature or fixing a bug test-first, or when you say "red-green-refactor".

| Your situation | Where to go |
| --- | --- |
| A behaviour with defined inputs and outputs (business logic, a request/response contract, a transformation, validation) | `tdd` |
| The behaviour isn't pinned down yet | [to-spec](https://aihero.dev/skills-to-spec), which agrees the test seams before code is written |
| The question is the shape of the interface, not the tests | [codebase-design](https://aihero.dev/skills-codebase-design) |
| You have a [spec](https://www.aihero.dev/ai-coding-dictionary/spec) or [tickets](https://www.aihero.dev/ai-coding-dictionary/ticket) and want the whole build run for you | [implement](https://aihero.dev/skills-implement) |
| You want to review, prune or clean up tests that already exist | `tdd`, through its audit workflow |

## The loop, and the seam it runs at

**Red-green.** Write the failing test, then only enough code to pass it. Do not write code for the test after next. There is no refactor phase in this skill: refactoring belongs to [code-review](https://aihero.dev/skills-code-review), where implementation and review stay separate.

**Vertical slice.** One test at one seam, then the minimal implementation, then repeat. The first cycle is a **tracer bullet** that proves one path end to end. The opposite is horizontal slicing: all the tests first, then all the code. Bulk tests verify *imagined* behaviour, check the shape of things rather than what a user does, and commit you to a test structure before you understand the implementation.

**Pre-agreed seam.** A seam is the public boundary where you observe behaviour without reaching inside. The rule has no exceptions: no test at an unconfirmed seam. In the full chain the seams are agreed earlier, during [to-spec](https://aihero.dev/skills-to-spec); invoked on its own, `tdd` asks you directly and gives each candidate seam a note on what it catches and what it misses.

**The authoring gate.** Before writing each test, the skill names the behaviour it protects, the regression that would break it, why existing coverage does not already catch it, and whether it needs a production seam nothing else uses. For a bug fix, the first red test must fail on the unfixed code for the reason the bug describes.

**The audit.** When the request is to review or prune tests, it follows the audit workflow: read the test, its production owner and its history first, keep discovery read-only, record evidence per candidate, and keep anything that meets the retention bar. With permission to edit, it works in batches by owner, never toward a deletion quota.

## Anti-patterns it is written to prevent

| Anti-pattern | The tell |
| --- | --- |
| Implementation-coupled | The test breaks when you rename an internal function, though behaviour did not change. Mocked internal collaborators, asserted call counts, database queries used to verify instead of the interface. |
| Tautological | The expected value is computed the way the code computes it, so the test passes by construction. Expected values have to come from somewhere else: a known-good literal, a worked example, the spec. |
| Mock drift | The mock returns, raises or writes something the real dependency never would, so the test passes against behaviour that does not exist. |
| Horizontal slicing | A batch of tests landed before any implementation. |

Mocks are for system boundaries only: external APIs, time, randomness, sometimes the filesystem or the database. Never mock your own modules.

## Common questions

**Why doesn't it refactor? The description still says "red-green-refactor".**

Because refactoring lives in [code-review](https://aihero.dev/skills-code-review), and the trigger phrase stays in the description on purpose so saying it still fires the skill. What you get is red-green, with the cleanup reviewed in its own pass.

**It asked me to choose a test seam and I had no idea which to pick.**

The most-reported friction with the skill. Ask for the trade-offs before answering: what does the component-level seam miss that the integration seam catches, and how much slower is it. It is also why the chain agrees seams up front in [to-spec](https://aihero.dev/skills-to-spec), where the whole feature is in view.

**Is it worth running on a trivial change?**

The authoring gate is exactly for that: if there is no behaviour to protect and no independent way to assert it, the honest answer is that the loop has nothing to buy you. Config, wiring, glue and straight CRUD delegation often fall there.

## It's working if

- Each test would survive a rewrite of the internals.
- Expected values are literals or worked examples, not expressions copied from the code.
- The suite grows one behaviour at a time, and every test can name the regression it guards.
- An audit ends with reasons per kept or dropped test, not a count.

## Where it fits

A reference layer under the build flow: [implement](https://aihero.dev/skills-implement) drives it per ticket and [code-review](https://aihero.dev/skills-code-review) checks the result. It leans on [codebase-design](https://aihero.dev/skills-codebase-design) for the module and seam vocabulary. See [ask-matt](https://aihero.dev/skills-ask-matt) for the whole map.
