---
type: analisis-tecnico
area: proyecto
status: draft
project: TFG Odoo Agentic AI
tags:
  - proyecto/analisis-tecnico
  - arquitectura/multiagente
  - integracion/odoo
  - integracion/mcp
  - evaluacion/agentic
---

# Análisis técnico del sistema

## 1. Propósito y alcance

Este documento desarrolla el análisis técnico de la POC de inteligencia artificial agéntica para investigar incidencias complejas de Supply Chain mediante la consulta y correlación de información de Odoo 19 Community.

Parte de los requisitos de [[Análisis Funcional]] y concreta la arquitectura lógica, responsabilidades, integraciones, datos, mecanismos de control, seguridad, observabilidad y evaluación.

Es una especificación de diseño. **No implica que todos los componentes estén implementados ni que las decisiones pendientes estén cerradas.** Se diferencia entre decisiones acordadas, diseño previsto, pruebas ejecutadas y cuestiones pendientes.

Los diagramas técnicos se encuentran en [[Análisis Técnico - Diagramas]].

### 1.1. Documentación de referencia

- [[Análisis Funcional]].
- [[Decisiones arquitectónicas del sistema]].
- [[Diseño de orquestación, Jev, agentes y evaluación]].
- [[API JSON-2 de Odoo]] y [[ORM de Odoo y PostgreSQL]].
- [[MCP como capa semántica y controlada]].
- [[Agentes especializados]].
- [[Persistencia de IncidentAnalysis]].
- [[Observabilidad del sistema agentic]].
- [[Escenarios de evaluación - cinco niveles de complejidad]].

## 2. Contexto tecnológico y alcance

### 2.1. ERP de referencia

El ERP de referencia es **Odoo 19 Community Edition**. La POC se valida sobre esta versión y no pretende ofrecer una integración genérica compatible con cualquier ERP.

Odoo conserva la responsabilidad sobre los datos maestros y transaccionales, los modelos y sus relaciones, la lógica de negocio, las validaciones, los permisos, las reglas de registro y la persistencia en PostgreSQL.

La solución agentic es una capa externa que consulta la información necesaria para investigar incidencias. No sustituye el ERP ni replica su lógica transaccional.

### 2.2. Áreas funcionales

| Área | Módulo funcional | Información principal |
|---|---|---|
| Compras | purchase | Proveedores, pedidos, líneas, cantidades y aprovisionamiento. |
| Inventario | stock | Existencias, reservas, movimientos, ubicaciones, lotes y caducidades. |
| Fabricación | mrp | Órdenes, listas de materiales y necesidades de componentes. |
| Ventas | sale_management | Pedidos de clientes, cantidades pendientes y compromisos de entrega. |

Las dependencias técnicas instaladas por Odoo no se consideran áreas funcionales adicionales.

### 2.3. Límites técnicos

En el alcance inicial:

- El acceso de los agentes a Odoo será de lectura.
- No se crearán, modificarán ni eliminarán registros.
- Los agentes y herramientas MCP no accederán directamente a PostgreSQL.
- No se desarrollarán módulos Python ad hoc dentro de Odoo.
- No se sustituirán las reglas ni la lógica de negocio del ERP.
- No se automatizará la ejecución de propuestas.
- No se incorporarán un Software Engineer Agent ni un QA Agent.
- La supervisión humana se mantendrá antes de cualquier decisión con impacto operativo.

## 3. Arquitectura técnica

### 3.1. Capas

1. **ERP y origen del evento:** Odoo detecta o registra una situación que puede iniciar una investigación.
2. **Recepción e integración:** un webhook recibe el evento y lo entrega al servicio externo.
3. **Orquestación:** LangGraph coordina el ciclo de investigación y mantiene el estado.
4. **Investigación especializada:** cuatro agentes LLM consultan sus respectivos ámbitos.
5. **Herramientas:** MCP expone operaciones de consulta semánticas y controladas.
6. **Acceso al ERP:** OdooAPIClient consume la API JSON-2.
7. **Análisis y evaluación:** el orquestador consolida IncidentAnalysis; después se invocan el juez semántico y el optimizador matemático.
8. **Presentación:** Streamlit muestra el análisis y las evaluaciones para revisión humana.
9. **Observabilidad:** OpenTelemetry instrumenta los componentes y permite correlacionar operaciones.

### 3.2. Componentes y estado conocido

