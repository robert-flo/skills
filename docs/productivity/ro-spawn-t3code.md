## What it does

`ro-spawn-t3code` creates the t3code_bot Grok Bot (bridge to T3 Code over MCP) from the template at `t3code-bot.md` in `robert-flo/HR-ENGLEAD`. You type the command; the [agent](https://www.aihero.dev/ai-coding-dictionary/agent) never spawns a bot on its own.

The path is already filled. The template sets the bot name `t3code_bot`. Use it as written, so you do not pick a name or a path.

## When to reach for it

You invoke this by typing `/ro-spawn-t3code`, and the agent won't reach for it on its own. Reach for it when you want t3code_bot from that template.

| Situation | What to type |
| --- | --- |
| A new t3code_bot from the known template | `/ro-spawn-t3code` |
| A different bot template, or a path you still need to choose | [ro-spawn-bot](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-bot/SKILL.md) |
| An Engineering Lead bot from the same repo | [ro-spawn-lead](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-lead/SKILL.md) |
| A Planeador for a named Subproyecto | [ro-spawn-planeador](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-planeador/SKILL.md) |
| An Ingeniería poteto bot from the same repo | [ro-spawn-poteto](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-poteto/SKILL.md) |
| A pine_bot from the same repo | [ro-spawn-pine](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-pine/SKILL.md) |

## Filled path, template name

The skill is a **shortcut**: it points [ro-spawn-bot](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-bot/SKILL.md) at a known template instead of asking you for a repo and path. The name is the one the template writes (`t3code_bot`), not a date or a Subproyecto.

After create, the agent lists existing bots. If another bot is named `t3code_bot` or «T3 Code», it reports those names and ids so you can delete the old ones. It does not delete anything.

## Common questions

**Do I still pick the template path?**

No. The skill already uses `robert-flo/HR-ENGLEAD` `t3code-bot.md` on that repo's default branch. If you need a different file, use [ro-spawn-bot](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-bot/SKILL.md) and pass the path yourself.

**Will it delete older t3code_bot or T3 Code bots?**

No. It only names them (name and id) after create. Nothing is deleted.

## It's working if

- You typed `/ro-spawn-t3code` and a bot named `t3code_bot` exists afterwards.
- The agent did not ask you for a repo, path, or bot name.
- Other bots named `t3code_bot` or «T3 Code» are still there, and the reply named them with ids instead of deleting them.

## Where it fits

`ro-spawn-t3code` is a **reach-for-it-anytime standalone**, a filled-in wrapper around [ro-spawn-bot](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-bot/SKILL.md). Its neighbours are [ro-spawn-lead](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-lead/SKILL.md), [ro-spawn-pine](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-pine/SKILL.md), [ro-spawn-planeador](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-planeador/SKILL.md), and [ro-spawn-poteto](https://github.com/robert-flo/skills/blob/personal/skills/productivity/ro-spawn-poteto/SKILL.md), which do the same job for other templates in the same repo. For the complete map, consult [ask-matt](https://aihero.dev/skills-ask-matt).
