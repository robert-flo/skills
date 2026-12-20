## What it does

`impeccable` handles frontend interface work: designing a screen, critiquing an existing one, or polishing it. It covers hierarchy, layout, typography, color, motion, UX copy, accessibility, responsive behavior, edge cases, and capturing a design system as tokens or a `DESIGN.md`.

The defining constraint: it treats the interface as a system, not a coat of paint. A review is not "this looks nice", it is whether the hierarchy survives the empty state, the long label, the narrow window, and the keyboard.

## When to reach for it

Type `/impeccable`, or the agent reaches for it automatically when the task is UI work: websites, landing pages, dashboards, product UI, components, forms, settings, onboarding, empty states, or native mobile screens.

Reach for it when the problem is the interface itself. For throwaway UI variations that answer a design question, use [prototype](https://aihero.dev/skills-prototype). For explaining a dense concept visually, use [show-me](https://aihero.dev/skills-show-me).

## Prerequisites

A frontend codebase to work in. Some of its scripts drive a live browser for inspection, which needs the matching browser tooling available.

## The design pass

The skill reads the product before it writes anything: existing colors, type scale, spacing, components, and the vocabulary the interface already uses. Then it decides the shape, the smallest structure that carries the intent, and only after that the surface details.

It is equally useful in the opposite direction. "Make this bolder" and "make this quieter" are the same job: finding the one element that should carry the weight and removing the competition around it.

## Common questions

**Is it only for greenfield design?**
No. It audits, simplifies, hardens, animates, and fixes existing interfaces. A review of a messy screen is as much its job as a new one.

**Does it work outside a UI repo?**
It can write and critique HTML artifacts anywhere, but its real value is in a frontend codebase with real components and data.

**How is it different from prototype?**
`prototype` builds something throwaway to answer a question. `impeccable` improves the thing you are going to keep.

## It's working if

- The critique names specific elements and the decision behind them, not vague taste.
- Edge states (empty, loading, error, long text) are covered, not just the happy path.
- The result still matches the product's existing visual language unless the task was to change it.

## Where it fits

A standalone discipline for interface work, model-invoked so it arrives when a UI task does. It pairs with [prototype](https://aihero.dev/skills-prototype) when a design question needs throwing away, and with [show-me](https://aihero.dev/skills-show-me) when the result needs to be explained. See [ask-matt](https://aihero.dev/skills-ask-matt) for the whole map.