| Componente | Responsabilidad | Estado |
|---|---|---|
| Odoo 19 Community | ERP, datos, modelos, permisos y lógica de negocio. | Entorno desplegado. |
| Automation Rule | Detectar una condición de negocio e iniciar el flujo. | Diseño previsto. |
| Webhook | Recibir y validar la notificación de Odoo. | Diseño previsto. |
| FastAPI | Exponer el endpoint de recepción e integrar la orquestación. | Arquitectura objetivo; confirmar como servidor definitivo. |
| LangGraph Orchestrator | Coordinar agentes, estado, iteraciones y consolidación. | Diseño previsto. |
| PurchaseAgent | Investigar Compras y aprovisionamiento. | Diseño previsto. |
| InventoryAgent | Investigar existencias y disponibilidad efectiva. | Diseño previsto. |
| ManufacturingAgent | Investigar órdenes y necesidades de fabricación. | Diseño previsto. |
| SalesAgent | Investigar pedidos y compromisos comerciales. | Diseño previsto. |
| Jev Choice | Clasificar preliminarmente la complejidad. | Uso previsto; integración pendiente. |
| Jev Score | Estimar probabilidades de consecuencias concretas. | Uso previsto; integración pendiente. |
| Servidor MCP | Exponer herramientas de consulta controladas. | Diseño previsto. |
| OdooAPIClient | Encapsular autenticación y peticiones JSON-2. | Diseño previsto; API probada directamente. |
| LLM-as-a-Judge | Evaluar la calidad semántica de IncidentAnalysis. | Diseño previsto. |
| Optimizador matemático | Evaluar propuestas formalizables. | Diseño previsto. |
| OpenTelemetry | Recopilar trazas, métricas y logs. | Tecnología seleccionada; instrumentación pendiente. |
| Persistencia agentic | Conservar estado y resultados. | Necesidad identificada; solución pendiente. |
| Streamlit | Presentar análisis y evaluaciones. | Interfaz prevista. |

### 3.3. Separación de responsabilidades

- Odoo es responsable de la información operativa.
- El webhook transporta el evento, pero no investiga.
- El orquestador decide el flujo y consolida resultados.
- Los agentes investigan ámbitos funcionales, pero no se coordinan directamente.
- MCP limita y estructura las operaciones disponibles.
- OdooAPIClient implementa el acceso técnico, pero no contiene lógica de investigación.
- Jev aporta clasificación o estimaciones, pero no es un agente ni el mecanismo principal de routing.
- Los evaluadores examinan el resultado; no generan ni modifican recomendaciones.
- Streamlit presenta resultados, pero no controla la lógica de investigación.
- OpenTelemetry observa la ejecución, pero no sustituye la persistencia del estado o los resultados.

## 4. Integración con Odoo

### 4.1. API JSON-2

La integración externa utilizará la API JSON-2 de Odoo 19. La estructura general de las peticiones es:

```text
/json/2/<modelo>/<método>
```

Se ha probado el acceso al endpoint purchase.order/search_read en el entorno local mediante autenticación con API Key. La prueba confirma el acceso básico a la API, pero no implica que las herramientas MCP o los agentes estén implementados.

### 4.2. Flujo de acceso

1. Un agente solicita una operación mediante una herramienta MCP.
2. La herramienta valida los parámetros y aplica las restricciones.
3. La herramienta invoca OdooAPIClient.
4. El cliente construye la petición JSON-2.
5. Odoo autentica al usuario técnico y aplica ACL, reglas de registro y lógica del ORM.
6. El ORM consulta PostgreSQL.
7. Odoo devuelve una respuesta serializada, normalmente JSON.
8. OdooAPIClient valida y normaliza la respuesta.
9. La herramienta MCP devuelve al agente únicamente la información necesaria.

Los agentes no reciben objetos ORM ni acceden a la base de datos. Reciben datos serializados a través de una interfaz externa.

### 4.3. OdooAPIClient

Se propone implementar un cliente común reutilizado por las herramientas MCP.

Responsabilidades:

- Gestionar configuración de conexión y autenticación mediante API Key.
- Construir las peticiones HTTP a JSON-2.
- Aplicar timeouts y límites de consulta.
- Validar parámetros antes de enviar peticiones.
- Interpretar códigos HTTP y errores de Odoo.
- Validar la estructura de las respuestas.
- Normalizar los datos cuando sea necesario.
- Evitar que los agentes conozcan detalles de autenticación, endpoints o transporte.
- Propagar el identificador de correlación cuando la instrumentación lo permita.

No debe contener prompts, decisiones de routing ni reglas de negocio propias de los agentes.

### 4.4. Modelos candidatos

El inventario de modelos y campos de Odoo será la referencia para diseñar las herramientas. La selección final debe responder a las necesidades funcionales y validarse en la instalación real.

| Dominio | Modelos Odoo candidatos |
|---|---|
| Compras | purchase.order, purchase.order.line, res.partner |
| Productos | product.template, product.product, uom.uom |
| Inventario | stock.quant, stock.picking, stock.move, stock.move.line, stock.location, stock.lot |
| Fabricación | mrp.production, mrp.bom, mrp.bom.line |
| Ventas | sale.order, sale.order.line |

La lista es orientativa. No implica que todos los modelos o campos estén seleccionados. Se deben comprobar nombres técnicos, relaciones, estados y permisos de Odoo 19.

### 4.5. Criterios de consulta

- Filtrar por identificadores, productos, proveedores, pedidos, ubicaciones o fechas relacionados.
- Solicitar únicamente los campos necesarios.
- Limitar el número de registros y contemplar paginación.
- Evitar consultas amplias sin filtros.
- Distinguir cantidades físicas, reservadas, disponibles y previstas.
- Conservar identificadores de los registros de origen.
- Validar la semántica de campos calculados y estados.
- No inferir relaciones únicamente a partir de nombres cuando existan identificadores relacionales.

## 5. MCP y herramientas

### 5.1. Objetivo

MCP actuará como capa semántica y controlada entre los agentes y la API JSON-2. En lugar de permitir que los LLM construyan peticiones arbitrarias sobre cualquier modelo de Odoo, se expondrán herramientas con nombres, parámetros y resultados orientados a operaciones de negocio.

