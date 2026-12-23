# SEM — Scriptorium Bodoni (v1.0)

Sistema Epistémico de Maestría (`SEM-I1`, `SEM-I2`, `SEM-I3`) montado como **códice digital multipágina en flujo continuo (verso/recto)** sobre los 4 palimpsestos ya generados en Google Drive, con rotación aleatoria de **semilla fija por pliego** y velo de pergamino calibrado por lámina (sin recortar ni volver a correr Colab).

## Contenido del paquete

- `index.html` — Versión web interactiva **editable en línea**, con guardado automático en el navegador (`localStorage`), cálculo automático de la rúbrica (`0–100%`), rotación por pliegos con semilla fija, exportación/importación JSON, exportación Markdown e impresión directa a PDF (*US Letter*).
- `sem_codice_maestro.tex` — Plantilla maestra multipágina en **LuaLaTeX + TikZ** (`twoside`, *Glossa Ordinaria* espejada en márgenes exteriores, velo automático por folio, rotación por pliegos vía Lua y protección `\IfFileExists`).
- `modulo_van_eemeren_2004.tex` — Módulo IV completo (`SEM-I1`, `SEM-I2`, `SEM-I3`) para *A Systematic Theory of Argumentation* (van Eemeren & Grootendorst, 2004), con las fichas de `SEM-I2` listas para llenar con citas literales y páginas exactas extraídas desde tu PDF en NotebookLM.
- `modulo_matematicas_01.tex` — Clon limpio para el primer nodo de matemáticas (por definir).
- `palimpsestos/LEEME.txt` — Lista de los 4 archivos PNG exactos que van en esa carpeta.

## Archivos exactos en `palimpsestos/` (sin renombrar)

1. `01_default_2_palimpsesto.png` — *Decretum Gratiani* (`cod. lat. 23 552`, S. 352). Velo por defecto: opacidad `0.22` + encuadre superior automático para ocultar la franja inferior de catálogo.
2. `02_item_4152983_JP2_2906d473954403fcb308086_palimpsesto.png` — Folio poético-astronómico latino (*Helice / Cynosura*). Velo por defecto: opacidad `0.16`.
3. `03_Joannis_de_Monteregio_Disputationes_cont_palimpsesto.png` — Regiomontano, *Disputationes* (Gallica `bd6t54281627h`). Velo por defecto: opacidad `0.11`.
4. `04_Joannis_de_Sacro_Bosco_Sphaera__Regiomon_palimpsesto.png` — Sacrobosco / Regiomontano, *Sphaera* (Gallica `bpt6k9131915r`). Velo por defecto: opacidad `0.30` (portadilla / `f. 1r`).

## Subida a GitHub (sin consola)

1. Entra a tu cuenta en `github.com`, pulsa **New repository**, nómbralo `sem-scriptorium-bodoni` (Public si usarás GitHub Pages gratis) y márcalo con **Add a README file**.
2. Dentro del repo, pulsa **Add file → Upload files** y arrastra:
   - `index.html`
   - `sem_codice_maestro.tex`
   - `modulo_van_eemeren_2004.tex`
   - `modulo_matematicas_01.tex`
   - `README_GITHUB.md`
   Pulsa **Commit changes**.
3. Pulsa **Add file → Create new file**, escribe `palimpsestos/LEEME.txt` (la barra `/` crea la carpeta), pega el contenido de `palimpsestos/LEEME.txt` y pulsa **Commit changes**.
4. Entra a la carpeta `palimpsestos/`, pulsa **Add file → Upload files**, arrastra los **4 PNG exactos desde tu Google Drive / Downloads** y pulsa **Commit changes**.
5. Para verlo en línea (y luego enlazarlo bajo Cloudflare si quieres): ve a **Settings → Pages**, selecciona Branch `main` / `/ (root)` y pulsa **Save**.

## Uso rápido en local (antes de subir)

Si abres `index.html` directo en tu navegador sin servidor:
- Abre el panel **Controles de taller** arriba a la derecha.
- Pulsa **Cargar 4 PNGs locales** y selecciona los 4 archivos en tu carpeta de descargas. Se cargan solo en memoria del navegador para previsualizar al instante.

## Compilación de la versión imprimible (LuaLaTeX)

En Overleaf (para no gastar espacio en el disco `C:`):
1. Sube `sem_codice_maestro.tex`, `modulo_van_eemeren_2004.tex`, `modulo_matematicas_01.tex` y la carpeta `palimpsestos/` con los 4 PNG.
2. En **Menu → Compiler**, elige **LuaLaTeX**.
3. Pulsa **Recompile** dos veces para fijar los fondos de palimpsesto y márgenes espejados.
4. Para cambiar al módulo de matemáticas, comenta `\input{modulo_van_eemeren_2004}` y descomenta `\input{modulo_matematicas_01}` en `sem_codice_maestro.tex`.
5. Para cambiar el orden pseudoaleatorio de los pliegos, cambia el número en `\newcommand{\SemSeed}{1600}`.
