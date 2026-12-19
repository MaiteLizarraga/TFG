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

Este documento identifica las relaciones de precedencia entre las fases y actividades del proyecto. Las dependencias permiten determinar qué trabajos necesitan resultados previos y cuáles pueden desarrollarse en paralelo.

## Dependencias entre fases

| Fase / actividad | Requiere previamente | Relación |
|---|---|---|
| F1. Investigación documental | — | Puede continuar durante el resto del proyecto para resolver cuestiones técnicas y fundamentar decisiones. |
| F2. Diseño de la solución y escenarios | Resultados iniciales de F1 | Define arquitectura, alcance, escenarios y criterios que guían la implementación. |
| F3. Preparación del entorno y los datos | Entorno Odoo disponible; diseño funcional inicial de F2 | La preparación de datos depende de conocer los modelos, relaciones y condiciones del escenario. |
| F4. Desarrollo e integración multiagente | Diseño de arquitectura de F2; interfaces y datos de Odoo preparados en F3 | La integración y las pruebas de los agentes requieren herramientas de consulta y datos disponibles. |
| F5. Control, estado y observabilidad | Estructura inicial de F4 | Los controles y la instrumentación se integran progresivamente con el orquestador, los agentes y las herramientas. |
| F6. Diseño y ejecución de la evaluación | Escenarios y referencias de F2/F3; componentes evaluables de F4/F5 | Los evaluadores y procedimientos necesitan resultados del sistema y datos de referencia. El diseño de evaluación puede prepararse antes de completar la implementación. |
| F7. Pruebas y análisis de resultados | Flujo integrado de F4/F5; procedimientos y evaluadores de F6 | La evaluación experimental requiere una versión ejecutable y criterios de contraste definidos. |
| F8. Documentación y cierre | Resultados de todas las fases | La memoria final debe reflejar el diseño realizado, la implementación efectiva y los resultados obtenidos. La documentación se actualizará durante todo el proyecto. |

## Dependencias técnicas relevantes

- **Datos y modelos Odoo → herramientas MCP:** es necesario identificar los modelos, campos, relaciones y permisos antes de definir las consultas que expondrán las herramientas.
- **API JSON-2 y OdooAPIClient → agentes:** los agentes necesitan una vía de consulta estable y controlada al ERP.
- **Herramientas MCP → investigación de los agentes:** cada agente requiere herramientas adecuadas a su dominio funcional.
- **Estado compartido → orquestación y consolidación:** el orquestador necesita un estado común para coordinar la ejecución y reunir los resultados.
- **IncidentAnalysis → evaluación y presentación:** el análisis consolidado constituye la entrada de los evaluadores y de la interfaz.
- **Escenarios y ground truth → evaluación:** las pruebas requieren condiciones iniciales y resultados de referencia definidos independientemente de las respuestas del sistema.
- **Propuestas formalizables → optimización matemática:** el modelo de optimización solo podrá evaluar propuestas que puedan expresarse mediante variables, restricciones y objetivos cuantificables.
- **Instrumentación → análisis de ejecución:** OpenTelemetry requiere instrumentar los componentes para recopilar trazas, métricas y registros.

## Actividades que pueden desarrollarse en paralelo

- La investigación documental puede continuar durante el diseño, desarrollo y evaluación.
- El análisis de modelos Odoo puede avanzar en paralelo con el diseño detallado de la arquitectura, una vez identificados los módulos funcionales.
- La definición de la rúbrica LLM-as-a-Judge y el planteamiento del modelo de optimización pueden prepararse mientras se desarrolla el sistema multiagente.
- La documentación técnica puede actualizarse de forma continua, aunque su revisión final depende de los resultados obtenidos.

## Gestión de cambios

Si una tarea se retrasa o cambia de alcance, se revisarán sus tareas dependientes y el impacto sobre los hitos del proyecto. Los cambios se reflejarán en [[Cronograma de ejecución (Gantt)]] y [[Hitos y entregables]].