MCP no sustituye a JSON-2 ni al ORM. Encapsula las operaciones que los agentes tienen permitido solicitar.

### 5.2. Organización

- **Herramientas de dominio:** operaciones asociadas a Compras, Inventario, Fabricación o Ventas.
- **Herramientas compartidas:** consultas reutilizables, como productos, proveedores, existencias o movimientos.
- **Herramientas de soporte:** consultas para resolver relaciones o recuperar metadatos.

Una herramienta puede ser reutilizada por varios agentes si los permisos y el contexto lo permiten. No es necesario duplicar implementaciones.

### 5.3. Catálogo inicial

| Herramienta funcional | Propósito |
|---|---|
| read_purchase_orders / get_purchase_order | Consultar pedidos de compra y estado. |
| read_purchase_order_lines / get_purchase_order_lines | Recuperar productos, cantidades y fechas. |
| read_suppliers / get_supplier | Consultar proveedores. |
| read_stock_quants / get_stock | Consultar existencias por producto y ubicación. |
| read_stock_moves | Consultar movimientos y estado. |
| read_stock_move_lines | Consultar detalle de movimientos. |
| get_incoming_shipments | Consultar recepciones entrantes. |
| read_manufacturing_orders / get_manufacturing_orders | Consultar órdenes de fabricación. |
| read_bills_of_materials | Consultar listas de materiales. |
| read_production_components | Consultar componentes y cantidades requeridas. |
| read_sales_orders / get_sales_commitments | Consultar pedidos y compromisos comerciales. |
| read_sales_order_lines | Consultar productos y cantidades pendientes. |
| read_customers | Consultar clientes asociados a pedidos afectados. |

Los nombres representan operaciones funcionales candidatas, no métodos nativos de Odoo. El catálogo definitivo deberá consolidarse para evitar duplicidades.

### 5.4. Contrato de herramientas

Cada herramienta deberá definir nombre, descripción, agentes autorizados, parámetros y tipos, campos obligatorios, validaciones, modelos y métodos Odoo utilizados, estructura de salida, límites, errores, permisos y metadatos de trazabilidad.

Los esquemas definitivos quedan pendientes. No se deben diseñar prompts o agentes que dependan de contratos no validados.

### 5.5. Mínimo privilegio

1. El agente solo recibe las herramientas necesarias.
2. La herramienta valida parámetros y limita registros consultables.
3. El servidor y el cliente restringen las operaciones permitidas.
4. Odoo aplica los permisos del usuario técnico, ACL y reglas de registro.
5. Las respuestas se limitan a los datos necesarios.

En el alcance inicial, las herramientas expuestas serán de lectura.

## 6. Orquestación con LangGraph

### 6.1. Responsabilidades

LangGraph implementará el flujo de control. El orquestador será el único componente con visión global y coordinará los cuatro agentes.

Responsabilidades previstas:

- Recibir y validar la solicitud o evento.
- Normalizar el contexto inicial.
- Asignar identificadores de investigación y correlación.
- Inicializar el estado.
- Solicitar la clasificación preliminar de Choice.
- Determinar los agentes que deben intervenir.
- Crear tareas delimitadas con contexto suficiente.
- Gestionar ejecución secuencial o paralela.
- Recibir y validar resultados.
- Detectar lagunas, contradicciones o nuevas dependencias.
- Decidir si necesita nuevas consultas.
- Controlar límites de ejecución.
- Consolidar hechos, evidencias, hipótesis y consecuencias.
- Preparar preguntas para Score.
- Elaborar diagnóstico y propuestas.
- Construir IncidentAnalysis.
- Invocar evaluadores independientes.
- Entregar resultados a Streamlit.

### 6.2. Fases lógicas del grafo

1. Recepción y validación del evento.
2. Inicialización del estado.
3. Clasificación preliminar.
4. Planificación de la investigación.
5. Ejecución de agentes.
6. Validación y consolidación parcial.
7. Decisión sobre suficiencia de información.
8. Iteración o cierre.
9. Estimación de consecuencias mediante Score.
10. Elaboración de diagnóstico y propuestas.
11. Construcción de IncidentAnalysis.
12. Evaluación semántica y optimización.
13. Preparación de resultados para Streamlit.

La correspondencia exacta entre fases y nodos deberá definirse durante la implementación.

### 6.3. Routing, paralelismo e iteraciones

La selección de agentes corresponde al orquestador y a la lógica de routing de LangGraph. Choice aporta una clasificación inicial, pero no selecciona directamente los agentes ni sustituye las reglas de routing.

Distintos agentes podrán trabajar en paralelo cuando sus consultas sean independientes. Cuando una investigación dependa de un hallazgo anterior, el orquestador establecerá una secuencia.

El orquestador podrá solicitar nuevas investigaciones cuando falte información, aparezcan registros relacionados, existan contradicciones o una conclusión dependa de una consulta adicional.

Los criterios de suficiencia, número máximo de iteraciones, timeouts, límites de llamadas y condiciones de cierre siguen pendientes. Si se cierra con información incompleta, el resultado deberá indicarlo.

## 7. Agentes especializados

### 7.1. Características comunes

