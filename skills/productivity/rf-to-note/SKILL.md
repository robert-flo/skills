---
name: rf-to-note
description: "Aterrizar una sesión de trabajo en una nota customer-facing en el vault de kaku o haku. Usar solo cuando Roberto la invoque a mano con /rf-to-note."
disable-model-invocation: true
---

# rf-to-note

Convierte los resultados de una sesión de trabajo en una nota orientada al usuario final (instalación, onboarding o nueva funcionalidad) lista para publicar en el vault de `kaku` o `haku`.

## Pasos

1. **Elegir el vault destino.** Antes de redactar o leer evidencia, preguntá a Roberto en cuál de los dos vaults va la nota y esperá su respuesta (saltá este paso solo si ya nombró el vault al invocar la skill):
   - **`kaku`**: `/z-home-repos/repos/kaku-app-vault/vault/master` (repo `kaku-app/vault`, rama `master`, sitio `https://kaku.25asab015.workers.dev/en_US/`)
   - **`haku`**: `/z-home-repos/repos/haku/master` (repo `haku-os/haku`, rama `master`, sitio `https://haku.25asab015.workers.dev/en_US/`)

2. **Leer la guía de estilo.** Leé completo [`NOTES-GUIDE.md`](./NOTES-GUIDE.md) junto a este archivo. Si no existe o no se puede leer, pará y decilo en una línea.

3. **Juntar evidencia real de toda la sesión completa** (nunca de memoria y **no solo el cambio más reciente**):
   - revisar toda la conversación desde el inicio (incluido el resumen de contexto si hubo compactación) para capturar todas las decisiones y entregables relevantes de una sesión larga;
   - `git log` y `git diff` de cada repo tocado a lo largo de la sesión (incluye cambios sin commitear);
   - PRs, issues y releases abiertos o actualizados de todos esos repos (`gh pr list`, `gh issue list`, `gh release list`);
   - comandos, rutas y salidas reales verificadas en esta conversación;
   - notas existentes en `<vault>/vault/notes/` para no duplicar temas ni desalinear el frontmatter.
   - Si la sesión larga dejó varios entregables o decisiones independientes orientados al usuario final, listarlos todos y proponer si van en una nota unificada o en notas separadas antes de omitir partes de la sesión.

4. **Alinear huecos (solo si faltan).** Si la audiencia objetivo (perfil técnico y sistema operativo), el alcance exacto (qué entra y qué queda fuera) o las precondiciones no quedaron resueltos en la sesión, hacé de 1 a 3 preguntas cortas con tu opción recomendada marcada y esperá respuesta. Si ya está todo claro, pasá directo al paso 5.

5. **Presentar el borrador completo y frenar.** Mostrá en el chat el nombre de archivo propuesto, el frontmatter y el cuerpo completo siguiendo `NOTES-GUIDE.md`. Detenete a esperar la aprobación explícita de Roberto antes de escribir archivos, hacer commit, abrir PR o desplegar.

6. **Escribir, compilar y previsualizar (solo tras aprobación):**
   - Escribir la nota en `<vault>/vault/notes/<título>.md`.
   - Compilar el sitio en `<vault>` (`make build` si existe `Makefile`, o `npm run build` / `./.daybook/bin/daybook build`) y verificar que la página generada exista en `public/en_US/notes/`.
   - Asegurar que haya una vista previa local arriba (`make serve` o `./.daybook/bin/daybook serve` en `http://localhost:1313` si nada escucha ya en `8787` o `1313`).
   - Dejar el archivo sin commit, PR ni deploy salvo aprobación explícita. Si Roberto pide publicar (`push`, `merge` o `deploy`), usar rama auxiliar, PR, squash merge con `--match-head-commit` y el deploy del Worker del vault elegido.

7. **Reportar siempre:**
   - la ruta del archivo creado;
   - el **link clicable para abrir la nota directamente en el navegador** (URL-encoded, p. ej. `http://localhost:1313/en_US/notes/<archivo-sin-md>/`, y la URL pública en vivo si se desplegó);
   - si la sesión también actualizó una skill, una línea con el formato `Skill actualizada: <skill> ...; commit <sha> en el repo de skills`;
   - el **último link de la respuesta es el de la web en vivo** (producción) una vez desplegada, para que Roberto la abra en su navegador.

8. **Servidor local.** Cuando el deploy terminó y la URL de producción responde, preguntale a Roberto si quiere que apagues el servidor de desarrollo local (el que escucha en `1313` o en `8787`). No lo apagues hasta que diga que sí. Si dice que sí, apagá solo ese proceso de vista previa. Si no hubo deploy, no preguntes: la vista previa sigue siendo el sitio.
