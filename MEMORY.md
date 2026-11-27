# MEMORY

## 27/11/2026, Artefacto de Claude sincronizado con el repositorio
**What was decided:** publicar la app como artefacto de Claude (`artifact.json` guarda su slug) generado con `npm run build:artifact`. Sincronización bajo demanda: el repo es la fuente de verdad y el artefacto se republica desde el build tras cada cambio. Los cambios se suben directamente a `main`.
**Why:** el artefacto no puede leer GitHub por sí mismo; con el repo como única fuente se evitan divergencias y no hay coste mientras no se usa. La comparación de sha256 entre el build local y los ficheros publicados dice si hace falta republicar (el build es determinista).
**What was rejected:** tarea programada que republica sola (innecesaria por ahora; se puede añadir más adelante si se edita a menudo fuera de Claude); copia única sin sincronización (el PDF/TXT no funcionaría en el artefacto); rama + PR (el usuario prefirió `main`).

## 27/11/2026, Descargas PDF/TXT dentro del artefacto
**What was decided:** `index.tsx` usa un helper `saveFile()` que guarda con la capacidad `downloads` de Claude cuando existe `window.claude` y, si no, descarga con un enlace como antes. El artefacto declara `{"downloads": true}`.
**Why:** el iframe del artefacto bloquea `<a download>` y `jsPDF.save()`.
**What was rejected:** quitar la exportación en el artefacto o mantener dos versiones del código.
