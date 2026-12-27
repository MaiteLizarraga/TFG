---
type: referencia
area: posibles-evoluciones
status: proposed
project: TFG Odoo Agentic AI
tags:
  - tfg/evoluciones-futuras
  - evaluacion/ground-truth
  - odoo/api/json-2
  - evaluacion/reglas-deterministas
  - arquitectura/orquestacion
---

# Posibles evoluciones a futuro

Este documento recoge posibles ampliaciones de la prueba de concepto que podrían abordarse en una fase posterior. Se trata de líneas de evolución, no de funcionalidades comprometidas para el alcance inicial del TFG.

## 1. Evaluador determinista independiente para la validación factual

### Objetivo

Incorporar un componente de evaluación independiente que permita comprobar automáticamente la exactitud factual de las investigaciones realizadas por los agentes. Su función sería contrastar los registros, cantidades, fechas y relaciones identificados por el sistema con una referencia construida a partir de los datos de Odoo.

Esta mejora complementaría la evaluación semántica mediante LLM-as-a-Judge y la evaluación operativa mediante optimización matemática. No pretende evaluar la calidad global de las conclusiones ni de las propuestas, sino verificar que se apoyan en una representación factual correcta de la incidencia.

### Funcionamiento propuesto

El componente consistiría en un script convencional desarrollado en Python, separado de los agentes y del orquestador. Consultaría Odoo mediante la API JSON-2, con permisos de solo lectura, y aplicaría reglas de negocio y cálculos previamente definidos para construir los resultados de referencia (*ground truth*).

El flujo sería el siguiente:

1. Consultar en Odoo los modelos y campos necesarios para el escenario, como pedidos de compra, líneas de pedido, existencias, movimientos de stock, órdenes de fabricación y pedidos de venta.
2. Aplicar criterios deterministas para identificar los registros relevantes y reconstruir las relaciones entre ellos.
3. Calcular los valores de referencia, como necesidades de materia prima, disponibilidad y déficit.
4. Recibir la salida estructurada generada por el sistema multiagente.
5. Comparar los resultados del agente con la referencia y registrar las discrepancias.

El evaluador utilizaría consultas y reglas independientes de las empleadas por los agentes. Aunque ambos componentes consultarían la misma instancia de Odoo, el evaluador no debería reutilizar las respuestas ni los resultados intermedios de la investigación, para evitar reproducir sus posibles errores.

### Comprobaciones posibles en el escenario del salmón

- **Pedidos de compra relevantes:** comprobar si se han identificado todos los pedidos que cumplen los criterios definidos para la incidencia y si se han evitado incluir pedidos que no son relevantes.
- **Déficit de materia prima:** recalcular las necesidades y la disponibilidad de salmón y comparar el déficit obtenido por el agente con el valor de referencia.
- **Órdenes de fabricación afectadas:** comprobar qué órdenes requieren salmón, cuáles siguen pendientes y cuáles no disponen de material suficiente.
- **Relaciones con pedidos de venta:** verificar que las órdenes de fabricación se han relacionado con los pedidos de venta correspondientes, a partir de las relaciones existentes en Odoo.
- **Cantidades y fechas:** contrastar cantidades, unidades de medida, fechas previstas de recepción, fechas de fabricación y compromisos de entrega.

Para comparar conjuntos de registros o relaciones podrían utilizarse métricas como precisión y recall. Para cantidades y fechas se aplicarían comparaciones directas, con tolerancias únicamente cuando estuvieran justificadas por conversiones de unidades o redondeos.

### Formato de salida necesario

Para que la comparación pueda realizarse sin recurrir a otro modelo de lenguaje, el sistema multiagente tendría que exponer los hechos identificados en un formato estructurado, además de las conclusiones y propuestas redactadas en lenguaje natural.

Ese bloque factual podría incluir:

- Identificadores de pedidos de compra.
- Productos y cantidades necesarias y disponibles.
- Déficit calculado y unidad de medida.
- Identificadores de órdenes de fabricación afectadas.
- Relaciones entre órdenes de fabricación y pedidos de venta.
- Fechas y estados relevantes.
- Referencias a los registros de Odoo utilizados como evidencia.

El evaluador podría leer esos campos y compararlos directamente con los valores de referencia mediante código convencional. No necesitaría interpretar la explicación en lenguaje natural ni utilizar un segundo LLM.

### Alcance y complejidad

Esta evolución requiere un desarrollo adicional que no se considera necesario para la POC inicial. Aunque las consultas a Odoo mediante JSON-2 y las comparaciones en Python son técnicamente abordables, habría que implementar y mantener:

- Consultas específicas para construir la referencia factual.
- Reglas de negocio que definan qué registros y relaciones se consideran relevantes.
- Cálculos independientes para cantidades, disponibilidad y déficit.
- Un formato estructurado y estable para la salida factual de los agentes.
- Mecanismos de comparación y generación de métricas.
- Pruebas que permitan verificar que el propio evaluador no contiene errores.

Además, la construcción del *ground truth* exige definir previamente criterios operativos precisos. Por ejemplo, el concepto de cantidad disponible debe especificar cómo se tratan las reservas, las recepciones previstas, los lotes caducados y el horizonte temporal considerado. Las reglas deterministas solo pueden evaluar aquello que se haya definido de forma explícita.

Por estos motivos, se plantea como una posible mejora futura y no como parte del alcance de implementación de la POC.

### Relación con la evaluación propuesta

Este componente cubriría una dimensión distinta de las otras dos vías documentadas en [[Evaluación]]:

- **Validación factual determinista:** comprueba si los datos, cálculos y relaciones identificados son correctos.
- **LLM-as-a-Judge:** valora la relevancia, completitud, coherencia, calidad de las conclusiones y fundamentación de las propuestas.
- **Optimización matemática:** contrasta la viabilidad y el rendimiento operativo de las propuestas que puedan formalizarse.

La validación factual ayudaría a detectar respuestas semánticamente convincentes que, sin embargo, contienen omisiones, relaciones incorrectas o cálculos erróneos. De este modo, podría reforzar la fiabilidad de la evaluación semántica sin sustituirla.

## 2. Evaluación individual de las respuestas de los agentes

### Objetivo

Ampliar la evaluación semántica para analizar las respuestas de cada agente especializado de forma independiente, además de la evaluación del resultado consolidado del orquestador mediante `IncidentAnalysis`.

Esta ampliación permitiría identificar con mayor precisión en qué fase de la investigación se producen errores, omisiones o problemas de fundamentación. Por ejemplo, ayudaría a distinguir si una conclusión incorrecta se origina en la recuperación de información de PurchaseAgent, en la interpretación de InventoryAgent o en la consolidación realizada por el orquestador.

### Funcionamiento propuesto

El evaluador recibiría las salidas individuales de los agentes —junto con las tareas que se les asignaron, las evidencias recuperadas y las referencias correspondientes— y aplicaría criterios adaptados a las responsabilidades de cada uno.

La evaluación podría analizar:

- Si cada agente responde a la tarea que le ha asignado el orquestador.
- Si las evidencias recuperadas son pertinentes para su ámbito funcional.
- Si interpreta correctamente los datos y relaciones de Odoo que ha consultado.
- Si sus conclusiones están respaldadas por las evidencias disponibles.
- Si comunica adecuadamente las limitaciones o la información que no ha podido obtener.

Los resultados permitirían comparar la calidad de las respuestas intermedias con la valoración del `IncidentAnalysis` final y localizar mejor el origen de posibles errores.

### Alcance y complejidad

Esta ampliación requeriría conservar y estructurar las respuestas intermedias de cada agente, definir criterios de evaluación específicos para sus funciones y realizar evaluaciones adicionales durante cada ejecución. También aumentaría el coste de inferencia y la complejidad de interpretar los resultados.

Por estos motivos, queda fuera del alcance inicial de la POC. La primera versión evaluará únicamente el resultado consolidado por el orquestador, tal como se describe en [[Detalle del LLM-as-a-Judge]]. La evaluación individual de agentes se plantea como una posible evolución posterior.

## 3. Evolución hacia un loop agéntico como alternativa al orquestador basado en LangGraph

### Objetivo

Estudiar una arquitectura alternativa en la que la coordinación de la investigación no dependa de un grafo de ejecución definido explícitamente con LangGraph, sino de un **loop agéntico**. En este enfoque, un agente coordinador utilizaría un LLM para decidir de forma iterativa qué hacer a continuación, qué información necesita, qué agente especializado debe intervenir y cuándo considera que la investigación ha finalizado.

Esta alternativa supondría sustituir la lógica de routing y control explícita del orquestador actual por un proceso de planificación y decisión más dinámico, guiado por el LLM. No implicaría necesariamente eliminar los cuatro agentes especializados ni modificar la capa MCP de acceso a Odoo.

### Funcionamiento propuesto

