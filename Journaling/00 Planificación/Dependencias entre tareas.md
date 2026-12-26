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

Este documento recoge las relaciones de precedencia entre las actividades de diseño realizadas en la asignatura actual y las actividades de ejecución previstas para la asignatura de TFG del semestre siguiente.

La planificación distingue dos contextos:

- **Asignatura actual — diseño del TFG:** definición del problema, alcance, objetivos, investigación documental, análisis funcional y técnico, diseño de la solución, escenario experimental, evaluación prevista y planificación. Los prototipos, pruebas de viabilidad y verificaciones técnicas realizados en esta asignatura sirven como evidencia para el diseño, pero no determinan por sí mismos los entregables que deberán desarrollarse o presentarse en el TFG.
- **Asignatura de realización del TFG — ejecución:** desarrollo progresivo del proyecto mediante PEC1 a PEC5. El alcance concreto de cada entrega se ajustará a la guía docente y a las indicaciones del director.

## Dependencias de la fase de diseño

| Actividad | Requiere previamente | Relación |
|---|---|---|
| Definición del problema, objetivos y alcance | — | Establece el propósito, los límites y los resultados que se pretenden alcanzar. |
| Investigación documental | Problema y áreas temáticas identificados | Fundamenta las decisiones funcionales, arquitectónicas, tecnológicas y metodológicas. Puede continuar durante todo el proyecto. |
| Análisis funcional | Problema, objetivos y alcance iniciales | Identifica actores, procesos, requisitos, escenarios y resultados esperados. |
| Análisis técnico y arquitectura conceptual | Análisis funcional inicial e investigación documental | Traduce los requisitos a componentes, responsabilidades, interfaces y decisiones técnicas. Puede iterarse a medida que se resuelvan cuestiones abiertas. |
| Inventario técnico de Odoo y comprobaciones de API | Entorno Odoo disponible y módulos funcionales identificados | Aporta evidencia sobre modelos, campos, relaciones, permisos y viabilidad de la integración. Las comprobaciones preliminares no sustituyen las pruebas de la implementación final. |
| Diseño del escenario y de los datos de prueba | Análisis funcional e inventario de Odoo | Define las condiciones iniciales, los cinco niveles de complejidad, los datos necesarios y las referencias esperadas. |
| Diseño de MCP, orquestación y agentes | Arquitectura conceptual, análisis funcional e inventario de modelos/herramientas | Permite especificar contratos, permisos, responsabilidades y coordinación antes de implementar los componentes. |
| Diseño de estado, persistencia, harness y observabilidad | Flujo funcional y arquitectura de integración | Define cómo se controlará, conservará y observará la ejecución. Algunas decisiones pueden cerrarse durante la implementación. |
| Diseño de los evaluadores y del procedimiento experimental | Escenarios, ground truth, resultados esperados y propuesta de arquitectura | Permite definir de forma independiente la rúbrica del LLM-as-a-Judge, el modelo de optimización y los criterios de análisis. Su implementación y validación requieren el sistema ejecutable. |
| Plan de trabajo y entregables del TFG | Alcance, metodología, dependencias, riesgos y recursos identificados | Organiza la ejecución futura y se concreta en la PEC1 de la asignatura de TFG. |

## Dependencias de la asignatura de realización del TFG

La secuencia siguiente refleja la estructura comunicada para la asignatura. La asignación detallada de componentes a PEC2 y PEC3 es orientativa y deberá ajustarse a las instrucciones de cada reto.

