---
type: concepto
area: observabilidad
status: planned
project: TFG Odoo Agentic AI
tags:
  - observabilidad/trazas
  - observabilidad/opentelemetry
  - arquitectura/multiagente
---

# Observabilidad del sistema agentic

La observabilidad se ha definido como un elemento de primera clase en la arquitectura. La tecnología seleccionada para instrumentar y recopilar la información de ejecución es OpenTelemetry.

## Herramienta prevista: OpenTelemetry

OpenTelemetry permitirá recopilar y correlacionar trazas, métricas y registros (*logs*) de los principales componentes del sistema. Se contempla instrumentar:

- La recepción del webhook.
- La ejecución del orquestador y las invocaciones de los agentes.
- Las llamadas a herramientas MCP.
- Las consultas a la API JSON-2 de Odoo.
- Las interacciones con los modelos y servicios de inteligencia artificial, en la medida en que las integraciones disponibles lo permitan.

Cada investigación dispondrá de un identificador de correlación que permitirá relacionar las operaciones realizadas durante su ejecución. Las trazas facilitarán reconstruir el flujo seguido y localizar errores; las métricas y los registros complementarán esta información con datos sobre el comportamiento del sistema.

OpenTelemetry se utilizará como mecanismo de instrumentación y observabilidad, no como sistema de persistencia del estado de la investigación ni del objeto `IncidentAnalysis`. La definición del almacenamiento persistente y del ciclo de vida de dicho objeto se documenta por separado y queda pendiente de concretar.

## Aspectos pendientes de concretar

- Qué eventos y atributos se registran en cada componente.
- Cómo se propaga el identificador de correlación entre el webhook, el orquestador, los agentes y las herramientas.
- Qué información de análisis y ejecución se conserva y durante cuánto tiempo.
- Cómo se evitan secretos y datos sensibles en trazas, métricas y registros.
- Qué instrumentación permiten las integraciones con MCP, Odoo y los modelos de IA.

## Enlaces

- [[Decisiones arquitectónicas del sistema]]
- [[Diseño de orquestación, Jev, agentes y evaluación]]
- [[MCP como capa semántica y controlada]]
- [[Persistencia de IncidentAnalysis]]
- [[Roadmap de integración]]
