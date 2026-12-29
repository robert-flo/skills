## What it does

`ro-spawn-planeador` creates a Planeador Grok Bot from the template at `planeador-bot.md` in `robert-flo/HR-ENGLEAD`. You type the command; the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) never spawns a bot on its own.

The path is already filled. The bot is named `Planeador <subproyecto>` with no date, so several Planeadores can live at once, one per Subproyecto.

## When to reach for it

You invoke this by typing `/ro-spawn-planeador`, and the agent won't reach for it on its own. Reach for it when you want a Planeador for a named Subproyecto.

| Situation | What to type |
| --- | --- |
| A Planeador for a Subproyecto you already named | `/ro-spawn-planeador` |
| A Planeador, but you have not named the Subproyecto | `/ro-spawn-planeador`, then answer the one question |
| A different bot template, or a path you still need to choose | [ro-spawn-bot](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-bot/SKILL.md) |
| An Engineering Lead bot from the same repo | [ro-spawn-lead](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-lead/SKILL.md) |
| A pine_bot from the same repo | [ro-spawn-pine](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-pine/SKILL.md) |
| An Ingeniería poteto bot from the same repo | [ro-spawn-poteto](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-poteto/SKILL.md) |
| A t3code_bot from the same repo | [ro-spawn-t3code](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-t3code/SKILL.md) |

## Filled path, named Subproyecto

The skill is a **shortcut**: it points [ro-spawn-bot](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-bot/SKILL.md) at a known template instead of asking you for a repo and path. The name carries the Subproyecto, not a creation date, so two Planeadores are two Subproyectos, not two versions of the same bot.

After create, the agent lists existing bots whose names start with «Planeador». That list is for you to read. It is not a prompt to delete the others.

## Common questions

**Can I keep more than one Planeador?**

Yes. One per Subproyecto is the intended shape. Listing other Planeadores after create is so you can see what already exists, not so you replace them.

**Do I still pick the template path?**

No. The skill already uses `robert-flo/HR-ENGLEAD` `planeador-bot.md` on that repo's default branch. If you need a different file, use [ro-spawn-bot](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-bot/SKILL.md) and pass the path yourself.

## It's working if

- You typed `/ro-spawn-planeador` and a bot named `Planeador <subproyecto>` exists afterwards.
- If you omitted the Subproyecto, the agent asked once and waited before creating.
- Other Planeadores are still there, and the reply named them with ids instead of offering to delete them.

## Where it fits

`ro-spawn-planeador` is a **reach-for-it-anytime standalone**, a filled-in wrapper around [ro-spawn-bot](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-bot/SKILL.md). Its neighbours are [ro-spawn-lead](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-lead/SKILL.md), [ro-spawn-pine](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-pine/SKILL.md), [ro-spawn-poteto](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-poteto/SKILL.md), and [ro-spawn-t3code](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-t3code/SKILL.md), which do the same job for other templates in the same repo. For the complete map, consult [ask-matt](https://aihero.dev/skills-ask-matt).
