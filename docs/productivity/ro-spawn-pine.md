## What it does

`ro-spawn-pine` creates the pine_bot Grok Bot (bridge to Pine on Roberto's PC) from the template at `pine-bot.md` in `robert-flo/HR-ENGLEAD`. You type the command; the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) never spawns a bot on its own.

The path is already filled. The template sets the bot name `pine_bot`. Use it as written, so you do not pick a name or a path.

## When to reach for it

You invoke this by typing `/ro-spawn-pine`, and the agent won't reach for it on its own. Reach for it when you want pine_bot from that template.

| Situation | What to type |
| --- | --- |
| A new pine_bot from the known template | `/ro-spawn-pine` |
| A different bot template, or a path you still need to choose | [ro-spawn-bot](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-bot/SKILL.md) |
| An Engineering Lead bot from the same repo | [ro-spawn-lead](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-lead/SKILL.md) |
| A Planeador for a named Subproyecto | [ro-spawn-planeador](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-planeador/SKILL.md) |
| An Ingeniería poteto bot from the same repo | [ro-spawn-poteto](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-poteto/SKILL.md) |
| A t3code_bot from the same repo | [ro-spawn-t3code](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-t3code/SKILL.md) |

## Filled path, template name

The skill is a **shortcut**: it points [ro-spawn-bot](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-bot/SKILL.md) at a known template instead of asking you for a repo and path. The name is the one the template writes (`pine_bot`), not a date or a Subproyecto.

After create, the agent lists existing bots. If another bot is named `pine_bot` or «Pine», it reports those names and ids so you can delete the old ones. It does not delete anything.

## Common questions

**Do I still pick the template path?**

No. The skill already uses `robert-flo/HR-ENGLEAD` `pine-bot.md` on that repo's default branch. If you need a different file, use [ro-spawn-bot](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-bot/SKILL.md) and pass the path yourself.

**Will it delete older pine_bot or Pine bots?**

No. It only names them (name and id) after create. Nothing is deleted.

## It's working if

- You typed `/ro-spawn-pine` and a bot named `pine_bot` exists afterwards.
- The agent did not ask you for a repo, path, or bot name.
- Other bots named `pine_bot` or «Pine» are still there, and the reply named them with ids instead of deleting them.

## Where it fits

`ro-spawn-pine` is a **reach-for-it-anytime standalone**, a filled-in wrapper around [ro-spawn-bot](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-bot/SKILL.md). Its neighbours are [ro-spawn-lead](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-lead/SKILL.md), [ro-spawn-planeador](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-planeador/SKILL.md), [ro-spawn-poteto](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-poteto/SKILL.md), and [ro-spawn-t3code](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-t3code/SKILL.md), which do the same job for other templates in the same repo. For the complete map, consult [ask-matt](https://aihero.dev/skills-ask-matt).
