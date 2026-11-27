# Artefacto sincronizado con el repositorio

**Objetivo:** publicar CalculadoraEdad como artefacto de Claude y mantenerlo sincronizado con este repo, de forma que se pueda usar tanto la app (Vite / AI Studio) como el artefacto.

**Decisiones (27/11/2026):** sincronización bajo demanda + skill; cambios directos a `main`.

## Especificación

- El repositorio es la única fuente de verdad. El artefacto es un *build* de `index.html` + `index.tsx`.
- `npm run build:artifact` genera `dist/artifact/` con rutas relativas (`--base ./`), que es lo que exige el artefacto para cargar sus propios ficheros.
- Se publican `index.html` y `assets/*` (no `events.json` ni `screenshots/`, que la app actual no usa).
- En el artefacto las descargas directas (`<a download>`, `jsPDF.save`) están bloqueadas: se usa la capacidad `downloads` de Claude (`claude.use("downloads")`). Fuera del artefacto `window.claude` no existe y la descarga funciona como siempre.
- `artifact.json` guarda el slug del artefacto para que cualquier sesión futura sepa cuál actualizar.
- Sincronizar = `git pull` → `npm run build:artifact` → comparar sha256 con `list_files` → `publish_files` (modo `replace`, etiqueta = commit corto) solo si cambió algo.
- Cambios hechos con Claude: primero en el repo (commit + push), después republicar.

## Checklist

- [x] Clonar el repo y comprobar que compila con `--base ./`
- [x] Confirmar que el artefacto permite Tailwind CDN, Google Fonts y la capacidad `downloads` (pdf y txt admitidos)
- [x] `index.tsx`: helper `saveFile()` usado por `exportToText` y `exportToPdf`
- [x] `package.json`: script `build:artifact`
- [x] Verificar con Playwright: cálculo, conversor, TXT y PDF en modo normal y con `window.claude` simulado
- [x] Publicar el artefacto y declarar `downloads`
- [x] Comprobar que los sha256 publicados coinciden con el build local
- [x] Crear `artifact.json` y `MEMORY.md`
- [x] Commit + push a `main`
- [x] Proponer la skill de sincronización

## Revisión

- Commit de código: `95cd9c8` (artefacto publicado con la etiqueta `main@95cd9c8`).
- Playwright (Chrome headless sobre `dist/artifact`): 12/12 comprobaciones OK. Modo normal: años = 41 para 15/06/1985, TXT y PDF descargados con el nombre correcto (`%PDF-` en cabecera), conversor 8760 h = 1,00 años, sin errores JS. Modo artefacto (`window.claude` simulado): TXT y PDF pasan por `downloads.save`, ninguna descarga directa, la cancelación muestra aviso.
- Build determinista: dos builds seguidos dan los mismos sha256, que coinciden con los 5 ficheros publicados.
- Artefacto abierto en el navegador integrado: carga con Tailwind y la maquetación correcta. Las herramientas del navegador no llegan dentro del iframe del artefacto, así que la descarga real de PDF/TXT allí queda por probar a mano.
- Pendiente fuera del alcance: `src/` (versión antigua con eventos históricos) no se usa en la app actual; `Situación Financiera 2026.xlsx` está en un repo público.
