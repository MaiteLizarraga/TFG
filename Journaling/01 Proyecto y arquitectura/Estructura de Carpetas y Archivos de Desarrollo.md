---
type: arquitectura-desarrollo
area: proyecto
status: draft
project: TFG Odoo Agentic AI
tags:
  - proyecto/estructura
  - arquitectura/desarrollo
  - arquitectura/multiagente
  - integracion/odoo
  - integracion/mcp
  - llm/modelos
---

# Estructura de Carpetas y Archivos de Desarrollo

## 1. Propósito

Este documento define la estructura de carpetas y archivos prevista para desarrollar la POC de inteligencia artificial agéntica integrada con Odoo 19 Community Edition.

La estructura organiza el código por responsabilidades y separa la recepción de eventos, la orquestación, los agentes, las integraciones, la gestión de modelos LLM, los mecanismos de control, la evaluación, la persistencia, la observabilidad y la interfaz.

Se basa en el [[Análisis Funcional]], el [[Análisis Técnico]] y las decisiones arquitectónicas documentadas en el proyecto.

Es una estructura objetivo de desarrollo, no un inventario de código ya implementado. Los directorios y archivos se crearán de forma progresiva cuando exista una necesidad concreta. Los elementos cuya tecnología o comportamiento no se ha decidido se identifican como pendientes.

## 2. Criterios de organización

La estructura sigue estos criterios:

1. **Separación por responsabilidades:** cada módulo debe tener una finalidad clara y evitar mezclar lógica de negocio, transporte, acceso a datos, ejecución de modelos y presentación.
2. **Modularidad sin microservicios prematuros:** el código se organiza en módulos Python independientes, pero no todos ellos tienen que desplegarse como procesos o servicios separados.
3. **Contratos compartidos:** los componentes intercambian datos mediante esquemas y modelos comunes, evitando representaciones incompatibles de una misma incidencia, evidencia o recomendación.
4. **Integraciones encapsuladas:** los agentes no deben depender directamente de los detalles de la API de Odoo ni de los proveedores de modelos.
5. **Control transversal:** el Harness, los Guardrails, la configuración y la observabilidad proporcionan capacidades comunes a distintos componentes.
6. **Evaluación independiente:** el juez y el optimizador reciben resultados de la investigación, pero no forman parte de los agentes ni modifican sus recomendaciones.
7. **Configuración externa al código:** credenciales, endpoints, identificadores de modelos y parámetros de ejecución se gestionan mediante configuración y variables de entorno.
8. **Evolución incremental:** la estructura debe permitir incorporar, sustituir o separar componentes sin tener que reorganizar todo el proyecto.

## 3. Estructura general propuesta

La siguiente estructura representa la organización objetivo del repositorio de desarrollo:

```text
TFG-Odoo-Agentic-AI/
│
├── src/
│   │
│   ├── api/
│   │   ├── main.py
│   │   ├── routes/
│   │   │   └── webhook.py
│   │   ├── schemas/
│   │   │   └── webhook.py
│   │   └── middleware/
│   │       ├── authentication.py
│   │       └── correlation.py
│   │
│   ├── orchestration/
│   │   ├── graph.py
│   │   ├── nodes.py
│   │   ├── routing.py
│   │   ├── state.py
│   │   ├── workflow.py
│   │   └── policies.py
│   │
│   ├── agents/
│   │   ├── base/
│   │   │   ├── agent.py
│   │   │   ├── context.py
│   │   │   └── prompts.py
│   │   ├── purchase/
│   │   │   ├── agent.py
│   │   │   ├── tools.py
│   │   │   └── prompts.py
│   │   ├── inventory/
│   │   │   ├── agent.py
│   │   │   ├── tools.py
│   │   │   └── prompts.py
│   │   ├── manufacturing/
│   │   │   ├── agent.py
│   │   │   ├── tools.py
│   │   │   └── prompts.py
│   │   └── sales/
│   │       ├── agent.py
│   │       ├── tools.py
│   │       └── prompts.py
│   │
│   ├── llms/
│   │   ├── clients/
│   │   │   ├── base.py
│   │   │   └── provider_clients.py
│   │   ├── registry.py
│   │   ├── model_factory.py
│   │   ├── model_config.py
│   │   ├── invocation.py
│   │   └── usage_tracking.py
│   │
│   ├── integrations/
│   │   ├── odoo/
│   │   │   ├── client.py
│   │   │   ├── authentication.py
│   │   │   ├── queries.py
│   │   │   └── permissions.py
│   │   ├── mcp/
│   │   │   ├── client.py
│   │   │   ├── server.py
│   │   │   ├── schemas.py
│   │   │   └── tools/
│   │   │       ├── purchases.py
│   │   │       ├── inventory.py
│   │   │       ├── manufacturing.py
│   │   │       └── sales.py
│   │   └── decision_engine/
│   │       ├── client.py
│   │       ├── laya.py
│   │       ├── choice.py
│   │       ├── score.py
│   │       └── schemas.py
│   │
│   ├── harness/
│   │   ├── agent_runner.py
│   │   ├── execution_context.py
│   │   ├── execution_limits.py
│   │   └── error_handling.py
│   │
│   ├── guardrails/
│   │   ├── input_validation.py
│   │   ├── output_validation.py
│   │   ├── tool_permissions.py
│   │   ├── data_validation.py
│   │   └── security_checks.py
│   │
│   ├── evaluation/
│   │   ├── judge/
│   │   │   ├── evaluator.py
│   │   │   ├── criteria.py
│   │   │   └── prompts.py
│   │   └── optimization/
│   │       ├── evaluator.py
│   │       ├── model.py
│   │       └── constraints.py
│   │
│   ├── domain/
│   │   ├── models/
│   │   │   ├── incident.py
│   │   │   ├── incident_analysis.py
│   │   │   ├── evidence.py
│   │   │   └── recommendation.py
│   │   └── enums/
│   │       ├── incident_complexity.py
│   │       └── agent_status.py
│   │
│   ├── persistence/
│   │   ├── repositories/
│   │   ├── database.py
│   │   └── checkpointing.py
│   │
│   ├── observability/
│   │   ├── tracing.py
│   │   ├── metrics.py
│   │   ├── logging.py
│   │   └── instrumentation.py
│   │
│   └── config/
│       ├── settings.py
│       └── logging_config.py
│
├── frontend/
│   └── streamlit_app/
│       ├── app.py
│       ├── pages/
│       ├── components/
│       └── services/
│
├── tests/
│   ├── unit/
│   ├── integration/
│   ├── functional/
│   └── evaluation/
│
├── scripts/
│   ├── setup/
│   └── test_data/
│
├── docs/
│
├── docker/
│
├── .env.example
├── .gitignore
├── pyproject.toml
├── docker-compose.yml
└── README.md
```

