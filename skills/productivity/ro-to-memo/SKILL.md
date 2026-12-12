---
name: ro-to-memo
description: "Cerrar una sesión de trabajo dejando su entrada de bitácora en haku. Usar solo cuando Roberto la invoque a mano con /ro-to-memo."
disable-model-invocation: true
---

# ro-to-memo

Deja la entrada de la sesión en la bitácora de haku siguiendo su guía de memos.

## Pasos

1. Leer completo `/z-home-repos/repos/haku/master/docs/memos.md`, la fuente de verdad del flujo. Si no existe o no se puede leer, parar y decirlo en una línea.

2. Juntar los cambios de **toda la sesión completa** desde evidencia, no de memoria y **no solo el cambio más reciente**:
   - revisar toda la conversación desde el inicio (incluido el resumen de contexto si hubo compactación) y contrastar contra la última entrada ya publicada en `vault/memos/` para no omitir decisiones tempranas de una sesión larga;
   - `git log` y `git diff` de cada repo tocado a lo largo de toda la sesión (incluye lo no commiteado);
   - PRs, issues y releases abiertos o actualizados de todos esos repos (`gh pr list`, `gh issue list`, `gh release list`).
   - Si la sesión larga acumuló varias decisiones arquitectónicas independientes, cubrirlas todas explícitamente (proponiendo entradas separadas `sesion-N`, `sesion-(N+1)` según el principio de una idea central por memo en `memos.md`, o una sola entrada con secciones diferenciadas si forman parte de la misma decisión).

3. Presentar en el chat el **borrador completo** (nombre de archivo, frontmatter y cuerpo de cada entrada propuesta) siguiendo `memos.md` y **detenerse a esperar la aprobación de Roberto** antes de escribir ningún archivo.

4. Solo tras aprobación: escribir la entrada en `vault/memos/`, correr `make build` y asegurar que la vista previa local esté arriba (`make serve` en `http://localhost:1313` si no hay ya un servidor local escuchando en `8787` o `1313`). Dejar el archivo sin commit salvo aprobación explícita.

5. **Desplegar a producción (paso NO NEGOCIABLE).** Con el memo mergeado, correr `make deploy CONFIRM=1` desde el repo de haku para publicar el Worker y las migraciones. Si falta `CLOUDFLARE_API_TOKEN` o credenciales de wrangler, pedírselas a Roberto y **no dar la sesión por terminada** hasta que el deploy termine bien. Sin deploy, el memo no está publicado.

6. Reportar siempre:
   - la ruta de la entrada creada;
   - el **link clicable para abrir el memo directamente en el navegador** (URL-encoded, p. ej. `http://localhost:1313/memos/<archivo-sin-md>/`);
   - el **último link de la respuesta es el de producción** (base `https://haku.25asab015.workers.dev`, URL-encoded igual que el local, p. ej. `https://haku.25asab015.workers.dev/memos/<archivo-sin-md>/`), nunca el local, para que Roberto abra el memo publicado en su navegador.

7. **Servidor local.** Cuando el deploy terminó y la URL de producción responde, preguntale a Roberto si quiere que apagues el servidor de desarrollo local (el que escucha en `1313` o en `8787`). No lo apagues hasta que diga que sí. Si dice que sí, apagá solo ese proceso de vista previa.
