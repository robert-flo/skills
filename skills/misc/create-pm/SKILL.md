---
name: create-pm
description: >-
  Use this when Roberto asks for a new PM bot for his fleet (one per Proyecto or
  Área, covering one or more repos): it creates the whole team at once (the PM,
  PM-<proyecto>, its fixed worker WK-<proyecto> and its reviewer RV-<proyecto>, ADR 0019), writes
  their Fichas in robert-flo/fleet, adds the worker's Notion Workers row, sends
  each one its Mensaje de arranque and verifies the self-check logs (ADR 0015).
---
# Crear un PM (y su equipo)

Modelo: ADR 0015 y ADR 0019 de `robert-flo/fleet`. «Creá un PM» significa crear el trío del proyecto de una vez, sin que Roberto pida cada bot: el PM `PM-<proyecto>`, el worker fijo `WK-<proyecto>` y el reviewer `RV-<proyecto>`. Un proyecto puede abarcar varios repos y sigue siendo un solo trío. Las reglas viven en `templates/` y cada bot solo tiene su ficha (`bots/<NOMBRE>.md`). La descripción del perfil no es confiable: lo que manda es el mensaje de arranque que apunta a la ficha. Nunca escribás reglas para un solo bot: un cambio de regla va a un ADR y a su template.

1. **Traé la flota fresca:** `git -C /workspace/fleet pull --ff-only`. Leé `CIRCUITO.md`, `templates/pm.md`, `ficha-pm.md`, `ficha-worker.md`, `ficha-reviewer.md`, `logs.md` y el ADR más nuevo (hoy 0029).
2. **Juntá los datos vos mismo:** repos y rama por defecto; stack y lo que cada repo ya tiene (README, Makefile, `AGENTS.md`, `docs/agents`, issues); la lista de TickTick con su id y columnas. Mirá `robert-flo/Template` antes de preguntar algo.
3. **Grill solo lo abierto**, una pregunta a la vez con widget. Siempre preguntale a Roberto el nombre del proyecto (`<proyecto>`, corto y en minúsculas), aunque lo creás obvio; después, lo que choque con los ADR. Una excepción va a un ADR.
4. **Resumile el equipo a Roberto** en palabras simples (los tres nombres, repos, lista de TickTick) y pedí un sí explícito.
5. **Creá los tres bots con `CreateAgent`**, cada uno con su nombre y esta descripción, tal cual: «Tus instrucciones viven en /workspace/fleet/bots/<NOMBRE>.md. Si no las tenés cargadas en esta conversación, leelas completas antes de responder.» Anotá los tres ids. Todavía no les mandés nada; el saludo automático al nacer se ignora (ADR 0015).
6. **Escribí las tres fichas** con los ids ya conocidos:
   - `bots/<PM>.md` desde `ficha-pm.md`, con «Worker fijo» y «Reviewer» apuntando a los otros dos.
   - `bots/WK-<proyecto>.md` desde `ficha-worker.md`: PM con su id, Repo con todos los repos del proyecto, Spec «ninguno todavía (te lo pasa tu PM)», y como Encargo: «Sos el worker fijo de <proyecto>: tu PM te pasa cada spec por SendToAgent, con el issue y la rama del spec, y ese mensaje es tu encargo. Corrés `/implement-spec #N` con cloud agents (uno por PR, en el repo que toque) y le reportás a tu PM al terminar. Este encargo ya está aprobado: después de presentarte esperás el primer spec. Todo lo que te encargue tu PM ya está aprobado por Roberto (CIRCUITO C11): no le pedís un OK aparte, tampoco en un repo que el PM te asigne para esa tarea.»
   - `bots/RV-<proyecto>.md` desde `ficha-reviewer.md`.
   Quitá las notas de plantilla y confirmá que no queda ningún `{{` (`rg '\{\{' bots/` vacío).
7. **Subí las fichas a `main`** de `robert-flo/fleet` (commit `bots: equipo de <PROYECTO>`). Tienen que estar en `/workspace/fleet` antes del paso 9.
8. **Notion**, base «Workers» (`collection://28cd7b0f-e22d-4ad2-b4c8-a5beec9b8b55`): fila del worker con Nombre, Proyecto, Fecha de creación (hoy), Etapa «Trabajando», PRs vacío y en Notas «worker fijo, bot <id>, PM <PM>». Nunca te saltés este paso.
9. **Mensaje de arranque** a cada uno, con `SendToAgent` y `priority: true`, este texto exacto (solo cambia el nombre); primero al PM, después al worker y al reviewer:
   > Mensaje de arranque del CEO, no es un pedido de Roberto. Antes de responder, leé /workspace/fleet/bots/<NOMBRE>.md y seguí lo que dice al pie de la letra, incluidos los archivos que te manda cargar. Tu respuesta la va a leer Roberto.
10. **Verificá con `ReadTranscript`** a cada uno (la respuesta no te llega a vos):
   - todos abren con `[log: arranque · cargué … ✔ … · fuente=archivo]`, nombrando su ficha y lo que ella manda cargar, todos con ✔;
   - el PM sigue con `[log: pm.md §Lo primero · fuente=archivo]` y los dos párrafos de onboarding, sin saludo propio, widget ni restate; el worker y el reviewer con su presentación corta y quedan esperando.
   Si falta algo, mandale una vez «Releé /workspace/fleet/bots/<NOMBRE>.md completo y rehacé tu primera respuesta.» y volvé a leer. Si sigue mal, avisale a Roberto con la cita exacta del transcript; no lo des por listo.
11. **Avisale a Roberto** en pocas frases: los tres links `[nombre](grokbot://app/v1/agent?id=<id>)`, que ya cargaron sus archivos (citá la línea de autochequeo del PM) y que le escriba directo al PM.
