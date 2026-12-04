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
---

# Posibles evoluciones a futuro

Este documento recoge posibles ampliaciones de la prueba de concepto que podrían abordarse en una fase posterior. Se trata de líneas de evolución, no de funcionalidades comprometidas para el alcance inicial del TFG.

## 3. Evaluador determinista independiente para la validación factual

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


## 4. Evaluación individual de las respuestas de los agentes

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

## Enlaces relacionados

- [[Evaluación]]
- [[MOC - Trazabilidad y Evaluación]]
- [[Estrategia de datos de prueba]]
- [[Diseño de orquestación, Jev, agentes y evaluación]]
