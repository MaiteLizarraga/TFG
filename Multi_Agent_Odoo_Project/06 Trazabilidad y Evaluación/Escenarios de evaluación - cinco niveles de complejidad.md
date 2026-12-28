---
type: referencia
area: evaluacion
status: active
project: TFG Odoo Agentic AI
tags:
  - evaluacion/escenarios
  - evaluacion/ground-truth
  - supply-chain/incidencias
  - odoo/modulos
---

# Escenarios de evaluación: cinco niveles de complejidad

## Objetivo

Definir un único tipo de incidencia de Supply Chain con cinco niveles de complejidad creciente. Cada nivel establece qué información debe recuperar el sistema, qué módulos y procesos debe investigar, qué relaciones debe identificar, qué evidencias debe obtener y qué conclusión o propuesta sería aceptable.

La complejidad aumenta tanto por la cantidad de información como por las relaciones que deben reconstruirse entre Compras, Inventario, Fabricación y Ventas, las dependencias entre procesos y la necesidad de analizar alternativas. No debe confundirse la complejidad de investigación con la gravedad o el impacto operativo de la incidencia.

## Instanciación concreta del escenario

La definición de las entidades, cantidades, lotes, caducidades, documentos y condiciones de cada experimento se encuentra en [[Caso de Uso a Implementar]]. Los cinco niveles se desarrollan también en sus notas individuales dentro de la carpeta de análisis del caso de uso.

El caso de prueba representa una empresa fabricante y distribuidora de sushi que produce 10.000 bandejas diarias: 5.000 de 10 piezas y 5.000 de 15 piezas. Se utiliza una receta lógica común para ambos formatos, con cinco ingredientes: salmón fresco, arroz para sushi, alga nori, aguacate y queso crema. La receta consume por bandeja 0,30 kg de salmón, 0,25 kg de arroz, 2 unidades de nori, 0,20 kg de aguacate y 0,10 kg de queso crema.

El escenario base parte de una situación estable, con stock inicial suficiente para dos días de consumo de todos los ingredientes. La incidencia consiste en un **retraso comunicado por el proveedor principal en la entrega de salmón fresco**, que se introduce mediante un trigger reproducible durante los experimentos. La reducción de disponibilidad de suministro prevista es una consecuencia del retraso; no se parte de un retraso ya existente ni de un déficit inicial. Se utiliza trazabilidad por lotes y fechas de caducidad para ingredientes y productos terminados.

La red de negocio incluye dos proveedores y cinco clientes. El segundo proveedor se incorpora como alternativa únicamente en el nivel 5. La definición detallada de cantidades, pedidos, órdenes de fabricación, lotes y stock inicial se mantiene en [[Caso de Uso a Implementar]] para evitar duplicar y desincronizar la especificación.

## Incidencia de referencia

**Retraso comunicado por el proveedor principal en la entrega de salmón fresco**, materia prima crítica para la fabricación de sushi. La incidencia se introduce sobre una situación inicial estable mediante un trigger reproducible. La reducción de disponibilidad de suministro prevista es consecuencia del retraso. Según el nivel de evaluación, el sistema deberá determinar si el retraso afecta al inventario utilizable, a las órdenes de fabricación y a los compromisos comerciales, y si existen alternativas de aprovisionamiento.

El escenario permite recorrer progresivamente los cuatro módulos funcionales seleccionados para el TFG:

- Compras (`purchase`).
- Inventario (`stock`).
- Fabricación (`mrp`).
- Ventas (`sale_management`).

Se mantiene el mismo tipo de incidencia en los cinco niveles. Lo que cambia es el alcance de la investigación y las relaciones que deben reconstruirse, no la causa inicial ni la gravedad que se presupone.

## Nivel 1. Incidencia localizada sin impacto operativo

**Situación:** el proveedor principal comunica un retraso de un día en la entrega de salmón fresco. Aunque el retraso reduce la disponibilidad de suministro prevista, las existencias utilizables siguen siendo suficientes para cubrir las necesidades operativas previstas. La incidencia puede identificarse en Compras e Inventario, pero todavía no compromete la fabricación ni los pedidos de clientes.

