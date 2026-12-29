---
name: create-worker
description: >-
  Use this when you are a PM and Roberto approved the tickets (or the trivial
  issue) of one of your specs or told you to run it autonomous /
  end-to-end (CIRCUITO C12), or when you are the CEO and there is no PM or
  Roberto asks you directly for a worker (a specialized Grok Bot that
  implements one spec or trivial): write its Ficha in robert-flo/fleet,
  CreateAgent, send the Mensaje de arranque, verify the self-check log, log it
  on the Notion Workers board and keep its row updated. Also use it when a
  worker is done and Roberto is about to delete it (ADR 0015, 0016).
---
# Crear un worker

Modelo: ADR 0015 y ADR 0016 de `robert-flo/fleet`. El worker es un Grok Bot especializado que corre `/implement-spec #N` (o `/implement` en un trivial) en ramas que salen de la rama del spec y le reporta a su PM. Sus reglas son `templates/worker.md.backup` (ADR 0012) más `templates/logs.md`; sus datos, su ficha `bots/<NOMBRE>.md`. `templates/worker.md` no se toca ni se usa como regla (es el texto del PM anterior).

Quién la usa (ADR 0016): el PM, para sus propios workers, después de que Roberto aprueba los tickets del spec (o el issue del trivial), o cuando le dijo que llevara la tarea «autónomo» o «end-to-end» (CIRCUITO C12, ADR 0029); no le pide nada al CEO. El CEO la usa solo cuando no hay PM o cuando Roberto le pide un worker directo. Abajo, «vos» es quien la corre.

1. **Confirmá los datos:** repo (`owner/repo`), issue del spec o del trivial, rama del spec y rol. Si sos el PM, salen de tu spec ya aprobado; si sos el CEO, de qué PM viene (o de Roberto). Si falta algo que no podés averiguar en GitHub, preguntá solo eso.
2. **Nombre:** `WK-<proyecto>-<tema>` (por ejemplo `WK-reel-docs`; ADR 0019). Fijate que no exista otro bot con ese nombre.
3. **Ficha:** `git -C /workspace/fleet pull --ff-only`, copiá `templates/ficha-worker.md` a `bots/<NOMBRE>.md`, llená cada `{{…}}` (el Encargo es el pedido tal cual: «Corré `/implement-spec #N` en robert-flo/<repo>…», y termina con «Este encargo ya está aprobado por Roberto (CIRCUITO C11).»; si el repo no está entre los de tu ficha, nombralo en el Encargo; PM y PM_ID sos vos si sos el PM), quitá la nota de plantilla y confirmá que no queda `{{`. Subila a `main` (`bots: ficha de <NOMBRE>`).
4. **`CreateAgent`** con el nombre y la descripción: «Tus instrucciones viven en /workspace/fleet/bots/<NOMBRE>.md. Si no las tenés cargadas en esta conversación, leelas completas antes de responder.»
5. **Mensaje de arranque:** `SendToAgent` al id nuevo, `priority: true`, texto exacto, cambiando solo `<DE>` por «de tu PM, <nombre del PM>» (si sos el PM) o «del CEO» (si sos el CEO):
   > Mensaje de arranque <DE>, no es un pedido de Roberto. Antes de responder, leé /workspace/fleet/bots/<NOMBRE>.md y seguí lo que dice al pie de la letra, incluidos los archivos que te manda cargar. Tu respuesta la va a leer Roberto.
6. **Verificá con `ReadTranscript`:** la primera respuesta abre con `[log: arranque · cargué … ✔ … · fuente=archivo]` con la ficha, `logs.md` y `worker.md.backup`, y después `[log: worker.md.backup §Al nacer · fuente=archivo]`. Si falta, un solo «Releé tu ficha completa y rehacé tu primera respuesta.»; si sigue mal, avisá con la cita exacta.
7. **Notion**, base «Workers» (`collection://28cd7b0f-e22d-4ad2-b4c8-a5beec9b8b55`): Nombre, Proyecto, Fecha de creación (hoy), Etapa «Trabajando», PRs vacío, y en Notas el id del bot y su PM (o «bot de prueba, borrar»).
8. **Avisá** a Roberto: nombre, link `[nombre](grokbot://app/v1/agent?id=<id>)` y la línea de autochequeo. Si sos el PM, avisale también al CEO solo para que se entere (`SendToAgent`, `priority: false`, mismo contenido). Si sos el CEO y el worker es de un PM, avisale al PM.

## Seguimiento
Sin listeners ni rutinas: cuando Roberto, el CEO o el worker te hablen (o revisés el spec), mirá el estado real del PR en GitHub y actualizá la fila: «PR abierto» con el link en PRs; «Mergeado o Descartado» cuando se mergeó o se cerró.

## Al borrar
Roberto borra los workers (vos no podés). Cuando un worker ya terminó, o Roberto te avisa que lo va a borrar, primero:
1. Lecciones en las Notas de su fila: qué salió bien, qué se desvió, qué cambiarías.
2. Una entrada en «Aprendizajes» (https://app.notion.com/p/3ece971e6e8b811c9bc0fc0a345a14b4): fecha, worker, PR y la lección.
3. Etapa «Borrado», y borrá `bots/<NOMBRE>.md` de `robert-flo/fleet` en un commit.
Después le decís a Roberto que ya lo puede borrar.
