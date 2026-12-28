---
type: analisis-funcional
area: proyecto
status: draft
project: TFG Odoo Agentic AI
tags:
  - proyecto/analisis-funcional
  - supply-chain/incidencias
  - arquitectura/multiagente
  - odoo/procesos
---

# Análisis funcional del sistema

## 1. Propósito del documento

Este documento recoge el análisis funcional de la prueba de concepto (POC) de un sistema de inteligencia artificial agéntica destinado a investigar incidencias complejas de la cadena de suministro (*Supply Chain*), relacionar información de distintas áreas empresariales y generar propuestas de resolución fundamentadas y trazables.

El análisis describe **qué debe hacer el sistema, qué información necesita, qué resultados debe producir y qué límites debe respetar**. No pretende cerrar todavía la arquitectura técnica, los contratos de software, los modelos de datos ni los mecanismos concretos de implementación. Esos aspectos se desarrollarán en el análisis técnico a partir de los requisitos funcionales aquí definidos.

==🔴El documento consolida las decisiones disponibles en la propuesta del TFG y en la documentación del proyecto. Cuando existe una decisión pendiente, una ambigüedad o una contradicción entre documentos, se señala expresamente mediante una pregunta abierta, en lugar de darla por resuelta.==

## 2. Contexto y necesidad

La cadena de suministro comprende procesos empresariales relacionados entre sí, entre ellos compras, aprovisionamiento, inventario, fabricación, distribución y ventas. La información necesaria para investigar una incidencia puede encontrarse repartida entre distintas áreas y registros del ERP.

Los ERP permiten gestionar estas áreas y mantener la información operativa, pero la investigación de incidencias transversales puede requerir relacionar datos de distintos procesos, reconstruir dependencias y valorar consecuencias que no se resuelven mediante una única consulta o un flujo transaccional predefinido.

La POC pretende comprobar si un sistema multiagente puede apoyar esta investigación mediante agentes especializados que consulten información del ERP, aporten análisis de sus respectivas áreas y permitan al orquestador consolidar una visión global de la incidencia.

El sistema es una capa complementaria al ERP. No pretende sustituirlo, replicar su lógica de negocio ni asumir la responsabilidad de las decisiones operativas.

## 3. Objetivo funcional

El objetivo funcional es que, ante una incidencia de cadena de suministro, el sistema sea capaz de:

1. Recibir la notificación o solicitud que inicia la investigación.
2. Identificar y caracterizar la incidencia a partir de la información inicial.
3. Determinar qué áreas funcionales deben investigarse.
4. Consultar la información pertinente del ERP.
5. Relacionar registros y procesos de distintas áreas.
6. Identificar hechos, evidencias, dependencias, hipótesis e información que falta.
7. Reconstruir el alcance de la incidencia y sus posibles consecuencias.
8. Elaborar una o varias propuestas de actuación fundamentadas en la información recuperada.
9. Consolidar los resultados en un análisis estructurado y trazable.
10. Presentar el análisis y las evaluaciones complementarias a una persona, que conserva la decisión final.

El resultado esperado no es una transacción ejecutada en el ERP, sino una investigación documentada que permita comprender la incidencia y valorar posibles actuaciones.

## 4. Alcance funcional

### 4.1. Áreas funcionales del ERP

La POC se centra en cuatro áreas funcionales de Odoo 19 Community:

| Área funcional | Módulo de referencia | Responsabilidad dentro de la investigación |
|---|---|---|
| Compras | `purchase` | Investigar proveedores, pedidos de compra, líneas, cantidades y fechas de aprovisionamiento. |
| Inventario | `stock` | Investigar existencias, reservas, movimientos, ubicaciones, lotes y disponibilidad efectiva. |
| Fabricación | `mrp` | Investigar órdenes de fabricación, listas de materiales, necesidades de componentes y posibles afecciones a la producción. |
| Ventas | `sale_management` | Investigar pedidos de clientes, cantidades pendientes y compromisos de entrega. |

Las dependencias técnicas que Odoo instala para estos módulos no se consideran áreas funcionales adicionales del proyecto.

### 4.2. Funcionalidades incluidas

- Inicio de una investigación a partir de un evento o una solicitud.
- Clasificación preliminar de la complejidad de la incidencia.
- Selección y coordinación de agentes especializados.
- Consulta de información de las cuatro áreas funcionales.
- Correlación de registros y reconstrucción de relaciones entre procesos.
- Identificación de evidencias, hipótesis, incertidumbres y datos pendientes.
- Análisis de consecuencias sobre aprovisionamiento, inventario, fabricación y ventas.
- Generación de propuestas de resolución.
- Estimaciones probabilísticas sobre consecuencias concretas mediante Jev Score.
- Consolidación del resultado de investigación en `IncidentAnalysis`.
- Evaluación independiente de la calidad semántica mediante LLM-as-a-Judge.
- Evaluación independiente de la viabilidad operativa de propuestas formalizables mediante optimización matemática.
- Presentación del análisis, las propuestas y las evaluaciones para su revisión humana.

### 4.3. Límites funcionales

En el alcance inicial:

- El sistema consulta información del ERP; no crea ni modifica registros.
- No confirma, cancela ni modifica pedidos de compra o venta.
- No registra recepciones, movimientos de inventario ni consumos.
- No crea, libera, reprograma ni cierra órdenes de fabricación.
- No envía comunicaciones a proveedores o clientes.
- No ejecuta automáticamente ninguna propuesta.
- No sustituye la planificación ni la lógica transaccional de Odoo.
- No toma la decisión final sobre la actuación que debe realizarse.
- No se plantea como una solución genérica para cualquier ERP: la POC se valida sobre Odoo 19 Community y el escenario definido.
- No incorpora un Software Engineer Agent ni un QA Agent.

La ejecución de las propuestas y la automatización de cambios en el ERP quedan fuera del alcance de esta POC.

## 5. Actores y responsabilidades funcionales

### 5.1. Odoo

Es el sistema de información empresarial de referencia. Mantiene los registros operativos y sus relaciones, y constituye la fuente de información que consulta el sistema agentic.

Odoo puede originar el inicio de una investigación cuando se produce un evento configurado. También puede proporcionar la información necesaria para analizar el estado de compras, inventario, fabricación y ventas.

### 5.2. Persona usuaria o responsable de la incidencia

