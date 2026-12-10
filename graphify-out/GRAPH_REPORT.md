# Graph Report - Seguridad-informatica  (2026-12-09)

## Corpus Check
- Corpus is ~3,836 words - fits in a single context window. You may not need a graph.

## Summary
- 29 nodes · 59 edges · 5 communities
- Extraction: 86% EXTRACTED · 14% INFERRED · 0% AMBIGUOUS · INFERRED: 8 edges (avg confidence: 0.94)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- Seguridad Web, Ética y Reglas
- Bases de Datos, Guías y Memoria
- Fundamentos, Estándares y Riesgos
- Redes LAN/Wi-Fi y Propuesta Integral
- Planificación, Informe UEA y Cierre

## God Nodes (most connected - your core abstractions)
1. `Guía de Prácticas #01 (UEA-L-UFPTI-015)` - 12 edges
2. `Proyecto Seguridad Informática (README)` - 9 edges
3. `Sección 8: Propuesta Integral de Seguridad Informática` - 9 edges
4. `Metodología Incremental de 4 Entregas (entregas/README.md)` - 7 edges
5. `Entrega 4: Redes LAN/Wi-Fi y Propuesta Final` - 6 edges
6. `Entrega 1: Fundamentos y Riesgos` - 5 edges
7. `Sección 4: Seguridad para Sistemas Web` - 5 edges
8. `Sección 7: Análisis de Tráfico, Monitoreo y Evidencias` - 5 edges
9. `Principio Ético y Autorización Expresa en Entornos Controlados` - 5 edges
10. `Entrega 2: Seguridad Web` - 4 edges

## Surprising Connections (you probably didn't know these)
- `Proyecto Seguridad Informática (README)` --cites--> `Guía de Prácticas #01 (UEA-L-UFPTI-015)`  [EXTRACTED]
  README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Definición de Escenario Organizacional (Pendiente)` --conceptually_related_to--> `Principio Ético y Autorización Expresa en Entornos Controlados`  [EXTRACTED]
  README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Entrega 4: Redes LAN/Wi-Fi y Propuesta Final` --references--> `Sección 9: Presentación Final del Proyecto`  [EXTRACTED]
  entregas/entrega-4-redes-y-propuesta-final/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf
- `Sección 9: Presentación Final del Proyecto` --conceptually_related_to--> `Criterios Informe Final UEA y APA 7.ª Edición`  [EXTRACTED]
  guia/Guia_Practicas_01_Seguridad_Informatica.pdf → README.md
- `Entrega 1: Fundamentos y Riesgos` --references--> `Sección 1: Caracterización del Entorno y Activos`  [EXTRACTED]
  entregas/entrega-1-fundamentos-y-riesgos/README.md → guia/Guia_Practicas_01_Seguridad_Informatica.pdf

## Hyperedges (group relationships)
- **Estructura de Cuatro Entregas Incrementales del Proyecto** — entregas_entrega_1_fundamentos_y_riesgos_readme_entrega_1, entregas_entrega_2_seguridad_web_readme_entrega_2, entregas_entrega_3_seguridad_bases_de_datos_readme_entrega_3, entregas_entrega_4_redes_y_propuesta_final_readme_entrega_4 [EXTRACTED 1.00]
- **Componentes Técnicos de la Propuesta Integral de Seguridad** — guia_guia_practicas_01_seguridad_informatica_seccion_4_seguridad_web, guia_guia_practicas_01_seguridad_informatica_seccion_5_seguridad_bd, guia_guia_practicas_01_seguridad_informatica_seccion_6_redes_lan_wifi, guia_guia_practicas_01_seguridad_informatica_seccion_8_propuesta_integral [EXTRACTED 1.00]

## Communities (5 total, 0 thin omitted)

### Community 0 - "Seguridad Web, Ética y Reglas"
Cohesion: 0.38
Nodes (4): Entrega 2: Seguridad Web, Alcance Permitido en Laboratorios Locales Controlados, Buenas Prácticas OWASP y Laboratorios (ZAP, Burp Suite, Juice Shop, DVWA, WebGoat), Sección 4: Seguridad para Sistemas Web