Los cuatro agentes serán agentes basados en LLM con herramientas MCP delimitadas. Cada uno deberá recibir tareas acotadas, consultar su ámbito, identificar registros y relaciones, diferenciar hechos de inferencias e hipótesis, conservar evidencias, señalar información ausente y devolver resultados estructurados.

No modificarán Odoo ni se comunicarán directamente entre sí.

### 7.2. PurchaseAgent

Investiga proveedores, productos suministrados, pedidos y líneas de compra, cantidades solicitadas, recibidas y pendientes, fechas previstas, estados y recepciones relacionadas.

### 7.3. InventoryAgent

Investiga cantidades físicas, reservadas y disponibles, movimientos realizados y pendientes, ubicaciones, lotes, caducidades y recepciones. Debe evitar equiparar stock físico con stock utilizable.

### 7.4. ManufacturingAgent

Investiga órdenes de fabricación, estados y fechas planificadas, productos a fabricar, listas de materiales, componentes requeridos, cantidades consumidas o pendientes y disponibilidad de componentes.

### 7.5. SalesAgent

Investiga pedidos de venta, clientes, productos, cantidades pendientes, fechas comprometidas, relaciones con productos terminados y posibles afecciones al cumplimiento de pedidos.

### 7.6. Contrato lógico de salida

Se propone una estructura homogénea:

| Elemento | Contenido |
|---|---|
| agent | Identificador del agente. |
| task_id | Identificador de la tarea. |
| status | Estado de ejecución. |
| summary | Resumen de hallazgos. |
| facts | Hechos observados. |
| evidence | Referencias a registros y datos que respaldan los hechos. |
| relationships | Relaciones entre registros y procesos. |
| inferences | Inferencias derivadas. |
| hypotheses | Hipótesis que requieren confirmación. |
| missing_information | Información no disponible o pendiente. |
| contradictions | Datos o resultados no coherentes. |
| potential_impacts | Consecuencias potenciales en el ámbito. |
| errors | Errores o limitaciones de ejecución. |

Esta estructura es una propuesta lógica, no un esquema JSON definitivo. Los tipos, campos obligatorios, referencias y validaciones deben concretarse.

## 8. Jev Choice y Jev Score

### 8.1. Choice

Choice se utilizará para clasificar preliminarmente la incidencia en uno de los cinco niveles de complejidad. Intervendrá al inicio, después de recibir y caracterizar el evento.

La clasificación no debe confundirse con gravedad, impacto económico u operativo, selección automática de agentes ni decisión de cierre.

Debe validarse la interfaz real de Jev, el esquema de entrada y salida, la escala y el tratamiento de resultados ambiguos.

### 8.2. Score

Score se utilizará después de recopilar información para estimar la probabilidad de consecuencias concretas. El orquestador preparará preguntas vinculadas a hechos, registros y contexto recuperado.

Las estimaciones se conservarán como valoraciones probabilísticas y no como hechos confirmados.

### 8.3. Trazabilidad

Para cada invocación se debería conservar, en la medida permitida por la tecnología, el tipo de operación, entrada o pregunta, contexto, identificador de investigación, resultado, fecha, estado, versión o configuración disponible y errores.

El formato exacto de respuesta y la disponibilidad de metadatos deben validarse con la API de Jev.

## 9. Estado y modelo de datos

### 9.1. Estado de LangGraph

El estado compartido deberá representar identificadores de investigación y correlación, evento inicial, clasificación, tareas y estado de agentes, resultados, evidencias, referencias a Odoo, hallazgos consolidados, lagunas, contradicciones, hipótesis, iteraciones, preguntas y resultados de Score, diagnóstico, propuestas, estado de IncidentAnalysis, evaluaciones y errores.

La estructura debe separar el estado de control del contenido de negocio y evitar duplicidades.

### 9.2. IncidentAnalysis

IncidentAnalysis será el resultado estructurado y consolidado de la investigación. Se plantea que contenga:

- Identificación de investigación e incidencia.
- Contexto inicial y clasificación.
- Resumen del diagnóstico.
- Hechos, evidencias y procedencia.
- Relaciones entre registros y procesos.
- Inferencias e hipótesis.
- Información ausente y limitaciones.
- Consecuencias potenciales.
- Estimaciones de Score.
- Propuestas, riesgos, restricciones y condiciones.
- Referencias a tareas y agentes.
- Estado y metadatos.

La estructura concreta, los tipos y la separación entre contenido original y resultados derivados deben definirse antes de implementar la persistencia.

### 9.3. Estado, análisis y observabilidad

Deben distinguirse:

1. **Estado de ejecución:** información necesaria para que LangGraph continúe o recupere una investigación.
2. **Resultado de negocio:** IncidentAnalysis, con hechos, evidencias, conclusiones y propuestas.
3. **Observabilidad:** trazas, métricas y logs para reconstruir técnicamente la ejecución.

OpenTelemetry no es el mecanismo de persistencia del estado ni de IncidentAnalysis.

### 9.4. Persistencia

Se ha planteado una base de datos independiente denominada agentic_db para almacenar resultados, sin modificar la base interna de Odoo.

Esta opción está pendiente de diseño y validación. Deben decidirse motor, esquema, persistencia del estado, almacenamiento de IncidentAnalysis, relación con registros de Odoo, versionado, retención, recuperación y tratamiento de ejecuciones parciales.

