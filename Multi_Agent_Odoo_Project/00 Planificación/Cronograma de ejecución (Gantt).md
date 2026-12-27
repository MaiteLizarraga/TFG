---
type: planificacion
area: proyecto
project: TFG Odoo Agentic AI
status: planned
tags:
  - tfg/planificacion
  - tfg/cronograma
---

# Cronograma de ejecución (Gantt)

## Criterios de planificación

==🟡El proyecto se desarrolla de forma continua desde el **27/09/2026** hasta el **11/06/2027**. El trabajo de diseño realizado en la asignatura actual enlaza directamente con la realización del TFG; no se contempla un parón entre ambas asignaturas. Las PEC1 a PEC5 indicadas por el tutor se desarrollan en el segundo semestre, del **21/02/2027** al **11/06/2027**; las actividades previas son preparatorias[^1].==

==🔴Las fechas anteriores al 26/12/2026 se han estimado a partir del diario de trabajo y del historial de GitHub. Las fechas posteriores son estimaciones de ejecución, ya que todavía no se dispone del calendario oficial ni de los enunciados detallados de las PEC. Las ventanas pueden solaparse cuando las actividades no presentan una dependencia estricta.==

## Cronograma general

| ID | Bloque de trabajo / entrega | Actividades principales | Inicio estimado | Fin estimado | Duración aproximada | Estado |
|---|---|---|---:|---:|---:|---|
| D1 | Definición del proyecto | Problema, motivación, objetivos, alcance, delimitaciones y criterios de éxito. | 27/09/2026 | ==🟡26/12/2026== | ==🟡13 semanas== | ==🟡Primera versión elaborada; revisión en PEC1== |
| D2 | Investigación y metodología | Investigación documental, marco conceptual, selección de fuentes, metodología, riesgos y recursos. | 27/09/2026 | 31/03/2027 | 27 semanas | En curso |
| D3 | Análisis funcional y escenario | Actores, proceso de investigación, requisitos, cinco niveles de complejidad, datos y referencias esperadas. | 30/10/2026 | ==🟡15/02/2027== | 15 semanas | Diseño avanzado; preparación y validación de datos pendientes |
| D4 | Análisis técnico y arquitectura | Arquitectura, API JSON-2, MCP, LangGraph, agentes, estado, evaluadores, seguridad y observabilidad. | 30/10/2026 | ==🟡28/02/2027== | 18 semanas | Diseño avanzado; contratos e implementación pendientes |
| ==🟢D5== | ==🟢Viabilidad técnica preliminar== | ==🟢Entorno Odoo, inventario de modelos y campos, consultas de prueba y comprobaciones de integración.== | ==🟢27/09/2026== | ==🟢23/11/2026== | ==🟢9 semanas== | ==🟢Primera versión realizada; verificaciones complementarias pendientes[^2]== |
| PEC1 | Definición y plan de trabajo | Revisar la propuesta; concretar objetivos, alcance, metodología, tareas, dependencias, riesgos, hitos y calendario con el director. | ==🟡21/02/2027== | ==🟡07/03/2027== | 2 semanas | Pendiente |
| PEC2 | Desarrollo del trabajo — fase 1 | Ejecutar la primera fase de desarrollo conforme al plan aprobado y preparar la entrega de seguimiento indicada en el enunciado. | ==🟡08/03/2027== | ==🟡04/04/2027== | 4 semanas | Pendiente |
| PEC3 | Desarrollo del trabajo — fase 2 | Completar la segunda fase de desarrollo e integración; realizar las pruebas y análisis previstos para esta entrega. | ==🟡05/04/2027== | ==🟡02/05/2027== | 4 semanas | Pendiente |
| PEC4 | Cierre de la memoria y de la presentación | Consolidar metodología, recursos, arquitectura, implementación, análisis, resultados, discusión y conclusiones; revisar memoria y presentación. | ==🟡03/05/2027== | ==🟡30/05/2027== | 4 semanas | Pendiente |
| PEC5 | Defensa pública y entrega final | Preparar y realizar la defensa pública del TFG y completar la última entrega. | ==🟡31/05/2027== | ==🟡11/06/2027== | 2 semanas | Pendiente |

## ==🟡Desglose orientativo de ejecución técnica==