La estructura podrá simplificarse durante la implementación. Por ejemplo, no es necesario crear un archivo por cada responsabilidad si el código todavía es reducido. Los nombres indican una separación lógica prevista, no una obligación de generar archivos vacíos.

## 4. Responsabilidad de los módulos

### 4.1. `api/` — Recepción de eventos y API de entrada

Contendrá la aplicación FastAPI y los endpoints expuestos al exterior.

- `main.py`: creación y configuración de la aplicación FastAPI.
- `routes/webhook.py`: endpoint que recibe las notificaciones de Odoo.
- `schemas/webhook.py`: contrato de entrada y validación estructural del evento.
- `middleware/authentication.py`: controles de autenticación de las peticiones entrantes, según el mecanismo que se defina.
- `middleware/correlation.py`: generación o propagación de identificadores de correlación.

La API valida y acepta el evento, gestiona los aspectos propios de la recepción y deriva el trabajo al mecanismo de ejecución. No debe contener la lógica de investigación, los prompts de los agentes ni las consultas a Odoo.

Quedan por decidir el endpoint definitivo, el mecanismo de autenticación, el contrato del webhook, la idempotencia y cómo se inicia o encola una investigación de larga duración.

### 4.2. `orchestration/` — Orquestación con LangGraph

Contendrá la definición del grafo y la lógica que coordina la investigación.

- `graph.py`: construcción y compilación del grafo de LangGraph.
- `nodes.py`: nodos que representan las etapas de la investigación.
- `routing.py`: selección de agentes y transiciones condicionales.
- `state.py`: esquema del estado compartido del grafo.
- `workflow.py`: punto de entrada de la ejecución y coordinación del ciclo de vida.
- `policies.py`: reglas de coordinación, suficiencia de información, iteraciones y cierre, cuando se concreten.

El orquestador coordina PurchaseAgent, InventoryAgent, ManufacturingAgent y SalesAgent. Los agentes no se llaman directamente entre sí: intercambian resultados a través del estado y de los mecanismos de coordinación de LangGraph.

Choice, ejecutado inicialmente mediante Laya, aporta una clasificación preliminar, pero no sustituye el routing. El orquestador conserva la responsabilidad de decidir qué agentes participan, si pueden trabajar en paralelo y si hacen falta nuevas iteraciones.

### 4.3. `agents/` — Agentes especializados

Cada agente tendrá un módulo propio con sus instrucciones, herramientas permitidas y lógica de investigación.

- `base/`: abstracciones y funcionalidades comunes, como el contrato de ejecución, el contexto y elementos reutilizables de los prompts.
- `purchase/`: investigación de proveedores, pedidos de compra, líneas y recepciones.
- `inventory/`: investigación de existencias, reservas, movimientos, ubicaciones, lotes y caducidades.
- `manufacturing/`: investigación de órdenes de fabricación, listas de materiales y necesidades de componentes.
- `sales/`: investigación de pedidos de venta, clientes, cantidades pendientes y compromisos de entrega.

En cada agente:

- `agent.py` implementará su comportamiento de investigación.
- `tools.py` declarará o agrupará las herramientas que tiene permitido utilizar. La implementación común de las herramientas MCP permanecerá en la capa de integración.
- `prompts.py` contendrá las instrucciones específicas del agente.