Es quien necesita comprender la incidencia y decidir cómo actuar. Puede recibir el resultado de la investigación, consultar las evidencias y revisar las propuestas y evaluaciones.

La persona conserva la responsabilidad de aceptar, rechazar, modificar o no aplicar las propuestas. El sistema no debe presentar una recomendación como una decisión ya aprobada.

==🟡**Pendiente de concretar:** no se ha definido todavía el perfil exacto de la persona usuaria (por ejemplo, responsable de Supply Chain, planificador, responsable de operaciones o usuario con un rol transversal), ni si habrá distintos perfiles con diferentes niveles de acceso.==

### 5.3. LangGraph Orchestrator

Es el coordinador funcional de la investigación. Recibe el inicio de la incidencia, mantiene la visión global, determina qué áreas deben investigarse, asigna tareas a los agentes, recibe sus resultados y consolida la investigación.

También controla si la información disponible es suficiente o si es necesario solicitar nuevas consultas o análisis.

No sustituye la investigación especializada de los agentes ni delega en los evaluadores la elaboración de recomendaciones.

### 5.4. Agentes especializados

Cada agente investiga un ámbito funcional y devuelve sus hallazgos al orquestador. No se comunican directamente entre sí: la coordinación y consolidación corresponden al orquestador.

- **PurchaseAgent:** investiga pedidos de compra, proveedores, productos, cantidades, fechas previstas, recepciones pendientes y posibles problemas de aprovisionamiento.
- **InventoryAgent:** investiga existencias físicas, cantidades disponibles y reservadas, movimientos, ubicaciones, lotes, caducidades y disponibilidad efectiva.
- **ManufacturingAgent:** investiga órdenes de fabricación, listas de materiales (BoM), componentes requeridos, cantidades disponibles y posibles afecciones a la producción.
- **SalesAgent:** investiga pedidos de venta, productos, cantidades pendientes, clientes y fechas comprometidas de entrega.

Un agente puede necesitar información relacionada con otras áreas para completar su investigación. La disponibilidad de esa información se resolverá mediante las consultas que el orquestador le permita realizar; no mediante comunicación directa entre agentes.

### ==🟡5.5. Jev Choice y Jev Score[^1]==

Jev se utiliza como mecanismo de clasificación y estimación estructurada, no como agente de investigación ni como coordinador.

- **Jev Choice:** realiza obligatoriamente la clasificación inicial de la incidencia en uno de los cinco niveles de complejidad definidos. Es el primer paso que ejecuta el orquestador tras recibir el evento, antes de iniciar cualquier otra actividad de investigación. El nivel asignado condiciona el alcance de la investigación y la intervención de los agentes; no sustituye la coordinación del orquestador.
- **Jev Score:** estima probabilidades asociadas a consecuencias concretas después de recopilar información. Por ejemplo, la probabilidad de que una orden de fabricación se interrumpa o de que un pedido de venta incumpla su fecha comprometida.

Las estimaciones de Score son probabilísticas, no hechos confirmados ni decisiones. Deben interpretarse junto con las evidencias y limitaciones de la investigación.

### 5.6. Evaluadores independientes

Los evaluadores reciben el resultado consolidado de la investigación o las propuestas que corresponda analizar. No realizan la investigación operativa, no coordinan agentes y no modifican las recomendaciones.

- **LLM-as-a-Judge:** evalúa la calidad semántica del análisis consolidado y de sus propuestas.
- **Optimizador matemático:** analiza la viabilidad y las consecuencias operativas de las propuestas que puedan expresarse mediante un modelo matemático.

Sus resultados se presentan como perspectivas complementarias y diferenciadas de las recomendaciones del orquestador.

## 6. Proceso funcional de investigación

### 6.1. Inicio de la investigación

La investigación se inicia automáticamente cuando una incidencia genera un evento en Odoo que activa una regla de automatización (*Automation Rule*). Esta regla envía una petición HTTP mediante un webhook al servicio FastAPI, que recibe el evento e inicializa la ejecución del grafo de LangGraph, responsable de coordinar la investigación.

El alcance de la POC contempla el inicio automático a partir de eventos de Odoo. No se prevé un mecanismo adicional de inicio manual.

Cada evento dará lugar a una investigación independiente: **un evento equivale a una incidencia**. No se contempla agrupar varios eventos en una misma investigación.

El evento inicial debe incluir la información necesaria para identificar su origen y permitir que el sistema recupere el contexto de la incidencia. Como mínimo, se propone transmitir:

- **Identificador del evento:** referencia única para relacionar la notificación con la ejecución.
- **Tipo de evento:** código o descripción del evento que ha activado la regla.
- **Fecha y hora:** momento en que se ha producido o detectado el evento.
- **Registro de origen:** modelo de Odoo e identificador del registro que ha desencadenado la notificación.
- **Referencias relacionadas:** identificadores de otros registros directamente vinculados a la incidencia, únicamente cuando sean necesarios para localizar su contexto inicial.
- **Descripción o motivo:** información breve sobre la incidencia, cuando no pueda deducirse directamente del tipo de evento y del registro de origen.

El evento debe transportar información suficiente para caracterizar la incidencia y permitir que Jev Choice evalúe su complejidad y le asigne el nivel correspondiente. Por tanto, además de identificar el origen del evento y los registros de Odoo afectados, el payload debe incluir los datos de negocio relevantes para realizar esta clasificación. No es necesario que contenga toda la información disponible en el ERP: los agentes especializados podrán consultar posteriormente los detalles adicionales que necesiten mediante la API JSON-2 de Odoo.

La composición definitiva del payload dependerá del trigger concreto y del modelo de Odoo sobre el que se configure la regla de automatización. Por tanto, los campos anteriores constituyen el contenido funcional mínimo propuesto, no un contrato técnico cerrado.

==🔴Para el escenario de la POC se presupone que cada incidencia genera un único evento de inicio. No se contempla implementar un mecanismo específico de agrupación ni de tratamiento de notificaciones duplicadas o repetidas.==
 
### 6.2. Caracterización inicial y clasificación

El orquestador recibe el evento y, como primera actuación, ejecuta obligatoriamente Jev Choice para clasificar la incidencia en uno de los cinco niveles de complejidad definidos. No se realizará ninguna otra actividad de investigación antes de obtener esta clasificación.

