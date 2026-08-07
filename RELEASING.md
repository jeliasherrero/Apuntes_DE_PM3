# Cómo publicar una nueva versión

Este documento se compila y publica automáticamente mediante GitHub Actions, y se archiva de
forma permanente en Zenodo (DOI de concepto:
[10.5281/zenodo.21822856](https://doi.org/10.5281/zenodo.21822856)). Hay dos flujos
distintos, con propósitos diferentes:

## 1. PDF de la última compilación (automático, en cada push)

El workflow `.github/workflows/build-pdf.yml` se dispara **solo con pushes directos a
`main`**. Compila el documento y:

- sube el PDF como *artifact* de GitHub Actions (disponible 30 días, para depuración rápida);
- mueve el tag `latest` al commit actual (`git tag -f latest` + push forzado), para que el
  grafo de commits refleje siempre dónde está realmente esa release;
- lo publica también en la release fija `latest`, que se sobrescribe en cada push y da un
  enlace de descarga permanente:
  `https://github.com/jeliasherrero/Apuntes_DE_PM3/releases/download/latest/DE_PM3_Apuntes.pdf`.

**Importante**: usa siempre esa URL exacta (con `download/latest/`, tag explícito), no
`.../releases/latest/download/...` --- esa segunda forma apunta a la release publicada más
recientemente *en el tiempo*, que puede dejar de ser `latest` en cuanto se publique una
versión archivable (paso 2 más abajo). Es el enlace que debe usarse en Moodle o en cualquier
sitio donde se quiera apuntar siempre a la última compilación de `main`.

No hace falta hacer nada para esto: ocurre solo. **No** representa una "versión" citable —
es simplemente la vista previa más reciente del documento.

## 2. Versión archivable, con DOI propio (manual, cuando tú decidas)

Úsalo cuando el documento tenga cambios que merezca la pena fijar como una versión citable
(por ejemplo, un cambio de contenido sustancial en un capítulo, no una errata suelta).

### Paso 1 — Actualiza los números de versión en el propio documento

Antes de lanzar el release, edita a mano estos dos sitios para que el PDF resultante ya
refleje la nueva versión:

- **`DE_PM3_Apuntes.tex`**, portada (`\begin{titlepage}`): la línea `{\large Versión X.Y\par}`.
- **`chapters/presentacion.tex`**, tabla "Historial de revisiones": añade una fila nueva con
  el número de versión, la fecha y un resumen de los cambios.

Confirma y sube este cambio (`git commit` + `git push`) **antes** del paso 2, para que el PDF
que se archive ya lleve la versión correcta impresa.

### Paso 2 — Lanza el workflow de release

En la pestaña **Actions** del repositorio → workflow **"Crear versión archivable"** → botón
**Run workflow** → introduce el número de versión (sin la `v`, por ejemplo `1.2`) → **Run
workflow**.

También puedes lanzarlo por línea de comandos, si tienes `gh` autenticado:

```bash
gh workflow run release-versioned.yml -f version=1.2
```

Ese workflow (`.github/workflows/release-versioned.yml`), en un único job:

1. crea el tag `v1.2` y lo empuja al repositorio;
2. compila el PDF;
3. publica una release de GitHub **nueva y distinta** (no sobrescribe `latest`) con el tag
   `v1.2` y el PDF adjunto.

### Paso 3 — Verifica el archivado en Zenodo

Si el repositorio sigue activado en tu cuenta de Zenodo
(<https://zenodo.org/account/settings/github/>), la release nueva dispara automáticamente un
archivado con DOI propio, visible bajo el mismo DOI de concepto de arriba. Comprueba en
<https://zenodo.org/deposit> que:

- los metadatos recogidos coinciden con `.zenodo.json` (título, autoría, licencia CC BY-SA
  4.0, tipo "lesson");
- si no coinciden, corrígelos a mano en esa versión concreta desde el propio panel de Zenodo
  --- el DOI de concepto no cambia, pero cada versión archivada guarda sus propios metadatos.

## Notas

- El DOI de concepto (arriba) **no cambia nunca**: siempre resuelve a la última versión
  archivada. Cada versión (`v1.1`, `v1.2`, ...) tiene además su propio DOI específico, que
  puedes citar si necesitas referenciar una versión exacta en vez de "la última".
- `.zenodo.json`, en la raíz del repositorio, controla los metadatos que Zenodo usa al
  archivar --- edítalo si cambia el título, la autoría, la licencia o la descripción.