Los agentes utilizarán el modelo LLM común asignado a la función de investigación. No deben crear clientes de proveedor de forma independiente ni incluir credenciales o parámetros de conexión en sus prompts.

Sus resultados deberán ajustarse a contratos compartidos y distinguir hechos, evidencias, relaciones, inferencias, hipótesis, contradicciones e información pendiente.

### 4.4. `llms/` — Gestión e integración de modelos LLM

Esta capa será responsable de configurar y proporcionar los modelos utilizados directamente por el sistema. Se incorpora como módulo de primer nivel porque los LLM se utilizan en distintos componentes y no deben quedar acoplados a la implementación de cada agente o evaluador.

La POC contempla **dos configuraciones de LLM diferenciadas**:

| Identificador lógico | Modelo asignado | Consumidor | Función |
|---|---|---|---|
| `agents_llm` | LLM para agentes | Los cuatro agentes especializados | Investigar, interpretar la información recuperada y producir resultados estructurados. |
| `judge_llm` | LLM para el juez | LLM-as-a-Judge | Evaluar la calidad semántica de `IncidentAnalysis` y de las propuestas según los criterios definidos. |

Los dos LLM son asignaciones funcionales distintas: no se presupone que utilicen el mismo proveedor, modelo, parámetros o credenciales. Tampoco se presupone que sean necesariamente modelos de proveedores diferentes. La selección concreta de proveedor, familia, versión y parámetros queda pendiente.

El motor de decisión se mantiene separado de estas dos configuraciones. Jev es el servicio comercial de TypeSafe AI y Laya es una alternativa open source independiente, publicada bajo licencia Apache 2.0, que ofrece operaciones equivalentes a Choice y Score y una interfaz compatible con el contrato `/v1/systemone`. Laya no es un LLM generativo ni una versión del propio Jev con pesos abiertos. Se considera la primera candidata open source para la POC, pero deberá compararse con Jev y con otras alternativas mediante pruebas propias. La integración se encapsulará en `integrations/decision_engine/`.

#### 4.4.1. Archivos previstos

- `clients/base.py`: interfaz o contrato común para los clientes de modelos, si los proveedores utilizados permiten una abstracción común.
- `clients/provider_clients.py`: adaptadores de los proveedores de LLM que se seleccionen.
- `registry.py`: registro de las configuraciones lógicas disponibles.
- `model_factory.py`: construcción de clientes o instancias a partir de la configuración.
- `model_config.py`: definición tipada de parámetros de cada configuración.
- `invocation.py`: funciones comunes de invocación, tratamiento de respuestas y errores.
- `usage_tracking.py`: registro del uso y, cuando estén disponibles, tokens y costes.

La estructura concreta de clientes dependerá de las librerías y proveedores seleccionados. Si LangChain ofrece una integración adecuada para los proveedores elegidos, podrá utilizarse sin crear una abstracción adicional innecesaria.

#### 4.4.2. Principios de configuración

- Cada consumidor solicitará su configuración lógica, sin seleccionar arbitrariamente credenciales o endpoints.
- Los nombres de proveedor, modelos, versiones y parámetros estarán centralizados.
- Las credenciales se obtendrán de variables de entorno o de un mecanismo seguro de secretos.
- Se distinguirán los parámetros de los agentes y los del juez.
- Se podrán registrar las versiones de modelo y parámetros relevantes para reproducir y analizar una ejecución.
- Los errores, límites, timeouts y respuestas no válidas tendrán un tratamiento común cuando sea posible.
- El seguimiento de uso no almacenará contenido sensible innecesario ni razonamientos internos del modelo.

No se prevé guardar Chain of Thought. Se conservarán los resultados, consultas, evidencias y justificaciones que formen parte del resultado funcional y de la trazabilidad definida.

#### 4.4.3. Preferencia por modelos y tecnologías open source

Como criterio de selección, se priorizarán modelos y tecnologías open source siempre que exista una alternativa que cumpla los requisitos funcionales, técnicos y de calidad de la POC. Esta preferencia responde principalmente a dos objetivos:

- **Reducir el coste de inferencia:** poder ejecutar modelos en infraestructura propia o en entornos controlados, comparar distintas opciones y evitar depender exclusivamente de APIs comerciales cuyo coste crece con el volumen de tokens y llamadas.
- **Aumentar el control sobre los datos:** limitar la exposición de consultas, evidencias y datos operativos a proveedores externos, y poder decidir dónde se procesan y almacenan las entradas y salidas de los modelos.

La preferencia no implica que la inferencia local sea siempre más barata. Deben considerarse el hardware necesario, la utilización de GPU, el consumo energético, el mantenimiento, la escalabilidad y el coste de operación. Tampoco se asumirá que un modelo con pesos disponibles es automáticamente open source en sentido estricto: habrá que revisar la licencia, las condiciones de uso y las restricciones de redistribución o explotación.