### Community 1 - "Bases de Datos, Guías y Memoria"
Cohesion: 0.38
Nodes (7): Entrega 3: Seguridad en Bases de Datos, Metodología Incremental de 4 Entregas (entregas/README.md), Guía de Prácticas #01 (UEA-L-UFPTI-015), Motores BD y Controles Preventivos SQLi (MySQL, PostgreSQL, MariaDB, SQLite, phpMyAdmin), Sección 5: Seguridad en Bases de Datos, Instructivo Base de Estudiantes (INSTRUCCIONES_BASE_ESTUDIANTES.md), Memoria Persistente del Proyecto con Graphify

### Community 2 - "Fundamentos, Estándares y Riesgos"
Cohesion: 0.40
Nodes (6): Entrega 1: Fundamentos y Riesgos, Estándares ISO/IEC 27001, ISO/IEC 27002 y NIST CSF, Principios CIA, Autenticación, Autorización, Trazabilidad, No Repudio y Continuidad, Sección 1: Caracterización del Entorno y Activos, Sección 2: Fundamentos, Modelos y Estándares, Sección 3: Gestión del Riesgo, Amenazas y Vulnerabilidades

### Community 3 - "Redes LAN/Wi-Fi y Propuesta Integral"
Cohesion: 0.70
Nodes (5): Entrega 4: Redes LAN/Wi-Fi y Propuesta Final, Sección 6: Seguridad en Redes LAN e Inalámbricas, Sección 7: Análisis de Tráfico, Monitoreo y Evidencias, Sección 8: Propuesta Integral de Seguridad Informática, Simuladores de Red y Analizadores (Packet Tracer, GNS3, EVE-NG, Wireshark, Wazuh)

### Community 4 - "Planificación, Informe UEA y Cierre"
Cohesion: 0.50
Nodes (4): Sección 9: Presentación Final del Proyecto, Criterios Informe Final UEA y APA 7.ª Edición, Hoja de Ruta de 6 Fases (0 a 6), Proyecto Seguridad Informática (README)

## Knowledge Gaps
- **3 isolated node(s):** `Hoja de Ruta de 6 Fases (0 a 6)`, `Estándares ISO/IEC 27001, ISO/IEC 27002 y NIST CSF`, `Memoria Persistente del Proyecto con Graphify`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 3 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `Guía de Prácticas #01 (UEA-L-UFPTI-015)` connect `Bases de Datos, Guías y Memoria` to `Seguridad Web, Ética y Reglas`, `Fundamentos, Estándares y Riesgos`, `Redes LAN/Wi-Fi y Propuesta Integral`, `Planificación, Informe UEA y Cierre`?**
  _High betweenness centrality (0.362) - this node is a cross-community bridge._
- **Are the 6 inferred relationships involving `Sección 8: Propuesta Integral de Seguridad Informática` (e.g. with `Sección 1: Caracterización del Entorno y Activos` and `Sección 3: Gestión del Riesgo, Amenazas y Vulnerabilidades`) actually correct?**
  _`Sección 8: Propuesta Integral de Seguridad Informática` has 6 INFERRED edges - model-reasoned connections that need verification._
- **What connects `Hoja de Ruta de 6 Fases (0 a 6)`, `Estándares ISO/IEC 27001, ISO/IEC 27002 y NIST CSF`, `Memoria Persistente del Proyecto con Graphify` to the rest of the system?**
  _3 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Why does `Proyecto Seguridad Informática (README)` connect `Planificación, Informe UEA y Cierre` to `Seguridad Web, Ética y Reglas`, `Bases de Datos, Guías y Memoria`, `Fundamentos, Estándares y Riesgos`, `Redes LAN/Wi-Fi y Propuesta Integral`?**
  _High betweenness centrality (0.235) - this node is a cross-community bridge._
- **Why does `Sección 8: Propuesta Integral de Seguridad Informática` connect `Redes LAN/Wi-Fi y Propuesta Integral` to `Seguridad Web, Ética y Reglas`, `Bases de Datos, Guías y Memoria`, `Fundamentos, Estándares y Riesgos`?**
  _High betweenness centrality (0.110) - this node is a cross-community bridge._