# Guía de runbooks vivos (`vault/notes/`)

Fuente de verdad para `/ro-to-runbook` en el **Cuaderno canónico** público `haku-os/haku`. Define cómo crear o actualizar runbooks de arquitectura y operación (inspirados en la claridad estructural de una estación de trabajo por módulos, con Mermaid y MOCs) respetando las reglas de Daybook y de privacidad pública.

## Runbook vs Memo vs Nota

| Pieza | Vive en | Skill / guía | Propósito | Ciclo de vida |
| --- | --- | --- | --- | --- |
| **Memo** | `vault/memos/` | `/ro-to-memo` · `docs/memos.md` | Diario cronológico: problema, causa en arquitectura y decisión de una sesión | Inmutable por fecha (`YYYY-MM-DD sesion-N slug.md`) |
| **Nota** | `vault/notes/` | `/ro-to-note` · `NOTES-GUIDE.md` | Guía customer-facing para una máquina limpia o lector externo | Se actualiza cuando cambia el flujo del usuario |
| **Runbook** | `vault/notes/` | `/ro-to-runbook` · esta guía | Arquitectura, topología, procedimiento reproducible y verificación de un subsistema de `haku-os` o `kaku-app` | Vivo: se actualiza **en sitio** conforme evoluciona el sistema |

## Crecimiento orgánico (sin capas pre-fijadas)

No pre-crees esqueletos vacíos ni una numeración rígida de capas (`00` a `08`) antes de tener contenido real. Las carpetas bajo `vault/notes/<area>/` y los MOCs nacen únicamente cuando un subsistema los necesita. Cuando un área ya tiene varios runbooks relacionados, agrupálos bajo un MOC que enlace lo que sí existe.

## Invariantes de Daybook

- **Sin `title` ni `slug` en frontmatter:** el nombre del archivo (sin `.md`) es el título público y la ruta relativa bajo `vault/notes/` fija la URL permanente. Por eso, al actualizar un runbook ya publicado, editá el mismo archivo en sitio en lugar de renombrarlo o duplicarlo por fecha.
- **Idioma y fecha:** usá `lang: en_US` para publicar bajo `/en_US/notes/`, mantené `date` como fecha inicial y actualizá `updated` cada vez que refresques el contenido.
- **Wikilinks nativos:** enlazá otras entradas con `[[notes/ruta/Nombre|Etiqueta]]` o `[[memos/YYYY-MM-DD sesion-N slug|Etiqueta]]` para que funcionen igual en Obsidian y en el Knowledge Graph (`/graph`). Evitá URIs `obsidian://open?...`.
- **Sin H1 redundante:** si el tema de Daybook ya renderiza el filename como título principal de la página, arrancá directamente con el callout de navegación y el cuerpo en `##`.

## Anatomía del Runbook

Orden recomendado (omití solo la sección que genuinamente no aplique):

1. **Frontmatter estándar:**

```yaml
---
date: YYYY-MM-DD
updated: YYYY-MM-DD
lang: en_US
tags: [runbook, haku-os] # o kaku-app, mas el area concreta
summary: Resumen de una o dos lineas para indice, SEO y tarjeta social.
draft: false
toc: true
# pinned: true  # opcional, solo para el MOC maestro o entrada principal
---
```

2. **Callout de navegación (`> [!NOTE]`):** enlaces hacia el MOC padre y runbooks vecinos que **ya existan** en `vault/notes/`. Nunca dejes wikilinks rotos.
3. **Propósito y alcance:** un párrafo breve que diga qué subsistema cubre, si pertenece a `haku-os` o `kaku-app`, y qué queda fuera.
4. **Topología y arquitectura:**
   - Un diagrama **Mermaid** (`flowchart TD`, `flowchart LR` o `sequenceDiagram`) legible tanto en tema claro como en oscuro. Evitá `classDef` con colores oscuros fijos (`#1e1e2e`, `#181825`) para no romper el contraste en el tema claro de Daybook.
   - Opcionalmente, un bloque `text` con el árbol de rutas o servicios clave cuando aclare el layout.
5. **Decisiones de arquitectura:** lista numerada con el porqué de cada decisión clave y enlace a ADRs públicos o `GLOSSARY.md` cuando existan.
6. **Procedimiento reproducible e idempotente:** pasos numerados con comandos reales verificados y listos para copiar y pegar. Usá callouts (`> [!IMPORTANT]`, `> [!TIP]`, `> [!WARNING]`) para advertencias críticas y `:::fold[Titulo]` para salidas extensas o detalles opcionales.
7. **Verificación y diagnóstico:** comandos observables con la salida esperada para confirmar que el subsistema funciona, más cómo diagnosticar o revertir los fallos comunes.
8. **Referencias:** únicamente repositorios, documentación, ADRs y memos públicos (`[[memos/...]]`).

## Patrón de MOC (Map of Content)

Creá un MOC (`Mapa del sistema.md` o `<area>/MOC <area>.md`) cuando ayude a navegar varios runbooks de una misma área:

- Frontmatter igual al de un runbook (podés sumar `pinned: true` en el MOC principal y el tag `moc`).
- Un diagrama **Mermaid** con las dependencias entre los módulos ya documentados (sin nodos vacíos por adelantado).
- Una tabla compacta con wikilinks:

| Módulo | Runbook | Responsabilidad |
| --- | --- | --- |
| Área ejemplo | [[notes/area/Nombre del runbook\|Nombre]] | Qué problema resuelve en una línea |

- Enlaces a los ADRs públicos que gobiernan esa área.

## Privacidad (vault público)

`haku-os/haku` es público en Internet:

- Enlazá solo repositorios, releases y recursos públicos.
- Omití nombres, URLs, PRs, rutas e inventarios de repositorios privados, así como secretos, tokens o datos personales ajenos al procedimiento.
- Cuando un ejemplo toque una carpeta o repositorio privado del lector, usá conceptos o placeholders claros (`/ruta/a/tu-repo`, `TU_USUARIO`).

## Checklist final

- [ ] ¿Se revisó `vault/notes/` para actualizar en sitio si el runbook ya existía?
- [ ] ¿La ruta es estable y no usa `title` ni `slug` en frontmatter?
- [ ] ¿El frontmatter tiene `date`, `updated`, `lang: en_US`, `tags`, `summary`, `draft: false` y `toc: true`?
- [ ] ¿Todos los `[[wikilinks]]` apuntan a archivos existentes y no hay URIs `obsidian://`?
- [ ] ¿El diagrama Mermaid evita colores oscuros hardcodeados y refleja solo componentes reales?
- [ ] ¿El procedimiento y la verificación vienen de evidencia real de la sesión?
- [ ] ¿Se evitó cualquier enlace, nombre o inventario de repositorio privado o secreto?
- [ ] ¿Pasó el build (`make build` o `npm run build`) cuando el entorno lo soporta?