La selección se realizará atendiendo, al menos, a la calidad de las respuestas, capacidad de seguir instrucciones, uso de herramientas y salida estructurada, contexto disponible, latencia, consumo de tokens, coste total de operación, requisitos de hardware, licencia, madurez del ecosistema y garantías de privacidad. Cuando una alternativa abierta no alcance el nivel requerido o no sea viable para la POC, podrá utilizarse un servicio propietario, justificando la excepción.

Esta preferencia se aplicará a la selección de `agents_llm` y `judge_llm`. El motor de decisión se evaluará por separado, comparando Laya con Jev y con otras alternativas open source. No se tratará como un proveedor general de inferencia ni como un LLM generativo. La comparación deberá considerar, entre otros aspectos, la calidad de Choice y Score, la calibración, el rendimiento en español, la estabilidad y los requisitos de despliegue.

### 4.5. `integrations/` — Integraciones externas

Agrupará las interfaces con sistemas y servicios externos. Cada integración encapsula el protocolo y los detalles propios del sistema al que se conecta.

#### 4.5.1. `integrations/odoo/`

- `client.py`: OdooAPIClient, responsable de las peticiones a la API JSON-2.
- `authentication.py`: configuración y gestión de autenticación mediante API Key.
- `queries.py`: operaciones de consulta reutilizables sobre los modelos seleccionados.
- `permissions.py`: restricciones y comprobaciones de las operaciones permitidas por la aplicación.

El cliente utilizará la API JSON-2 de Odoo 19 y dejará que Odoo aplique su ORM, ACL y reglas de registro. No se conectará directamente a PostgreSQL ni realizará escrituras en el ERP.

#### 4.5.2. `integrations/mcp/`

- `client.py`: conexión de los consumidores al servidor MCP mediante el cliente del SDK oficial.
- `server.py`: inicialización y exposición del servidor MCP mediante Streamable HTTP.
- `schemas.py`: esquemas compartidos de parámetros y resultados de las herramientas.
- `tools/purchases.py`: herramientas de consulta del dominio de Compras.
- `tools/inventory.py`: herramientas de consulta del dominio de Inventario.
- `tools/manufacturing.py`: herramientas de consulta del dominio de Fabricación.
- `tools/sales.py`: herramientas de consulta del dominio de Ventas.

El servidor se implementará en Python mediante el SDK oficial de MCP. Expondrá un catálogo cerrado de Tools de solo lectura, agrupadas por dominio funcional. No se incorporarán inicialmente Resources ni Prompts.

Las herramientas utilizarán OdooAPIClient en lugar de implementar cada una su propia comunicación HTTP con Odoo. Los agentes consumirán subconjuntos del catálogo mediante clientes MCP integrados con LangGraph.

El servidor MCP será un proceso independiente y podrá desplegarse en un contenedor Docker separado. Que cliente y servidor compartan repositorio no implica que deban ejecutarse en el mismo proceso. Se utilizará Streamable HTTP como transporte inicial; stdio podrá reservarse para pruebas locales.

#### 4.5.3. `integrations/decision_engine/`

- `client.py`: interfaz común para invocar el motor de decisión seleccionado.
- `laya.py`: adaptador de Laya, incluida su configuración y mecanismo de ejecución.
- `choice.py`: operación de clasificación preliminar.
- `score.py`: operación de estimación probabilística.
- `schemas.py`: contratos de entrada y salida del motor de decisión.

La primera implementación candidata será Laya. La capa de orquestación invocará Choice y Score a través de esta interfaz, sin acoplarse a Laya ni al contrato específico de Jev. Esta separación permitirá comparar o sustituir el motor sin modificar la lógica de coordinación.

La integración deberá verificar la compatibilidad real del contrato `/v1/systemone`, el mecanismo de autenticación, los formatos de petición y respuesta, las versiones del SDK y las opciones de ejecución local. Si se incorpora Jev como referencia comercial, podrá añadirse un adaptador específico sin cambiar la interfaz funcional.

### 4.6. `harness/` — Infraestructura común de ejecución de agentes

Contendrá los mecanismos comunes que permiten ejecutar los agentes bajo condiciones controladas.

- `agent_runner.py`: punto común de ejecución y ciclo de vida de un agente.
- `execution_context.py`: preparación del contexto, identificadores y datos de la tarea.
- `execution_limits.py`: límites de tiempo, iteraciones, llamadas a herramientas u otros recursos.
- `error_handling.py`: tratamiento común de excepciones, reintentos y fallos recuperables.

El Harness no sustituye a LangGraph. LangGraph coordina el grafo y el flujo global; el Harness controla aspectos comunes de la ejecución de cada agente.

### 4.7. `guardrails/` — Validaciones y controles de seguridad

Contendrá validaciones y mecanismos de protección aplicables a las entradas, salidas, herramientas y datos utilizados por el sistema.

- `input_validation.py`: validación de entradas antes de iniciar una operación.
- `output_validation.py`: comprobación de que las salidas cumplen los esquemas y restricciones esperados.
- `tool_permissions.py`: comprobación de que un agente puede invocar una herramienta y de que la operación está permitida.
- `data_validation.py`: controles de coherencia, integridad y tratamiento de los datos recuperados.
- `security_checks.py`: controles de seguridad, incluido el tratamiento de instrucciones potencialmente maliciosas procedentes de datos externos.

