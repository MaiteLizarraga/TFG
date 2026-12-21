---
type: diseño
area: arquitectura
status: proposed
project: TFG Odoo Agentic AI
tags:
  - arquitectura/multiagente
  - arquitectura/orquestacion
  - arquitectura/mcp
  - arquitectura/observabilidad
  - jev/choice
  - jev/score
---

# Diseño de orquestación, Jev, agentes y evaluación

## Estado y alcance de esta decisión

Este documento consolida el diseño conceptual acordado para la prueba de concepto. Es una propuesta de arquitectura que deberá concretarse durante la implementación y validarse con la documentación y las APIs reales de las tecnologías seleccionadas.

Se mantiene el alcance inicial: Odoo Community Edition como ERP de referencia, datos sintéticos, investigación y análisis de incidencias de cadena de suministro, generación de propuestas y supervisión humana. Los agentes no ejecutarán modificaciones en Odoo.

## 1. Arquitectura general

La arquitectura sigue un patrón en estrella: LangGraph Orchestrator es el componente central y coordina cuatro agentes especializados. Los agentes no se comunican directamente entre sí; envían sus resultados al orquestador.

Flujo conceptual:

1. Odoo activa el proceso mediante una Automation Rule y un webhook.
2. El orquestador inicializa el estado de la incidencia y registra su identificador.
3. El motor de decisión (inicialmente, Laya) realiza una clasificación preliminar mediante Choice, asignando la incidencia a uno de los cinco niveles definidos.
4. LangGraph decide qué agentes deben intervenir, asigna tareas y controla el flujo.
5. Los agentes LLM consultan Odoo mediante herramientas MCP de solo lectura.
6. El orquestador consolida resultados, evidencias, hipótesis e información pendiente. Puede solicitar nuevas investigaciones.
7. Cuando dispone de información suficiente, prepara preguntas para Score sobre las probabilidades de consecuencias concretas.
8. El orquestador consolida el resultado de la investigación en IncidentAnalysis.
9. Después de esa consolidación, el flujo invoca dos componentes externos de evaluación: el LLM-as-a-Judge, que valora la calidad semántica del análisis y de las propuestas, y el optimizador, que contrasta la viabilidad y las consecuencias operativas de las propuestas que puedan formalizarse.
10. Streamlit presenta conjuntamente, pero sin fusionar, las tres perspectivas: recomendaciones del orquestador, veredicto del LLM-as-a-Judge y resultado del modelado de optimización. La persona consulta los detalles y decide si acepta, rechaza o modifica las recomendaciones.

La clasificación inicial de Choice es preliminar y no sustituye la evaluación posterior basada en evidencias. Los cinco niveles deben conservar sus criterios y denominaciones ya definidos en [[Escenarios de evaluación - cinco niveles de complejidad]]. Se debe mantener diferenciada la complejidad de investigación de la gravedad o impacto operativo: no son necesariamente la misma dimensión.

## 1.1. Configuración de inferencia y asignación de modelos

La POC contempla dos configuraciones de LLM diferenciadas:

| Identificador lógico | Consumidor | Función |
|---|---|---|
| `agents_llm` | PurchaseAgent, InventoryAgent, ManufacturingAgent y SalesAgent | Modelo LLM compartido por los cuatro agentes para investigar sus respectivos dominios y generar resultados estructurados. |
| `judge_llm` | LLM-as-a-Judge | Modelo LLM independiente para evaluar la calidad semántica del resultado consolidado. |

`agents_llm` y `judge_llm` son configuraciones lógicas separadas. Esto permite seleccionar y configurar cada función de manera independiente, aunque finalmente podrían utilizar modelos de la misma familia o incluso del mismo proveedor. No se ha decidido todavía el proveedor, la familia ni la versión concreta de ninguno de los dos LLM convencionales.

Se priorizarán alternativas open source siempre que sea posible y que cumplan los requisitos de calidad, capacidad, rendimiento y seguridad. Esta preferencia busca reducir el coste de inferencia y aumentar el control sobre los datos procesados. La elección entre inferencia local y un servicio alojado deberá considerar el coste total de operación, la infraestructura necesaria, la latencia, la escalabilidad, la licencia y las garantías de privacidad. La disponibilidad de los pesos de un modelo no se considerará por sí sola prueba suficiente de que su licencia sea open source.

Jev es el servicio comercial de TypeSafe AI. Laya es una alternativa open source independiente, publicada bajo licencia Apache 2.0, que implementa el mismo enfoque de decisiones estructuradas y ofrece operaciones equivalentes a Choice y Score, además de Noul. No es el código ni los pesos de Jev liberados: es otro modelo, con una interfaz compatible con el contrato `/v1/systemone`. Para la POC se considera Laya como primera opción open source para estas decisiones, sin dar por demostrada su superioridad frente a Jev ni frente a otras alternativas.

