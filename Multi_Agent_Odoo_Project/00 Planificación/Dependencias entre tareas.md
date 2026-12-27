---
type: planificacion
area: proyecto
project: TFG Odoo Agentic AI
status: planned
tags:
  - tfg/planificacion
  - tfg/dependencias
---

# Dependencias entre tareas

==🔴El proyecto se desarrolla de forma continua desde el **27/09/2026** hasta el **11/06/2027**. El paso de la asignatura de diseño a la asignatura de realización del TFG no supone una interrupción del proyecto: las actividades de diseño ya realizadas sirven de base para la ejecución. Las PEC1 a PEC5 del tutor corresponden al segundo semestre, del 21/02/2027 al 11/06/2027; el trabajo preparatorio puede avanzar antes de esa fecha.==

==🔴Las fechas son estimaciones de planificación. Para las actividades ya iniciadas o realizadas se han contrastado con el diario de trabajo y el historial de GitHub; para las actividades futuras son ventanas previstas que se revisarán con el director y con los enunciados y calendario oficiales de las PEC.==

## ==🟡Dependencias y ventanas temporales==

| Actividad | Requiere previamente | Inicio estimado | Fin estimado | Relación |
|---|---|---:|---:|---|
| Definición del problema, objetivos y alcance | — | 27/09/2026 | 26/12/2026 | Establece el propósito, los límites y los resultados que se pretenden alcanzar. Se revisará en PEC1. |
| Investigación documental y metodología | Problema y áreas temáticas identificados | 27/09/2026 | 31/03/2027 | Fundamenta las decisiones funcionales, arquitectónicas, tecnológicas y metodológicas. Continúa durante el desarrollo. |
| Preparación del entorno Odoo y PostgreSQL | Definición de Odoo como ERP de referencia | 27/09/2026 | 29/09/2026 | Proporciona la plataforma para las comprobaciones técnicas y la posterior integración. |
| Configuración de la API JSON-2 y primera consulta | Entorno Odoo operativo y módulos funcionales instalados | 27/09/2026 | 29/09/2026 | Verifica el acceso externo mediante la API y el ORM. |
| Inspección del esquema con DBeaver | PostgreSQL disponible y conexión configurada | 20/11/2026 | 23/11/2026 | Complementa la inspección de metadatos del ORM; no constituye la vía de acceso de los agentes. |
| Inventario técnico de Odoo y análisis de modelos | Entorno Odoo, API y módulos funcionales disponibles | 30/10/2026 | 20/02/2027 | El inventario inicial se realizó entre octubre y noviembre; la auditoría y las verificaciones pendientes se completarán antes de cerrar la generación de datos. |
| Análisis funcional y definición del escenario | Problema, alcance e inventario inicial de Odoo | 30/10/2026 | 20/02/2027 | Define el proceso, los requisitos, los cinco niveles, los datos iniciales y las referencias esperadas. El diseño ya iniciado se completa con la preparación y validación de datos. |
| Diseño de la arquitectura técnica | Análisis funcional e investigación documental | 30/10/2026 | 20/02/2027 | Concreta componentes, responsabilidades, interfaces y decisiones. Se refina al verificar compatibilidad y contratos durante la implementación. |
| Diseño de MCP y autorización por agente | Arquitectura, modelos Odoo y necesidades de consulta | 21/12/2026 | 20/02/2027 | Define el catálogo, contratos, transporte, clientes y controles. Precede a la implementación del servidor y las herramientas. |
| Preparación y carga de datos sintéticos | Escenario, modelos, relaciones y orden de creación definidos | 23/11/2026 | 21/03/2027 | El diseño del escenario y de la estrategia de datos ya se ha iniciado; la generación, carga y validación se realizarán durante el desarrollo. |
| Implementación de OdooAPIClient y herramientas MCP | Contratos de herramientas, autorización y API JSON-2 | 08/03/2027 | 04/04/2027 | MCP utiliza OdooAPIClient como única vía de acceso al ERP. Las herramientas deben estar validadas antes de integrarlas con los agentes. |
| Implementación del webhook, orquestador y agentes | Contratos de agentes, herramientas MCP y estado compartido definidos | 05/04/2027 | 02/05/2027 | El webhook inicia la investigación; LangGraph coordina los agentes y consolida los resultados. |
| Estado, checkpoints y persistencia de IncidentAnalysis | Flujo de investigación y esquema de resultados definidos | 05/04/2027 | 02/05/2027 | Permite mantener el estado de ejecución y persistir el análisis consolidado sin almacenar Chain of Thought. |
| Harness, guardrails y controles de seguridad | Interfaces de componentes, catálogo MCP y modelo de amenazas | 08/03/2027 | 25/04/2027 | Se integran transversalmente y se validan en las pruebas técnicas. |
| OpenTelemetry e instrumentación | Componentes y límites de servicio identificados | 05/04/2027 | 02/05/2027 | Instrumenta webhook, orquestador, agentes, MCP, Odoo y llamadas LLM; permite analizar la ejecución. |
| Jev Choice/Score y configuración de modelos | Semántica de decisión, escenarios y plataformas candidatas | 08/03/2027 | 25/04/2027 | Se implementa y valida la integración estructurada; el benchmark homogéneo se ejecuta con el sistema disponible. |
| Implementación de Streamlit y supervisión humana | Contrato de IncidentAnalysis y resultados de evaluación | 05/04/2027 | 02/05/2027 | Presenta evidencias, resultados y recomendaciones para revisión humana. |
| Implementación de LLM-as-a-Judge y optimizador | IncidentAnalysis, rúbrica, ground truth y modelo matemático definidos | 05/04/2027 | 02/05/2027 | Los evaluadores actúan de forma independiente después de la investigación y producen resultados estructurados. |
| Pruebas técnicas de extremo a extremo | Componentes integrados, datos cargados y controles implementados | 19/04/2027 | 10/05/2027 | Verifican contratos, consultas, routing, persistencia, evaluación, interfaz, seguridad y solo lectura. |
| Ejecución de los cinco niveles experimentales | Pruebas técnicas satisfactorias y condiciones reproducibles | 03/05/2027 | 15/05/2027 | Contrasta las investigaciones con ground truth y reference paths, conservando resultados y trazas. |
| Análisis de resultados y conclusiones | Ejecuciones experimentales y evaluaciones disponibles | 10/05/2027 | 30/05/2027 | Analiza calidad, comportamiento, errores, limitaciones y cumplimiento de objetivos. |
| Memoria, anexos y presentación | Implementación y resultados suficientemente consolidados | 03/05/2027 | 30/05/2027 | La memoria recoge métodos, recursos, arquitectura, análisis y resultados reales. El código se mantiene principalmente en el repositorio. |
| Defensa pública y entrega final | Memoria y presentación cerradas | 31/05/2027 | 11/06/2027 | Cierre del proyecto y defensa pública. |

