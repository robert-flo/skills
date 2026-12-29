# Productivity

General workflow tools, not code-specific.

## User-invoked

Reachable only when you type them (Claude Code: `disable-model-invocation: true`; Codex: `policy.allow_implicit_invocation: false` in `agents/openai.yaml`).

- **[grill-me](./grill-me/SKILL.md)**: Get relentlessly interviewed about a plan or design until every branch of the design tree is resolved.
- **[handoff](./handoff/SKILL.md)**: Compact the current conversation into a handoff document so another agent can continue the work.
- **[ro-install-pkg](./ro-install-pkg/SKILL.md)**: Audit Arch/AUR package options from a URL, GitHub repo, or query, add to Chezmoi `packages.json`, install, fix Clavis Spotlight/Dock icons, and merge via PR.
- **[ro-post-session-review](./ro-post-session-review/SKILL.md)**: At the end of a work session, critically review what changed, what is missing, ranked next steps, hindsight, and bold ideas, then ask what to do next.
- **[ro-spawn-bot](./ro-spawn-bot/SKILL.md)**: Create a new Grok Bot from a `template.md` in a GitHub repo.
- **[ro-spawn-lead](./ro-spawn-lead/SKILL.md)**: Create an Engineering Lead Grok Bot from `robert-flo/HR-ENGLEAD` `template.md`.
- **[ro-spawn-pine](./ro-spawn-pine/SKILL.md)**: Create the pine_bot Grok Bot (bridge to Pine on Roberto's PC) from `robert-flo/HR-ENGLEAD` `pine-bot.md`.
- **[ro-spawn-planeador](./ro-spawn-planeador/SKILL.md)**: Create a Planeador Grok Bot from `robert-flo/HR-ENGLEAD` `planeador-bot.md`.
- **[ro-spawn-poteto](./ro-spawn-poteto/SKILL.md)**: Create an Ingeniería poteto Grok Bot from `robert-flo/HR-ENGLEAD` `poteto-bot.md`.
- **[ro-spawn-t3code](./ro-spawn-t3code/SKILL.md)**: Create the t3code_bot Grok Bot (bridge to T3 Code over MCP) from `robert-flo/HR-ENGLEAD` `t3code-bot.md`.
- **[ro-to-memo](./ro-to-memo/SKILL.md)**: At the end of a session, gather its changes from evidence and write the memo entry in haku following its memos guide.
- **[ro-to-note](./ro-to-note/SKILL.md)**: Turn a work session into a customer-facing guide or feature note in the haku vault.
- **[ro-to-runbook](./ro-to-runbook/SKILL.md)**: Create or update a living architecture and operations runbook with Mermaid diagrams and MOCs in the haku vault.
- **[teach](./teach/SKILL.md)**: Teach the user a new skill or concept over multiple sessions, using the current directory as a stateful teaching workspace.
- **[to-questionnaire](./to-questionnaire/SKILL.md)**: Turn a decision you can't answer alone into a Markdown questionnaire for the one person who can (filled in async, or together over a meeting).
- **[wait-what](./wait-what/SKILL.md)**: Fire this the moment a message doesn't land. The agent re-pitches it with the context you're missing, in plain English, using your `GLOSSARY.md` vocabulary.

## Model-invoked

Model- or user-reachable (rich trigger phrasing so the model can reach for them).

- **[grilling](./grilling/SKILL.md)**: Interview the user relentlessly about a plan, decision, or idea until every branch of the design tree is resolved.
- **[ro-restate-goals](./ro-restate-goals/SKILL.md)**: Restate the user's goals and problem before acting, stopping for a short confirmation before starting work.
- **[writing-for-agents](./writing-for-agents/SKILL.md)**: Writing documents for agents: skills, AGENTS.md/CLAUDE.md, and any doc an agent reaches by a pointer.
- **[show-me](./show-me/SKILL.md)**: Explain the current topic visually with concise diagrams, code-shape sketches, and focused HTML artifacts.
