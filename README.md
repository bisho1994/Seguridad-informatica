# Seguridad informática

## Estado del proyecto

**En preparación; las actividades todavía no han comenzado.** Aún no se ha definido la empresa u organización, real o ficticia, con la que se trabajará. La elección del escenario es un requisito previo para iniciar la práctica. Si se elige una organización real, cualquier observación o prueba deberá limitarse a sistemas propios o contar con autorización expresa.

Por ahora, el trabajo se limita a analizar la guía y planificar su desarrollo. No se han realizado análisis técnicos, pruebas, simulaciones ni recolección de evidencias, y no existen resultados que reportar.

## Estructura de entregas

El trabajo se organizará en cuatro entregas parciales e incrementales. Cada etapa tendrá un informe de avance en formato UEA, diapositivas, un guion cronometrado para el video y una carpeta de evidencias. La estructura ya está creada, pero todavía no contiene desarrollo técnico.

| Entrega | Alcance según la guía | Carpeta |
|---|---|---|
| 1. Fundamentos y riesgos | Secciones 1–3: caracterización del entorno y activos; fundamentos, modelos y estándares; amenazas, vulnerabilidades y gestión del riesgo. | [entrega-1-fundamentos-y-riesgos](entregas/entrega-1-fundamentos-y-riesgos/README.md) |
| 2. Seguridad web | Sección 4: escenario y arquitectura web, superficie de exposición, análisis de seguridad y controles. | [entrega-2-seguridad-web](entregas/entrega-2-seguridad-web/README.md) |
| 3. Seguridad en bases de datos | Sección 5: activos y riesgos de datos, control de acceso, protección, respaldo y recuperación. | [entrega-3-seguridad-bases-de-datos](entregas/entrega-3-seguridad-bases-de-datos/README.md) |
| 4. Redes LAN/Wi-Fi y propuesta final | Secciones 6–9: redes LAN e inalámbricas; análisis de tráfico y monitoreo; propuesta integral; informe y presentación final. | [entrega-4-redes-y-propuesta-final](entregas/entrega-4-redes-y-propuesta-final/README.md) |

Cada carpeta de entrega contiene `documento/`, `presentacion/`, `guion-video/` y `evidencias/`. El README de cada etapa delimita las secciones que le corresponden. La empresa u organización sigue pendiente de definición; crear estas carpetas no significa que las actividades hayan comenzado.

## Documento de referencia

