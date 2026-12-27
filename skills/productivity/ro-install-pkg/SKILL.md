---
name: ro-install-pkg
description: "Auditar un paquete (web, repo de GitHub o búsqueda en AUR/Arch), agregarlo al packages.json de Chezmoi, instalarlo, verificar su icono en Clavis (Spotlight y Dock) y publicarlo vía PR."
disable-model-invocation: true
---

# ro-install-pkg

Audita candidatos en repositorios oficiales y AUR a partir de una web, un repo de GitHub o un nombre de paquete; declara la mejor opción en el manifiesto SSoT de Chezmoi (`.chezmoidata/packages.json`); la instala sin sobrescribir archivos locales; asegura que su icono se resuelva y se vea bien en Spotlight y el Dock (Clavis / Niri); y publica el cambio en `master` mediante rama, PR y merge.

## Pasos

### 1. Auditar origen oficial y comparar opciones

A partir del input del usuario (URL web, repo de GitHub, paquete `aur/<nombre>` o búsqueda):

1. **Confirmar la fuente oficial (upstream):** inspeccionar la web o el `README.md` del proyecto para verificar la organización/repo real de GitHub y el canal oficial de releases (`.deb`, `.AppImage`, tarball, etc.).
2. **Buscar todos los candidatos:** consultar repos pacman (`pacman -Ss`) y AUR RPC (`https://aur.archlinux.org/rpc/v5/search/<termino>`). Filtrar homónimos de proyectos distintos.
3. **Inspeccionar cada candidato relevante en AUR:**
   - Leer el `PKGBUILD` completo (`https://aur.archlinux.org/cgit/aur.git/plain/PKGBUILD?h=<pkg>`), el árbol de archivos (revisar si trae hooks `.install` o parches) y los commits recientes (`atom`).
   - Verificar que las URLs de `source` apunten al upstream oficial y que los `sha256sums` / `sha512sums` coincidan con los digests reales publicados en GitHub Releases.
   - Evaluar calidad de empaquetado: dependencias acordes a la arquitectura real de la app (evitar dependencias heredadas/obsoletas o bloat innecesario como `java-runtime` o `nodejs` cuando ya vienen embebidos, y confirmar librerías críticas como `webkit2gtk-4.1`), uso de `options=('!strip' '!debug')` en binarios precompilados, `noextract`, y presencia de symlink en `/usr/bin/` (Arch no ejecuta scripts `postinst` de Debian).
   - Revisar votos, comentarios en AUR, fecha de actualización y estado `OutOfDate`.
4. **Presentar veredicto y pausar (si hace falta elegir):** mostrar una tabla comparativa corta con riesgos, ventajas y recomendación clara (indicando también si conviene un canal fuera de AUR, como AppImage auto-actualizable). **Detenerse a confirmar** qué paquete quiere instalar el usuario, salvo que ya haya especificado explícitamente el paquete final o pedido correr todo sin pausar.

### 2. Declarar en el manifiesto SSoT de dotfiles

1. Localizar el repo fuente de Chezmoi de forma dinámica con `chezmoi source-path` (por ejemplo `/z/rf-dotfiles`; nunca asumir una ruta fija ni hardcodear `/home/<user>`).
2. Comprobar que el árbol esté limpio (`git -C "$SOURCE" status -sb`) y sincronizado con su rama principal (`master`).
3. Editar `.chezmoidata/packages.json` insertando el paquete en orden alfabético dentro del array correspondiente:
   - `packages.official` para repos oficiales de Arch o `[omarchy]`;
   - `packages.personal` para `[omarchy-personal]`;
   - `packages.aur` para AUR.
4. Validar sintaxis JSON y duplicados: `make -C "$SOURCE" packages-check` (o validación equivalente con `jq` si el repo no tiene `Makefile`).

### 3. Instalar vía Chezmoi sin pisar cambios locales

1. Ejecutar únicamente el hook de paquetes a través de Chezmoi para respetar el hash `run_onchange` sin tocar archivos locales modificados en `$HOME`:
   ```bash
   chezmoi apply --no-tty --source="$SOURCE" "$HOME/01-install-packages.sh"
   ```
2. Verificar la instalación con `pacman -Qi <pkg>` y listar binarios, lanzadores e iconos instalados:
   ```bash
   pacman -Ql <pkg> | grep -E "applications/|icons/|usr/bin/"
   ```

### 4. Verificar y corregir icono en Spotlight y Dock (Clavis / Niri)

Aplicar este paso a cualquier app gráfica que instale un archivo `.desktop` (omitirlo en herramientas puramente CLI). Sigue los criterios de `ravn-webapps` y `rf-dotfiles`:

1. **Ejecutar el hook de iconos hicolor (si existe en dotfiles):**
   ```bash
   chezmoi apply --no-tty --source="$SOURCE" "$HOME/03-hicolor-icons.sh"
   ```
   Este hook rasteriza copias PNG `256x256` y `48x48` en `~/.local/share/icons/hicolor/` si el tema activo (`MacTahoe-dark`) no logra resolver `Icon=` (por ejemplo paquetes que solo instalan `1024x1024` o SVGs incompatibles).
2. **Revisar `.desktop`, formato y contraste del icono:**
   - Comprobar en el `.desktop` que `Icon=` coincida exactamente (respetando mayúsculas/minúsculas) con un icono resolvible y que `Exec=` apunte a un binario existente.
   - Preferir siempre PNG en `hicolor/{256x256,48x48}/apps/` y evitar `.svg` en `hicolor/scalable/apps/` (Qt/Quickshell falla con SVGs que usan `<style>` CSS o `prefers-color-scheme`).
   - Revisar contraste del PNG sobre dock oscuro con ImageMagick (`magick <png> -format "%[fx:mean.a] %[fx:mean.r] %[fx:mean.g] %[fx:mean.b]" info:`). Si resulta muy oscuro sobre transparencia (`alpha < 0.40` y `lum < 0.08`), aplanarlo sobre fondo `#f2f2f2` redondeado (512 px, radio 102, marca al 74 %, salida `PNG32:`) y generar `256x256` y `48x48`.
3. **Verificar emparejamiento en el Dock (`App ID` vs `StartupWMClass`):**
   - Clavis (`DockModel.js`) empareja la ventana por coincidencia exacta con el nombre del `.desktop` o por un `StartupWMClass` único (`byClass.length === 1`).
   - Comprobar el `App ID` real (revisando la app o `niri msg windows` si está abierta). Si no coincide con el id del `.desktop` ni con `StartupWMClass`, o si el `StartupWMClass` está duplicado, crear un override limpio o hook idempotente en dotfiles (al estilo `run_before_02-splayer-desktop.sh.tmpl`) que añada o corrija `StartupWMClass`, `Icon=` o `Exec=` sin romper el paquete del sistema.
4. **Validar en Quickshell y reiniciar Clavis (obligatorio):**
   - Comprobar con un script `qs` limpio contra `/etc/xdg/quickshell/clavis/Common/functions/DockModel.js` que:
     - `Quickshell.hasThemeIcon("<icon>")` devuelve `true`;
     - un `Image` con `Quickshell.iconPath("<icon>", true)` llega a `Image.Ready` (`status === 1`) con tamaño mayor que cero;
     - `DockModel.applicationForWindow({ id: 1, appId: "<app_id>", title: "<name>" }, apps)` resuelve al `.desktop` correcto.
   - **Reiniciar siempre `clavis-shell.service`** si está activo:
     ```bash
     systemctl --user restart clavis-shell.service
     ```
     Clavis cachea los iconos en memoria al iniciar sesión; incluso cuando el paquete instala PNGs válidos en `/usr/share/icons/hicolor/`, Spotlight y el Dock seguirán mostrando el icono genérico hasta reiniciar el servicio.

### 5. Commit, push, PR y merge en dotfiles

1. Crear una rama descriptiva desde `master` en `$SOURCE` (p. ej. `feat/add-<pkg>`).
2. Añadir solo los archivos del cambio (`.chezmoidata/packages.json` y, si fue necesario, el hook/override de icono o `.desktop`).
3. Hacer commit con Conventional Commits (p. ej. `feat(packages): agregar <pkg> en AUR`), **sin trailers `Co-authored-by` ni atribución a IAs**.
4. Subir la rama (`git push -u origin feat/add-<pkg>`), abrir el PR contra `master` con `gh pr create` y, si el usuario pidió publicar completo (o tras su confirmación de merge), mergear con squash borrando la rama:
   ```bash
   gh pr merge <PR_URL> --squash --delete-branch
   ```
5. Volver a `master` en `$SOURCE`, actualizar con `git pull --ff-only origin master`, eliminar la rama local temporal y verificar `git status -sb` limpio.

## Reporte final

Informar de forma concisa:
- paquete instalado y versión (`pacman -Qi`);
- estado del icono en Spotlight/Dock (resolución Quickshell, `StartupWMClass` si aplicó y reinicio de `clavis-shell.service`);
- URL del PR mergeado y commit resultante en `master`.