El nivel asignado determina el perfil de complejidad con el que trabajará el sistema y condiciona el alcance de las consultas, las áreas funcionales que se investigan y la coordinación de los agentes. En principio, el nivel inicial se mantiene durante toda la investigación y no se contempla asignar un nivel final de complejidad al cierre. No obstante, queda abierta la decisión de permitir una reevaluación del nivel durante la investigación.

La complejidad de investigación se mantiene separada de la gravedad, la urgencia y el impacto operativo. El sistema no aplicará una escala independiente para valorar estas dimensiones: su valoración corresponde a la persona que revise el resultado mediante el Human in the Loop (HITL).

==🟡**Pregunta abierta:**==
- ==🟡¿Se permitirá reevaluar el nivel de complejidad asignado inicialmente durante la investigación o se mantendrá necesariamente hasta el cierre?==

### 6.3. Planificación de la investigación

Una vez obtenida la clasificación de complejidad, el orquestador planifica la investigación. Para ello, utiliza el nivel asignado y la información disponible sobre la incidencia para determinar qué agentes deben intervenir y qué objetivos de investigación debe encomendarles. LangGraph proporciona los mecanismos para implementar y controlar este flujo de trabajo, pero los criterios de selección de agentes y planificación de las consultas deberán definirse como parte de la lógica del orquestador.

Puede activar uno o varios agentes, de forma secuencial o paralela según las dependencias de la investigación. Cada tarea debe tener un objetivo delimitado y contexto suficiente.

El orquestador mantiene la responsabilidad de coordinar las investigaciones y de decidir si los resultados recibidos permiten continuar o si se necesita información adicional.

==🟡**Preguntas abiertas:**==
- ==🟡¿Qué criterios funcionales concretos determinarán la activación de cada agente?==
- ==🟡¿Qué investigaciones podrán ejecutarse en paralelo y cuáles dependerán de resultados previos?==
- ==🟡¿Qué condiciones permitirán considerar que la investigación dispone de información suficiente?==
- ==🟡¿Se establecerá un límite funcional de iteraciones o consultas por investigación?==
- ==🟡¿La selección de agentes y la planificación de las consultas se implementarán mediante decisiones de un LLM, reglas deterministas o una combinación de ambas? Esta decisión se concretará en el análisis técnico.==

### 6.4. Consulta y análisis por áreas

Los agentes consultan la información necesaria dentro de su ámbito mediante las herramientas (*tools*) disponibles a través de MCP (*Model Context Protocol*). Estas herramientas permiten acceder de forma controlada a la información de Odoo y ejecutar las consultas necesarias para cada investigación. Cada agente utiliza las herramientas autorizadas para su función y devuelve los resultados estructurados al orquestador, que mantiene la coordinación y consolidación de la investigación.

La investigación debe identificar los registros relevantes y explicar por qué son importantes para la incidencia. No basta con devolver una lista de registros: es necesario establecer las relaciones entre ellos y su significado para el proceso de negocio.

El resultado de cada agente debe distinguir, al menos conceptualmente:

- Hechos observados directamente en los registros.
- Evidencias que respaldan esos hechos.
- Relaciones identificadas entre registros o procesos.
- Inferencias o hipótesis derivadas de la información.
- Información que no se ha podido obtener o que requiere confirmación.
- Consecuencias potenciales dentro de su área funcional.

La investigación no debe presentar una hipótesis como si fuera un dato confirmado. Cuando los datos sean insuficientes o contradictorios, esa limitación debe quedar reflejada.

### 6.5. Consolidación transversal

El orquestador, implementado sobre LangGraph y apoyado en un LLM para las tareas que requieran interpretación y razonamiento, integra los resultados de los agentes para construir una visión transversal de la incidencia. LangGraph gestiona el estado y el flujo de ejecución; la lógica del orquestador utiliza el LLM para interpretar y relacionar los hallazgos.

Debe relacionar la información de Compras, Inventario, Fabricación y Ventas cuando corresponda, evitando duplicidades y conservando la procedencia de las evidencias.

La consolidación debe permitir reconstruir, por ejemplo, cómo una reducción de disponibilidad de una materia prima puede afectar a las existencias utilizables, a las órdenes de fabricación que necesitan ese componente y a los pedidos de clientes que dependen de los productos terminados.

El orquestador puede identificar lagunas o contradicciones en los resultados y solicitar nuevas investigaciones a los agentes antes de cerrar el análisis.

### ==🟠6.6. Estimación de consecuencias mediante Jev Score==

==🟠Una vez reunida la información pertinente, el orquestador puede formular preguntas concretas para estimar la probabilidad de determinadas consecuencias.==

==🟠Las preguntas deben referirse a eventos identificables y sustentarse en el contexto recuperado. Algunos ejemplos son:==

- ==🟠¿Qué probabilidad existe de que las existencias utilizables de un ingrediente sean insuficientes para cubrir las necesidades previstas?==
- ==🟠¿Qué probabilidad existe de que una orden de fabricación no pueda completarse según lo planificado?==
- ==🟠¿Qué probabilidad existe de que un pedido de venta incumpla su fecha comprometida?==

==🟠Las estimaciones se incorporan al resultado como valoraciones probabilísticas, manteniendo su significado y sin convertirlas en hechos confirmados.==

==🟠**Preguntas abiertas:**==
- ==🟠¿Qué consecuencias se evaluarán de forma estándar en cada nivel?==
- ==🟠¿Qué formato, escala, umbrales y metadatos devolverá Jev Score?==
- ==🟠¿Cómo se representará una estimación cuando no haya información suficiente para formular la pregunta con garantías?==
- ==🟠¿Se conservarán las preguntas y el contexto enviados a Score junto con sus resultados?==

### 6.7. Elaboración de propuestas

A partir del diagnóstico y de las evidencias, el orquestador elabora propuestas de actuación. Las propuestas deben ser pertinentes para la incidencia, coherentes con las restricciones y los datos conocidos, y explicar sus posibles consecuencias.

En función del escenario, pueden incluir:

- Solicitar confirmación o una nueva fecha de suministro al proveedor.
- Valorar un suministro parcial o una alternativa de aprovisionamiento.
- Revisar la disponibilidad real y las reservas de inventario.
- Redistribuir existencias entre ubicaciones, si los datos y las condiciones lo permiten.
- Priorizar o reprogramar órdenes de fabricación.
- Revisar la priorización de pedidos de venta o negociar nuevas fechas de entrega.
- Comparar alternativas disponibles en el ERP.