El loop agéntico recibiría el evento y el contexto inicial de la incidencia. A partir de ahí, el LLM del coordinador analizaría el estado disponible y seleccionaría la siguiente acción. Esta podría consistir en consultar información, invocar uno de los agentes especializados, solicitar una investigación adicional, contrastar resultados o finalizar el análisis.

El proceso se repetiría hasta alcanzar una condición de finalización o alguno de los límites establecidos:

1. Recibir el evento y construir el contexto inicial de la incidencia.
2. Analizar la información disponible y determinar qué necesita investigar.
3. Seleccionar una acción o delegar una tarea en uno de los agentes especializados.
4. Recibir el resultado de la acción y actualizar el estado de la investigación.
5. Comprobar si la información es suficiente o si quedan cuestiones pendientes.
6. Si es necesario, planificar y ejecutar otra acción; en caso contrario, consolidar el resultado en `IncidentAnalysis`.
7. Activar los evaluadores externos y presentar los resultados para su revisión humana.

El coordinador podría invocar a los mismos PurchaseAgent, InventoryAgent, ManufacturingAgent y SalesAgent. Estos continuarían investigando sus respectivos dominios y utilizando herramientas MCP para consultar Odoo. La diferencia estaría en quién decide qué agente interviene y qué tarea debe realizar a continuación: en lugar de aplicar reglas y transiciones predefinidas, esa decisión se tomaría dinámicamente mediante el LLM coordinador.

### Diferencias respecto al diseño actual

| Aspecto | Orquestador con LangGraph | Loop agéntico |
|---|---|---|
| Coordinación | Grafo de ejecución con nodos y transiciones definidos explícitamente. | Ciclo iterativo en el que el LLM selecciona la siguiente acción. |
| Routing | Reglas y funciones de decisión, con posibilidad de incorporar decisiones LLM puntuales. | Decisión dinámica del LLM a partir del estado y los resultados obtenidos. |
| Planificación | Plan de investigación y condiciones de routing definidos por la lógica del sistema. | El LLM puede revisar y adaptar el plan durante la ejecución. |
| Iteraciones | Ciclos previstos en el grafo y sujetos a condiciones de parada. | El loop decide si necesita continuar, dentro de los límites configurados. |
| Control | Mayor control explícito sobre las transiciones y el recorrido posible. | Mayor flexibilidad, pero más dependencia del comportamiento del modelo. |
| Trazabilidad | Es posible identificar las transiciones y los nodos ejecutados. | Es necesario registrar las decisiones del LLM, las acciones y sus justificaciones. |

La distinción se refiere al modelo de coordinación, no a que LangGraph y los loops agénticos sean técnicamente incompatibles. LangGraph también permite implementar ciclos con decisiones tomadas por un LLM. Por tanto, un loop agéntico podría construirse sobre LangGraph; para sustituir realmente el diseño actual habría que prescindir de su grafo explícito como mecanismo principal de coordinación y utilizar otro runtime o una implementación propia del ciclo.

### Ventajas potenciales

- **Mayor adaptabilidad:** el coordinador podría modificar el plan de investigación a medida que aparecen nuevos hallazgos, sin tener que definir previamente todas las rutas posibles.
- **Routing más flexible:** podría seleccionar agentes y formular tareas en función del contexto concreto de cada incidencia, incluyendo combinaciones no previstas inicialmente.
- **Menor necesidad de enumerar transiciones:** parte de la lógica de decisión podría expresarse mediante instrucciones y herramientas disponibles para el agente coordinador.
- **Investigación más dinámica:** el coordinador podría profundizar en una línea de investigación cuando detecte indicios relevantes y cambiar de estrategia cuando los resultados no sean concluyentes.

### Riesgos y limitaciones

Esta flexibilidad también introduce riesgos que habría que controlar:

- **Menor previsibilidad:** el mismo contexto podría dar lugar a secuencias de acciones diferentes entre ejecuciones.
- **Decisiones de routing incorrectas:** el LLM podría seleccionar un agente inadecuado, omitir un área funcional relevante o asignar una tarea demasiado amplia.
- **Ciclos innecesarios:** podría repetir consultas o investigaciones sin obtener información nueva, o no identificar correctamente cuándo debe detenerse.
- **Mayor coste y latencia:** cada decisión del coordinador puede requerir una inferencia adicional, además de las llamadas a los agentes especializados.
- **Control más complejo:** los límites de iteraciones, llamadas, tiempo y coste tendrían que aplicarse externamente, sin depender únicamente de que el LLM decida finalizar.
- **Evaluación más difícil:** habría que distinguir los errores de investigación de los errores de planificación y coordinación, y analizar si las decisiones tomadas por el coordinador eran adecuadas.

