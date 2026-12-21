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

### Observabilidad del uso y coste de inferencia

Las llamadas a los modelos deberán instrumentarse para poder analizar el consumo y su impacto en el rendimiento y el coste de cada investigación. Cuando las integraciones lo permitan, se recopilarán atributos como:

- Configuración lógica y versión del modelo utilizado (`agents_llm`, `judge_llm` u otra).
- Componente que realiza la llamada y, cuando corresponda, agente que la origina.
- Tokens de entrada y salida.
- Número de llamadas, reintentos y errores.
- Latencia y estado de cada invocación.
- Coste estimado, cuando se disponga de tarifas o de un método de imputación de costes de infraestructura.

Estos datos permitirán relacionar el consumo de inferencia con una incidencia concreta y comparar el comportamiento de los agentes y del juez. Se evitará registrar el contenido completo de prompts y respuestas cuando no sea necesario, así como credenciales o información sensible.

OpenTelemetry proporciona la instrumentación y la correlación de métricas y trazas, pero no calcula por sí solo el coste económico. Para estimarlo será necesario incorporar las tarifas de cada proveedor o un modelo de imputación de los costes de infraestructura propia. Por tanto, el seguimiento técnico del uso pertenece a la observabilidad, mientras que la definición de tarifas, el cálculo económico y la comparación de alternativas se desarrollan en [[Inferencia y selección de modelos LLM]].

OpenTelemetry se utilizará como mecanismo de instrumentación y observabilidad, no como sistema de persistencia del estado de la investigación ni del objeto `IncidentAnalysis`. La definición del almacenamiento persistente y del ciclo de vida de dicho objeto se documenta por separado y queda pendiente de concretar.

## Aspectos pendientes de concretar

- Qué eventos y atributos se registran en cada componente.
- Cómo se propaga el identificador de correlación entre el webhook, el orquestador, los agentes y las herramientas.
- Qué métricas de tokens, llamadas, latencia y errores exponen los clientes de modelos.
- Cómo se incorporan las tarifas o los costes de infraestructura para estimar el coste por llamada e incidencia.
- Qué información de análisis y ejecución se conserva y durante cuánto tiempo.
- Cómo se evitan secretos y datos sensibles en trazas, métricas y registros.
- Qué instrumentación permiten las integraciones con MCP, Odoo y los modelos de IA.

## Enlaces

- [[Decisiones arquitectónicas del sistema]]
- [[Diseño de orquestación, Jev, agentes y evaluación]]
- [[MCP como capa semántica y controlada]]
- [[Persistencia de IncidentAnalysis]]
- [[Roadmap de integración]]