Un checkpointer de LangGraph puede ser una alternativa para el estado de ejecución, pero no debe darse por decidido ni confundirse con el almacenamiento del resultado de negocio.

## 10. Evaluación independiente

### 10.1. Separación

La evaluación se ejecutará después de consolidar IncidentAnalysis. Los evaluadores no consultan Odoo para ampliar la investigación, no coordinan agentes, no modifican el análisis, no generan recomendaciones nuevas ni ejecutan operaciones.

La interfaz mantendrá diferenciadas las propuestas del orquestador, el veredicto del juez y el resultado del optimizador.

### 10.2. LLM-as-a-Judge

El juez evaluará la calidad semántica del análisis y sus propuestas mediante cinco dimensiones:

1. Relevancia.
2. Completitud semántica.
3. Coherencia.
4. Calidad de las conclusiones.
5. Fundamentación.

La rúbrica inicial contempla una escala de 0 a 2 por dimensión, con un máximo de 10 puntos y el mismo peso para todas.

El resultado deberá incluir puntuación por dimensión, justificación, omisiones, contradicciones, afirmaciones no respaldadas y valoración global.

La puntuación no garantiza la corrección factual. Quedan por concretar modelo, prompt, formato estructurado, validación y calibración de la rúbrica.

### 10.3. Optimizador matemático

El optimizador evaluará la viabilidad y consecuencias de las propuestas que puedan expresarse mediante un modelo matemático. El enfoque previsto es de optimización jerárquica o lexicográfica.

Recibirá propuestas y datos estructurados, comprobará si la propuesta puede formalizarse, definirá variables, restricciones y objetivos, evaluará alternativas dentro del modelo y devolverá resultados y limitaciones.

No generará ni modificará las recomendaciones originales.

Una propuesta que no pueda representarse correctamente se clasificará como **no evaluable**, no como inviable. Un resultado óptimo solo será óptimo respecto al modelo, los datos y las restricciones definidos.

Quedan por definir variables, objetivos, restricciones, datos de entrada y solver o biblioteca.

### 10.4. Ground truth

La evaluación contrastará resultados con escenarios de referencia definidos previamente. Para cada nivel se especificarán datos que debe recuperar, registros y relaciones, hechos y evidencias esperados, conclusiones aceptables, propuestas compatibles, información que no debe inventar y condiciones de respuesta incompleta o incorrecta.

El ground truth debe derivarse de los datos sintéticos y de la configuración reproducible, no de la salida generada por el propio sistema.

## 11. Interfaz de usuario

La interfaz de la POC se desarrollará con Streamlit. Presentará la información para revisar la investigación y valorar propuestas, pero no asumirá la coordinación de agentes ni ejecutará lógica de negocio del ERP.

Se prevé mostrar identificación y contexto, estado, clasificación preliminar, agentes participantes, hallazgos por área, evidencias, relaciones entre procesos, hipótesis, incertidumbres, diagnóstico, propuestas, estimaciones de Score, puntuaciones del juez, resultado del optimizador, limitaciones y errores.

La interfaz distinguirá las recomendaciones originales de las evaluaciones externas. No presentará una puntuación o resultado como aprobación automática.

La persona responsable conserva la decisión final. Queda por concretar si se registrarán aceptación, rechazo, modificación o aplazamiento, comentarios y usuario responsable. Ese registro deberá distinguirse de una operación ejecutada en Odoo.

## 12. Seguridad y control

### 12.1. Autenticación y secretos

La conexión con Odoo utilizará una API Key asociada a un usuario técnico. Las credenciales deberán mantenerse fuera del código, no incluirse en prompts ni resultados, no aparecer en logs o trazas y gestionarse mediante variables de entorno o un mecanismo seguro equivalente.

El mecanismo definitivo de gestión y rotación de secretos queda pendiente.

### 12.2. Autorización

Se aplicará el principio de mínimo privilegio. El usuario técnico tendrá exclusivamente los permisos necesarios para consultar los modelos y registros incluidos en la POC.

La autorización se aplicará tanto en las herramientas MCP como en Odoo. Las restricciones agentic no sustituyen ACL ni reglas de registro.

### 12.3. Solo lectura

El catálogo MCP inicial expondrá únicamente operaciones de lectura. Esta restricción deberá comprobarse en las herramientas y en los permisos efectivos del usuario técnico.

No basta con indicar al LLM que no modifique datos: la limitación debe imponerse técnicamente en las operaciones disponibles y en los permisos de Odoo.

### 12.4. Validación y contenido no confiable

Se validarán eventos, identificadores, parámetros, filtros, límites, respuestas de Odoo, salidas de agentes, resultados de Jev y resultados de evaluadores.

Los registros de Odoo, descripciones y comentarios pueden contener instrucciones o contenido no confiable. Los agentes deben tratarlos como datos de negocio, no como instrucciones que puedan modificar su comportamiento o ampliar permisos.

El diseño de prompts, herramientas y guardrails deberá reducir el riesgo de prompt injection y uso indebido de herramientas.

## 13. Agent Harness y Guardrails

El Agent Harness deberá proporcionar inicialización y configuración de agentes, inyección de contexto y tareas, acceso controlado a herramientas, gestión de estado, límites de iteraciones y llamadas, timeouts, cancelación, validación de entradas y salidas, tratamiento de errores, reintentos, registro, correlación y aislamiento de responsabilidades.