Estas propuestas son ejemplos de actuaciones que el sistema podría recomendar; no constituyen una lista cerrada ni autorizan su ejecución. El sistema debe indicar las condiciones, dependencias, riesgos e información pendiente de cada alternativa. No debe inventar proveedores, existencias, sustitutos ni capacidades que no estén respaldados por la información disponible. La decisión final sobre qué propuesta aceptar, modificar o descartar corresponde a la persona responsable mediante el mecanismo de Human in the Loop (HITL).

### 6.8. Evaluación independiente

Una vez consolidado el análisis y las propuestas, se ejecutan dos evaluaciones complementarias.

**LLM-as-a-Judge**

Evalúa la calidad semántica del resultado consolidado atendiendo a cinco dimensiones:

1. Relevancia.
2. Completitud semántica.
3. Coherencia.
4. Calidad de las conclusiones.
5. Fundamentación.

La rúbrica prevista utiliza una escala de 0 a 2 puntos por dimensión, con un máximo inicial de 10 puntos y el mismo peso para todas ellas. El juez debe aportar justificaciones y señalar omisiones, contradicciones o afirmaciones sin respaldo.

El objeto principal de evaluación es el análisis consolidado (`IncidentAnalysis`), no el rendimiento aislado de cada agente.

**Optimización matemática**

Evalúa las consecuencias operativas y la viabilidad de las propuestas que puedan formalizarse. El diseño previsto utiliza optimización jerárquica o lexicográfica para comparar alternativas bajo restricciones del escenario.

El optimizador no debe inventar alternativas ni modificar las propuestas del orquestador. Su resultado debe indicar qué propuesta o escenario se ha evaluado, bajo qué condiciones y con qué resultado.

Una propuesta que no pueda representarse adecuadamente en el modelo se clasificará como **no evaluable**, no como inviable. Del mismo modo, un resultado óptimo significa óptimo respecto al modelo, sus datos y sus restricciones, no una garantía de que sea la mejor decisión en el contexto real.

Los objetivos y restricciones concretos del modelo deben mantenerse alineados con el escenario y se detallarán en el análisis técnico y en la especificación experimental.

### 6.9. Presentación y revisión humana

La interfaz prevista es Streamlit. Debe permitir consultar la investigación y presentar separadamente:

- La caracterización y el estado de la incidencia.
- Las áreas investigadas y los agentes que han intervenido.
- Las evidencias y los registros de origen.
- Las relaciones reconstruidas entre procesos.
- Las conclusiones, hipótesis e incertidumbres.
- Las propuestas de actuación y su fundamentación.
- Las estimaciones probabilísticas de Jev Score.
- El resultado del LLM-as-a-Judge.
- El resultado del optimizador, incluida la indicación de propuestas no evaluables.

Las tres perspectivas principales deben mantenerse diferenciadas: recomendaciones del orquestador, evaluación semántica del juez y evaluación operativa del optimizador. No se combinarán automáticamente en una única puntuación ni se presentará el resultado de un evaluador como una autorización.

La persona usuaria podrá revisar la información y decidir qué hacer. En esta POC, la aceptación de una propuesta no desencadena una operación automática en Odoo.

En el alcance actual, la interfaz tendrá una función de consulta y presentación. La persona usuaria podrá revisar el análisis completo y decidir cómo actuar, pero no se registrará su decisión ni se recogerán comentarios o justificaciones. Tampoco habrá un mecanismo de interacción o retroalimentación entre la persona usuaria y el orquestador.

La POC no contempla autenticación, inicio de sesión, perfiles de usuario ni permisos diferenciados. Se mostrarán los resultados y la información recuperada que estén disponibles, incluyendo la recomendación del orquestador, el veredicto del LLM-as-a-Judge y el resultado de la optimización matemática, además de las evidencias y el resto de contenidos de la investigación.

El registro de decisiones humanas, la recogida de comentarios y la incorporación de mecanismos de interacción, así como la gestión de usuarios y permisos, quedan fuera del alcance inicial y se consideran posibles evoluciones futuras.

## 7. Escenario funcional de referencia

### 7.1. Empresa y proceso

El escenario representa una empresa sintética dedicada a fabricar y distribuir sushi. La empresa produce 10.000 bandejas diarias: 5.000 bandejas de 10 piezas y 5.000 bandejas de 15 piezas.

Se utiliza una receta lógica común para ambos formatos con los siguientes consumos por bandeja:

| Ingrediente | Consumo por bandeja |
|---|---:|
| Salmón fresco | 0,30 kg |
| Arroz para sushi | 0,25 kg |
| Alga nori | 2 unidades |
| Aguacate | 0,20 kg |
| Queso crema | 0,10 kg |

La red de negocio incluye dos proveedores y cinco clientes. Se contempla trazabilidad por lotes y fechas de caducidad para ingredientes y productos terminados. El segundo proveedor se considera como alternativa en el nivel 5.

Estos datos describen el escenario de referencia conocido. La configuración exacta de pedidos, fechas, cantidades, lotes, caducidades, recepciones, órdenes y existencias se mantiene en la documentación específica de preparación de datos y no se duplica aquí.

### 7.2. Incidencia desencadenante

La documentación de datos del escenario describe una situación inicial estable, con existencias suficientes para dos días de consumo de los ingredientes. La incidencia desencadenante es un **retraso en la entrega de salmón fresco por parte del proveedor principal, Atlántico Fresh Foods, S.L.**, que reduce la disponibilidad de suministro prevista. Por tanto, el retraso del proveedor y la reducción de disponibilidad no son incidencias distintas: la segunda es la consecuencia del primero.

==🟢En el nivel 1,== el proveedor comunica un retraso de un día respecto a la fecha de entrega prevista del pedido TFG-PO-001. Tras aplicar el trigger, todavía queda suficiente salmón utilizable para cubrir las necesidades operativas previstas. El sistema debe identificar la incidencia, reconstruir su relación con Compras e Inventario y concluir que todavía no existe impacto sobre fabricación ni ventas. ==🔵La duración y el alcance del retraso en los niveles siguientes se definirán como parámetros del mismo trigger reutilizable al concretar cada variante experimental; no se implementará un trigger distinto por nivel.==

