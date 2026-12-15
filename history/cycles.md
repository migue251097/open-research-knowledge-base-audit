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
- No se modificaron los documentos originales, la evidencia raw ni sus hashes.
