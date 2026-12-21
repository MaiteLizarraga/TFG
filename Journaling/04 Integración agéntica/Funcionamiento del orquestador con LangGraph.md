---
type: diseño
area: integracion
status: proposed
project: TFG Odoo Agentic AI
tags:
  - arquitectura/orquestacion
  - arquitectura/langgraph
  - arquitectura/multiagente
  - integracion/mcp
---

# Funcionamiento del orquestador con LangGraph

## 1. Objetivo y principio de diseño

El orquestador coordina la investigación de una incidencia de Supply Chain. Recibe el evento inicial, determina qué agentes deben intervenir, distribuye el trabajo, controla las iteraciones, consolida los resultados y activa las evaluaciones posteriores.

La implementación se realizará mediante **LangGraph**, un framework para definir y ejecutar flujos de trabajo con estado (*stateful workflows*) como grafos. LangGraph no es, por sí mismo, un agente ni un modelo de lenguaje. Proporciona la estructura de ejecución: estado compartido, nodos, transiciones, ramificaciones, ciclos, persistencia/checkpointing y mecanismos de interrupción.

Por tanto, el orquestador no tiene que ser otro agente LLM. En el diseño inicial será principalmente un componente de coordinación implementado como un grafo de LangGraph. La lógica de routing y control del proceso será explícita y, siempre que sea posible, determinista. Los LLM se utilizarán en los agentes especializados para interpretar información y elaborar resultados.

## 2. Componentes y responsabilidades

| Componente | Responsabilidad |
|---|---|
| LangGraph | Ejecutar el grafo, gestionar el estado, aplicar transiciones y controlar ciclos y concurrencia. |
| Orchestrator | Implementar la lógica de coordinación, routing, consolidación y control de la investigación. |
| Jev Choice | Proporcionar una clasificación preliminar de la incidencia en uno de los cinco niveles. |
| Agentes especializados | Investigar Compras, Inventario, Fabricación y Ventas mediante LLM y herramientas MCP. |
| Jev Score | Estimar probabilidades sobre consecuencias concretas a partir de preguntas preparadas por el orquestador. |
| LLM-as-a-Judge | Evaluar posteriormente la calidad semántica del resultado consolidado. |
| Optimizador | Evaluar la viabilidad y las consecuencias operativas de las propuestas formalizables matemáticamente. |

El orquestador no realiza por sí mismo las investigaciones funcionales de los agentes. Tampoco sustituye a los evaluadores ni decide automáticamente la aceptación de las propuestas.

## 3. LangGraph: grafo de ejecución

En LangGraph, el flujo se representa mediante un grafo compuesto por:

- **State:** estructura compartida que contiene el contexto y los resultados de la investigación.
- **Nodes:** funciones que ejecutan una operación concreta. Pueden contener lógica Python, invocar servicios externos o llamar a un agente LLM.
- **Edges:** transiciones que determinan qué nodo se ejecuta a continuación.
- **Conditional edges:** transiciones seleccionadas según el estado o el resultado de una función de routing.
- **Reducers:** reglas que permiten actualizar o combinar valores del estado, especialmente cuando varias ramas se ejecutan en paralelo.

Un nodo no tiene por qué ser un agente. Por ejemplo, inicializar el estado, comprobar si faltan evidencias, preparar preguntas para Jev Score o consolidar resultados son operaciones que pueden implementarse mediante funciones convencionales.

El grafo principal coordinará los agentes especializados. Cada agente podrá encapsular internamente su propia secuencia de razonamiento y uso de herramientas, pero esa implementación interna no cambia el papel del orquestador.

## 4. Estado compartido de la incidencia

El estado es el contexto estructurado que circula por los nodos del grafo. No debe confundirse con el historial completo de razonamiento del modelo ni con la persistencia definitiva de `IncidentAnalysis`.

Como diseño inicial, el estado podrá contener los siguientes bloques:

| Bloque | Contenido |
|---|---|
| Identificación | `incident_id`, identificador de correlación y datos del evento de origen. |
| Clasificación | Resultado de Jev Choice, nivel asignado y justificación disponible. |
| Plan de investigación | Agentes seleccionados, tareas asignadas y objetivos de cada tarea. |
| Resultados por agente | Hallazgos, evidencias, hipótesis, consultas realizadas, incertidumbres y errores. |
| Control | Iteración actual, agentes pendientes, información que falta y condición de finalización. |
| Evaluación probabilística | Preguntas enviadas a Jev Score y estimaciones recibidas. |
| Resultado consolidado | Datos preparados para construir `IncidentAnalysis`. |
| Estado de ejecución | Estado del flujo, marcas temporales y referencias de trazabilidad. |

Los resultados de cada agente se conservarán de forma estructurada y atribuida a su origen. Cuando existan ramas paralelas, las actualizaciones del estado deberán combinarse mediante reducers adecuados para evitar que un resultado sobrescriba el de otro agente.