==🔵La nueva fecha comunicada por el proveedor no se considerará automáticamente registrada en Odoo: se comprobará si puede representarse mediante los campos y flujos disponibles o si debe conservarse como información externa asociada a la incidencia.==

### 7.3. Niveles de complejidad

Se mantiene un único tipo de incidencia con cinco niveles de complejidad creciente. Los niveles representan la ampliación progresiva de la investigación y de las dependencias entre procesos, no cinco incidencias independientes.

#### Nivel 1. Compras e Inventario: identificación localizada

El sistema identifica la incidencia y relaciona la información básica de aprovisionamiento con la situación de inventario.

Debe investigar, según corresponda:

- Proveedor y producto afectado.
- Pedido de compra y líneas relacionadas.
- Cantidades solicitadas, recibidas y pendientes.
- Recepciones previstas y fechas asociadas.
- Existencias actuales del producto.

**Resultado esperado:** identificar el origen o manifestación de la incidencia y establecer qué registros de compras e inventario están relacionados.

#### Nivel 2. Disponibilidad efectiva de Inventario

El sistema profundiza en la disponibilidad real del ingrediente, sin limitarse a consultar una cantidad agregada de existencias.

Debe investigar:

- Cantidades físicas y disponibles.
- Cantidades reservadas.
- Movimientos realizados y pendientes.
- Ubicaciones relevantes.
- Lotes y fechas de caducidad.
- Diferencia entre stock físico y stock realmente utilizable.
- Necesidades previstas frente a disponibilidad efectiva.

**Resultado esperado:** determinar si existe un déficit real o potencial, cuantificarlo y explicar qué condiciones de inventario lo provocan.

#### Nivel 3. Impacto en Fabricación

El sistema amplía la investigación a las órdenes de fabricación y sus necesidades de componentes.

Debe investigar:

- Órdenes de fabricación afectadas.
- Listas de materiales y componentes requeridos.
- Cantidades necesarias, disponibles, consumidas y pendientes.
- Fechas y estados de las órdenes.
- Dependencias entre la disponibilidad del ingrediente y la producción prevista.

**Resultado esperado:** identificar las órdenes en riesgo y explicar cómo la incidencia puede afectar a la producción.

#### Nivel 4. Impacto en Ventas

El sistema relaciona la producción afectada con los compromisos comerciales.

Debe investigar:

- Pedidos de venta y líneas relacionadas.
- Productos y cantidades pendientes de entrega.
- Fechas comprometidas.
- Relación entre productos terminados, órdenes de fabricación y pedidos de clientes.
- Consecuencias potenciales sobre las entregas.

**Resultado esperado:** reconstruir el impacto transversal desde el ingrediente y la producción hasta los compromisos con los clientes.

#### Nivel 5. Alternativas y dependencias múltiples

El sistema amplía la investigación para identificar y comparar alternativas representadas en los datos del ERP.

Debe investigar, cuando existan:

- Proveedor alternativo y condiciones de aprovisionamiento.
- Existencias disponibles en otras ubicaciones.
- Posibilidades de redistribución.
- Alternativas de planificación de fabricación.
- Consecuencias de las alternativas sobre los pedidos de venta.
- Restricciones o información pendiente que condicione cada opción.

**Resultado esperado:** presentar alternativas fundamentadas y explicar sus consecuencias, limitaciones y dependencias, sin tomar la decisión final.

### 7.4. Progresión funcional

| Nivel | Áreas investigadas | Capacidad que se comprueba |
|---|---|---|
| 1 | Compras e Inventario | Identificación y correlación de la incidencia. |
| 2 | Compras e Inventario | Determinación de disponibilidad efectiva. |
| 3 | Compras, Inventario y Fabricación | Reconstrucción de dependencias de producción. |
| 4 | Las cuatro áreas | Reconstrucción del impacto sobre clientes y entregas. |
| 5 | Las cuatro áreas | Identificación y comparación de alternativas. |

La progresión no consiste únicamente en aumentar el número de registros. Debe aumentar la cantidad de relaciones entre procesos, las dependencias que deben reconstruirse y la necesidad de valorar consecuencias y alternativas.

## 8. Información funcional necesaria

La investigación necesita relacionar información de diferentes entidades del ERP. A nivel funcional, se consideran relevantes:

| Dominio | Información necesaria |
|---|---|
| Productos | Productos, variantes, unidades de medida y relaciones con componentes. |
| Proveedores y compras | Proveedores, pedidos de compra, líneas, cantidades, estados y fechas. |
| Inventario | Existencias, reservas, movimientos, ubicaciones, lotes y caducidades. |
| Fabricación | Órdenes de fabricación, listas de materiales, componentes, consumos, cantidades y fechas. |
| Clientes y ventas | Clientes, pedidos de venta, líneas, productos, cantidades y fechas comprometidas. |
| Trazabilidad | Relaciones entre documentos, productos, lotes, movimientos y procesos. |

La disponibilidad concreta de cada dato depende de la configuración de Odoo y de los datos sintéticos preparados para la POC. El análisis funcional no presupone que cualquier campo o relación esté disponible sin validación.

### ==🔵8.1. Calidad y suficiencia de la información==

==🔵El sistema debe contemplar que los datos consultados puedan ser incompletos, contradictorios, desactualizados o insuficientes para alcanzar una conclusión.==

==🔵En esos casos deberá:==

- ==🔵Indicar qué información falta.==
- ==🔵Identificar las conclusiones que no pueden confirmarse.==
- ==🔵Diferenciar los hechos observados de las inferencias.==
- ==🔵Evitar completar datos ausentes mediante suposiciones presentadas como hechos.==
- ==🔵Explicitar las limitaciones que afecten a las propuestas.==

==🔵**Preguntas abiertas:**==
- ==🔵¿Qué criterio funcional determinará que una fuente de información es suficientemente fiable o actual?==
- ==🔵¿Cómo se resolverán discrepancias entre documentos o estados relacionados?==
- ==🔵¿Qué antigüedad máxima se considerará aceptable para determinados datos?==
- ==🔵¿Se permitirá concluir una investigación con información incompleta, siempre que se identifiquen sus limitaciones?==

## ==🔵9. Resultado funcional: IncidentAnalysis==

