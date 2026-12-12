---
name: ro-spawn-bot
description: "Create a new Grok Bot from a bot definition file (template.md) in a GitHub repo. Use when the user names a repo and template path and wants a bot created from it."
disable-model-invocation: true
---

# Spawn a Grok Bot

Create a Grok Bot from a `template.md` that lives in a GitHub repo. Input: the repo and path of the template (for example `robert-flo/HR-ENGLEAD template.md`).

## Steps

1. **Read the whole template with `gh`.** Never slice it: no line ranges, no `head`, no partial API. If the user did not give `owner/repo` and path, ask once and stop. Use the repo's default branch unless they named another.

   ```bash
   gh api -H "Accept: application/vnd.github.raw" "repos/<owner>/<repo>/contents/<path>"
   ```

   URL-encode the path. The response must be the full file.

2. **Find the creation section** titled «Cómo crear este bot», or the equivalent section that tells you how to create this bot. Follow it literally:
   - the bot **name** rule (for example the given name plus the creation date)
   - the **single profile text**, assembled exactly as that section says (word for word, headings kept)
   - what **not** to put in the profile

   Do not invent extra profile material. Do not ask for choices the template already resolves.

3. **Create the bot** with the creation tool. It accepts only a **name** and **one profile text**. It cannot set another bot's memory or avatar; those come from the profile and from the new bot's own startup.

4. **Verify** the created bot's name, and that its profile matches the assembled text.

5. **Send the first message** the template specifies (for example `Arrancá.`) so the bot runs its startup.

6. **If something blocks, is unclear, or creation fails**, ask the user before continuing. Never fail silently.

7. **Report** the bot's name, a link or id, and anything that did not fit (fields the tool cannot set, skipped steps, mismatches you could not fix).
