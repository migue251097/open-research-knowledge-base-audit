# Nota de estudio: Flexible zero trust architecture for industrial IoT

- Referencia interna: `REF-0006`
- Autores: Claudio Zanasi, Silvio Russo y Michele Colajanni.
- Publicación: *Ad Hoc Networks* 156 (2024), artículo 103414.
- DOI: `10.1016/j.adhoc.2024.103414`
- URL directa de la fuente original estudiada: https://cris.unibo.it/bitstream/11585/958250/1/1-s2.0-S1570870524000258-main.pdf
- Fecha de consulta: 2026-12-15.
- SHA-256 del documento estudiado: 5d09e5e5be262bc1e4fd5d01b19db547b74433d4ac313e4fc276801c6e29e8f8
- Copia conservada: `documents/REF-0006-flexible-zero-trust-iiot.pdf`.
- Acceso legal: artículo open access bajo CC BY-NC-ND 4.0, según Crossref y la primera página del PDF.
- Alcance real de lectura: resumen, introducción, trabajo relacionado parcial, sección 3, partes de la sección 4, sección 5, sección 6 y conclusiones. No se afirma lectura línea por línea de todo el artículo ni revisión de todas las referencias.

## Problema

Los autores sostienen que las soluciones tradicionales no fueron diseñadas para IIoT heterogéneo con operación en tiempo real estricto, alta confiabilidad y decisión distribuida. La microsegmentación ayuda a aislar recursos, pero genera muchas políticas dinámicas cuya gestión puede ser lenta y propensa a errores. Fuente: resumen e introducción, página 1 del artículo.

## Propuesta

La arquitectura combina microsegmentación con una SDN superpuesta y una capa central de gestión. La SDN aporta abstracción y aplicación de políticas entre entornos; la gestión central simplifica definición y distribución de políticas y certificados. Fuente: resumen, página 1; sección 3, páginas 3 a 5.

Principios de diseño declarados:

- **Centrado en recursos:** autenticar interacciones entre recursos, no solo usuarios. Sección 3, página 3.
- **Descentralización:** evitar puntos únicos de falla. Sección 3, página 3.
- **Bajo overhead:** respetar restricciones industriales y de tiempo real. Sección 3, página 3.
- **Compatibilidad hacia atrás:** minimizar cambios disruptivos en equipos legados. Sección 3, páginas 3 a 4.

## Diferencia frente al modelo NIST

Los autores parten del modelo lógico NIST, pero descentralizan PDP y PEP hacia los recursos. Un servicio central calcula la configuración local mínima de cada PDP y la distribuye por canales autenticados; un monitoreo central detecta discrepancias y corrige políticas. Si la gestión central deja de estar disponible temporalmente, la aplicación local de políticas continúa. Fuente: sección 3, página 4.

Los certificados digitales en la interfaz inteligente permiten autenticación mutua y metadatos de privilegios. La decisión de aceptar o rechazar puede tomarse localmente sin depender de un componente central durante el handshake. Fuente: sección 3, página 4.

## Implementación estudiada

El prototipo usa Nebula como red superpuesta SDN, con canales cifrados punto a punto y grupos de seguridad en certificados. Los autores desarrollaron gestión de configuración y distribución de certificados, adaptando Enrollment over Secure Transport. Fuente: sección 4, páginas 5 a 8.

La renovación de certificados se probó con validez de dos minutos para simular alta frecuencia. El cliente reinicia la interfaz Nebula de forma atómica; los autores reportan picos locales de latencia del orden de 100 ms en sus pruebas y 3 a 4 segundos en Windows. Fuente: sección 4.5, páginas 8 a 9.

## Evidencia experimental

El testbed incluyó dos máquinas virtuales y dos clústeres Kubernetes en zonas de disponibilidad distintas. Clientes HTTP hicieron pedidos cada 250 ms durante 15 minutos, en doce pruebas de 50 a 300 clientes. Fuente: sección 5, página 9.

Resultados reportados:

- Un servidor con 1 GB de RAM y 1 vCPU manejó más de 50 conexiones concurrentes, con uso de CPU de 18,4 % y RAM de 1,5 % en la tabla de overhead. Fuente: Tabla 1 y sección 5, página 9.
- Los autores observaron menores tiempos de respuesta y tasas de falla que la línea base sin la propuesta, atribuyéndolo en parte a la arquitectura distribuida y al modo TCP-over-UDP de Nebula. Fuente: sección 5, página 9.
- Identifican el servicio de configuración como posible cuello de botella porque mantiene estado global y se consulta en cada enrollment o re-enrollment. Fuente: sección 5, páginas 9 a 10.

## Limitaciones y riesgos

- La validación es un prototipo en entorno emulado/cloud, no una planta industrial real con controladores y restricciones físicas completas. Fuente: secciones 4 y 5.
- La propagación de cambios de topología o políticas no es instantánea; durante una remediación puede tardar más que en un sistema centralizado. Fuente: sección 6, página 11.
- Dispositivos sin soporte Nebula pueden requerir un gateway NAT en modo unsafe; si un gateway sirve a varios recursos, las conexiones entre ellos inicialmente no están cifradas. Fuente: sección 6, página 10.
- La disponibilidad de datos se declara “a pedido”, lo que limita reproducibilidad independiente inmediata. Fuente: Data availability, página 12.
- La seguridad depende de certificados, CA, NEST, monitoreo y servicio de configuración; el artículo no elimina la necesidad de proteger esos componentes.

## Evaluación separada

- **Rigor metodológico:** prototipo implementado y evaluación de rendimiento, con diseño y trade-offs explícitos; falta validación en planta real y análisis adversarial completo.
- **Actualidad:** publicado en 2024, vigente para el problema, sujeto a cambios en Nebula y amenazas IIoT.
- **Relevancia:** alta para zero trust en IIoT heterogéneo e híbrido IT/OT.
- **Calidad de evidencia:** moderada preliminar; resultados de testbed y logs, sin dataset público en el artículo.
- **Limitaciones:** emulación, dependencia de Nebula, cuello de botella de configuración, propagación y dispositivos legados.

## Pendiente

- Revisar en detalle secciones 4.1 a 4.4 y figuras/tablas completas antes de usar cifras fuera de contexto.
- Contrastar con literatura posterior a 2024 y con guías NIST/OT antes de recomendar implementación.