==🔵El resultado consolidado de la investigación se denomina `IncidentAnalysis`. Funcionalmente representa el expediente estructurado de una investigación y debe permitir comprender qué ha ocurrido, qué información se ha consultado, qué relaciones se han identificado y qué propuestas se derivan de los hallazgos.==

==🔵Como mínimo, debe contemplar los siguientes contenidos funcionales:==

1. ==🔵**Identificación:** identificador de la investigación y referencia a la incidencia de origen.==
2. ==🔵**Caracterización:** descripción de la incidencia, clasificación preliminar y contexto conocido.==
3. ==🔵**Alcance:** áreas, procesos y registros afectados o potencialmente afectados.==
4. ==🔵**Investigación:** consultas realizadas y agentes que han contribuido, con sus resultados.==
5. ==🔵**Evidencias:** datos recuperados, registros de origen y relación con los hallazgos.==
6. ==🔵**Hechos e inferencias:** separación explícita entre información observada, hipótesis y conclusiones derivadas.==
7. ==🔵**Relaciones:** dependencias reconstruidas entre proveedores, compras, inventario, fabricación, productos y ventas.==
8. ==🔵**Consecuencias:** impactos confirmados o potenciales, con sus condiciones e incertidumbres.==
9. ==🔵**Estimaciones:** preguntas y resultados probabilísticos de Jev Score, claramente identificados como estimaciones.==
10. ==🔵**Propuestas:** alternativas recomendadas, justificación, consecuencias, restricciones y datos pendientes.==
11. ==🔵**Limitaciones:** información ausente, contradicciones, supuestos y aspectos no verificables.==
12. ==🔵**Evaluaciones:** resultados del LLM-as-a-Judge y del optimizador, almacenados o presentados de forma diferenciada respecto al análisis original.==
13. ==🔵**Estado:** situación de la investigación y resultado de su revisión, si se decide registrar la decisión humana.==

==🔵Esta lista define el contenido funcional esperado, no el esquema técnico definitivo ni la decisión de persistencia.==

==🔵No se contempla almacenar cadenas de pensamiento (*Chain of Thought*) de los modelos. La trazabilidad funcional se basa en consultas, evidencias, resultados, procedencia y justificaciones explícitas.==

==🔵**Preguntas abiertas:**==
- ==🔵¿Qué estados funcionales tendrá una investigación (por ejemplo, recibida, en curso, pendiente de información, completada, fallida, revisada)?==
- ==🔵¿Se permitirá reabrir una investigación ya completada cuando cambien los datos?==
- ==🔵¿Las evaluaciones se incorporarán al mismo expediente o se mantendrán como resultados asociados e independientes?==
- ==🔵¿La decisión humana se registrará dentro de `IncidentAnalysis` o en un objeto separado?==
- ==🔵¿Qué nivel de detalle de consultas y evidencias necesita conservarse para que la investigación sea auditable?==

## ==🟠10. Requisitos funcionales==

==🟠Los siguientes requisitos expresan el comportamiento que deberá satisfacer la POC. Se podrán refinar durante el análisis detallado y convertir posteriormente en casos de prueba.==

| ==🟠ID== | ==🟠Requisito funcional== | ==🟠Prioridad== |
|---|---|---|
| ==🟠RF-01== | ==🟠El sistema deberá recibir una notificación o solicitud que permita iniciar una investigación de incidencia.== | ==🟠Obligatorio== |
| ==🟠RF-02== | ==🟠El sistema deberá identificar y mantener un identificador para cada investigación.== | ==🟠Obligatorio== |
| ==🟠RF-03== | ==🟠El sistema deberá caracterizar la incidencia a partir del contexto disponible.== | ==🟠Obligatorio== |
| ==🟠RF-04== | ==🟠El orquestador deberá ejecutar obligatoriamente Jev Choice como primer paso de la investigación para asignar uno de los cinco niveles de complejidad definidos.== | ==🟠Obligatorio== |
| ==🟠RF-05== | ==🟠El orquestador deberá determinar qué áreas funcionales y agentes deben intervenir.== | ==🟠Obligatorio== |
| ==🟠RF-06== | ==🟠El orquestador deberá coordinar a los agentes y recibir sus resultados, sin comunicación directa entre agentes.== | ==🟠Obligatorio== |
| ==🟠RF-07== | ==🟠Cada agente deberá investigar su ámbito funcional y devolver resultados estructurados.== | ==🟠Obligatorio== |
| ==🟠RF-08== | ==🟠El sistema deberá consultar información de Compras, Inventario, Fabricación y Ventas cuando sea relevante para la incidencia.== | ==🟠Obligatorio== |
| ==🟠RF-09== | ==🟠El sistema deberá relacionar registros y procesos de distintas áreas para reconstruir las dependencias de la incidencia.== | ==🟠Obligatorio== |
| ==🟠RF-10== | ==🟠El sistema deberá identificar y conservar evidencias que respalden los hallazgos.== | ==🟠Obligatorio== |
| ==🟠RF-11== | ==🟠El sistema deberá diferenciar hechos observados, inferencias, hipótesis e información pendiente.== | ==🟠Obligatorio== |
| ==🟠RF-12== | ==🟠El sistema deberá identificar contradicciones, datos ausentes o insuficientes que limiten la investigación.== | ==🟠Obligatorio== |
| ==🟠RF-13== | ==🟠El orquestador deberá poder solicitar investigaciones adicionales cuando los resultados sean insuficientes o aparezcan nuevas dependencias.== | ==🟠Previsto== |
| ==🟠RF-14== | ==🟠El sistema deberá elaborar conclusiones sobre el alcance y las posibles consecuencias de la incidencia.== | ==🟠Obligatorio== |
| ==🟠RF-15== | ==🟠El sistema deberá generar propuestas de actuación fundamentadas en las evidencias disponibles.== | ==🟠Obligatorio== |
| ==🟠RF-16== | ==🟠El sistema deberá permitir incorporar estimaciones probabilísticas de Jev Score sobre consecuencias concretas.== | ==🟠Previsto== |
| ==🟠RF-17== | ==🟠El sistema deberá consolidar los resultados en un objeto funcional `IncidentAnalysis`.== | ==🟠Obligatorio== |
| ==🟠RF-18== | ==🟠El sistema deberá evaluar la calidad semántica del análisis consolidado mediante un LLM-as-a-Judge independiente.== | ==🟠Obligatorio== |
| ==🟠RF-19== | ==🟠El sistema deberá evaluar mediante optimización matemática las propuestas que puedan formalizarse bajo las condiciones del escenario.== | ==🟠Obligatorio== |
| ==🟠RF-20== | ==🟠El sistema deberá distinguir las recomendaciones originales de los resultados de los evaluadores.== | ==🟠Obligatorio== |
| ==🟠RF-21== | ==🟠El sistema deberá presentar el análisis, las evidencias, las propuestas y las evaluaciones para revisión humana.== | ==🟠Obligatorio== |
| ==🟠RF-22== | ==🟠El sistema no deberá ejecutar modificaciones ni transacciones en Odoo en el alcance inicial.== | ==🟠Obligatorio== |
| ==🟠RF-23== | ==🟠El sistema deberá mantener la procedencia de las evidencias y la justificación de las conclusiones.== | ==🟠Obligatorio== |
| ==🟠RF-24== | ==🟠El sistema deberá indicar cuándo una propuesta no puede evaluarse mediante el modelo matemático, sin clasificarla por ello como inviable.== | ==🟠Obligatorio== |
| ==🟠RF-25== | ==🟠El sistema deberá poder completar la investigación en los cinco niveles del escenario experimental, dentro de las condiciones de datos definidas.== | ==🟠Obligatorio== |

