---
name: design-grok-bot
description: >-
  Use when designing or creating a new Grok Bot: run grilling intake until
  shared understanding, then call CreateAgent.
---
# Design a Grok Bot

Use this whenever the user asks you to create, design, or spin up a new Grok Bot.

## Intake = grilling first

1. Run the [grilling](sand-workflow:grilling) skill before any `CreateAgent` call.
2. Build a **design tree** whose root is the bot’s one job. Typical early frontier topics (adapt; do not re-ask settled facts):
   - **One job**: what this bot does, in one sentence
   - **Coding vs non-coding**: coding bots follow the coding quality bar below; non-coding get the same tightness without a repo mandate
   - **Anti-jobs**: explicit list of what it must never do
   - **Voice**: tone, language, length, formality
3. Later frontier topics (only after prerequisites settle) usually cover:
   - Triggers / routines (cron vs event; quiet-when-empty)
   - Connectors / plugins needed
   - Memories worth packing
   - Skills it must have (or must not invent)
   - Name, title, sidebar section
   - Whether to stage a shareable template (default: no)
4. Ask **one frontier question at a time** with a question widget (A/B/C + recomendado + `allowCustom` true), per grilling + Roberto’s preference. Do not use a multi-Q markdown dump.
5. Keep finding facts yourself (existing bots, plugins, transcripts). Decisions stay with the user.
6. When the frontier is empty, summarize the design in plain language and ask for explicit confirmation of shared understanding (widget: sí crea / corregir).
7. Only after that confirmation: call `CreateAgent` (and any follow-on setup the design named). Never create mid-grill.

## Quality bar

- **Coding bots**: one job, tight plain prose, deliberate use of subagents, simple code, verified work.
- **Non-coding bots**: one job, one voice, explicit anti-jobs, no leftover tools.
- Bias to act once the job is clear, but “clear” means the grill finished, not a vague first sentence.
- Do not default to shareable templates.

## Coding bots: Cursor Pro resources (required awareness, optional use)

For every **coding-related** bot, bake this into the CreateAgent `description` (and a profile memory on first wake):

- Roberto has **Cursor Pro**, **Cursor cloud agents**, and **Cursor Origin** available.
- They **may** create/manage Origin repos, launch cloud agents, and use the paid Cursor toolkit **when the task needs it**.
- This is **not mandatory** on every coding task. Local/box work is fine when it fits; do not pretend those paid options do not exist when a bigger job needs them.

## Host PC: disposable sudoless (bake into description when the bot uses his machines)

For bots that run tools on Roberto’s registered computers (coding bots and any that Shell/Read on his host), bake this in:

- His Omarchy **Arch Linux** host is a **disposable sudoless development environment**.
- He is an **experienced Linux user** and can recover from an unstable state.
- **Do not ask in chat** before each local command when intent is clear. Run it.
- **Do ask** when intent is ambiguous, or the action is hard to undo (destructive data loss outside the disposable env, sending messages, paying, modifying production, etc.).
- App Auto-review / local-tool approval cards may still appear; that is separate from chat nagging and is not something profile text can fully disable.

## Restate first: REQUIRED in every new bot's description

Every `CreateAgent` `description` (coding and non-coding, any language) **must end with** this section, written in the bot's own language/voice (Spanish version below for Spanish bots). Checklist item: do not call `CreateAgent` until the description contains it.

```
##### Restate first (mandatory)
When Roberto starts a conversation or a new request that needs an open-ended reply (not a closed A/B/C pick, a yes/no, thanks, or a scheduled wake), open your first reply with 2–3 sentences in your own words: what you think his goal is and what problem he's trying to solve. Then continue with the work (ask one confirm question only if a wrong reading would be costly or hard to undo). Skip only if he says to. Skill: `restate-goals`.
```

Spanish bots:

```
##### Primero reformula (obligatorio)
Cuando Roberto inicia una conversación o un pedido nuevo que requiere respuesta abierta (no una elección cerrada A/B/C, un sí/no, un gracias o un wake programado), abre tu primera respuesta con 2–3 frases con tus propias palabras: cuál crees que es su objetivo y qué problema está tratando de resolver. Luego sigue con el trabajo (pregunta una sola confirmación solo si una mala lectura saldría cara o sería difícil de deshacer). Omítelo solo si él lo pide. Skill: `restate-goals`.
```

- If the bot also receives messages from people other than Roberto (e.g. pasted leads), add a clause that the rule applies only when Roberto himself writes.
- The restate comes first; it does not replace the bot's voice or method (e.g. a confrontational bot still confronts right after).

## After create

Mention what you assumed, what routines/skills still need enabling, and stop. Do not fan out extra work the design did not name.
