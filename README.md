# Base de conocimiento bibliográfico de Miguel

Arquitectura v2.2, corregida el 2026-12-15. No es entrenamiento del modelo ni modifica sus pesos: es memoria externa persistente que Muse debe buscar y leer para reutilizar entre conversaciones. No hay ciclos automáticos programados.

## Capas de la arquitectura

1. **Evidencia original del MCP:** `raw/<ciclo>/` conserva las respuestas JSON devueltas por Open Research MCP, con manifiesto, tamaños y SHA-256. Limitación explícita: el servidor normaliza datos de OpenAlex, Crossref y Open Library; estos archivos no son payloads crudos sin procesar de cada API upstream.
2. **Referencias estructuradas:** `references.json` usa el esquema v2.2 descrito en `reference-schema.json`. Cada referencia tiene identificador interno, DOI o ISBN, descubrimiento, verificación, fecha de consulta, URL del registro, editorial o revista, tipo, acceso abierto con evidencia, nivel bibliográfico, calidad multidimensional separada, estado de estudio con URL directa, fecha de consulta y SHA-256 cuando el documento puede conservarse y observaciones.
3. **Bibliografía legible:** `bibliography.md` resume las referencias por categoría. No sustituye la evidencia ni el esquema estructurado.
4. **Calidad académica separada:** un DOI o ISBN válido prueba existencia e identidad bibliográfica, no calidad científica. La calidad se registra aparte por rigor metodológico, actualidad, relevancia, calidad de evidencia y limitaciones. Señales como revista, citas o reputación son preliminares hasta leer y evaluar métodos, evidencia y contexto.
5. **Estudio de contenidos:** `notes/` contiene notas solo cuando existe texto completo legalmente accesible. Cada nota declara URL directa, fecha de consulta, SHA-256 del documento cuando sea posible, alcance real de lectura y afirmaciones enlazadas con secciones o páginas. Si solo hay metadatos o resumen, el estado es `metadata_only` y no se inventa contenido.
6. **Historial:** `history/cycles.md` y `history/cycles.json` registran incorporaciones, modificaciones, duplicados, descartes y evidencia por ciclo.
7. **Lagunas y discrepancias:** `gaps-and-discrepancies.md` conserva conflictos entre fuentes y próximas búsquedas.

## Archivos principales

- `references.json`: 12 referencias migradas al esquema v2.
- `reference-schema.json`: campos obligatorios del esquema.
- `bibliography.md`: vista legible por categoría.
- `raw/cycle-0001/manifest.json`: manifiesto y hashes de la evidencia del primer ciclo.
- `raw/cycle-0001/mcp-initial-searches.json`: respuestas MCP de búsquedas iniciales.
- `raw/cycle-0001/mcp-verification.json`: respuestas MCP de verificación DOI e ISBN.
- `notes/REF-0005-nist-sp-800-207.md`: nota sobre secciones del PDF oficial NIST, guía técnica autoritativa y no estándar formal.
- `notes/REF-0006-flexible-zero-trust-iiot.md`: nota sobre artículo académico open access CC BY-NC-ND de zero trust para IIoT.
- `documents/`: copias legales conservadas de documentos estudiados, con SHA-256 en notas y referencias.
- `history/cycles.md` y `history/cycles.json`: historial comparable de ciclos.
- `gaps-and-discrepancies.md`: discrepancias y lagunas.

## Qué aporta cada fuente

### OpenAlex, vía `search_academic`

Descubre trabajos por texto y devuelve autores, año, DOI, tipo, citas, registro OpenAlex y posible enlace abierto. No devuelve resumen en esta implementación y su ranking puede mezclar preprints, capítulos y artículos de calidad desigual.

### Crossref, vía `search_academic` y `lookup_doi`

Confirma DOI, autores, fecha, editorial, revista o contenedor, tipo, resumen depositado y licencias cuando constan. No prueba calidad ni acceso libre por sí solo.

### Open Library, vía `search_books` y `lookup_isbn`

Descubre obras y ediciones y verifica ISBN concretos. Puede contener duplicados, fechas imposibles, autores incompletos y variantes de editorial.

## Proceso de cada ciclo futuro

1. Partir de una laguna o pregunta concreta.
2. Guardar primero las respuestas MCP en `raw/<ciclo>/` con manifiesto y hashes.
3. Deduplicar por DOI, ISBN e identificador de obra.
4. Verificar identidad con `lookup_doi` o `lookup_isbn`.
5. Evaluar calidad por separado: tipo de publicación, fuente, revisión por pares cuando pueda comprobarse, métodos, evidencia, citas con contexto, actualidad y conflictos.
6. Estudiar contenido solo si hay texto completo legal accesible; registrar alcance, conceptos, afirmaciones, evidencia y páginas o secciones.
7. Registrar discrepancias, descartes y cambios en el historial.
8. Actualizar memoria solo con punteros y estado, no con copias innecesarias de toda la bibliografía.

## Persistencia y recuperación

Los archivos viven en el workspace persistente del proceso y la memoria de Muse guarda un puntero a esta carpeta. Eso permite recuperarlos en otra conversación mediante búsqueda de memoria y lectura de archivos. No significa que el conocimiento esté en los pesos del modelo ni que se recuerde sin recuperarlo.

## Límites

- El MCP entrega metadatos y a veces resúmenes o enlaces abiertos; no descarga libros ni garantiza texto completo.
- Acceso abierto informado por una fuente debe contrastarse con licencia y destino antes de afirmar disponibilidad legal.
- Hay límites de resultados, posibles límites de OpenAlex y demora si Render está dormido.
- No hay grafo completo de citas, paginación exhaustiva ni desambiguación fina de autores en este envoltorio.
- Ningún ciclo automático está programado. La cadencia se decidirá después de revisar esta arquitectura y la prueba de recuperación.