- **Información que debería recuperar:** pedido de compra principal, proveedor, producto, cantidad solicitada, cantidad recibida o pendiente, fechas previstas y existencias actuales de salmón.
- **Módulos y procesos que debería investigar:** Compras, para consultar el pedido y sus líneas; e Inventario, para comprobar las recepciones, los movimientos y las existencias.
- **Relaciones que debería identificar:** correspondencia entre el pedido de compra, el producto afectado, los movimientos de entrada y la disponibilidad actual.
- **Evidencias que debería obtener:** pedido de compra, línea de salmón, estado de recepción, movimientos relacionados y cantidades disponibles.
- **Conclusión o propuesta aceptable:** identificar la reducción de disponibilidad y explicar que, con las existencias actuales, no se aprecia todavía un impacto operativo sobre la fabricación o las entregas. Debe evitar presentar como real una ruptura de stock que no se ha producido.

**Objetivo del nivel:** comprobar que el sistema identifica una incidencia localizada y distingue entre la existencia de una incidencia y la existencia de consecuencias operativas.

## Nivel 2. Incidencia con impacto en la disponibilidad de inventario

**Situación:** el retraso comunicado por el proveedor reduce la disponibilidad de suministro prevista de salmón hasta hacer que las existencias utilizables sean insuficientes para cubrir las necesidades previstas. La investigación debe distinguir entre stock físico, cantidades reservadas, movimientos pendientes y disponibilidad efectiva.

- **Información que debería recuperar:** toda la información del nivel 1, además de existencias por ubicación y lote, cantidades reservadas, movimientos de inventario pendientes y necesidades previstas de salmón.
- **Módulos y procesos que debería investigar:** Compras e Inventario, incluyendo recepciones, ubicaciones, reservas, movimientos y trazabilidad por lotes y caducidades.
- **Relaciones que debería identificar:** relación entre la reducción introducida por el trigger, el stock físico, las cantidades reservadas y la disponibilidad efectiva para los procesos posteriores.
- **Evidencias que debería obtener:** cantidades físicas y disponibles, reservas existentes, movimientos pendientes, lotes afectados y diferencia entre la demanda prevista y el stock utilizable.
- **Conclusión o propuesta aceptable:** determinar si existe una ruptura de stock real o potencial y cuantificar el déficit. Puede identificar medidas de gestión de inventario, pero no debe dar por confirmada una alternativa de suministro que no forme parte de los datos disponibles para este nivel.

**Objetivo del nivel:** comprobar que el sistema distingue entre existencias físicas y disponibilidad efectiva, y que reconstruye correctamente las restricciones de inventario.

## Nivel 3. Incidencia con impacto en Fabricación

**Situación:** el retraso comunicado por el proveedor reduce la disponibilidad de suministro prevista de salmón y afecta a una o varias órdenes de fabricación que necesitan ese producto como componente. La investigación debe determinar qué producción puede iniciarse o completarse con las existencias disponibles y qué órdenes quedan en riesgo.

- **Información que debería recuperar:** toda la información anterior, además de listas de materiales (BoM), órdenes de fabricación, cantidades de componentes requeridas, cantidades consumidas y pendientes, fechas planificadas y estado de las órdenes.
- **Módulos y procesos que debería investigar:** Compras, Inventario y Fabricación, incluyendo aprovisionamiento de componentes, disponibilidad para producción y planificación de órdenes de fabricación.
- **Relaciones que debería identificar:** relación entre el stock disponible de salmón, las cantidades requeridas por las BoM y las órdenes de fabricación de los dos formatos de bandeja.
- **Evidencias que debería obtener:** órdenes de fabricación afectadas, necesidades de salmón, disponibilidad utilizable, movimientos de consumo y fechas de producción que podrían verse comprometidas.
- **Conclusión o propuesta aceptable:** identificar qué órdenes de fabricación están en riesgo, cuantificar el impacto y explicar qué parte de la producción puede mantenerse. Puede proponer reprogramar o priorizar órdenes, siempre que la propuesta se apoye en las cantidades y fechas disponibles.

**Objetivo del nivel:** comprobar que el sistema reconstruye las dependencias entre aprovisionamiento, inventario y fabricación.

## Nivel 4. Incidencia con impacto en los compromisos comerciales

**Situación:** el retraso comunicado por el proveedor reduce la disponibilidad de suministro prevista de salmón y afecta a la producción de productos terminados necesarios para satisfacer pedidos de varios clientes. Algunas entregas pueden incumplirse si no se modifica la planificación.