El loop necesitaría mantener un estado estructurado y persistente, registrar las acciones y evidencias, y disponer de condiciones de parada verificables. También debería evitar que el coordinador trate las respuestas de los agentes como hechos confirmados cuando no estén respaldadas por evidencias.

### Condiciones para valorar su adopción

Antes de sustituir el modelo de coordinación actual, sería necesario implementar un prototipo y compararlo con la arquitectura basada en LangGraph utilizando los mismos escenarios y datos de prueba. La comparación debería considerar, al menos:

- Calidad y completitud del análisis final.
- Capacidad para seleccionar los agentes adecuados.
- Omisiones y redundancias en las investigaciones.
- Número de iteraciones y llamadas a modelos y herramientas.
- Tiempo y coste por incidencia.
- Reproducibilidad de las ejecuciones.
- Trazabilidad y facilidad para identificar el origen de los errores.

La evaluación debería mantener separados el resultado de la investigación, la calidad de las decisiones de coordinación y el coste de ejecución. Así se podría determinar si la flexibilidad adicional del loop agéntico aporta una mejora real o si introduce una complejidad que no compensa sus beneficios.

### Alcance y relación con la arquitectura inicial

Esta evolución no supone que el diseño actual con LangGraph sea inadecuado ni que deba sustituirse antes de completar la POC. La coordinación explícita permite controlar mejor el routing, las condiciones de parada y los ciclos de investigación, y facilita analizar de forma separada el comportamiento de los agentes y del orquestador.

El loop agéntico se plantea como una alternativa que podría estudiarse cuando la POC permita disponer de escenarios de evaluación y resultados suficientes para comparar ambos enfoques. La decisión dependería de que la adaptabilidad y autonomía adicionales mejorasen de forma demostrable la investigación sin comprometer la trazabilidad, el control de ejecución y la supervisión humana.

En cualquier caso, se mantendrían las restricciones arquitectónicas del proyecto: acceso a Odoo mediante API JSON-2 y MCP, herramientas de solo lectura en el alcance previsto, evaluación externa de los resultados y supervisión humana antes de cualquier decisión con impacto operativo.


## 4. Gestión de ejecuciones concurrentes mediante una cola de trabajos

### Objetivo

Incorporar una capa de gestión asíncrona de trabajos entre la recepción de los eventos de Odoo y el inicio de las investigaciones con LangGraph. Esta ampliación permitiría absorber picos de triggers simultáneos, distribuir las investigaciones entre varios workers y controlar la carga de ejecución sin tener que procesar todos los incidentes inmediatamente ni de forma secuencial.

La cola no formaría parte de la POC inicial. Se plantea como una evolución para un escenario en el que el sistema deba atender un volumen mayor de incidentes y mantener un comportamiento estable ante llegadas concurrentes.

### Funcionamiento propuesto

Cuando Odoo genere un trigger, el webhook registraría el evento como un trabajo pendiente en la cola. Uno de los workers disponibles lo recogería e iniciaría una ejecución independiente de LangGraph para ese incidente.

El flujo sería el siguiente:

1. Recibir el trigger de Odoo y validar el evento.
2. Registrar el trabajo en una cola persistente, conservando el identificador del incidente y el contexto necesario para iniciar la investigación.
3. Distribuir los trabajos pendientes entre los workers disponibles, aplicando límites de concurrencia.
4. Iniciar una ejecución independiente de LangGraph por cada incidente, con su propio estado y ciclo de investigación.
5. Gestionar los resultados, errores y reintentos, registrando el estado de cada trabajo.

La cola permitiría desacoplar la recepción de eventos de su procesamiento. Así, el webhook podría aceptar y registrar nuevos triggers sin tener que esperar a que finalicen las investigaciones anteriores.

### Concurrencia y comunicación MCP

Cada ejecución de LangGraph mantendría su propio estado de investigación. Los agentes seguirían utilizando las herramientas que LangGraph les proporciona y las invocaciones continuarían pasando por el cliente MCP de LangGraph y el servidor MCP mediante Streamable HTTP.

La incorporación de una cola no implica crear una conexión MCP independiente por agente ni obliga a procesar las investigaciones de forma secuencial. El servidor MCP tendría que atender las invocaciones concurrentes procedentes de las distintas ejecuciones, respetando los límites de capacidad y las políticas de acceso establecidos.