Laya no es un LLM generativo ni forma parte de las configuraciones `agents_llm` y `judge_llm`. Se tratará como un motor de decisión independiente y se encapsulará en su propia integración. La selección y comparación de alternativas se desarrollarán en el documento específico sobre inferencia y modelos LLM.

## 2. LangGraph Orchestrator

### Responsabilidades

- Recibir el trigger de Odoo mediante webhook.
- Inicializar y mantener el estado global de la incidencia, incluido un identificador de correlación.
- Solicitar la clasificación inicial mediante Choice al motor de decisión.
- Determinar qué agentes deben intervenir mediante la lógica de routing de LangGraph y reglas de coordinación.
- Asignar tareas delimitadas a los agentes con el contexto y los datos pertinentes.
- Recibir y consolidar resultados, evidencias, hipótesis y propuestas.
- Controlar iteraciones y decidir si se necesita información adicional de uno o varios agentes.
- Preparar las preguntas de evaluación que se enviarán a Score al finalizar la investigación.
- Consolidar el resultado de la investigación en IncidentAnalysis.
- Invocar, una vez consolidado el análisis, los componentes externos de evaluación semántica y operativa.
- Entregar a Streamlit el análisis original y los dos resultados de evaluación, manteniéndolos diferenciados.

### Qué no hace

- No realiza las investigaciones funcionales que corresponden a los agentes.
- No sustituye a los LLM en la interpretación y análisis de información.
- No delega en el motor de decisión la coordinación del flujo ni el routing principal.
- No permite comunicación directa entre agentes.
- No ofrece acceso indiscriminado a todos los modelos y registros de Odoo.
- No ejecuta modificaciones en Odoo en el alcance inicial.
- No aprueba automáticamente propuestas ni convierte una estimación probabilística o una evaluación externa en una autorización de ejecución.
- No delega la investigación en los evaluadores ni permite que estos modifiquen automáticamente IncidentAnalysis.

### Routing y Choice

La selección de agentes corresponde al orquestador y a la lógica de LangGraph, no a Choice. El orquestador puede activar uno o varios agentes según el trigger, la clasificación preliminar, los hallazgos y las reglas de coordinación. Choice puede utilizarse para clasificar cuestiones cerradas, pero no es el mecanismo principal de routing.

## 3. Motor de decisión: Laya como alternativa open source a Jev

Jev es el servicio comercial de TypeSafe AI. Laya es una implementación open source independiente del mismo enfoque de decisiones estructuradas (*System 1*), publicada bajo licencia Apache 2.0. No es el código ni los pesos de Jev liberados, pero ofrece operaciones equivalentes a `choice`, `score` y `noul`, además de una interfaz HTTP compatible con el contrato `/v1/systemone`.

Para la POC se considera Laya como primera opción open source para cubrir las operaciones Choice y Score. La integración deberá permitir comparar esta implementación con Jev u otros motores de decisión si las pruebas muestran limitaciones. La versión 0.6.0 de Laya incorpora, además de los encoders clásicos, el motor Vega; la elección entre ambas vías y sus checkpoints deberá validarse con las tareas y los datos del escenario.

Este componente no es un agente, no consulta Odoo y no coordina agentes. Tampoco es un LLM generativo: devuelve decisiones estructuradas y probabilidades para preguntas definidas.

### Choice: clasificación inicial

- Interviene al principio, después de recibir el trigger.
- Clasifica la incidencia en uno de los cinco niveles definidos.
- Permite mostrar una primera valoración en Streamlit y aporta contexto al orquestador.
- Es una clasificación preliminar que puede revisarse con la información obtenida durante la investigación.

### Score: estimaciones probabilísticas al final

Después de que los agentes hayan recopilado y estructurado la información, el orquestador prepara preguntas concretas sobre las consecuencias de la incidencia. El motor de decisión devuelve estimaciones probabilísticas que se incorporan al análisis final.

Ejemplos de preguntas:
- ¿Qué probabilidad hay de que el pedido de compra X no pueda entregarse a tiempo?
- ¿Qué probabilidad hay de que la falta de este componente provoque una interrupción de la orden de fabricación?
- ¿Qué probabilidad hay de que el pedido de venta Y incumpla su fecha comprometida?
- ¿Qué probabilidad hay de que las existencias disponibles sean insuficientes para cubrir las necesidades previstas?

Estas estimaciones no son certezas ni decisiones de ejecución. La semántica exacta, el formato de salida, la calibración y la interpretación de Score deberán contrastarse con la documentación de Laya y con pruebas sobre el escenario de la POC.