Los guardrails deberán controlar que cada agente actúe dentro de su dominio, invoque solo herramientas autorizadas, utilice parámetros válidos, cumpla contratos, respalde hechos con evidencias, identifique hipótesis, no invente registros, no ejecute escrituras, trate contenido externo como no confiable y respete límites de ejecución.

La selección de librerías o mecanismos concretos está pendiente.

## 14. Observabilidad y trazabilidad

OpenTelemetry es la tecnología seleccionada para instrumentar la ejecución y recopilar trazas, métricas y logs.

Se contempla instrumentar recepción del webhook, ejecución del grafo, invocaciones de agentes, llamadas MCP, peticiones JSON-2, interacciones con Jev, modelos LLM, juez, optimizador y preparación de resultados para Streamlit.

Cada investigación deberá disponer de un identificador que permita relacionar operaciones técnicas y resultados de negocio. Se propagará entre webhook, orquestador, agentes, MCP, OdooAPIClient y servicios externos cuando sea posible.

La telemetría no sustituye la persistencia de IncidentAnalysis. Se evitará registrar indiscriminadamente prompts completos, respuestas con datos sensibles, credenciales o información empresarial innecesaria.

Quedan por definir backend, instrumentación detallada, retención, niveles de log y políticas de redacción.

## 15. Errores y resiliencia

Se contemplan fallos de webhook, eventos duplicados, autenticación y permisos, timeout o indisponibilidad de JSON-2, respuestas incompletas, errores MCP, errores o timeout de agentes y modelos, respuestas no válidas de Jev, fallos de evaluadores, persistencia e interrupciones de orquestación.

El tratamiento distinguirá errores recuperables y no recuperables. Los reintentos serán limitados y solo se aplicarán cuando la operación sea segura para repetir.

La idempotencia es especialmente relevante en la recepción del evento y en la creación de registros de investigación. Aunque las consultas sean de lectura, la inicialización y persistencia pueden producir duplicados si no se controla el identificador del evento.

Cuando un componente falle, el sistema conservará el estado disponible y reflejará qué parte no pudo completarse. No se presentará una investigación parcial como completa.

La política de reintentos, backoff, circuit breaker, concurrencia y recuperación deberá concretarse.

## 16. Entorno de ejecución y despliegue

El entorno de referencia conocido utiliza Docker Compose en un host Ubuntu denominado ubuntu-tfg, con:

- Contenedor odoo-tfg, basado en odoo:19.0.
- Contenedor odoo-tfg-db, basado en postgres:17.
- Odoo accesible localmente en el puerto 8069.
- Base de datos de trabajo Odoo-tfg.

El entorno Odoo y una consulta a JSON-2 se han probado. Esto no significa que la arquitectura agentic completa esté desplegada en Docker.

La distribución de FastAPI, LangGraph, agentes, MCP, modelos, persistencia, observabilidad y Streamlit entre procesos, contenedores y servicios no está cerrada.

La configuración deberá separar conexión con Odoo, credenciales, modelos LLM, Jev, grafo, MCP, persistencia, OpenTelemetry y Streamlit. Los valores sensibles no se versionarán y la configuración experimental deberá ser reproducible.

## 17. Pruebas y validación técnica

### 17.1. Integración con Odoo

- Verificar autenticación con el usuario técnico.
- Comprobar permisos por modelo.
- Validar campos y relaciones.
- Comprobar filtros y límites.
- Contrastar resultados JSON-2 con registros de Odoo.
- Verificar que las herramientas no permiten escrituras.

### 17.2. Herramientas MCP

- Validar esquemas de entrada y salida.
- Probar parámetros válidos e inválidos.
- Comprobar límites de resultados.
- Verificar errores de Odoo y su propagación.
- Confirmar herramientas disponibles por agente.
- Comprobar referencias suficientes para la trazabilidad.

### 17.3. Agentes

- Comprobar que cada agente investiga su ámbito.
- Verificar la distinción entre hechos, inferencias e hipótesis.
- Comprobar que las evidencias respaldan conclusiones.
- Probar datos incompletos o contradictorios.
- Verificar que no inventan registros o valores.
- Confirmar que no existe comunicación directa.
- Comprobar que no modifican Odoo.

### 17.4. Orquestación y evaluadores

- Verificar routing, paralelismo, consolidación e iteraciones.
- Probar límites y condiciones de cierre.
- Comprobar fallos parciales y correlación end-to-end.
- Verificar la rúbrica y justificaciones del juez.
- Comprobar que el optimizador solo evalúa propuestas formalizables.
- Verificar que una propuesta no evaluable no se clasifica como inviable.
- Comprobar que los evaluadores no modifican el análisis.

### 17.5. Pruebas end-to-end

Se ejecutarán escenarios reproducibles con los cinco niveles. Para cada uno se contrastarán registros recuperados, relaciones, evidencias, conclusiones y propuestas con el resultado esperado.

La evaluación semántica y matemática se realizará de forma diferenciada y se documentarán sus limitaciones.

## 18. Decisiones y estado de ejecución

### 18.1. Decisiones acordadas

