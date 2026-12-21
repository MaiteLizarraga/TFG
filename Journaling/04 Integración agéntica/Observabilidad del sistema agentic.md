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


### Métricas operativas para comparar plataformas de inferencia

Además del consumo de tokens y del coste estimado, la instrumentación permitirá recopilar métricas para comparar el comportamiento operativo de los proveedores y modelos. El objetivo es disponer de datos por llamada y agregados por investigación, proveedor y modelo.

| Dimensión | Datos y métricas observables | Consideraciones |
|---|---|---|
| Coste total | Tokens de entrada y salida, número de llamadas, reintentos, consumo de recursos y coste estimado por llamada e investigación. | OpenTelemetry registra el consumo; el cálculo económico requiere aplicar las tarifas del proveedor o imputar el coste de la infraestructura propia. Deben contemplarse también los costes adicionales que formen parte del servicio. |
| Latencia | Duración de cada petición y percentiles P50, P95 y P99, tanto por llamada como por proveedor/modelo. | Conviene separar, cuando sea posible, el tiempo de espera, el tiempo de inferencia y el tiempo total de la operación. |
| Disponibilidad | Número y proporción de peticiones completadas correctamente, errores, timeouts y tasa de éxito. | Permite estimar la disponibilidad observada del servicio durante las pruebas, pero no sustituye a la disponibilidad comprometida contractualmente. |
| Cuotas y límites de uso | Respuestas de rate limit (por ejemplo, HTTP 429), frecuencia de estas respuestas, esperas, reintentos y tiempo hasta recuperar el servicio. | Cuando el proveedor exponga información sobre límites y consumo de cuota, también podrá registrarse. No todos los proveedores ofrecen la misma visibilidad. |
| SLA | Disponibilidad y latencia observadas, errores y duración de las interrupciones. | Estos indicadores pueden contrastarse con los umbrales y compromisos del SLA del proveedor. El SLA y sus condiciones deben obtenerse de la documentación o del contrato; OpenTelemetry no los determina. |
| Esfuerzo de operación | Errores que requieren intervención, reintentos, intervenciones manuales, incidencias operativas y recursos consumidos por la infraestructura autogestionada. | La telemetría permite cuantificar parte de la carga operativa. Para medir el esfuerzo humano será necesario registrar también las intervenciones y el tiempo dedicado; no se puede deducir únicamente de las trazas. |

La comparación deberá utilizar un periodo y una carga de trabajo equivalentes, y distinguir las métricas por proveedor y modelo. Cuando resulte relevante, se analizarán tanto los valores medios como los percentiles y las tasas de error, ya que un promedio puede ocultar episodios de latencia elevada o degradación del servicio.

La privacidad no se considera una métrica que pueda obtenerse directamente de OpenTelemetry. Se evaluará por separado mediante el análisis de las condiciones de tratamiento de datos de cada proveedor: retención, ubicación y residencia de los datos, uso de entradas y salidas para entrenamiento, controles de acceso y garantías contractuales. La instrumentación deberá, en cualquier caso, evitar la exposición de prompts, respuestas, credenciales y datos sensibles que no sean necesarios para la observabilidad.

OpenTelemetry se utilizará como mecanismo de instrumentación y observabilidad, no como sistema de persistencia del estado de la investigación ni del objeto `IncidentAnalysis`. La definición del almacenamiento persistente y del ciclo de vida de dicho objeto se documenta por separado y queda pendiente de concretar.

## Aspectos pendientes de concretar

- Qué eventos y atributos se registran en cada componente.
- Cómo se propaga el identificador de correlación entre el webhook, el orquestador, los agentes y las herramientas.
- Qué métricas de tokens, llamadas, latencia, disponibilidad, cuotas y errores exponen los clientes de modelos.
- Cómo se incorporan las tarifas o los costes de infraestructura para estimar el coste total por llamada e incidencia.
- Cómo se registran las intervenciones manuales y el tiempo dedicado para estimar el esfuerzo operativo.
- Cómo se contrastan las métricas observadas con los SLA y límites de uso documentados por cada proveedor.
- Cómo se evalúan, fuera de OpenTelemetry, las condiciones de privacidad y tratamiento de datos de cada proveedor.
- Qué información de análisis y ejecución se conserva y durante cuánto tiempo.
- Cómo se evitan secretos y datos sensibles en trazas, métricas y registros.
- Qué instrumentación permiten las integraciones con MCP, Odoo y los modelos de IA.

## Enlaces

- [[Decisiones arquitectónicas del sistema]]
- [[Diseño de orquestación, Jev, agentes y evaluación]]
- [[MCP como capa semántica y controlada]]
- [[Persistencia de IncidentAnalysis]]
- [[Roadmap de integración]]
