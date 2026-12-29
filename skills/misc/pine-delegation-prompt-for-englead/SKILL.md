---
name: "Pine delegation prompt for englead"
description: "Use when delegating a task to Roberto's local Pine instance (englead@pc) over SSH: defines POST /peers/chat transport (field \"text\") and enforces sending the official filled-in HR-ENGLEAD prompt template (docs/delegacion.md + plantillas/prompt-{os,wk,rv}.md)."
---
# Pine delegation to englead@pc (HR-ENGLEAD transport)

Use this skill alongside `pine-peer-ssh` when delegating a coding, oneshot, or review task to Roberto's local Pine instance (`englead@pc`, permanently in `bypass` mode).

## Single source of truth

`robert-flo/HR-ENGLEAD` owns all delegation rules and prompt formats:
- Process and profiles: `docs/delegacion.md`
- Official prompt templates: `plantillas/prompt-os.md`, `plantillas/prompt-wk.md`, `plantillas/prompt-rv.md`
- Pine-specific bridge notes: `agents-pine.md`

Never invent a shortened prompt wrapper or a parallel response format. Always send the filled-in official template from `plantillas/`.

## Transport (`POST /peers/chat`)

1. Send directly to `englead@pc` (never nest under `main@pc`):
   - Endpoint: `POST http://127.0.0.1:7463/peers/chat`
   - Auth header: `Authorization: Bearer $(cat /workspace/pine-home/data/http-token)` (never print or echo the token)
   - JSON body:
     ```json
     {
       "peer": "pc",
       "agent": "englead",
       "session": "<repo>-<issue>",
       "title": "<REPO> #<N> (<ORA-key>)",
       "text": "<transport header + filled template>",
       "wait": false
     }
     ```
   - The message field **must** be `"text"` (not `"message"`, which fails with HTTP 400 `text or attachments required`).

## Prompt construction

1. Read `plantillas/prompt-<os|wk|rv>.md` from `robert-flo/HR-ENGLEAD` (`main`).
2. Fill every placeholder cleanly according to `docs/delegacion.md` and `docs/openboard.md`:
   - `Carril: D-0<d>-ORA-<n>-C_<cc> · <OS|WK|RV> — <tarea corta>`
   - Branch: `issue/<n>-<slug>` (OS / Trivial con RV) or `specs/<n>-<slug>` (WK)
   - Author: `Roberto Flores <25asab015@ujmd.edu.sv>`, zero tool/agent signatures (`Sin firma`)
   - Keep step 5 (`pr` skill + exact fallback), `## Límites duros`, `## Respuesta final`, `Cierre:`, and `gh pr comment` intact.
3. Prepend only this 2-line Pine transport header before the filled template:

```markdown
Transporte Pine (`englead@pc`, modo bypass): no te frenés en el Saludo. Actualizá `HR-ENGLEAD` con `git pull --ff-only`, creá un worktree nuevo para la rama `<rama>` desde `origin/main` (nunca en el checkout compartido) y ejecutá exactamente el encargo de abajo.
```

## Watching for completion

- Do not create a 5-minute polling routine.
- Create a native GitHub `pr-opened` routine on the target repo (`userAllowlist: ["robert-flo"]`) that stays quiet on unrelated PRs, deletes itself (`watch_finished`) when the target PR opens, and wakes you to review and merge.