Los Guardrails no tienen por qué ser un servicio independiente. Se implementarán mediante funciones, validadores, esquemas y controles ubicados donde puedan aplicarse de forma efectiva. Algunas comprobaciones se realizarán también en MCP, OdooAPIClient o en la configuración de LangGraph.

La validación de una estructura o de permisos no debe confundirse con la evaluación de la calidad de una recomendación ni con la optimización matemática de su viabilidad.

### 4.8. `evaluation/` — Evaluación independiente

Contendrá los evaluadores que se ejecutan después de consolidar la investigación. No se integrarán como agentes especializados ni participarán en el routing.

#### 4.8.1. `evaluation/judge/`

- `evaluator.py`: ejecución y consolidación de la evaluación.
- `criteria.py`: dimensiones, rúbricas y escala.
- `prompts.py`: instrucciones de evaluación.

Utilizará la configuración `judge_llm`, independiente de `agents_llm`.

Evaluará cinco dimensiones: relevancia, completitud semántica, coherencia, calidad de las conclusiones y fundamentación. La escala prevista inicialmente es de 0 a 2 por dimensión, con un máximo de 10 puntos y el mismo peso para todas ellas.

#### 4.8.2. `evaluation/optimization/`

- `evaluator.py`: preparación y ejecución de la evaluación matemática.
- `model.py`: formulación del modelo de optimización.
- `constraints.py`: restricciones y parámetros.

El optimizador evaluará la viabilidad de propuestas que puedan formalizarse matemáticamente, utilizando el enfoque lexicográfico acordado. No generará ni modificará recomendaciones. Si una propuesta no puede formalizarse con la información disponible, deberá quedar identificada como no evaluable, no como inviable.

La librería matemática concreta y la formulación definitiva están pendientes.

### 4.9. `domain/` — Modelos y conceptos del dominio

Contendrá las representaciones compartidas de los conceptos funcionales del proyecto, independientes de los detalles de transporte o de proveedor.

- `models/incident.py`: representación de la incidencia.
- `models/incident_analysis.py`: resultado consolidado de la investigación.
- `models/evidence.py`: evidencias y referencias a los registros de origen.
- `models/recommendation.py`: propuestas de actuación y sus atributos.
- `enums/incident_complexity.py`: niveles de complejidad.
- `enums/agent_status.py`: estados normalizados de ejecución.

Se podrán añadir modelos para evaluaciones, tareas o decisiones humanas cuando se definan sus contratos.

Los modelos de dominio no deben confundirse con el estado interno de LangGraph. El estado puede contener datos temporales de coordinación; `IncidentAnalysis` representa el resultado funcional consolidado y debe poder evolucionar con independencia del grafo.

Pydantic puede utilizarse para implementar estos contratos y validar datos, pero el esquema definitivo y la relación entre modelos de dominio, estado y persistencia deben concretarse.

### 4.10. `persistence/` — Persistencia de la aplicación agentic

Contendrá los mecanismos de almacenamiento de los datos propios de la aplicación.

- `repositories/`: interfaces y operaciones de persistencia para incidencias, análisis, evidencias, evaluaciones y decisiones, si finalmente se almacenan.
- `database.py`: configuración y conexión con la tecnología de persistencia que se seleccione.
- `checkpointing.py`: integración con el mecanismo de checkpoint de LangGraph, si se decide utilizarlo.

Esta persistencia es independiente de PostgreSQL de Odoo. No se utilizará la base de datos del ERP para guardar el estado interno de la aplicación agentic.

La tecnología, el ciclo de vida de los registros, la retención, la relación entre estado y resultado y la necesidad de checkpoints permanecen pendientes de decisión.

### 4.11. `observability/` — Observabilidad con OpenTelemetry

Contendrá la configuración y los elementos comunes de instrumentación.

- `tracing.py`: configuración y utilidades de trazas.
- `metrics.py`: definición y registro de métricas.
- `logging.py`: logs estructurados y correlación.
- `instrumentation.py`: instrumentación de librerías y componentes.

Se prevé propagar el contexto de trazabilidad a través de FastAPI, LangGraph, agentes, MCP, OdooAPIClient y llamadas a modelos LLM, en la medida que las integraciones lo permitan.

OpenTelemetry se utilizará para observar la ejecución y relacionar operaciones. No será el repositorio funcional de `IncidentAnalysis`, evidencias o decisiones humanas.

### 4.12. `config/` — Configuración de la aplicación

- `settings.py`: carga y validación de configuración general, endpoints, parámetros y referencias a secretos.
- `logging_config.py`: configuración del sistema de logs.

La configuración diferenciará entornos y responsabilidades. No se incluirán credenciales reales en el repositorio. El archivo `.env.example` documentará los nombres de las variables necesarias con valores ficticios o vacíos.