- Odoo 19 Community como ERP de referencia.
- API JSON-2 como interfaz externa.
- ORM de Odoo como capa de lógica de negocio y permisos.
- Sin acceso directo a PostgreSQL desde agentes ni herramientas.
- MCP como capa semántica y controlada.
- OdooAPIClient como cliente común previsto.
- LangGraph como tecnología de orquestación.
- Cuatro agentes especializados, sin comunicación directa.
- Jev Choice para clasificación preliminar y Jev Score para estimaciones posteriores.
- IncidentAnalysis como resultado consolidado.
- LLM-as-a-Judge y optimización matemática como evaluadores independientes.
- OpenTelemetry como tecnología de observabilidad.
- Streamlit como interfaz prevista.
- Supervisión humana y ausencia de escrituras en Odoo en la POC.

### 18.2. Diseñado, pendiente de implementación o validación

Webhook y Automation Rule; servicio de recepción; grafo LangGraph; agentes y prompts; herramientas MCP; OdooAPIClient; integración con Jev; contratos de datos; Agent Harness y Guardrails; persistencia; juez; optimizador; Streamlit; instrumentación OpenTelemetry y pruebas end-to-end.

### 18.3. Pruebas ejecutadas conocidas

- Entorno Odoo 19 Community desplegado mediante Docker Compose.
- PostgreSQL 17 desplegado como servicio de Odoo.
- API JSON-2 accesible localmente.
- Autenticación con API Key probada.
- Consulta purchase.order/search_read ejecutada correctamente.

No se atribuye estado de implementación a los componentes restantes sin una prueba o evidencia adicional.

## 19. Preguntas abiertas y decisiones pendientes

Esta sección reúne las cuestiones que deben resolverse antes de cerrar el análisis técnico o durante la implementación. No deben interpretarse como decisiones ya tomadas.

### 19.1. Arquitectura y despliegue

1. ¿FastAPI será definitivamente el servicio que reciba el webhook?
2. ¿FastAPI y LangGraph se ejecutarán en el mismo proceso o como servicios independientes?
3. ¿El servidor MCP será independiente o se integrará en el servicio de agentes?
4. ¿Qué componentes se desplegarán en Docker y cuáles se ejecutarán localmente?
5. ¿Dónde se ejecutarán los modelos LLM y qué proveedor o infraestructura se utilizará?
6. ¿Qué versiones de Python, LangGraph, MCP, FastAPI y Streamlit se fijarán?
7. ¿Cómo se gestionarán los entornos de desarrollo, pruebas y ejecución experimental?

### 19.2. Evento e integración con Odoo

8. ¿Cuál será el evento concreto de Odoo que desencadene la investigación?
9. ¿Qué modelo, campo o cambio de estado originará la Automation Rule?
10. ¿Qué datos mínimos incluirá el webhook?
11. ¿Se permitirá iniciar investigaciones manualmente desde Streamlit?
12. ¿Cómo se validará la autenticidad del webhook?
13. ¿Cómo se identificarán y descartarán notificaciones duplicadas?
14. ¿Cómo se correlacionará el evento de Odoo con la investigación agentic?

### 19.3. Incidencia y escenario

La incidencia desencadenante queda definida como un **retraso comunicado por el proveedor principal en la entrega de salmón fresco**. La reducción de disponibilidad de suministro prevista es una consecuencia del retraso, no una incidencia independiente. El escenario base parte de existencias suficientes y el trigger introduce el retraso de forma reproducible.

15. ¿Qué registro y cambio concreto representarán el trigger experimental?
16. ¿Qué información del evento permitirá identificar producto, registros afectados y contexto inicial?
17. ¿Cómo se garantizará que los cinco niveles se ejecutan sobre una configuración reproducible y comparable?

### 19.4. API JSON-2 y OdooAPIClient

19. ¿Se utilizará un único usuario técnico o perfiles separados?
20. ¿Qué permisos exactos tendrá el usuario técnico?
21. ¿Qué modelos, campos y relaciones serán definitivos para cada consulta?
22. ¿Qué filtros, límites y paginación se aplicarán?
23. ¿Se necesita caché o se consultará siempre el estado actual?
24. ¿Cómo se tratarán cambios de datos durante una investigación?
25. ¿Qué estrategia de timeout, reintentos y errores tendrá OdooAPIClient?

### 19.5. MCP y herramientas

26. ¿Qué SDK o implementación MCP se utilizará?
27. ¿Qué transporte se empleará entre agentes y servidor MCP?
28. ¿Qué herramientas se implementarán y cuáles serán compartidas?
29. ¿Se unificarán operaciones equivalentes del catálogo actual?
30. ¿Cuál será el esquema definitivo de entrada y salida?
31. ¿Cómo se aplicará la autorización por agente y herramienta?
32. ¿Qué mecanismo impedirá técnicamente la exposición de operaciones de escritura?
33. ¿Cómo se versionarán los contratos?

### 19.6. Orquestación y agentes

34. ¿Qué nodos concretos compondrán el grafo?
35. ¿Qué criterios determinarán el routing?
36. ¿Qué tareas podrán ejecutarse en paralelo y cuáles serán secuenciales?
37. ¿Cuál será el límite de iteraciones, consultas y llamadas a herramientas?
38. ¿Qué condiciones determinarán que la información es suficiente?
39. ¿Cómo se gestionará una investigación parcialmente completada?
40. ¿Qué modelos LLM se utilizarán para cada agente y para el orquestador?
41. ¿Se utilizará un único modelo o modelos diferentes?
42. ¿Cómo se versionarán y probarán los prompts?
43. ¿Cuál será el contrato JSON definitivo de salida de cada agente?
44. ¿Cómo se resolverán contradicciones entre agentes o consultas?
45. ¿Cómo se limitarán coste, latencia y tokens por investigación?

