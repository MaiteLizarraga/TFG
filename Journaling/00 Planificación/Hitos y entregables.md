---
type: planificacion
area: proyecto
project: TFG Odoo Agentic AI
status: planned
tags:
  - tfg/planificacion
  - tfg/hitos
  - tfg/entregables
---

# Hitos y entregables

Los hitos representan resultados verificables que permiten comprobar el avance del proyecto. Se relacionan con las fases del [[Cronograma de ejecución (Gantt)]] y con las dependencias descritas en [[Dependencias entre tareas]].

| Hito | Resultado esperado | Entregables asociados | Fase |
|---|---|---|---|
| H1. Diseño y alcance definidos | Arquitectura, alcance y escenario experimental especificados. | Diseño de arquitectura; definición de los cinco niveles de complejidad; especificación inicial de datos y referencias de evaluación. | F2 |
| H2. Entorno y datos preparados | Odoo configurado y escenario sintético preparado para las pruebas. | Entorno Odoo 19 CE; módulos funcionales y dependencias; datos sintéticos y documentación de modelos y relaciones. | F3 |
| H3. Integración básica operativa | Comunicación entre el sistema de investigación y Odoo mediante interfaces controladas. | Integración API JSON-2; cliente y herramientas MCP necesarias; pruebas de consulta. | F4 |
| H4. Flujo multiagente integrado | Orquestador y agentes especializados ejecutan una investigación coordinada. | Orquestador LangGraph; PurchaseAgent, InventoryAgent, ManufacturingAgent y SalesAgent; consolidación de resultados en IncidentAnalysis. | F4 |
| H5. Controles y trazabilidad incorporados | Ejecución delimitada, gestión de errores y observabilidad disponibles. | Agent Harness; guardrails; gestión del estado; trazabilidad; instrumentación OpenTelemetry. | F5 |
| H6. Evaluación preparada | Procedimientos y evaluadores definidos para los escenarios. | Diseño experimental; rúbrica LLM-as-a-Judge; formulación del modelo de optimización matemática; casos de prueba y referencias. | F6 |
| H7. Evaluación completada | Resultados de los escenarios analizados y limitaciones identificadas. | Resultados de pruebas técnicas, evaluación semántica y evaluación operativa; análisis de resultados y limitaciones. | F7 |
| H8. Proyecto documentado y cerrado | Memoria y documentación revisadas y preparadas para la entrega. | Memoria del TFG; documentación técnica; anexos y material de soporte. | F8 |

## Criterios de cierre

- Cada hito deberá contar con evidencias verificables de su cumplimiento.
- Los entregables técnicos deberán distinguir los componentes implementados de los diseños pendientes o no incluidos en el alcance.
- Los resultados experimentales deberán poder relacionarse con los escenarios, datos y criterios de evaluación utilizados.
- Las fechas de consecución se añadirán cuando se cierre el cronograma.

## Seguimiento de hitos

Las fechas, el estado real y las evidencias de cada hito se actualizarán durante la ejecución del proyecto y se mantendrán coordinados con [[Cronograma de ejecución (Gantt)]].