El estado operativo de LangGraph y el objeto de negocio `IncidentAnalysis` tienen finalidades distintas. La estrategia de persistencia de este último se documenta en [[Persistencia de IncidentAnalysis]].

## 5. Flujo completo de ejecución

### 5.1. Recepción del evento e inicialización

1. Odoo detecta el evento relevante mediante una Automation Rule.
2. La regla activa un webhook que invoca el servicio de integración.
3. El servicio valida la petición y entrega al grafo el identificador de la incidencia y el contexto mínimo necesario.
4. El nodo de inicialización crea el estado de ejecución, genera o propaga un identificador de correlación y registra los datos de origen.

El webhook no debe entregar indiscriminadamente todos los datos del ERP. Los agentes recuperarán la información necesaria mediante las herramientas MCP autorizadas.

### 5.2. Clasificación preliminar con Jev Choice

El orquestador invoca Jev Choice para obtener una clasificación inicial de la incidencia en uno de los cinco niveles de complejidad definidos en [[Escenarios de evaluación - cinco niveles de complejidad]].

La clasificación se incorpora al estado y sirve como contexto para planificar la investigación. No determina por sí sola la gravedad operativa ni sustituye los hallazgos que se obtengan posteriormente.

Choice es un servicio externo invocado por un nodo del grafo; no es un nodo de coordinación ni un agente especializado.

### 5.3. Planificación y routing

A partir del evento, la clasificación preliminar y las reglas de coordinación, el orquestador determina qué agentes deben intervenir y qué información necesita obtener cada uno.

El routing se implementará mediante lógica explícita y funciones de decisión asociadas a las transiciones condicionales de LangGraph. No es necesario pedir a un LLM que decida cada transición.

La selección puede incluir uno o varios agentes. Por ejemplo, una incidencia localizada en un pedido de compra puede requerir inicialmente PurchaseAgent e InventoryAgent; si aparecen indicios de impacto productivo o comercial, el flujo puede incorporar ManufacturingAgent o SalesAgent.

La selección concreta dependerá de las reglas acordadas y de la información disponible. Los cinco niveles sirven como guía de complejidad, pero no deben convertirse en una correspondencia rígida que impida investigar hallazgos inesperados.

### 5.4. Ejecución de los agentes especializados

El grafo invoca los agentes seleccionados y les asigna tareas delimitadas. Los cuatro agentes previstos son:

- **PurchaseAgent:** pedidos de compra, proveedores, líneas, cantidades y fechas de entrega.
- **InventoryAgent:** existencias, reservas, movimientos y disponibilidad de materiales.
- **ManufacturingAgent:** órdenes de fabricación, listas de materiales y necesidades de componentes.
- **SalesAgent:** pedidos de venta, cantidades pendientes, fechas comprometidas y clientes afectados.

Cada agente utiliza un LLM para interpretar la información de su dominio y puede invocar herramientas MCP de lectura para recuperar datos de Odoo.

Los agentes no se comunican directamente entre sí. Devuelven sus resultados al orquestador, que conserva la responsabilidad de coordinar la investigación y relacionar los hallazgos de distintas áreas.

Cuando las tareas sean independientes, LangGraph podrá ejecutar varios agentes en paralelo mediante ramificaciones del grafo. Posteriormente, un nodo de sincronización esperará a que terminen las ramas seleccionadas y combinará sus resultados. Cuando exista una dependencia entre tareas, el orquestador podrá ejecutarlas secuencialmente.

### 5.5. Acceso a Odoo mediante MCP

Los agentes no acceden directamente a PostgreSQL ni construyen consultas SQL. El acceso se realiza mediante herramientas MCP semánticas:

```text
Agente especializado (LLM)
        ↓
Herramienta MCP
        ↓
OdooAPIClient
        ↓
API externa JSON-2
        ↓
ORM de Odoo
        ↓
PostgreSQL
```

MCP expone operaciones de negocio controladas. `OdooAPIClient` encapsula la comunicación con la API JSON-2, mientras que Odoo mantiene la responsabilidad sobre el ORM, los permisos, las reglas de acceso y la lógica de negocio.

Las herramientas disponibles en el alcance inicial serán de solo lectura. Los agentes recibirán únicamente las capacidades y el contexto necesarios para sus tareas.

### 5.6. Recepción y consolidación de resultados parciales

Cuando terminan las tareas asignadas, el orquestador recoge los resultados y actualiza el estado compartido.

Cada resultado debe permitir identificar, al menos:

- Qué información se ha consultado.
- Qué registros y relaciones se han identificado.
- Qué evidencias respaldan cada hallazgo.
- Qué hipótesis o conclusiones propone el agente.
- Qué información no se ha podido obtener.
- Qué incertidumbres o errores persisten.

