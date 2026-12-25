---
name: ro-to-runbook
description: "Crear o actualizar un runbook vivo de arquitectura y operación en haku con Mermaid y MOCs. Usar solo cuando Roberto la invoque a mano con /ro-to-runbook."
disable-model-invocation: true
---

# ro-to-runbook

Crea o actualiza en sitio un **Runbook** vivo de arquitectura y operación (con Mermaid, decisiones, procedimiento reproducible, verificación y MOC cuando corresponda) dentro del **Cuaderno canónico** `haku-os/haku`.

## Pasos

1. **Ubicar `haku-os/haku` y leer la guía.** Localizá el repo (en PC: `/z-home-repos/repos/haku/master` o el worktree activo; en la nube: clon local de `haku-os/haku`). Leé completo [`RUNBOOK-GUIDE.md`](./RUNBOOK-GUIDE.md), `AGENTS.md` de `haku` y el árbol actual de `vault/notes/` para decidir si corresponde actualizar un runbook existente en sitio o crear uno nuevo. Si falta la guía o el repo, pará y decilo en una línea.

2. **Juntar evidencia real de toda la sesión completa** (nunca de memoria y **no solo el cambio más reciente**):
   - revisá toda la conversación desde el inicio (incluido el resumen de contexto si hubo compactación);
   - `git log` y `git diff` de cada repo tocado (incluidos cambios sin commitear);
   - PRs, issues, configuraciones y comandos reales verificados en esta conversación;
   - notas y MOCs ya existentes en `vault/notes/` para evitar duplicados, respetar enlaces `[[...]]` y no romper URLs publicadas.

3. **Definir ruta estable y alcance (alinear huecos si faltan).** Determiná:
   - dominio: `haku-os` o `kaku-app`;
   - si se actualiza un runbook existente en sitio o nace un archivo nuevo;
   - ruta bajo `vault/notes/` (en Daybook el filename sin `.md` es el título público y la ruta relativa fija la URL permanente, así que evitá renombrar archivos ya publicados);
   - si conviene crear o actualizar un MOC que lo enlace (sin inventar jerarquías rígidas por adelantado).
   Si faltan decisiones reales sobre alcance o ruta, hacé de 1 a 3 preguntas cortas con tu opción recomendada marcada y esperá respuesta. Si ya está todo claro, seguí directo al paso 4.

4. **Presentar el borrador completo y frenar.** Mostrá en el chat:
   - la ruta exacta en `vault/notes/` (indicando si es nuevo o actualización en sitio);
   - el frontmatter y el cuerpo completo siguiendo `RUNBOOK-GUIDE.md` (con diagrama Mermaid, decisiones, procedimiento reproducible y verificación);
   - el cambio propuesto al MOC si aplica.
   Detenete a esperar la aprobación explícita de Roberto antes de escribir archivos, hacer commit, abrir PR o desplegar.

5. **Escribir y verificar (solo tras aprobación):**
   - Trabajá en una rama auxiliar (nunca commits directos a `master`).
   - Creá o actualizá en sitio el runbook y su MOC usando `[[wikilinks]]` nativos (nunca URIs `obsidian://`).
   - Confirmá privacidad (cero repos privados, inventarios internos ni secretos) y frontmatter Daybook.
   - Si el entorno soporta build local (`make build` o `npm run build`), compilá y comprobá que el HTML exista en `public/en_US/notes/`.
   - En PC, asegurate de que haya una vista previa local arriba (`make dev` en `http://localhost:8787` o `make serve` en `http://localhost:1313`) si nada escucha ya en esos puertos.
   - Dejá el archivo sin commit, PR ni deploy salvo aprobación explícita.

6. **Publicar (ejecutá únicamente la acción que Roberto pida):**
   - **Si pide PR:** abrí el PR a `master` sin firma de herramientas ni `Co-authored-by` de agentes, y frená sin mergear.
   - **Si pide merge:** mergeá con squash usando `--delete-branch --match-head-commit <sha>` solo con checks en verde y aprobación vigente.
   - **Si pide deploy (o tras mergear):** confirmá el despliegue en `https://haku.25asab015.workers.dev/en_US/notes/<ruta-url-encoded>/` (en PC, si Cloudflare Workers Builds no despliega automático, corré `make deploy CONFIRM=1`).

7. **Reportar siempre:**
   - la ruta de cada archivo creado o actualizado;
   - el MOC tocado (si hubo);
   - el **link clicable local** en PC (URL-encoded, p. ej. `http://localhost:1313/en_US/notes/<ruta>/`);
   - como **último link de la respuesta**, la URL pública en producción una vez desplegada, para que Roberto la abra en su navegador.
   - En PC, cuando producción ya responde, preguntá antes de apagar el servidor local de vista previa (el que escucha en `8787` o `1313`). Si no hubo deploy, no preguntes.
