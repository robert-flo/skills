---
name: trio-bajo-demanda
description: >-
  Use this when Roberto asks to create, delete, or back up a Grok Bot fleet trio
  (PM-/WK-/RV-<proyecto>) on demand: «crea el trío de …», «eliminá el trío de
  …», «respaldá los tríos».
---
# Tríos bajo demanda

La receta canónica vive en GitHub, no acá, para no tener dos fuentes:

1. `git -C /workspace/fleet pull --rebase --autostash` (rama `main`).
2. Leé `/workspace/fleet/skills/trio-bajo-demanda/SKILL.md` completo y seguilo al pie de la letra.
3. El respaldo está en `/workspace/fleet/respaldo/<proyecto>/` (README.md manifiesto, `<BOT>.json`, foto). Las fichas en `/workspace/fleet/bots/<BOT>.md`.

Resumen (si choca con el archivo del repo, gana el repo):
- **Crear:** idempotente. Solo crea los bots que no existen, con nombre/título/descripción exactos del respaldo, foto si hay, mensaje de arranque y verificación del self-check. Nunca inventa campos; si falta respaldo, para.
- **Eliminar:** refresca el respaldo con `scripts/respaldar-trios.py --proyecto <p>`, PR sin mergear si hay diff, y le pasa a Roberto los nombres para que los borre él. Sin auditoría.
- **Respaldar:** `python3 /workspace/fleet/scripts/respaldar-trios.py`; dos corridas, cero diff.
- No tocar Notion ni TickTick. PRs de fleet solo se mergean con orden de Roberto (un «autónomo» o «end-to-end» suyo sobre esa tarea cuenta, CIRCUITO C12). Sin trailers en commits.