El orquestador relaciona los resultados de las distintas áreas y detecta dependencias, contradicciones, duplicidades o lagunas de información. No debe convertir una hipótesis de un agente en un hecho confirmado sin evidencias suficientes.

### 5.7. Decisión de continuar o finalizar la investigación

Después de consolidar los resultados parciales, el orquestador comprueba si la información es suficiente para responder a los objetivos de la investigación.

Si faltan datos o existen relaciones que todavía no se han investigado, puede:

1. Identificar qué información adicional necesita.
2. Seleccionar el agente adecuado.
3. Formular una nueva tarea delimitada.
4. Volver a invocar el agente.
5. Incorporar el resultado y reevaluar la suficiencia de la información.

Este comportamiento se representa mediante un ciclo en el grafo. Para evitar investigaciones indefinidas, deberán definirse límites de iteraciones, presupuestos de llamadas y condiciones de parada. Si se alcanza un límite sin resolver las incertidumbres, el resultado debe indicarlo explícitamente.

La decisión de continuar puede basarse en reglas deterministas sobre campos obligatorios, evidencias pendientes y resultados incompletos. No requiere necesariamente una llamada adicional a un LLM.

### 5.8. Estimaciones probabilísticas con Jev Score

Cuando la investigación dispone de información suficiente, el orquestador prepara preguntas concretas para Jev Score sobre las posibles consecuencias de la incidencia.

Por ejemplo:

- Probabilidad de que un pedido de compra no pueda recibirse a tiempo.
- Probabilidad de que la falta de un componente interrumpa una orden de fabricación.
- Probabilidad de que un pedido de venta incumpla su fecha comprometida.
- Probabilidad de que las existencias disponibles sean insuficientes para cubrir las necesidades previstas.

Las preguntas se construyen a partir de los registros y evidencias recuperados. Las estimaciones se incorporan al estado como información probabilística, no como hechos ni decisiones de ejecución.

La integración y el formato de salida de Jev Score deberán validarse con la documentación y la implementación reales del servicio.

### 5.9. Consolidación en IncidentAnalysis

Una vez finalizada la investigación y recibidas las estimaciones de Score, el orquestador construye el resultado consolidado `IncidentAnalysis`.

Este objeto recoge de forma estructurada el diagnóstico, las evidencias, las hipótesis, las incertidumbres y las propuestas. Debe conservar la trazabilidad hacia los resultados de los agentes y las fuentes consultadas.

El resultado del orquestador se mantiene separado de las evaluaciones externas que se ejecutan a continuación.

### 5.10. Evaluación posterior

Después de consolidar `IncidentAnalysis`, el flujo invoca dos componentes independientes:

- **LLM-as-a-Judge:** evalúa la relevancia, completitud semántica, coherencia, conclusiones y fundamentación del análisis y las propuestas.
- **Optimizador matemático:** contrasta la viabilidad y las consecuencias operativas de las propuestas que puedan formalizarse con las restricciones y objetivos del escenario.

Estos componentes no realizan la investigación original, no modifican automáticamente `IncidentAnalysis` y no sustituyen al orquestador.

### 5.11. Presentación y supervisión humana

Streamlit presenta separadamente:

1. El análisis y las recomendaciones originales de `IncidentAnalysis`.
2. El veredicto y las justificaciones del LLM-as-a-Judge.
3. El resultado del modelado de optimización.

La persona puede consultar las evidencias, incertidumbres y resultados detallados. La decisión final sobre aceptar, rechazar o modificar las propuestas permanece bajo supervisión humana. En el alcance inicial, no se ejecutan modificaciones en Odoo.

## 6. Grafo lógico propuesto

El siguiente esquema representa el flujo principal. Las ramas paralelas son conceptuales; el grafo definitivo y sus mecanismos de concurrencia se concretarán durante la implementación.

```mermaid
flowchart TD
    A[Evento en Odoo] --> B[Webhook / inicialización]
    B --> C[Jev Choice]
    C --> D[Planificación y routing]
    D --> E{Agentes necesarios}
    E --> P[PurchaseAgent]
    E --> I[InventoryAgent]
    E --> M[ManufacturingAgent]
    E --> S[SalesAgent]
    P --> T[Herramientas MCP / OdooAPIClient]
    I --> T
    M --> T
    S --> T
    T --> O[Odoo JSON-2 / ORM]
    O --> R[Resultados de agentes]
    R --> V[Consolidación y comprobación]
    V --> W{¿Falta información?}
    W -- Sí --> D
    W -- No --> J[Jev Score]
    J --> N[IncidentAnalysis]
    N --> Q[Evaluaciones externas]
    Q --> L[LLM-as-a-Judge]
    Q --> X[Optimizador]
    L --> U[Streamlit / revisión humana]
    X --> U
```