### Noul: fuera del flujo principal inicial

No se incorpora como funcionalidad obligatoria en la primera versión. Su posible uso queda pendiente de identificar un caso de uso concreto que aporte valor adicional frente a Choice y Score. No se asignará automáticamente a todos los agentes.

## 4. Agentes especializados

Los cuatro agentes se implementarán como agentes basados en LLM. Su responsabilidad es investigar su ámbito funcional, consultar datos, relacionar registros, identificar evidencias e hipótesis y devolver resultados estructurados al orquestador.

### PurchaseAgent

Investiga pedidos de compra, proveedores, fechas previstas, cantidades y retrasos o incumplimientos.

Tools funcionales iniciales:
- `read_purchase_orders`: pedidos de compra, estados, fechas y cantidades.
- `read_suppliers`: información de proveedores.
- `read_purchase_order_lines`: detalle de líneas de compra y productos asociados.

### InventoryAgent

Investiga existencias, movimientos, reservas y disponibilidad de materiales.

Tools funcionales iniciales:
- `read_stock_quants`: cantidades disponibles y reservadas por producto y ubicación.
- `read_stock_moves`: movimientos de inventario y su estado.
- `read_stock_move_lines`: detalle de movimientos.

### ManufacturingAgent

Investiga órdenes de fabricación, necesidades de materiales y posibles interrupciones de producción.

Tools funcionales iniciales:
- `read_manufacturing_orders`: órdenes de fabricación, estados y fechas.
- `read_bills_of_materials`: listas de materiales (BoM).
- `read_production_components`: componentes y cantidades requeridas para fabricar un producto.

### SalesAgent

Identifica pedidos de venta afectados, compromisos de entrega e impacto en clientes.

Tools funcionales iniciales:
- `read_sales_orders`: pedidos de venta, estados y fechas de entrega.
- `read_sales_order_lines`: productos, cantidades y líneas de pedido.
- `read_customers`: información de clientes asociada a los pedidos afectados.

### Catálogo evolutivo

Este catálogo es una primera propuesta funcional, no una lista cerrada. A medida que avance el desarrollo y se identifiquen necesidades de investigación adicionales, podrán incorporarse, combinarse, dividirse o retirarse herramientas. Los nombres indicados son nombres funcionales, no necesariamente nombres de modelos o métodos nativos de Odoo. Habrá que validar los modelos, campos, relaciones, filtros y permisos concretos en Odoo 19 Community.

## 5. MCP y reutilización de herramientas

La integración de herramientas se realizará mediante MCP. Por tanto, las tools no tienen por qué pertenecer en exclusiva a un único agente. Un servidor MCP puede exponer herramientas comunes que distintos agentes reutilicen, siempre que el contexto de ejecución y los permisos permitan ese acceso.

Se propone distinguir:

- **Herramientas compartidas:** consultas de productos, proveedores, existencias, movimientos y otros datos transversales que pueden ser necesarios para más de un agente.
- **Herramientas de dominio:** operaciones de consulta más específicas de Compras, Fabricación o Ventas.
- **Permisos y contexto:** aunque una herramienta sea compartida, el acceso debe estar restringido por el usuario técnico, ACL, reglas de registro y validación de parámetros. La disponibilidad de una tool para varios agentes no implica acceso ilimitado a todos los datos.

Candidatas a reutilización compartida:
- Consulta de productos y variantes.
- Consulta de proveedores.
- Consulta de existencias por producto y ubicación.
- Consulta de movimientos de inventario.
- Consulta de pedidos de compra y sus líneas cuando la investigación de fabricación necesite conocer el aprovisionamiento.

La distribución final de las tools entre agentes se definirá según los recorridos de investigación y las necesidades observadas durante el desarrollo. Se evitará duplicar implementaciones cuando varios agentes necesiten la misma operación. La reutilización MCP no elimina la necesidad de delimitar qué agentes pueden invocar cada herramienta.

## 6. OdooAPIClient

Se implementará un cliente común, `OdooAPIClient`, que encapsule la comunicación con Odoo mediante la API externa JSON-2. No es un agente ni una herramienta del motor de decisión; es una capa de integración utilizada internamente por las herramientas MCP.

Responsabilidades:
- Gestionar la autenticación y las credenciales de integración.
- Construir y enviar peticiones JSON-2.
- Ejecutar operaciones de lectura sobre modelos autorizados.
- Validar parámetros de entrada y respuestas.
- Gestionar errores de comunicación y respuestas de la API.
- Controlar límites de consulta y evitar peticiones innecesariamente grandes.
- Devolver resultados estructurados a las herramientas MCP.