El análisis de este README se basa en la [Guía de Prácticas #01](guia/Guia_Practicas_01_Seguridad_Informatica.pdf), correspondiente a la asignatura Seguridad Informática de la Universidad Estatal Amazónica (UEA).

La práctica propone diseñar, analizar y evaluar un esquema integral de seguridad para una organización, abarcando sistemas web, bases de datos, redes LAN e inalámbricas. La guía indica una duración de **32 horas**, trabajo individual o en grupos de hasta tres personas, y actividades distribuidas entre las semanas 1 y 15; el informe y el video se presentan en la semana 16 por el aula virtual de la asignatura. Todo el trabajo debe ajustarse al formato UEA y realizarse con criterios éticos, académicos y legales.

## Análisis de la guía

La práctica tiene una secuencia acumulativa: primero define el contexto y los activos de la organización; después analiza principios y riesgos; luego estudia los componentes web, de datos y de red; y finalmente integra los hallazgos en una propuesta y en los entregables académicos. Por ello, la definición del escenario organizacional debe preceder a las demás fases.

### Bloques de trabajo y productos previstos

1. **Caracterización del entorno y sus activos.** Describir la organización, actividad, usuarios, áreas, servicios y sistemas tecnológicos; inventariar y clasificar activos según confidencialidad, integridad y disponibilidad; representar el entorno en un diagrama.
2. **Fundamentos, modelos y estándares.** Relacionar el escenario con confidencialidad, integridad, disponibilidad, autenticación, autorización, trazabilidad, no repudio y continuidad; considerar ISO/IEC 27001, ISO/IEC 27002, el Marco de Ciberseguridad NIST y políticas internas. Producir una tabla que relacione activos, amenazas, vulnerabilidades, impactos y controles recomendados.
3. **Riesgos, amenazas y vulnerabilidades.** Identificar amenazas internas y externas y perfiles de riesgo pertinentes al escenario. Elaborar una matriz con activo, amenaza, vulnerabilidad, probabilidad, impacto, nivel de riesgo y tratamiento; justificar la priorización.
4. **Seguridad web.** Definir una aplicación y describir su arquitectura, componentes y superficie de exposición. Analizar riesgos tomando como referencia buenas prácticas OWASP; si se realiza una revisión, limitarla a un laboratorio propio o autorizado. Documentar controles preventivos para autenticación, sesiones, permisos, entradas, cookies, errores, monitoreo y API.
5. **Seguridad de bases de datos.** Identificar datos y riesgos; diseñar roles y privilegios bajo mínimo privilegio; describir o aplicar, según el alcance autorizado, controles de acceso, respaldo, restauración y auditoría. Explicar conceptualmente el riesgo de inyección SQL y sus medidas preventivas, y considerar cifrado, hardening, recuperación y separación de ambientes.
6. **Redes LAN e inalámbricas.** Diseñar o simular una topología relacionada con el escenario, incluidos los segmentos y controles pertinentes. Analizar riesgos de acceso, configuración y monitoreo; proponer segmentación, listas de control, hardening y una configuración inalámbrica segura, incluida una red de invitados cuando corresponda.
7. **Tráfico, monitoreo y evidencias.** Observar tráfico y registros únicamente en un entorno propio, simulado o autorizado. Interpretar protocolos, extremos, puertos y riesgos de forma básica; guardar capturas claras y explicar qué muestran.
8. **Propuesta integral.** Consolidar el escenario, inventario, matriz de riesgos, controles físicos y lógicos, medidas para web, bases de datos y redes, políticas, monitoreo, respaldos y respuesta ante incidentes. Preparar un diagrama final y explicar cómo la propuesta apoya la confidencialidad, integridad, disponibilidad, trazabilidad y continuidad.
9. **Presentación y entrega.** Preparar el informe en el formato UEA y una exposición o video de 10 a 15 minutos. Incluir diagramas, matrices, tablas, capturas y demás evidencias pertinentes; comprobar que el enlace del video permita el acceso requerido.

### Herramientas mencionadas

La guía presenta opciones, no una lista obligatoria de instalaciones: Draw.io, Lucidchart, Visio, PowerPoint o Canva para diagramas; Cisco Packet Tracer, GNS3 o EVE-NG para simulación de redes; Wireshark y registros del sistema para observación; OWASP ZAP, Burp Suite Community o listas de verificación para revisiones web; y MySQL, PostgreSQL, MariaDB, SQLite o herramientas equivalentes para bases de datos. También nombra laboratorios educativos como OWASP Juice Shop, DVWA y WebGoat, y herramientas de monitoreo como Wazuh. La selección dependerá del escenario, la disponibilidad y el alcance autorizado; no se ha elegido ni ejecutado ninguna.

## Hoja de ruta propuesta

La siguiente secuencia organiza el trabajo descrito por la guía; no significa que las actividades ya estén en curso.

| Fase | Enfoque | Resultado que se preparará |
|---|---|---|
| 0. Definir el escenario | Elegir la organización real o ficticia, su contexto y el alcance. Si es real, confirmar permisos y límites antes de cualquier actividad. | Descripción del escenario y alcance acordado. |
| 1. Caracterizar | Identificar usuarios, servicios, sistemas y activos; valorar su importancia y dependencias. | Inventario/clasificación inicial y diagrama del entorno. |
| 2. Establecer fundamentos y riesgos | Relacionar principios y estándares; identificar amenazas, vulnerabilidades e impactos; priorizar. | Tabla de amenazas y controles, matriz de riesgos priorizada. |
| 3. Analizar componentes | Revisar conceptualmente la aplicación web y la base de datos; diseñar controles y roles. | Descripción de arquitectura, riesgos y controles propuestos. |
| 4. Diseñar y observar la red | Preparar una topología LAN/inalámbrica y, si corresponde, simularla; observar tráfico o registros solo en un entorno autorizado. | Diagrama o simulación, análisis y evidencias explicadas. |
| 5. Integrar la propuesta | Consolidar los controles y justificar su aporte a los objetivos de seguridad y continuidad. | Propuesta integral y diagrama final. |
| 6. Documentar y presentar | Completar el informe UEA, anexos y presentación/video; revisar referencias, permisos del enlace y requisitos de entrega. | Informe y video/exposición listos para la entrega indicada en la semana 16. |

## Criterios para el informe final

- Mantener la estructura indicada por la guía: **introducción, desarrollo, resultados, conclusiones, bibliografía y anexos**.
- La introducción debe fundamentar el tema, presentar antecedentes y justificarlo; la guía pide citas de autores publicados en los últimos cinco años.
- El desarrollo debe describir el escenario, ubicación o ambiente, procedimientos y actividades que efectivamente se realicen.
- Los resultados y las conclusiones deben derivarse de las actividades realizadas; no deben redactarse como hallazgos antes de contar con evidencia.
- Aplicar **APA 7.ª edición** a las referencias y priorizar bibliografía reciente; la guía reserva las fuentes de más de cinco años para casos excepcionales.
- Incluir en anexos únicamente evidencias pertinentes, claras y obtenidas de forma ética y autorizada.

## Límites y decisiones pendientes

- **Pendiente principal:** definir la empresa u organización real o ficticia.
- Antes de avanzar a las fases técnicas, acordar alcance, herramientas y, para un entorno real, autorización expresa.
- Las herramientas, laboratorios y simuladores son opciones sujetas a disponibilidad; la guía permite alternativas equivalentes.
- Ninguna prueba, escaneo, acceso o intervención se realizará sobre sistemas reales sin autorización.
- El README es un análisis y una hoja de ruta, no sustituye el formato oficial del informe ni registra actividades ya ejecutadas.