| Entrega | Requiere previamente | Resultado / dependencia |
|---|---|---|
| PEC1 — Definición y plan de trabajo | Diseño elaborado en la asignatura actual y orientaciones del director | Revisa y concreta objetivos, alcance, metodología, planificación, riesgos y entregables. Constituye la referencia de ejecución del TFG. |
| PEC2 — Desarrollo, fase 1 | PEC1 definida y entorno/recursos disponibles | Desarrolla la primera parte del sistema conforme al plan aprobado. Las prioridades y criterios de aceptación se concretarán en la PEC1 y en el enunciado de la PEC2. |
| PEC3 — Desarrollo, fase 2 | Resultados y componentes de PEC2 | Completa e integra el desarrollo, aborda las pruebas previstas y obtiene resultados suficientes para el cierre. El alcance concreto dependerá del plan y del enunciado de la PEC3. |
| PEC4 — Cierre de memoria y presentación | Desarrollo y resultados de PEC2/PEC3 | Consolida metodología, implementación, resultados, discusión, conclusiones, limitaciones, memoria y presentación. |
| PEC5 — Defensa pública | PEC4 y materiales finales aceptados | Prepara y realiza la defensa pública del trabajo. |

## Dependencias técnicas relevantes durante la ejecución

- **Modelos, campos, relaciones y permisos de Odoo → herramientas MCP:** el catálogo de herramientas debe basarse en el esquema real y en las necesidades de consulta de cada dominio.
- **API JSON-2 y `OdooAPIClient` → servidor y clientes MCP:** MCP encapsula las consultas al ERP; no proporciona acceso directo a PostgreSQL.
- **Herramientas MCP y autorización → agentes especializados:** cada agente necesita únicamente las herramientas de su dominio y el servidor debe validar también la autorización.
- **Contratos de agentes y estado compartido → orquestación LangGraph:** el grafo coordina los agentes y consolida sus resultados sin comunicación directa entre ellos.
- **Orquestador y agentes → `IncidentAnalysis`:** el objeto consolidado recoge resultados, evidencias, consultas y justificaciones de la investigación.
- **`IncidentAnalysis` → evaluadores e interfaz:** el LLM-as-a-Judge y el optimizador reciben el resultado consolidado como evaluadores independientes; Streamlit presenta la investigación y sus evaluaciones.
- **Escenario, datos iniciales y ground truth → pruebas y evaluación:** las ejecuciones deben partir de condiciones reproducibles y referencias definidas con independencia de las respuestas del sistema.
- **Propuestas formalizables → optimización matemática:** solo las propuestas expresables mediante variables, restricciones y objetivos cuantificables pueden evaluarse mediante el optimizador.
- **Instrumentación de los componentes → análisis operativo:** OpenTelemetry debe integrarse en los servicios y llamadas cuya ejecución se quiera observar.
- **Controles de seguridad → integración completa:** mínimo privilegio, validación de parámetros, límites de ejecución y ausencia de escrituras deben comprobarse en las interfaces y componentes correspondientes.

## Actividades que pueden desarrollarse en paralelo

- La investigación documental y la actualización de la memoria pueden continuar durante todas las fases.
- El análisis detallado de modelos Odoo puede avanzar en paralelo con el cierre de la arquitectura, siempre que se mantenga el contraste con el esquema real.
- El diseño de agentes, herramientas MCP, estado y observabilidad puede evolucionar de forma coordinada, con interfaces y contratos explícitos.
- La definición de la rúbrica del juez y del modelo de optimización puede avanzar en paralelo con el desarrollo del sistema.
- La preparación de datos y la implementación de componentes pueden solaparse parcialmente, siempre que los contratos y las condiciones del escenario estén suficientemente definidos.
- La documentación técnica y el registro de decisiones deben actualizarse durante el desarrollo; la consolidación final depende de la implementación y de los resultados realmente obtenidos.

## Gestión de cambios

El diseño elaborado en la asignatura actual es una base de partida, no una obligación de ejecutar todos sus apartados ni de conservar todas las decisiones sin cambios. Durante la PEC1 se revisarán el alcance, los objetivos y el plan con el director. Cualquier ajuste sustancial deberá mantener la temática y el enfoque general del TFG, y se reflejará en las dependencias, los hitos y el cronograma.

Las fechas y el alcance detallado de cada PEC se actualizarán cuando estén disponibles el calendario y sus enunciados.