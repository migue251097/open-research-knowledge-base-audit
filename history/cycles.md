# Historial de ciclos

## cycle-0001 — exploración inicial, 2026-12-15

- Consultas: 6 búsquedas académicas, 5 búsquedas de libros, 1 búsqueda académica adicional, 6 verificaciones DOI y 5 verificaciones ISBN, además de la revisión previa de ediciones de *The Web Application Hacker's Handbook*.
- Incorporaciones: 12 referencias verificadas bibliográficamente.
- Candidatos no promovidos: revisión CRISPR en nivel B; resultados de corrección cuántica en nivel C por preprints o cero citas.
- Duplicados y problemas: registros duplicados de Open Library para *The Web Application Hacker's Handbook*; fecha imposible 1900 para *Computer Networking*; autores truncados en OpenAlex.
- Evidencia: `raw/cycle-0001/mcp-initial-searches.json`, `raw/cycle-0001/mcp-verification.json` y `raw/cycle-0001/manifest.json`.
- Limitación: la evidencia conserva respuestas del MCP, no payloads crudos sin normalizar de cada API upstream.

## cycle-0002-architecture — corrección de arquitectura, 2026-12-15

- No fue un ciclo automático ni programado.
- Se publicaron las respuestas MCP del primer ciclo dentro de `files/raw/`, porque `hidden_files/` no forma parte de los archivos entregados a Miguel.
- Se migraron las 12 referencias al esquema v2 con identificador interno, descubrimiento, verificación, registro original, acceso abierto, calidad separada, estudio de contenido, observaciones y ciclo de origen.
- Se separó verificación bibliográfica de calidad académica. Ninguna referencia se considera de alta calidad solo por tener DOI o ISBN.
- Se creó la capa `notes/` y una primera nota trazable sobre secciones del PDF oficial de NIST SP 800-207.
- No se agregaron referencias nuevas en esta corrección.
- No se programaron ejecuciones automáticas.

## cycle-0003-architecture-and-study — mejoras y segundo estudio, 2026-12-15

- No fue un ciclo automático ni programado.
- Se agregó trazabilidad de notas: URL directa, fecha de consulta y SHA-256 del documento cuando puede descargarse legalmente.
- NIST SP 800-207 se reclasificó como publicación especial y guía técnica autoritativa, no estándar formal.
- La calidad pasó a evaluarse por rigor metodológico, actualidad, relevancia, calidad de evidencia y limitaciones.
- Segundo estudio: Zanasi, Russo y Colajanni, artículo open access CC BY-NC-ND sobre zero trust para IIoT, con nota trazable por secciones.
- No se agregaron referencias nuevas; REF-0006 pasó de metadatos a estudio parcial de contenido.


## cycle-0004-corrections-v2.2 — correcciones de consistencia, 2026-12-15

- No fue un ciclo automático ni programado.
- Se corrigió `observations` de REF-0006 para reflejar el estudio parcial por secciones y su nota trazable.
- Se eliminaron los puntos duplicados al final de las líneas «Copia conservada» en las notas REF-0005 y REF-0006.
- Referencias modificadas: REF-0005 y REF-0006, por la corrección de puntuación en sus notas; en `references.json` solo cambió el registro REF-0006 y la versión del esquema.
- Archivos modificados frente a v2.1: `README.md`, `history/cycles.json`, `history/cycles.md`, `notes/REF-0005-nist-sp-800-207.md`, `notes/REF-0006-flexible-zero-trust-iiot.md` y `references.json`.
- No se modificaron los documentos originales, la evidencia raw ni sus hashes.


## cycle-0005-audit-closure-v2.2 — cierre de auditoría, 2026-12-15

- No fue un ciclo automático ni programado.
- Se actualizó el título de `reference-schema.json` de v2.1 a v2.2, en coherencia con `references.json`.
- Se corrigió el registro de `cycle-0004-corrections-v2.2`: referencias modificadas REF-0005 y REF-0006, con lista explícita de archivos modificados frente a v2.1.
- Archivos modificados en este cierre: `history/cycles.json`, `history/cycles.md` y `reference-schema.json`.
- No se modificó contenido académico, documentos PDF ni evidencia raw.


## cycle-0006-zero-trust-iiot — ampliación Zero Trust IIoT/OT, 2026-12-15

- No fue un ciclo automático ni programado. Base canónica: GitHub commit `b811fb05693902c52eb5c6a4c92ddff2e68dde8f`; no se usó el ZIP de Drive ni se modificaron ciclos anteriores.
- REF-0006: estudio detallado de secciones 4.1-4.4, Figuras 3-14 y Tabla 1, con limitaciones persistentes registradas en su nota.
- Referencias agregadas: REF-0013 a REF-0021, con DOI verificados por Crossref y clasificación de evidencia separada.
- Evidencia MCP conservada en `raw/cycle-0006/` con manifiesto y SHA-256.