La configuración deberá permitir identificar de forma inequívoca los dos LLM (`agents_llm` y `judge_llm`) y el motor de decisión seleccionado (Laya u otra alternativa).

### 4.13. `frontend/streamlit_app/` — Interfaz de usuario

Contendrá la aplicación Streamlit.

- `app.py`: punto de entrada.
- `pages/`: páginas o vistas de la aplicación.
- `components/`: componentes visuales reutilizables.
- `services/`: clientes o funciones para recuperar los resultados desde el backend.

La interfaz mostrará la incidencia, el estado de la investigación, los agentes participantes, las evidencias, las conclusiones, las propuestas, las evaluaciones y la información necesaria para la revisión humana.

También deberá contemplar cómo registrar la decisión humana, su autoría y su relación con la propuesta revisada. El alcance funcional exacto de esta interacción está pendiente.

Streamlit no contendrá la lógica de los agentes, el acceso directo a Odoo ni la ejecución de los evaluadores.

### 4.14. `tests/` — Pruebas

- `unit/`: pruebas de funciones, validadores, esquemas, clientes y lógica aislada.
- `integration/`: pruebas de comunicación con Odoo, MCP, el motor de decisión (Laya/Jev), proveedores LLM y persistencia.
- `functional/`: pruebas de los flujos completos de investigación y de los cinco niveles de complejidad.
- `evaluation/`: pruebas de las rúbricas del juez y de los modelos matemáticos del optimizador.

Las pruebas de integración que dependan de servicios externos deberán poder distinguir entre pruebas reales y dobles de prueba (*mocks* o *fakes*). Los resultados experimentales deberán conservar la configuración de modelos y escenarios utilizada.

### 4.15. `scripts/`, `docs/` y `docker/`

- `scripts/setup/`: scripts reproducibles de configuración y preparación del entorno.
- `scripts/test_data/`: utilidades controladas para preparar o comprobar datos del escenario, evitando escrituras directas en PostgreSQL.
- `docs/`: documentación técnica del repositorio de desarrollo, si se necesita documentación adicional a la mantenida en el vault.
- `docker/`: Dockerfiles y configuraciones auxiliares específicas de los contenedores, cuando proceda.

En la raíz:

- `.env.example`: plantilla de variables de entorno, sin secretos.
- `.gitignore`: exclusión de entornos virtuales, secretos, cachés, artefactos y archivos locales.
- `pyproject.toml`: dependencias, configuración de herramientas y metadatos del proyecto Python.
- `docker-compose.yml`: definición de los servicios que se decida ejecutar mediante Docker Compose.
- `README.md`: instrucciones de instalación, configuración, ejecución y pruebas.

## 5. Distribución de los modelos y del motor de decisión

La aplicación utilizará dos configuraciones lógicas de LLM y un motor de decisión independiente, con responsabilidades diferenciadas.

### 5.1. LLM de los agentes

Un LLM normal se utilizará para los cuatro agentes especializados:

- PurchaseAgent.
- InventoryAgent.
- ManufacturingAgent.
- SalesAgent.

Los agentes compartirán la configuración lógica `agents_llm`. Esto no impide que la configuración permita ajustes específicos en el futuro, pero no se presupone que cada agente necesite inicialmente un modelo diferente.

### 5.2. LLM del juez

Un segundo LLM normal, configurado como `judge_llm`, se utilizará exclusivamente para el LLM-as-a-Judge.

La separación permite seleccionar y evaluar el modelo del juez de forma independiente, sin asumir que debe ser el mismo que genera los análisis. También facilita registrar qué modelo ha producido una investigación y cuál la ha evaluado.

### 5.3. Motor de decisión: Laya como alternativa open source a Jev

La primera candidata será Laya, una implementación open source independiente de Jev que ofrece operaciones equivalentes a Choice y Score. La aplicación no debe tratar estas operaciones como llamadas genéricas de los agentes o del juez. Se encapsularán en `integrations/decision_engine/`, manteniendo separados:

- La clasificación preliminar de complejidad mediante Choice.
- Las estimaciones probabilísticas de consecuencias mediante Score.

La configuración, invocación y autenticación dependerán de la versión y modalidad de despliegue de Laya. La compatibilidad con el contrato HTTP de Jev deberá comprobarse con pruebas de integración.

### 5.4. Configuración y trazabilidad de modelos

Para cada invocación relevante se intentará conservar, cuando esté disponible y sea pertinente:

- Identificador lógico del modelo utilizado.
- Proveedor, nombre y versión del modelo.
- Parámetros relevantes de generación.
- Identificador de la operación y de la investigación.
- Componente que realiza la invocación.
- Resultado, estado o error de la llamada.
- Uso de tokens y coste, si el proveedor los proporciona.

No se almacenarán credenciales ni razonamientos internos del modelo. La información registrada deberá respetar los criterios de privacidad, minimización y retención del proyecto.

## 6. Relación entre módulos y flujo de ejecución

El flujo lógico previsto es:

1. Odoo detecta una condición mediante el mecanismo de automatización que se defina.
2. Odoo envía un evento al endpoint de FastAPI.
3. FastAPI autentica y valida la petición, comprueba los datos del contrato y gestiona su identificación.
4. La aplicación inicia la investigación mediante el flujo de LangGraph.
5. El orquestador inicializa el estado y puede solicitar la clasificación preliminar mediante Choice a través de `integrations/decision_engine/`, utilizando el motor seleccionado (inicialmente, Laya).
6. El orquestador determina qué agentes deben participar y crea sus tareas.
7. El Harness prepara y controla la ejecución de cada agente.
8. Los agentes utilizan `agents_llm` y solicitan información mediante las herramientas MCP autorizadas.
9. El servidor MCP valida la operación y utiliza OdooAPIClient para consultar Odoo mediante JSON-2.
10. Los resultados se validan, se incorporan al estado y se consolidan en el orquestador.
11. Si hacen falta datos adicionales, LangGraph puede iniciar nuevas consultas dentro de los límites definidos.
12. Cuando corresponde, el orquestador solicita estimaciones mediante Score al motor de decisión seleccionado (inicialmente, Laya).
13. El orquestador construye el resultado `IncidentAnalysis`.
14. El LLM-as-a-Judge evalúa el resultado utilizando `judge_llm`.
15. El optimizador matemático evalúa las propuestas que puedan formalizarse.
16. La aplicación conserva los datos que corresponda y expone el resultado a Streamlit.
17. La persona usuaria revisa el análisis, las propuestas y las evaluaciones, y mantiene la decisión final.

OpenTelemetry instrumentará las operaciones a lo largo del flujo. Los Guardrails se aplicarán en los puntos de entrada, ejecución, acceso a herramientas y validación de resultados que corresponda.

## 7. Separación entre módulos Python y procesos desplegables

La estructura de carpetas representa módulos lógicos, no una correspondencia uno a uno con procesos, contenedores o microservicios.

Como orientación inicial:

| Componente | Tratamiento previsto |
|---|---|
| FastAPI | Proceso de recepción de eventos. |
| Ejecución LangGraph | Puede ejecutarse en un proceso de aplicación dedicado a las investigaciones; no necesita ser un microservicio por el mero hecho de utilizar LangGraph. |
| Agentes | Módulos ejecutados bajo la coordinación de LangGraph, no servicios independientes inicialmente. |
| MCP | Servidor independiente, desplegado inicialmente como contenedor Docker y comunicado mediante Streamable HTTP. |
| Integración Odoo | Biblioteca/cliente utilizado por las herramientas MCP. |
| LLMs | Clientes y configuración compartidos por los componentes consumidores; no requieren un servicio propio en la POC. |
| Motor de decisión | Integración de Laya u otra implementación seleccionada; Jev puede mantenerse como referencia comercial de comparación. |
| Evaluadores | Módulos ejecutados después de la consolidación de `IncidentAnalysis`. |
| Streamlit | Proceso de interfaz independiente del backend de investigación. |
| Persistencia agentic | Servicio o recurso de almacenamiento por seleccionar. |
| Odoo y PostgreSQL | Se mantienen en el entorno existente de Odoo. |

La separación definitiva entre FastAPI, el proceso de ejecución de LangGraph y el servidor MCP requiere concretar el mecanismo de comunicación, la gestión de trabajos asíncronos, la recuperación ante fallos y el ciclo de vida de cada investigación.

## 8. Dependencias y dirección de las llamadas

Como criterio general:

- `api/` inicia el flujo, pero no contiene lógica de agentes.
- `orchestration/` coordina agentes y servicios de dominio.
- `agents/` utiliza la capa `llms/` y las herramientas autorizadas.
- El servidor MCP expone herramientas de negocio de solo lectura y utiliza `integrations/odoo/` para consultar el ERP mediante OdooAPIClient.
- Los agentes consumen mediante LangGraph únicamente los subconjuntos de herramientas MCP correspondientes a sus dominios; la autorización también se comprobará en el servidor.
- `integrations/decision_engine/` encapsula Choice y Score y los adaptadores de los motores comparados.
- `evaluation/judge/` utiliza la configuración `judge_llm`.
- `evaluation/optimization/` utiliza el modelo matemático y sus restricciones, no un LLM para decidir la viabilidad.
- `domain/` proporciona contratos compartidos.
- `harness/` y `guardrails/` aplican controles transversales.
- `persistence/` conserva los datos que se decida almacenar.
- `observability/` instrumenta las operaciones sin convertirse en dependencia funcional de la investigación.
- `frontend/` consume los resultados a través de interfaces del backend.

Se evitarán dependencias circulares y accesos directos desde la interfaz a los módulos internos de los agentes o a Odoo.

## 9. Decisiones acordadas y aspectos pendientes

### 9.1. Criterios ya acordados para esta propuesta

