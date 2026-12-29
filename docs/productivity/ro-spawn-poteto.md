## What it does

`ro-spawn-poteto` creates an Ingeniería poteto Grok Bot from the template at `poteto-bot.md` in `robert-flo/HR-ENGLEAD`. You type the command; the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) never spawns a bot on its own.

The path is already filled. The bot is named `Ingeniería poteto AAAA-MM-DD` with the creation date in America/El_Salvador, so you do not pick a name or a path.

## When to reach for it

You invoke this by typing `/ro-spawn-poteto`, and the agent won't reach for it on its own. Reach for it when you want a dated Ingeniería poteto bot from that template.

| Situation | What to type |
| --- | --- |
| A new Ingeniería poteto from the known template | `/ro-spawn-poteto` |
| A different bot template, or a path you still need to choose | [ro-spawn-bot](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-bot/SKILL.md) |
| An Engineering Lead bot from the same repo | [ro-spawn-lead](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-lead/SKILL.md) |
| A pine_bot from the same repo | [ro-spawn-pine](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-pine/SKILL.md) |
| A Planeador for a named Subproyecto | [ro-spawn-planeador](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-planeador/SKILL.md) |
| A t3code_bot from the same repo | [ro-spawn-t3code](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-t3code/SKILL.md) |

## Filled path, dated name

The skill is a **shortcut**: it points [ro-spawn-bot](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-bot/SKILL.md) at a known template instead of asking you for a repo and path. The name carries today's date, not a Subproyecto, so two Ingeniería poteto bots are two creation days.

After create, the agent lists existing bots whose names start with «Ingeniería poteto». That list is for you to read. It is not a prompt to delete the others.

## Common questions

**Do I still pick the template path?**

No. The skill already uses `robert-flo/HR-ENGLEAD` `poteto-bot.md` on that repo's default branch. If you need a different file, use [ro-spawn-bot](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-bot/SKILL.md) and pass the path yourself.

**Will it delete older Ingeniería poteto bots?**

No. It only names them (name and id) after create. Nothing is deleted.

## It's working if

- You typed `/ro-spawn-poteto` and a bot named `Ingeniería poteto AAAA-MM-DD` exists afterwards, with today's date in America/El_Salvador.
- The agent did not ask you for a repo, path, or bot name.
- Other Ingeniería poteto bots are still there, and the reply named them with ids instead of offering to delete them.

## Where it fits

`ro-spawn-poteto` is a **reach-for-it-anytime standalone**, a filled-in wrapper around [ro-spawn-bot](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-bot/SKILL.md). Its neighbours are [ro-spawn-lead](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-lead/SKILL.md), [ro-spawn-pine](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-pine/SKILL.md), [ro-spawn-planeador](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-planeador/SKILL.md), and [ro-spawn-t3code](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-t3code/SKILL.md), which do the same job for other templates in the same repo. For the complete map, consult [ask-matt](https://aihero.dev/skills-ask-matt).