OpenTelemetry instrumentará transversalmente el flujo para recopilar trazas, métricas y logs, sin formar parte de la lógica de routing ni del estado funcional de la incidencia.

## 7. Gestión de errores y condiciones de ejecución

El diseño deberá contemplar, como mínimo:

- **Errores de herramientas o API:** registrar el error, identificar la consulta afectada y decidir si procede reintentar o continuar con información parcial.
- **Agente sin respuesta válida:** marcar la tarea como fallida o incompleta y evitar tratar su resultado como evidencia.
- **Resultado parcial:** permitir que el orquestador continúe cuando sea seguro, dejando constancia de las limitaciones.
- **Límites de ejecución:** establecer presupuestos de iteraciones, llamadas a modelos, tiempo y consultas.
- **Idempotencia:** evitar que la repetición de un webhook o la recuperación de una ejecución provoque investigaciones duplicadas o resultados inconsistentes.
- **Trazabilidad:** propagar el identificador de incidencia y de ejecución a través del orquestador, agentes, MCP y llamadas a servicios externos.

Los reintentos, los límites y la estrategia de recuperación deberán concretarse en la implementación. No se presupone que cualquier error deba provocar la repetición automática de todo el grafo.

## 8. Persistencia, checkpoints y recuperación

LangGraph permite utilizar mecanismos de checkpointing para guardar el estado de ejecución y recuperar o reanudar un flujo. Esta capacidad puede ser útil para investigaciones largas, errores recuperables y puntos de interrupción.

Debe distinguirse entre:

- **Estado de ejecución de LangGraph:** datos necesarios para continuar el grafo y gestionar sus nodos y transiciones.
- **IncidentAnalysis:** resultado de negocio consolidado y persistente de la investigación.
- **Trazas de OpenTelemetry:** información técnica sobre la ejecución y el comportamiento del sistema.

Son elementos relacionados, pero no intercambiables. El backend de checkpoints, la política de retención y la persistencia definitiva de `IncidentAnalysis` quedan pendientes de decisión.

## 9. Qué utiliza LLM y qué no

| Operación | ¿Necesita LLM? | Motivo |
|---|---|---|
| Inicializar el estado | No | Operación estructural y determinista. |
| Clasificación Jev Choice | Servicio externo | Se utiliza la capacidad de clasificación de Jev. |
| Routing de agentes | No necesariamente | Puede resolverse mediante reglas y condiciones explícitas. |
| Investigar cada área funcional | Sí | Interpretar información, relacionar registros y elaborar hallazgos. |
| Consultar herramientas MCP | No necesariamente | Las llamadas a herramientas siguen contratos estructurados. |
| Consolidar resultados | No necesariamente | Puede combinar resultados estructurados mediante lógica convencional; la síntesis semántica podrá requerir LLM si se decide así. |
| Comprobar si falta información | No necesariamente | Puede basarse en criterios y condiciones explícitas. |
| Preparar preguntas para Jev Score | No necesariamente | Pueden construirse mediante plantillas y datos estructurados. |
| Estimar probabilidades con Score | Servicio externo | Se utiliza Jev Score. |
| Construir IncidentAnalysis | No necesariamente | La estructura puede generarse mediante validación y transformación de datos. |
| Evaluar la calidad semántica | Sí | Corresponde al LLM-as-a-Judge. |
| Evaluar restricciones operativas | No | Corresponde al optimizador matemático. |

La utilización de un LLM en tareas de planificación, routing o síntesis podrá estudiarse posteriormente, pero no es un requisito para que LangGraph coordine correctamente el sistema.

## 10. Decisiones pendientes de implementación

1. Definir el esquema definitivo del estado y los reducers necesarios.
2. Concretar los nodos, transiciones y condiciones de routing del grafo.
3. Definir qué agentes se pueden ejecutar en paralelo y qué dependencias requieren ejecución secuencial.
4. Establecer los criterios de suficiencia de información y los límites de iteración.
5. Definir los contratos de entrada y salida de los agentes y de las herramientas MCP.
6. Validar las integraciones reales con Jev Choice y Jev Score.
7. Decidir el mecanismo de checkpointing y la persistencia del estado de ejecución.
8. Concretar el tratamiento de errores, reintentos, idempotencia y límites de coste y latencia.
9. Definir la propagación del identificador de correlación y la instrumentación OpenTelemetry.

## Documentación relacionada

- [[Diseño de orquestación, Jev, agentes y evaluación]]
- [[Decisiones arquitectónicas del sistema]]
- [[Agentes especializados]]
- [[MCP como capa semántica y controlada]]
- [[Persistencia de IncidentAnalysis]]
- [[Observabilidad del sistema agentic]]
- [[Human-in-the-loop y rol del FDE]]
- [[Escenarios de evaluación - cinco niveles de complejidad]]
- [[Roadmap de integración]]