- Se adopta la organización modular descrita en este documento como estructura objetivo.
- Se separan API, orquestación, agentes, LLMs, integraciones, Harness, Guardrails, evaluación, dominio, persistencia, observabilidad, configuración e interfaz.
- Se mantienen cuatro agentes especializados: Compras, Inventario, Fabricación y Ventas.
- Se contemplan dos configuraciones de LLM (`agents_llm` y `judge_llm`) y un motor de decisión independiente, con Laya como primera candidata open source.
- El motor de decisión se encapsula en una integración específica para Choice y Score.
- El acceso a Odoo se realiza mediante JSON-2 y el ORM, sin acceso directo desde los agentes a PostgreSQL.
- Los agentes no se comunican directamente entre sí.
- Los evaluadores se ejecutan después de construir `IncidentAnalysis` y no modifican las recomendaciones.
- OpenTelemetry se mantiene separado de la persistencia funcional.
- Streamlit es la interfaz prevista para presentar los resultados y apoyar la supervisión humana.
- La estructura no obliga a desplegar cada módulo como un servicio independiente.

### 9.2. Preguntas y decisiones técnicas pendientes

#### API y comunicación entre procesos

1. ¿Cuál será el servicio definitivo de recepción del webhook y cómo se desplegará FastAPI?
2. ¿Cómo se separarán y comunicarán los procesos de FastAPI, LangGraph y el servidor MCP?
3. ¿Cuál será el evento concreto de Odoo y cuál será el contrato definitivo del webhook?
4. ¿Cómo se gestionarán idempotencia, duplicados, reintentos y errores de recepción?
5. ¿La ejecución de las investigaciones será asíncrona? En caso afirmativo, ¿qué mecanismo se utilizará para gestionar los trabajos?

#### Orquestación y estado

6. ¿Cuáles serán los criterios definitivos de routing, paralelismo, iteraciones y cierre?
7. ¿Cuál será el esquema definitivo del estado de LangGraph?
8. ¿Cuál será el esquema definitivo de `IncidentAnalysis` y cómo se relacionará con el estado del grafo?
9. ¿Qué información se conservará entre iteraciones y qué información formará parte del resultado final?

#### Persistencia

10. ¿Qué tecnología se utilizará para la persistencia agentic?
11. ¿Se utilizará un checkpointer de LangGraph? ¿Qué necesidades de reanudación, interrupción o supervisión justificarían su uso?
12. ¿Qué política de retención se aplicará a investigaciones, evidencias, evaluaciones y decisiones humanas?

#### LLMs y Jev

13. ¿Qué proveedor, familia y versión se utilizarán para `agents_llm`?
14. ¿Qué proveedor, familia y versión se utilizarán para `judge_llm`?
15. ¿Qué parámetros de generación tendrá cada configuración?
16. ¿Cómo se configura e invoca Laya en la modalidad seleccionada y qué compatibilidad real ofrece con el contrato de Jev?
17. ¿Qué contratos de entrada y salida, autenticación, límites y errores aplican a Choice y Score en Laya y, si se compara, en Jev?
18. ¿Qué metadatos de modelo y consumo estarán disponibles para registrar y comparar las ejecuciones?

#### MCP y Odoo

19. ¿Qué transporte y modo de despliegue se utilizarán para el servidor MCP?
20. ¿Cuál será el catálogo definitivo de herramientas y sus esquemas?
21. ¿Qué permisos tendrá el usuario técnico de Odoo y cómo se limitarán las consultas?
22. ¿Qué límites de registros, paginación, timeouts y reintentos se aplicarán?

#### Harness, Guardrails y seguridad

23. ¿Qué límites de ejecución se aplicarán a cada agente y a la investigación completa?
24. ¿Qué validaciones serán comunes y cuáles específicas de cada herramienta o agente?
25. ¿Qué controles se utilizarán para detectar y tratar instrucciones maliciosas en datos externos?
26. ¿Cómo se gestionarán los errores recuperables, los errores definitivos y las salidas incompletas?

#### Evaluación, observabilidad e interfaz

27. ¿Qué librería se utilizará para implementar el optimizador matemático?
28. ¿Cómo se propagará el contexto de OpenTelemetry entre procesos y servicios?
29. ¿Qué backend o destino recibirá las trazas, métricas y logs?
30. ¿Cómo se registrará la decisión humana y qué información de autoría y justificación se conservará?
31. ¿Qué operaciones y vistas incluirá exactamente Streamlit?
32. ¿Cómo se expondrán al frontend los resultados y el estado de las investigaciones?

## 10. Criterio de implementación

La estructura se materializará progresivamente. No se crearán todos los directorios y archivos como elementos vacíos ni se dará por implementada una responsabilidad por el mero hecho de aparecer en este documento.

El orden de implementación deberá seguir las dependencias entre contratos, integraciones y flujo de ejecución. En particular, conviene concretar primero los contratos del evento, del estado y de `IncidentAnalysis`, así como las interfaces de Odoo, MCP y del motor de decisión, antes de desarrollar en profundidad los agentes.

La estructura podrá revisarse durante la implementación siempre que se mantengan las separaciones de responsabilidad y las decisiones arquitectónicas acordadas. Cualquier cambio relevante deberá reflejarse también en el análisis técnico y en los diagramas correspondientes.