La seguridad se aplicará también en Odoo mediante un usuario técnico con permisos limitados, ACL y reglas de registro. No habrá acceso directo a PostgreSQL: las consultas se realizarán mediante JSON-2 y el ORM de Odoo.

Las tools de dominio pueden encapsular varias consultas JSON-2 y devolver resultados consolidados; no es necesario que exista una correspondencia uno a uno entre cada tool y cada método de Odoo.

## 7. Observabilidad: OpenTelemetry

OpenTelemetry es una capa de instrumentación y observabilidad, independiente de los mecanismos de evaluación. Permite recopilar trazas, métricas y logs de la ejecución del sistema.

Se utilizará para instrumentar, entre otros elementos, el webhook, el orquestador, las invocaciones de agentes, las llamadas a herramientas MCP, las consultas a Odoo y las llamadas a modelos o servicios de IA, en la medida en que las integraciones lo permitan.

La propagación explícita del identificador de incidencia permitirá correlacionar las operaciones, consultas y evidencias asociadas a cada investigación. Los datos instrumentados facilitarán la detección de errores y la reconstrucción de las ejecuciones.

## 8. Evaluación del sistema

La evaluación de la POC combinará dos mecanismos independientes y complementarios:

- **LLM-as-a-Judge:** evaluará el resultado consolidado del orquestador atendiendo a su relevancia, completitud semántica, coherencia y fundamentación. Analizará la relación entre evidencias, conclusiones y propuestas, sin realizar nuevas investigaciones ni modificar automáticamente el análisis.
- **Modelado de optimización:** evaluará la viabilidad y las consecuencias operativas de las propuestas que puedan formalizarse matemáticamente, considerando las restricciones y los objetivos definidos para el escenario. Las propuestas que no puedan traducirse adecuadamente al modelo se identificarán como no evaluables.

Ambos resultados se presentarán en Streamlit junto con las recomendaciones originales del orquestador, pero sin fusionarlos en una puntuación agregada. La revisión humana permitirá interpretar las tres perspectivas y conservará la decisión final sobre las recomendaciones.

La validación determinista de la corrección factual mediante referencias *ground truth* queda fuera del alcance inicial y se considera una posible evolución futura.

## 9. Supervisión humana y límites de autonomía

El sistema investiga, analiza, propone y aporta evaluaciones complementarias. En el alcance inicial:
- Los agentes disponen de herramientas de solo lectura.
- No se crean ni modifican pedidos, movimientos, órdenes de fabricación ni otros registros de Odoo.
- Las estimaciones probabilísticas del motor de decisión, el veredicto del LLM-as-a-Judge y el resultado del optimizador no autorizan automáticamente acciones.
- Streamlit presenta por separado las recomendaciones de IncidentAnalysis, la evaluación semántica del Judge y la evaluación operativa del optimizador.
- La persona puede consultar las evidencias, justificaciones y resultados detallados y conserva la decisión final de aceptar, rechazar o modificar las recomendaciones.
- Los evaluadores no reescriben automáticamente las propuestas ni ejecutan acciones en Odoo.
- Si una propuesta no puede formalizarse para el modelo matemático, se identifica como no evaluable; no se interpreta como una propuesta inviable.
- Las incertidumbres y la información insuficiente deben quedar explícitas en el resultado.

## 10. Decisiones pendientes

1. Confirmar las denominaciones y criterios exactos de los cinco niveles y mantener separadas complejidad y gravedad cuando corresponda.
2. Definir preguntas estándar para Score y el procedimiento para contrastar sus estimaciones con resultados de referencia.
3. Verificar la semántica, los tipos de salida y la integración de Choice, Score y Noul en Laya, así como su compatibilidad con el contrato de Jev si se reutiliza el cliente.
4. Contrastar el catálogo funcional de tools con los modelos, campos y relaciones de Odoo 19 Community.
5. Definir qué herramientas MCP serán compartidas, cuáles serán específicas y cómo se aplicarán los permisos por agente.
6. Concretar la propagación del identificador de incidencia y la instrumentación OpenTelemetry.
7. Precisar el método de cálculo del coste de inferencia según el proveedor y los modelos utilizados.

## Enlaces relacionados

- [[Decisiones arquitectónicas del sistema]]
- [[Funcionamiento del orquestador con LangGraph]]
- [[Agentes especializados]]
- [[MCP como capa semántica y controlada]]
- [[Observabilidad del sistema agentic]]
- [[Escenarios de evaluación - cinco niveles de complejidad]]
- [[Persistencia de IncidentAnalysis]]
- [[Evaluación]]
- [[Relación entre Evaluación y HITL]]