| Bloque | Actividades principales | Inicio estimado | Fin estimado |
|---|---|---:|---:|
| Cierre del diseño y planificación | Revisar objetivos, alcance, criterios de aceptación, riesgos y plan con el director. | 27/12/2026 | 17/01/2027 |
| Auditoría del inventario Odoo y contratos | Completar verificaciones del esquema, relaciones, permisos y contratos de herramientas. | 01/02/2027 | 20/02/2027 |
| Datos sintéticos | Completar generador, carga por API JSON-2/ORM y validación del escenario. | 21/02/2027 | 21/03/2027 |
| MCP y acceso a Odoo | Implementar OdooAPIClient, servidor, clientes, herramientas y autorización. | 08/03/2027 | 04/04/2027 |
| Orquestación y agentes | Implementar webhook, LangGraph, agentes especializados, routing y consolidación. | 08/03/2027 | 18/04/2027 |
| Estado y persistencia | Implementar estado, checkpoints y persistencia de IncidentAnalysis. | 08/03/2027 | 18/04/2027 |
| Harness, guardrails y seguridad | Implementar controles de ejecución, validación, mínimo privilegio y pruebas de solo lectura. | 08/03/2027 | 25/04/2027 |
| Jev e inferencia | Integrar Choice/Score, configurar modelos y realizar comparación homogénea de plataformas. | 08/03/2027 | 25/04/2027 |
| Observabilidad | Instrumentar con OpenTelemetry y configurar recogida de trazas, métricas y logs. | 05/04/2027 | 02/05/2027 |
| Evaluadores | Implementar y validar LLM-as-a-Judge y optimizador matemático. | 05/04/2027 | 02/05/2027 |
| Interfaz y supervisión humana | Implementar Streamlit, presentación de evidencias y revisión de recomendaciones. | 05/04/2027 | 02/05/2027 |
| Pruebas de integración | Ejecutar pruebas unitarias, integración, seguridad y extremo a extremo. | 19/04/2027 | 10/05/2027 |
| Experimentación y análisis | Ejecutar los cinco niveles, revisar trazas y resultados, analizar limitaciones y conclusiones. | 03/05/2027 | 30/05/2027 |
| Memoria y presentación | Consolidar memoria, anexos, referencias, repositorio y presentación final. | 03/05/2027 | 30/05/2027 |
| Defensa y cierre | Preparar la defensa y completar la entrega final. | 31/05/2027 | 11/06/2027 |

## Representación temporal resumida

| Periodo | Actividad predominante |
|---|---|
| 27/09/2026 – 29/09/2026 | Puesta en marcha de Ubuntu, Docker, Odoo, PostgreSQL, módulos funcionales y primera consulta JSON-2. |
| 30/09/2026 – 30/10/2026 | Análisis inicial, investigación documental y consolidación de decisiones de arquitectura. |
| 30/10/2026 – 23/11/2026 | Inventario de módulos y modelos, diseño funcional, escenarios experimentales y estrategia de datos sintéticos. |
| 24/11/2026 – 26/12/2026 | Análisis funcional y técnico, diseño de evaluación, MCP, estado, observabilidad y consolidación de la propuesta. |
| 27/12/2026 – 20/02/2027 | Trabajo preparatorio: cierre de análisis funcional y técnico, contratos, auditoría y preparación de datos. |
| 21/02/2027 – 07/03/2027 | PEC1: definición y plan de trabajo; revisión del alcance y calendario con el director. |
| 08/03/2027 – 04/04/2027 | PEC2: desarrollo fase 1; datos sintéticos, MCP/Odoo y primera versión del flujo agentic. |
| 05/04/2027 – 02/05/2027 | PEC3: desarrollo fase 2; integración, evaluadores, observabilidad, interfaz y pruebas. |
| 03/05/2027 – 30/05/2027 | PEC4: pruebas finales, experimentación, análisis, memoria y presentación. |
| 31/05/2027 – 11/06/2027 | PEC5: defensa pública y entrega final. |

## Seguimiento y actualización

- Sustituir las estimaciones por las fechas oficiales cuando se publiquen el calendario y los enunciados de PEC1 a PEC5.
- Desglosar las actividades de PEC2 y PEC3 en tareas más precisas durante PEC1.
- Revisar las dependencias antes de modificar el orden o la duración de las actividades.
- Actualizar el estado con evidencias de avance, sin confundir diseño, primera implementación, revisión y validación final.
- Mantener coordinados este cronograma, [[Hitos y entregables]], [[Dependencias entre tareas]] y [[Lista de tareas]].
- Revisar el alcance con el director en PEC1: el análisis realizado hasta la fecha sirve de base, pero no obliga a trasladar todos sus apartados al desarrollo ni a la memoria final.

**Fecha de inicio del proyecto:** 27/09/2026.  
**Inicio del segundo semestre y de PEC1:** 21/02/2027.  
**Fecha de finalización prevista:** 11/06/2027.

[^1]: Revisar cuando se sepa

[^2]: Mover a D2, correr los demás una posición.
