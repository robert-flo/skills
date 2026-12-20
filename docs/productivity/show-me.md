## What it does

`show-me` explains the current topic visually. Instead of more prose, it picks the smallest medium that makes the shape clear: an indented call tree for control flow, a file tree for ownership, a diff for a change, a Mermaid diagram for interaction, or a focused HTML artifact when the point is a UI, a layout, or a state comparison.

The defining constraint: the visual has to be *about* the topic, not decoration. It uses real labels, real data, and the product's own colors and type when it renders HTML, so the reader recognizes the thing instead of admiring a mockup.

## When to reach for it

Type `/show-me`, or the agent reaches for it when a concept is too dense for paragraphs: a runtime flow, a module boundary, a before/after, a state machine, or a UI decision.

Reach for it when the medium is the problem. For teaching a body of work over time, use [teach](https://aihero.dev/skills-teach). For interview-style pressure on a plan, use [grilling](https://aihero.dev/skills-grilling).

## The medium ladder

It starts at the cheapest visual that works and climbs only when needed:

- text pseudocode or a call tree for logic;
- a shallow file tree for ownership;
- a diff for an existing shape;
- Mermaid for cross-component interaction;
- one HTML file for a dense UI, layout, or state comparison.

The HTML artifact is the last rung, not the first: a diagram that fits in a code block should stay in one.

## Common questions

**Does it write files?**
It can write one focused HTML artifact when the visual needs a browser. Smaller visuals stay inline in the answer.

**Is it a design skill?**
No. It is an explanation skill. It borrows the product's visual language to be legible, but it does not redesign the product.

**How is it different from teach?**
`teach` runs a multi-session teaching workspace with state on disk. `show-me` answers the current question with one visual.

## It's working if

- You understand the shape without reading the prose twice.
- The labels are the real ones from the code, not placeholders.
- The chosen medium is the cheapest one that could carry the idea.

## Where it fits

A standalone reach-for-it-anytime skill, model-invoked. It is the visual companion to [teach](https://aihero.dev/skills-teach) and to any planning skill whose output is hard to hold in text. See [ask-matt](https://aihero.dev/skills-ask-matt) for the whole map.