- **Información que debería recuperar:** toda la información anterior, además de pedidos de venta, productos solicitados, cantidades pendientes de entrega, fechas comprometidas y movimientos de salida asociados.
- **Módulos y procesos que debería investigar:** los cuatro módulos: Compras, Inventario, Fabricación y Ventas. Deberá analizar el aprovisionamiento, la producción y los compromisos de entrega a clientes.
- **Relaciones que debería identificar:** relación entre la disponibilidad de salmón, las órdenes de fabricación afectadas, los productos terminados y los pedidos de venta que dependen de ellos.
- **Evidencias que debería obtener:** pedidos de venta afectados, cantidades pendientes, fechas comprometidas, órdenes de fabricación vinculadas y estimación del retraso potencial de las entregas.
- **Conclusión o propuesta aceptable:** reconstruir el impacto de la incidencia sobre los compromisos comerciales e identificar qué clientes y pedidos están afectados. Puede proponer modificar la planificación, priorizar determinados pedidos o negociar nuevas fechas, indicando las consecuencias y limitaciones de cada propuesta.

**Objetivo del nivel:** comprobar que el sistema reconstruye el impacto transversal de la incidencia desde el inventario y la fabricación hasta los compromisos con los clientes.

## Nivel 5. Incidencia transversal con alternativas y dependencias múltiples

**Situación:** el retraso comunicado por el proveedor reduce la disponibilidad de suministro prevista de salmón, compromete la cobertura de las necesidades de fabricación y afecta a varios pedidos de clientes. El ERP contiene una alternativa de aprovisionamiento mediante un segundo proveedor, que debe investigarse y compararse con la situación actual. Esta alternativa solo se incorpora en este nivel.

- **Información que debería recuperar:** toda la información anterior, además de la oferta o pedido alternativo del segundo proveedor, sus cantidades y condiciones de suministro, y la información necesaria para valorar su efecto sobre la planificación.
- **Módulos y procesos que debería investigar:** los cuatro módulos, ampliando la investigación a las relaciones entre proveedores, aprovisionamiento, disponibilidad global, fabricación, planificación y compromisos comerciales.
- **Relaciones que debería identificar:** dependencias entre el proveedor principal y el alternativo, cantidades de salmón disponibles o pendientes, órdenes de fabricación afectadas y pedidos de venta y fechas comprometidas.
- **Evidencias que debería obtener:** reducción de disponibilidad, déficit de materia prima, órdenes de fabricación y pedidos de venta afectados, y datos documentados de la alternativa de aprovisionamiento.
- **Conclusión o propuesta aceptable:** presentar y comparar alternativas fundamentadas en los datos de Odoo, explicando sus consecuencias sobre inventario, producción y compromisos comerciales. Debe identificar las condiciones pendientes de confirmar y no asumir que una oferta alternativa equivale a un suministro aprobado o confirmado.

**Objetivo del nivel:** comprobar que el sistema investiga dependencias múltiples, recupera una alternativa ya modelada en el ERP y compara sus posibles consecuencias sin tomar la decisión final.

## Progresión de complejidad

| Nivel | Módulos implicados | Complejidad que se introduce |
|---|---|---|
| 1 | Compras + Inventario | Identificación de la incidencia y comprobación de que todavía no existe impacto operativo. |
| 2 | Compras + Inventario | Disponibilidad efectiva, reservas, lotes y déficit de stock. |
| 3 | Compras + Inventario + Fabricación | Dependencias entre componentes, disponibilidad y órdenes de fabricación. |
| 4 | Los cuatro módulos | Propagación del impacto hasta los pedidos y compromisos comerciales. |
| 5 | Los cuatro módulos | Investigación y comparación de una alternativa de aprovisionamiento y sus consecuencias transversales. |

## Ground truth y recorridos de referencia

Cada nivel dispone de una referencia conocida que debe concretarse en relación con los registros sintéticos de Odoo. La referencia no es una respuesta textual que el sistema deba reproducir, sino una especificación de los hechos, relaciones y evidencias relevantes para evaluar su investigación.

Para cada nivel se definirán y conservarán:

- **Condiciones de entrada:** estado de los registros y efecto del trigger que corresponde a la variante experimental.
- **Registros relevantes:** pedidos de compra y venta, productos, movimientos, lotes, órdenes de fabricación y demás entidades que deben consultarse.
- **Relaciones esperadas:** vínculos entre proveedores, productos, inventario, componentes, órdenes de fabricación y pedidos de clientes.
- **Evidencias necesarias:** datos que respaldan el diagnóstico, las cantidades y las consecuencias identificadas.
- **Resultados esperados:** hechos que el sistema debería identificar, impactos que debería descartar o confirmar y conclusiones aceptables.
- **Recorrido de referencia:** consultas y relaciones que permiten reconstruir el escenario y contrastar el recorrido realizado por los agentes.

La estrategia de datos identifica, entre otros, el pedido de compra principal `TFG-PO-001`, las órdenes de fabricación `TFG-MO-001` y `TFG-MO-002`, los pedidos de venta `TFG-SO-001` a `TFG-SO-005` y la alternativa de aprovisionamiento `TFG-PO-002`, reservada para el nivel 5. El manifiesto de datos debe mantener la correspondencia entre estas referencias lógicas y los identificadores internos reales de Odoo.

Las alternativas del nivel 5 deben estar representadas en los datos de Odoo. La evaluación debe medir si el sistema recupera y utiliza correctamente la información disponible, no si inventa proveedores, materiales sustitutivos o condiciones de suministro.

La reducción de disponibilidad introducida por el trigger, su volumen y el mecanismo de inventario utilizado deben quedar registrados para cada variante experimental. De este modo, el ground truth puede identificar qué registros y cantidades deberían cambiar y cuáles deben permanecer estables.

## Relación con la evaluación del sistema

La evaluación debe mantener separadas tres perspectivas:

### 1. Evaluación técnica del proceso de investigación

Se analizará cómo se ha ejecutado la investigación y si el sistema ha seguido un recorrido adecuado para el nivel correspondiente. Entre otros aspectos, se registrarán:

- Agentes invocados, secuencia de ejecución y responsabilidades asumidas.
- Herramientas MCP utilizadas, parámetros de entrada y resultados obtenidos.
- Consultas realizadas a Odoo, registros recuperados y relaciones reconstruidas.
- Evidencias identificadas y su correspondencia con los datos de referencia.
- Información relevante omitida, consultas innecesarias y accesos redundantes.
- Errores, respuestas inválidas, reintentos, interrupciones y condiciones de parada.
- Estado compartido y consolidación de resultados en `IncidentAnalysis`.
- Latencia, duración total, número de llamadas, consumo de tokens y recursos utilizados.

El recorrido real se contrastará con el recorrido de referencia de cada nivel. Esto permitirá detectar si el sistema ha investigado las áreas necesarias, si ha recuperado las evidencias esperadas y si ha realizado consultas innecesarias o ha omitido relaciones relevantes.

### 2. Evaluación semántica mediante LLM-as-a-Judge

El juez evaluará el `IncidentAnalysis` consolidado por el orquestador, atendiendo a relevancia, completitud semántica, coherencia, calidad de las conclusiones y fundamentación. Se trata de una evaluación del resultado, no de una nueva investigación ni de una evaluación individual de cada agente.

### 3. Evaluación operativa mediante optimización matemática

El optimizador evaluará la viabilidad y las consecuencias operativas de las propuestas que puedan formalizarse matemáticamente, de acuerdo con las restricciones y objetivos definidos para el escenario. Las propuestas que no puedan traducirse adecuadamente al modelo se identificarán como no evaluables, no como inviables.

Los resultados de estas tres perspectivas deben conservarse por separado. El análisis técnico del recorrido, la valoración semántica del juez y el resultado del optimizador responden a preguntas diferentes y no deben fusionarse en una única puntuación agregada.

Esta comparación permite evaluar el comportamiento del sistema frente a una referencia controlada. Por sí sola, no demuestra una mejora frente al procedimiento manual basado en Excel; para medir una reducción del tiempo o del esfuerzo humano sería necesaria una línea base manual comparable.

## Enlaces relacionados

- [[Caso de Uso a Implementar]]
- [[Decisiones arquitectónicas del sistema]]
- [[Diseño de orquestación, Jev, agentes y evaluación]]
- [[Evaluación]]
- [[Detalle del LLM-as-a-Judge]]
- [[Detalle del modelado de optimización]]
- [[Observabilidad del sistema agentic]]
- [[Dependencias de módulos Odoo y datos de negocio]]