## 11. Reglas de negocio y criterios funcionales

### 11.1. Reglas generales

- Odoo es la fuente de información operativa de la POC.
- Las conclusiones deben estar respaldadas por evidencias recuperadas o identificarse expresamente como inferencias.
- La cantidad física de un producto no debe confundirse automáticamente con su disponibilidad efectiva.
- Las reservas, los movimientos, las ubicaciones, los lotes y las caducidades pueden condicionar la disponibilidad.
- Las necesidades de fabricación deben analizarse en relación con las listas de materiales y las órdenes afectadas.
- Los compromisos comerciales deben analizarse en relación con los productos terminados y la producción disponible.
- Las alternativas deben estar respaldadas por datos y condiciones representadas en el escenario.
- Una estimación probabilística no constituye un hecho ni una garantía.
- Un resultado favorable del juez o del optimizador no sustituye la revisión humana.
- La decisión final corresponde a una persona autorizada.

### 11.2. Criterios de calidad del resultado

Una investigación funcionalmente satisfactoria deberá:

- Identificar correctamente la incidencia y su contexto.
- Consultar las áreas relevantes para el nivel correspondiente.
- Recuperar evidencias pertinentes y suficientes.
- Relacionar correctamente los registros y procesos.
- Explicar el alcance y las consecuencias de la incidencia.
- Diferenciar hechos, inferencias e incertidumbres.
- Formular propuestas coherentes con la información disponible.
- Explicitar las limitaciones de las propuestas.
- Mantener la trazabilidad entre evidencias, conclusiones y recomendaciones.
- Presentar los resultados de evaluación sin confundirlos con las recomendaciones originales.

## 12. Evaluación funcional de la POC

La evaluación funcional se realizará sobre los cinco niveles de complejidad del escenario de referencia. Para cada nivel se definirá previamente qué información debería recuperar el sistema, qué relaciones debería identificar, qué evidencias debería obtener y qué conclusiones o propuestas serían aceptables.

Se utilizarán referencias conocidas (*ground truth*) y recorridos de investigación esperados (*reference paths*) para contrastar el comportamiento observado. La especificación detallada de los registros y condiciones de cada experimento se mantendrá en la documentación de datos de prueba.

==🟡La evaluación combinará[^3]:==

- **Comprobación funcional:** si el flujo se inicia y finaliza, si intervienen las áreas pertinentes y si se obtienen los resultados esperados.
- **Análisis de la investigación:** consultas realizadas, evidencias recuperadas, relaciones identificadas, omisiones, errores y necesidad de nuevas iteraciones.
- **LLM-as-a-Judge:** valoración semántica del análisis consolidado mediante la rúbrica de cinco dimensiones.
- **Optimización matemática:** contraste de la viabilidad y las consecuencias de propuestas formalizables.
- **Revisión humana:** interpretación de los resultados y contraste de las valoraciones automáticas.

Los registros de ejecución y las métricas técnicas podrán utilizarse para analizar el comportamiento del sistema, pero no se establece en este documento un cuadro de KPI de negocio.

## 13. Requisitos no funcionales relacionados

Aunque el detalle corresponde al análisis técnico, el comportamiento funcional presupone las siguientes cualidades:

- **Trazabilidad:** debe poder reconstruirse qué información y evidencias sustentan cada conclusión.
- **Transparencia:** el resultado debe explicar las razones de las propuestas y las limitaciones conocidas.
- **Control de acceso:** cada agente solo debe consultar la información necesaria para su función.
- **Seguridad:** las entradas y los datos recuperados deben tratarse de forma controlada; la información externa no debe poder alterar indebidamente las instrucciones del sistema.
- **Robustez:** los errores, las respuestas incompletas y las consultas fallidas deben identificarse sin presentar resultados no confirmados como válidos.
- **Supervisión humana:** las decisiones con impacto operativo permanecen bajo responsabilidad humana.
- **Consistencia:** las conclusiones deben mantener coherencia con los registros y las relaciones de negocio consultadas.

Los niveles concretos de servicio, rendimiento, disponibilidad, retención y seguridad se definirán en el análisis técnico, ==🔴si resultan necesarios para la POC.==

## 14. Exclusiones y posibles evoluciones

Quedan fuera del alcance funcional inicial:

- Ejecutar automáticamente las recomendaciones.
- Modificar datos o transacciones de Odoo.
- Gestionar comunicaciones reales con proveedores o clientes.
- Investigar tipologías de incidencias distintas de la definida para el experimento.
- Extender la validación a otros ERP o a empresas reales.
- Evaluar individualmente el rendimiento de cada agente mediante un juez específico.
- Incorporar un agente de desarrollo de software o un agente QA.
- Convertir las estimaciones de Jev o las evaluaciones automáticas en autorizaciones de ejecución.

La automatización de operaciones, la ampliación a otros escenarios y la integración con otros ERP podrían estudiarse como evoluciones futuras, pero no forman parte de los criterios de aceptación de esta POC.

## 15. Preguntas abiertas y decisiones pendientes