Por tanto, habría que dimensionar y controlar la concurrencia en las distintas capas: número de investigaciones ejecutadas por los workers, invocaciones simultáneas al servidor MCP y carga de consultas sobre Odoo mediante JSON-2.

### Controles necesarios

Para que esta arquitectura fuese robusta, habría que contemplar:

- **Límites de concurrencia:** establecer cuántas investigaciones pueden ejecutarse simultáneamente y cuántas peticiones pueden atender MCP y Odoo.
- **Deduplicación de eventos:** evitar que un mismo incidente origine investigaciones duplicadas cuando Odoo o el mecanismo de webhook reenvíen un trigger.
- **Reintentos y gestión de errores:** definir qué fallos permiten reintentar un trabajo, con qué política y cuándo debe pasar a un estado de error definitivo.
- **Persistencia y recuperación:** conservar los trabajos pendientes y sus estados para poder recuperarlos ante una caída de los workers o del servicio.
- **Priorización:** permitir, si el caso de uso lo requiere, ordenar los incidentes según criterios de urgencia o impacto.
- **Trazabilidad:** relacionar el identificador del trabajo en la cola con la ejecución de LangGraph, las invocaciones MCP y el resultado de la investigación.

### Impacto en latencia y escalabilidad

La cola no elimina la latencia. Introduce un posible tiempo de espera mientras el trabajo permanece pendiente, pero permite absorber picos de entrada y evitar que un exceso de triggers sature directamente LangGraph, el servidor MCP u Odoo.

Cuando la capacidad disponible sea suficiente, los workers podrán recoger y procesar varios trabajos en paralelo. Si la demanda supera esa capacidad, los trabajos permanecerán pendientes hasta que haya recursos disponibles. El número de workers y los límites de concurrencia deberán ajustarse en función de la carga observada y de la capacidad de los servicios posteriores.

Esta separación también permitiría aumentar el número de workers sin modificar la lógica de investigación de los agentes, siempre que se mantengan las garantías necesarias sobre el estado y la ejecución de cada incidente.

### Alcance y relación con la arquitectura inicial

La POC mantendrá el flujo de activación actual, sin incorporar una cola de trabajos ni una infraestructura de workers distribuida. La gestión de múltiples ejecuciones concurrentes mediante una cola se considera una mejora posterior, que tendría sentido valorar si el volumen de triggers, los picos de carga o los requisitos de disponibilidad justificasen esa complejidad adicional.


## 5. Ampliación de la interacción humana y gestión de usuarios

### Objetivo

Ampliar la interfaz de revisión para permitir una interacción más completa entre la persona usuaria y el sistema, incorporando el registro de decisiones sobre las propuestas, la recogida de comentarios y la gestión de usuarios y permisos.

### Funcionalidades posibles

Esta evolución podría incorporar:

- **Registro de decisiones:** permitir que la persona usuaria marque cada propuesta como aceptada, rechazada, modificada o pendiente.
- **Justificación y comentarios:** recoger observaciones que expliquen la decisión adoptada, los cambios introducidos o la información adicional que considere relevante.
- **Retroalimentación al sistema:** poner las decisiones y comentarios a disposición del orquestador como contexto para futuras investigaciones, si se define un mecanismo controlado para ello. Esta retroalimentación no implicaría ejecutar automáticamente las propuestas.
- **Autenticación e inicio de sesión:** identificar a las personas que acceden a la interfaz.
- **Perfiles y permisos:** establecer distintos niveles de acceso para consultar investigaciones y, cuando corresponda, registrar decisiones o comentarios.

### Alcance y relación con la POC

Estas funcionalidades no forman parte del alcance actual. La interfaz de la POC se limita a presentar la información recuperada, las recomendaciones del orquestador y los resultados de las evaluaciones para su revisión. No registra la decisión humana ni establece un canal de comunicación o retroalimentación con el orquestador. Tampoco incorpora autenticación, perfiles ni permisos diferenciados.

La ampliación se podría valorar en una fase posterior, en función de las necesidades de uso y de los requisitos de trazabilidad y control. En particular, el registro de decisiones permitiría conservar el resultado de la revisión humana, mientras que los comentarios y la retroalimentación requerirían definir cómo se incorporan al contexto de las investigaciones sin confundirlos con evidencias procedentes de Odoo ni con decisiones operativas ejecutadas.

## Enlaces relacionados

- [[Evaluación]]
- [[z_MOC - Trazabilidad y Evaluación]]
- [[Estrategia de datos de prueba]]
- [[Diseño de orquestación, Jev, agentes y evaluación]]
- [[Funcionamiento del orquestador con LangGraph]]