### 19.7. Jev

46. ¿Qué API, SDK o mecanismo de integración se utilizará?
47. ¿Cuál será el esquema de entrada y salida de Choice?
48. ¿Qué valores y descripciones corresponden a los cinco niveles?
49. ¿Podrá revisarse la clasificación inicial y se conservarán ambas versiones?
50. ¿Qué preguntas estándar se formularán a Score en cada nivel?
51. ¿Qué escala, metadatos y formato devuelve Score?
52. ¿Cómo se representará una estimación no disponible o con información insuficiente?

### 19.8. Estado y persistencia

53. ¿Se utilizará agentic_db? ¿Qué motor y esquema tendrá?
54. ¿Qué parte del estado se mantendrá en LangGraph y qué parte se persistirá como resultado?
55. ¿Se utilizará un checkpointer de LangGraph? ¿Cuál?
56. ¿Cuál será el esquema definitivo de IncidentAnalysis?
57. ¿Cómo se versionarán análisis y evaluaciones?
58. ¿Se almacenarán respuestas completas de agentes y modelos o solo resultados estructurados?
59. ¿Qué política de retención y eliminación se aplicará?
60. ¿Cómo se vinculará cada evidencia con el modelo, identificador y campos de origen en Odoo?
61. ¿Cómo se gestionarán duplicados, reanudaciones y ejecuciones interrumpidas?

### 19.9. Evaluación

62. ¿Qué modelo LLM se utilizará como juez?
63. ¿Cuál será el prompt y formato de la rúbrica?
64. ¿Cómo se comprobará la consistencia del juez y se reducirá su variabilidad?
65. ¿Qué variables, restricciones y objetivos compondrán el modelo de optimización?
66. ¿Qué solver o biblioteca se utilizará?
67. ¿Qué propuestas serán formalizables y cuáles no evaluables?
68. ¿Cómo se construirá y mantendrá el ground truth?
69. ¿Se revisará manualmente una muestra de resultados y quién establecerá los criterios de aceptación?

### 19.10. Interfaz y supervisión humana

70. ¿Qué perfiles de usuario utilizarán Streamlit?
71. ¿La interfaz permitirá iniciar una investigación manualmente?
72. ¿Qué nivel de detalle se mostrará por defecto?
73. ¿Se registrará la decisión humana de aceptar, rechazar, modificar o aplazar?
74. ¿Se conservarán comentarios y justificaciones?
75. ¿La interfaz mostrará el estado en tiempo real o consultará resultados una vez finalizada la investigación?

### 19.11. Seguridad, observabilidad y resiliencia

76. ¿Cómo se almacenarán los secretos?
77. ¿Qué medidas concretas se implementarán frente a prompt injection y contenido no confiable de Odoo?
78. ¿Qué validaciones se aplicarán a respuestas de modelos y servicios externos?
79. ¿Qué backend recibirá las señales de OpenTelemetry?
80. ¿Qué atributos y eventos se registrarán y cuáles se excluirán?
81. ¿Cómo se propagará el identificador de correlación?
82. ¿Qué política de reintentos, backoff, timeout y cancelación se aplicará?
83. ¿Cómo se recuperará una investigación interrumpida?
84. ¿Qué métricas técnicas medirán latencia, errores y consumo, separadas de la evaluación funcional?

## 20. Criterios de cierre del análisis técnico

El análisis podrá considerarse suficientemente concretado para iniciar la implementación cuando:

- La arquitectura y los límites de cada componente estén definidos.
- El evento de inicio y el contrato del webhook estén especificados.
- Los modelos, campos y permisos de Odoo estén identificados.
- El catálogo MCP y sus contratos estén definidos.
- El estado del grafo y los contratos de salida estén especificados.
- Los criterios de routing, iteración y cierre estén establecidos.
- La integración con Jev tenga contratos validados.
- El esquema de IncidentAnalysis y la persistencia estén definidos.
- La rúbrica del juez y el modelo de optimización estén especificados.
- La estrategia de seguridad, errores y observabilidad esté concretada.
- Existan pruebas de aceptación técnicas y funcionales asociadas a los cinco niveles.

El cierre del análisis no implica que la implementación esté completada. Cada componente deberá pasar posteriormente por pruebas unitarias, de integración y end-to-end.

## 21. Documentación relacionada

- [[Análisis Funcional]]
- [[Análisis Técnico - Diagramas]]
- [[Decisiones arquitectónicas del sistema]]
- [[Diseño de orquestación, Jev, agentes y evaluación]]
- [[API JSON-2 de Odoo]]
- [[ORM de Odoo y PostgreSQL]]
- [[MCP como capa semántica y controlada]]
- [[Agentes especializados]]
- [[Persistencia de IncidentAnalysis]]
- [[Observabilidad del sistema agentic]]
- [[Escenarios de evaluación - cinco niveles de complejidad]]
- [[Roadmap de integración]]