## ==🟡Dependencias de las entregas PEC==

| Entrega | Requiere previamente | Inicio estimado | Fin estimado | Resultado / dependencia |
|---|---|---:|---:|---|
| PEC1 — Definición y plan de trabajo | Diseño elaborado hasta la fecha y orientaciones del director | 21/02/2027 | 07/03/2027 | Revisa y concreta objetivos, alcance, metodología, tareas, dependencias, riesgos y calendario. |
| PEC2 — Desarrollo del trabajo, fase 1 | Plan de trabajo acordado en PEC1 | 08/03/2027 | 04/04/2027 | Ejecuta la primera fase de desarrollo y entrega el seguimiento previsto en su enunciado. |
| PEC3 — Desarrollo del trabajo, fase 2 | Componentes y resultados de PEC2 | 05/04/2027 | 02/05/2027 | Completa el desarrollo e integración y realiza las pruebas y análisis previstos. |
| PEC4 — Cierre de la memoria y de la presentación | Desarrollo y resultados de PEC2 y PEC3 | 03/05/2027 | 30/05/2027 | Consolida memoria, anexos necesarios y presentación. |
| PEC5 — Defensa pública | Materiales finales preparados en PEC4 | 31/05/2027 | 11/06/2027 | Realiza la defensa pública y completa la última entrega del TFG. |

La distribución detallada de componentes entre PEC2 y PEC3 es provisional y se ajustará a los enunciados. Las ventanas temporales de las PEC son estimaciones, no fechas oficiales de entrega; se han situado dentro del segundo semestre, entre el 21/02/2027 y el 11/06/2027.

## ==🔵Actividades que pueden desarrollarse en paralelo[^1]==

- La investigación documental, el registro de decisiones y la actualización de la memoria continúan durante todo el proyecto.
- El análisis detallado de modelos Odoo puede avanzar en paralelo con el cierre de la arquitectura, siempre que se contraste con el esquema real.
- El diseño de agentes, herramientas MCP, estado y observabilidad evoluciona de forma coordinada, con interfaces y contratos explícitos.
- La definición de la rúbrica del juez y del modelo de optimización puede avanzar en paralelo con el desarrollo del sistema.
- La preparación de datos y la implementación de componentes pueden solaparse parcialmente, siempre que los contratos y las condiciones del escenario estén suficientemente definidos.
- La memoria se redacta de forma incremental y se consolida al disponer de resultados verificables.

## ==🔴Gestión de cambios==

==🔴El diseño elaborado hasta la fecha es una base de partida, no una obligación de implementar todos sus apartados ni de conservar todas las decisiones sin cambios. Los ajustes de alcance se revisarán con el director en PEC1 y se mantendrá la temática y el enfoque general del TFG. Las fechas se actualizarán cuando se publiquen el calendario oficial y los enunciados de las entregas.==

[^1]: Revisar que todas estas tareas estén añadidas a la lista de tareas
