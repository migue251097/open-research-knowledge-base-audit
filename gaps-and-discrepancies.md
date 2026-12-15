# Lagunas y discrepancias

Actualizado: 2026-12-15.

## Discrepancias observadas

- OpenAlex truncó listas de autores en algunos resultados. En “Graph Retrieval-Augmented Generation: A Survey” mostró seis autores; Crossref mostró ocho.
- OpenAlex informó “Laurie A. Williams” y Crossref “Laurie Williams” para DOI `10.1145/3714464`. Se conserva la forma de Crossref en la bibliografía y esta nota como evidencia de la variante.
- Open Library informó primer año 1900 para *Computer Networking* de Kurose y Ross, una fecha imposible para esa obra. No debe usarse ese campo sin verificación por edición.
- El ISBN `9780136681557` resolvió a “Computer Networking [RENTAL EDITION]” y el registro por ISBN mostró un solo autor enlazado, mientras la obra agrupa a James F. Kurose y Keith W. Ross.
- El ISBN `9780262510875` de *Structure and Interpretation of Computer Programs* mostró un solo autor enlazado y editoriales duplicadas; la obra sí agrupa a Abelson, Gerald Jay Sussman y Julie Sussman.
- Open Library agrupa 12 registros para *The Web Application Hacker's Handbook*, pero varios son duplicados, formatos o variantes regionales con ISBN repetidos. Cantidad de registros no equivale a ediciones comerciales distintas.
- La búsqueda académica puede devolver preprints y trabajos muy recientes con cero citas junto a artículos revisados. El tipo de documento y la fuente deben revisarse antes de aceptarlos.

## Lagunas prioritarias

- IA: evaluación de modelos, seguridad de agentes, inferencia eficiente y aprendizaje por refuerzo con retroalimentación humana, con revisiones verificadas y no solo preprints.
- Ciberseguridad: seguridad de Linux, identidad, criptografía aplicada, respuesta a incidentes y seguridad de aplicaciones más allá del handbook de Stuttard y Pinto.
- Programación: sistemas operativos, bases de datos, compiladores, sistemas distribuidos y métodos formales.
- Ciencia: una revisión sólida de corrección cuántica de errores y una revisión CRISPR de fuente primaria o revista reconocida, verificadas por DOI.
- Libros en español: Open Library devolvió sobre todo ediciones en inglés en la muestra inicial. Buscar traducciones y editoriales en español sin asumir disponibilidad.

## Próximas búsquedas sugeridas

1. `large language model evaluation survey` desde 2024, verificando DOI y tipo de publicación.
2. `Linux kernel security` y `operating system security textbook`, contrastando artículos y libros.
3. `distributed systems textbook` y `database system concepts`, verificando ediciones por ISBN.
4. `quantum error correction` acotado a revisiones con DOI de revista, descartando preprints sin citas para la colección principal.
5. `CRISPR Cas9 review Nature` o equivalente, verificando DOI antes de promover el candidato actual.


## cycle-0006 Zero Trust IIoT/OT

- La búsqueda desde 2024 devolvió muchos preprints, capítulos y trabajos de baja señal junto a conferencias IEEE/HICSS y revisiones. Se promovieron solo DOI verificados por Crossref y se dejó clasificación provisional cuando no hubo resumen o texto completo.
- REF-0014 y REF-0016 carecen de resumen en Crossref: no se afirma que sean experimentales.
- REF-0019 menciona implementación práctica en resumen institucional, pero falta verificar testbed y métricas en texto completo.
- Persiste escasez de evidencia en planta industrial real; REF-0006 es testbed emulado/cloud y REF-0013 es caso OT acotado.
- Falta incorporar y estudiar en detalle ISA/IEC 62443, CISA Zero Trust Maturity Model y guías sectoriales, con identificadores y acceso legal verificados.