Esta sección reúne las cuestiones que deben resolverse antes de cerrar el análisis funcional. Las preguntas no implican que el sistema deba incorporar necesariamente todas las funcionalidades mencionadas: sirven para delimitar el comportamiento esperado.

### 15.1. Incidencia y escenario

La incidencia desencadenante queda definida como un **retraso comunicado por el proveedor principal en la entrega de salmón fresco**. La reducción de disponibilidad de suministro prevista es una consecuencia del retraso, no una incidencia independiente. El escenario base parte de existencias suficientes y el retraso se introduce mediante un trigger reproducible.

1. **Trigger:** ¿qué hecho concreto inicia la investigación y qué registro de Odoo permite detectarlo?
2. **Evento y alcance:** ¿se investigará un único producto y una única incidencia por ejecución o pueden agruparse varias referencias?
3. **Niveles:** ¿los cinco niveles son perfiles experimentales preconfigurados o el sistema debe inferir el nivel a partir de cualquier incidencia recibida?
4. **Clasificación:** ¿cómo se resuelve una investigación que presenta características de varios niveles?

### 15.2. Usuario y supervisión

5. ¿Quién es el usuario funcional principal de la POC?
6. ¿La investigación podrá iniciarse manualmente además de mediante el evento de Odoo?
7. ¿La persona usuaria podrá registrar la aceptación, el rechazo o la modificación de una propuesta?
8. ¿Se conservará la justificación de la decisión humana?
9. ¿La interfaz tendrá distintos perfiles de acceso o un único perfil de demostración?

### 15.3. Coordinación y cierre

10. ¿Qué reglas funcionales activarán a cada agente?
11. ¿Qué condiciones permiten declarar que la investigación está completa?
12. ¿Cuándo debe solicitarse una investigación adicional?
13. ¿Qué límites de iteraciones o consultas se consideran aceptables?
14. ¿Qué ocurre si un agente no puede completar su investigación o devuelve resultados contradictorios?

### 15.4. Información y evidencias

15. ¿Qué campos y relaciones son imprescindibles para cada nivel, más allá de las categorías de información ya identificadas?
16. ¿Qué criterio se utilizará para determinar que una evidencia es suficiente y pertinente?
17. ¿Cómo se resolverán discrepancias entre datos de distintos documentos o procesos?
18. ¿Qué información se considera sensible y debe excluirse de la presentación o de los registros de ejecución?
19. ¿Qué datos de procedencia deben mostrarse al usuario: modelo, identificador del registro, campo, fecha de consulta, estado u otros?

### 15.5. Propuestas y evaluadores

20. ¿Qué tipos de propuestas se considerarán aceptables en cada nivel?
21. ¿Qué condiciones mínimas debe cumplir una propuesta para pasar al optimizador?
22. ¿Qué objetivos y prioridades del modelo de optimización se consideran definitivos para el escenario?
23. ¿Qué consecuencias se preguntarán a Jev Score en cada nivel?
24. ¿Cómo se presentarán las estimaciones probabilísticas cuando exista incertidumbre elevada?
25. ¿La puntuación del LLM-as-a-Judge se mostrará únicamente como apoyo o se establecerán umbrales descriptivos (por ejemplo, resultado insuficiente, aceptable o alto)?
26. ¿Cómo se resolverán discrepancias entre la recomendación del orquestador, el juez y el optimizador?

### 15.6. Ciclo de vida y conservación

27. ¿Qué estados funcionales tendrá una investigación?
28. ¿Se podrá reabrir una investigación si cambian las condiciones del ERP?
29. ¿Durante cuánto tiempo deben conservarse las investigaciones y sus evidencias?
30. ¿La decisión humana formará parte de `IncidentAnalysis` o se registrará como información asociada?
31. ¿Qué versión del análisis se conservará si una investigación se ejecuta de nuevo?

## 16. Criterios de aceptación funcional

La POC podrá considerarse funcionalmente completa cuando, dentro del escenario y los límites acordados:

1. Reciba el evento o solicitud de inicio y cree una investigación identificable.
2. Caracterice la incidencia y aplique la clasificación preliminar prevista.
3. Active los agentes pertinentes y coordine sus investigaciones.
4. Consulte información relevante de las áreas funcionales implicadas.
5. Reconstruya las relaciones entre registros y procesos que correspondan al nivel.
6. Conserve evidencias y distinga hechos, inferencias e incertidumbres.
7. Elabore un diagnóstico y propuestas fundamentadas.
8. Consolide los resultados en `IncidentAnalysis`.
9. Obtenga y presente las evaluaciones independientes previstas.
10. Permita revisar el resultado y sus evidencias mediante la interfaz.
11. Mantenga la decisión final bajo responsabilidad humana.
12. No ejecute modificaciones ni transacciones en Odoo.

La aceptación deberá comprobarse en los cinco niveles experimentales y no únicamente mediante una demostración de un flujo sencillo.

## 17. Relación con el análisis técnico

El análisis técnico deberá traducir este documento, una vez resueltas las preguntas que condicionen el diseño, a:

- Componentes y responsabilidades técnicas.
- Flujos y contratos entre componentes.
- Estructura de estado y contenido de `IncidentAnalysis`.
- Contratos funcionales y técnicos de las herramientas MCP.
- Requisitos de consulta sobre los modelos y relaciones de Odoo.
- Gestión de errores, reintentos, límites y permisos.
- Persistencia y ciclo de vida de las investigaciones.
- Instrumentación y observabilidad.
- Interfaces de los evaluadores.
- Casos de prueba y criterios de validación.

Las decisiones técnicas no deben alterar los requisitos funcionales sin documentar el motivo y revisar el alcance.

## 18. Documentación relacionada

- [[Contexto y alcance del TFG]]
- [[Decisiones arquitectónicas del sistema]]
- [[Diseño de orquestación, Jev, agentes y evaluación]]
- [[Escenarios de evaluación - cinco niveles de complejidad]]
- [[Observabilidad del sistema agentic]]
- [[Estrategia de datos de prueba]]
- [[MCP como capa semántica y controlada]]
- [[Persistencia de IncidentAnalysis]]

[^1]: Cambiar por Laya u alternativa Open Source

[^2]: Más específico: Trigger(s)

[^3]: Añadir referencias al Ground Truth y al Reference Path
