---
type: referencia
area: trazabilidad-evaluacion
status: proposed
project: TFG Odoo Agentic AI
tags:
  - evaluacion/llm-as-a-judge
  - evaluacion/optimizacion-matematica
  - evaluacion/propuestas
  - evaluacion/ground-truth
  - supply-chain/incidencias
---

# Evaluación

## Objetivo y enfoque

Los cinco niveles de complejidad y sus recorridos de referencia se definen en [[Escenarios de evaluación - cinco niveles de complejidad]]. La construcción de los datos sintéticos en Odoo se documenta en [[Estrategia de datos de prueba]].

La evaluación del sistema no debería limitarse a comprobar si los agentes recuperan correctamente los registros de Odoo o si identifican los módulos afectados. También debe determinar si son capaces de construir un diagnóstico coherente y formular propuestas operativas que se deriven de la información investigada.

El aspecto central es la relación lógica y suficientemente fundamentada entre tres elementos:

1. **Evidencias:** datos y registros recuperados de Odoo, con referencias que permitan verificarlos.
2. **Conclusiones:** interpretación de las evidencias y explicación de cómo se relacionan con la incidencia.
3. **Propuestas operativas:** medidas planteadas para responder a la incidencia, justificadas a partir de las conclusiones y de las restricciones del negocio.

El evaluador debe determinar si existe una relación lógica y suficientemente fundamentada entre estos elementos. No basta con que la propuesta parezca razonable de forma aislada: debe apoyarse en evidencias pertinentes, responder al diagnóstico y tener en cuenta las condiciones operativas conocidas.

Se plantean dos vías complementarias para evaluar esta calidad:

- **Evaluación semántica mediante LLM-as-a-Judge:** valorar la relevancia, completitud, coherencia y fundamentación del análisis y de las propuestas.
- **Evaluación operativa mediante optimización matemática:** disponer de un modelo matemático que actúe como referencia independiente para contrastar la viabilidad y el rendimiento de las propuestas operativas.

La primera vía evalúa principalmente la calidad del razonamiento expresado y de las relaciones establecidas. La segunda permite contrastar cuantitativamente las consecuencias de las decisiones propuestas. Ninguna sustituye a la otra.

## 1. Evaluación semántica: LLM-as-a-Judge

### 1.1. Concepto

LLM-as-a-Judge consiste en utilizar un modelo de lenguaje como evaluador de las respuestas generadas por el sistema. En lugar de limitarse a comprobar coincidencias exactas entre una respuesta y una referencia, el modelo evaluador analiza el contenido mediante una rúbrica definida previamente.

En este TFG, el evaluador recibiría, como mínimo:

- La descripción y el contexto de la incidencia.
- Las evidencias recuperadas por los agentes, incluyendo las referencias a los registros de Odoo.
- Las conclusiones elaboradas por el orquestador.
- Las propuestas operativas presentadas.
- La información de referencia del escenario (*ground truth*) y los criterios de evaluación aplicables.

El evaluador devolvería una valoración estructurada por dimensiones, acompañada de justificaciones breves que permitan entender la puntuación asignada.

Conviene mantener separado el modelo evaluador del modelo o los agentes evaluados, siempre que los recursos disponibles lo permitan. Esta separación reduce algunos riesgos de autoevaluación, aunque no elimina los sesgos propios de los modelos de lenguaje.

### 1.2. Dimensiones de evaluación

La rúbrica debería centrarse en la calidad de las conclusiones y propuestas y, especialmente, en la relación entre evidencias, conclusiones y acciones planteadas.

| Dimensión | Qué se evalúa |
|---|---|
| Relevancia | Si las evidencias, conclusiones y propuestas responden a la incidencia concreta y evitan información accesoria. |
| Completitud semántica | Si se consideran los factores necesarios para comprender el impacto de la incidencia y formular una respuesta suficientemente completa. |
| Coherencia | Si las conclusiones se derivan de las evidencias y si las propuestas son consistentes con dichas conclusiones. |
| Calidad de las conclusiones | Si el diagnóstico identifica correctamente el problema, sus consecuencias y las áreas o procesos afectados. |
| Fundamentación | Si las afirmaciones y propuestas están respaldadas por evidencias verificables y si se explicitan las incertidumbres o los datos que faltan. |

Estas dimensiones permiten evaluar tanto cada elemento por separado como las conexiones entre ellos. Por ejemplo, una propuesta puede ser operativamente plausible, pero recibir una valoración baja en fundamentación si no existe evidencia de que el proveedor alternativo dispone realmente de la materia prima.

### 1.3. Evaluar la cadena evidencias → conclusiones → propuestas

La evaluación debería prestar especial atención a la trazabilidad lógica del análisis:

- **Evidencias → conclusiones:** comprobar que las conclusiones se desprenden de los datos recuperados y que no se introducen afirmaciones sin respaldo.
- **Conclusiones → propuestas:** comprobar que las medidas propuestas responden al problema diagnosticado y no contradicen las conclusiones.
- **Evidencias → propuestas:** comprobar que las acciones tienen respaldo suficiente en los datos disponibles y respetan las restricciones conocidas.

Ejemplo aplicado al escenario de la empresa de sushi:

1. **Evidencias:** el proveedor comunica un retraso en la entrega de salmón; las existencias disponibles no cubren las necesidades de producción; determinadas órdenes de fabricación requieren ese ingrediente.
2. **Conclusión:** existe riesgo de que las órdenes de fabricación afectadas no puedan completarse según la planificación prevista.
3. **Propuestas:** consultar la disponibilidad de un proveedor alternativo, priorizar órdenes de fabricación o reprogramar la producción y las entregas comerciales afectadas.

El evaluador debe comprobar que las evidencias respaldan el riesgo identificado y que las propuestas responden a ese riesgo. También debe detectar saltos lógicos: por ejemplo, recomendar una compra alternativa sin haber comprobado que existe un proveedor disponible, que puede suministrar la cantidad necesaria o que su plazo de entrega resulta útil.

### 1.4. Formato y escala de valoración

Como punto de partida, puede utilizarse una escala ordinal de 0 a 2 para cada dimensión:

| Puntuación | Interpretación |
|---|---|
| 0 | Insuficiente: la dimensión no se cumple, presenta errores relevantes o carece de respaldo. |
| 1 | Parcial: se cumple de forma incompleta, con omisiones o justificaciones débiles. |
| 2 | Adecuado: se cumple de forma consistente y suficientemente fundamentada. |

Con cinco dimensiones, la puntuación agregada tendría un máximo de 10 puntos. Esta escala es una propuesta inicial y deberá ajustarse durante el diseño experimental. También se podría ponderar cada dimensión si se considera que la fundamentación y la coherencia deben tener más peso que otros aspectos.

El resultado debería conservar, además de la puntuación, una justificación breve por dimensión y las referencias a las evidencias utilizadas. Una salida estructurada podría incluir:

- Puntuación por dimensión.
- Justificación concisa de cada puntuación.
- Evidencias o referencias que respaldan la valoración.
- Contradicciones, omisiones o saltos lógicos detectados.
- Incertidumbres o información adicional necesaria.

No se pretende almacenar ni evaluar el razonamiento interno (*chain-of-thought*) de los agentes. La evaluación se limitará a las conclusiones, las propuestas y las justificaciones concisas y verificables que el sistema exponga como resultado.

### 1.5. Ventajas y limitaciones

**Ventajas**

- Permite evaluar aspectos semánticos que no se pueden medir adecuadamente mediante coincidencias exactas.
- Puede valorar la calidad de las conclusiones y propuestas, no solo la recuperación de información.
- Permite aplicar una rúbrica homogénea a los cinco niveles de complejidad.
- Facilita identificar errores de interpretación, omisiones y relaciones poco fundamentadas.

**Limitaciones y precauciones**

- El modelo evaluador también puede cometer errores o aceptar afirmaciones incorrectas.
- Puede presentar sesgos relacionados con la extensión, el estilo o el orden de presentación de las respuestas.
- Las puntuaciones pueden variar entre ejecuciones o modelos.
- Un modelo puede considerar convincente una explicación que no esté respaldada por los datos.
- La evaluación tiene un coste adicional de inferencia y puede aumentar la latencia experimental.

Por estos motivos, el LLM-as-a-Judge no debería utilizarse como única referencia. Será necesario contrastar sus valoraciones con una evaluación humana sobre una muestra de resultados, comprobar el grado de acuerdo entre ambos evaluadores y analizar la estabilidad de las puntuaciones. La rúbrica, las instrucciones del evaluador y la configuración del modelo deberán mantenerse constantes durante los experimentos para favorecer la reproducibilidad.

## 2. Evaluación operativa mediante optimización matemática

### 2.1. Concepto

La segunda vía consiste en disponer de un modelo matemático que represente las decisiones operativas relevantes del escenario y permita contrastar las propuestas generadas por los agentes.

La optimización matemática no evalúa directamente la calidad del lenguaje ni determina si una conclusión está semánticamente bien formulada. Su función es distinta: permite comprobar si una propuesta es viable bajo unas restricciones definidas y comparar sus consecuencias con las de otras alternativas.

La idea es utilizar el modelo como una referencia cuantitativa independiente. De esta forma, las propuestas de los agentes no se valorarían únicamente por su plausibilidad o por la opinión de un evaluador, sino también por su comportamiento frente a un problema de decisión formalizado.

El modelo matemático debe construirse a partir de los datos y las reglas operativas del escenario. No debería incorporar información que los agentes no tengan disponible cuando se evalúa su propuesta, salvo que se utilice expresamente como referencia experimental.

### 2.2. Ejemplo aplicado al escenario de sushi

Ante una incidencia de falta o retraso de salmón, los agentes podrían plantear distintas alternativas:

- Realizar una compra a un proveedor alternativo.
- Priorizar determinadas órdenes de fabricación.
- Reprogramar la producción.
- Redistribuir las existencias disponibles.
- Retrasar o renegociar determinados pedidos de venta.

Cada alternativa puede tener consecuencias diferentes sobre el coste de aprovisionamiento, la producción, los plazos de entrega y los compromisos con los clientes.

Un modelo de optimización podría representar las decisiones relevantes y buscar la combinación que minimice el impacto operativo, respetando las restricciones del escenario.

### 2.3. Formulación conceptual del modelo

Una primera aproximación podría utilizar programación lineal entera mixta (*Mixed-Integer Linear Programming*, MILP). Este tipo de modelo permite combinar variables continuas —por ejemplo, cantidades de materia prima o producción— y variables binarias —por ejemplo, seleccionar o no un proveedor alternativo—.

La formulación definitiva dependerá de las decisiones que se quieran representar y de los datos disponibles. A nivel conceptual, se pueden identificar los siguientes elementos:

**Variables de decisión**

- Cantidad de materia prima que se solicita a cada proveedor.
- Cantidad que se asigna a cada orden de fabricación.
- Cantidad de producto terminado que se fabrica en cada periodo.
- Órdenes de fabricación que se priorizan o reprograman.
- Pedidos de venta que se sirven total o parcialmente en cada fecha.
- Uso o no de determinadas alternativas de aprovisionamiento.

**Función objetivo**

Una función objetivo ilustrativa podría minimizar el impacto operativo total:

\[
\min Z = c_1 C + c_2 R + c_3 P
\]

Donde:

- \(C\): coste adicional de aprovisionamiento y operación.
- \(R\): retraso o incumplimiento de las entregas comprometidas.
- \(P\): producción no satisfecha respecto a la demanda planificada.
- \(c_1, c_2, c_3\): pesos que representan la importancia relativa de cada componente.

Los pesos deben definirse y justificarse. Una ponderación diferente puede producir soluciones distintas, por lo que la interpretación del resultado depende de las prioridades incorporadas en la función objetivo.

**Restricciones**

El modelo podría incluir, entre otras:

- Disponibilidad de materias primas, teniendo en cuenta existencias y cantidades que pueden recibirse de los proveedores.
- Necesidades de componentes derivadas de las listas de materiales (BoM).
- Capacidad de fabricación por periodo.
- Cantidades y fechas de aprovisionamiento.
- Cantidades pendientes y fechas comprometidas de los pedidos de venta.
- Compatibilidad entre las decisiones de producción y las necesidades de materiales.
- Restricciones de uso de proveedores o alternativas, cuando estén definidas en el escenario.

La formulación debe reflejar las condiciones reales del caso de prueba. Por ejemplo, una alternativa de aprovisionamiento no puede considerarse viable si su fecha de llegada es posterior al momento en que se necesita el ingrediente.

### 2.4. Uso del modelo como referencia de evaluación

Una vez formalizado, el modelo puede utilizarse para evaluar las propuestas de los agentes mediante un proceso como el siguiente:

1. Los agentes investigan la incidencia y recuperan la información necesaria de Odoo.
2. El orquestador consolida las evidencias, formula las conclusiones y genera una o varias propuestas.
3. Las propuestas se traducen a las variables y decisiones del modelo matemático, cuando su contenido sea formalizable.
4. Se comprueba si cada propuesta satisface las restricciones operativas.
5. Se compara su resultado con la solución de referencia obtenida por el optimizador.
6. Se registran las diferencias y se analizan las causas: inviabilidad, mayor coste, retrasos adicionales, producción no satisfecha u otras consecuencias.

Por tanto, el modelo puede actuar como evaluador independiente sin formar parte del flujo de generación de propuestas de los agentes. Esta separación permite estudiar la calidad operativa de las propuestas sin modificar inicialmente la arquitectura multiagente.

La comparación solo será válida si las propuestas de los agentes y el optimizador utilizan los mismos datos, horizonte temporal, restricciones y criterios de coste. También será necesario definir cómo se traducen las propuestas expresadas en lenguaje natural a decisiones formalizadas, evitando que esa traducción introduzca supuestos que favorezcan o perjudiquen artificialmente al sistema evaluado.

### 2.5. Métricas operativas posibles

El modelo permitiría obtener indicadores cuantitativos para complementar la evaluación semántica:

| Métrica | Qué permite evaluar |
|---|---|
| Viabilidad | Si la propuesta respeta todas las restricciones del modelo. |
| Coste operativo | Coste total de la alternativa propuesta, según los componentes definidos en la función objetivo. |
| Retraso de entregas | Retraso total o ponderado de los pedidos de venta afectados. |
| Producción satisfecha | Proporción de la producción planificada que puede completarse. |
| Demanda satisfecha | Cantidad o proporción de pedidos de venta que se pueden atender dentro de los plazos establecidos. |
| Diferencia respecto al óptimo | Distancia entre el resultado de la propuesta y el de la mejor solución encontrada por el optimizador, cuando ambos sean comparables. |
| Robustez | Comportamiento de la propuesta ante variaciones controladas de disponibilidad, retrasos o demanda. |

Si se utiliza un MILP y se dispone de una solución óptima o de una cota suficientemente buena, puede calcularse una diferencia relativa (*optimality gap*) entre la solución evaluada y la referencia. Su uso requiere que ambas soluciones estén expresadas en las mismas variables y se valoren con la misma función objetivo. Si la propuesta no se puede traducir a una solución comparable, esta métrica no sería aplicable.

### 2.6. Ventajas y limitaciones

**Ventajas**

- Introduce una referencia cuantitativa e independiente para evaluar propuestas operativas.
- Permite comprobar la viabilidad de las acciones frente a restricciones explícitas.
- Facilita comparar alternativas con criterios homogéneos.
- Permite medir consecuencias sobre costes, producción y entregas.
- Puede revelar propuestas aparentemente razonables que no son factibles o que generan un impacto operativo elevado.

**Limitaciones y precauciones**

- El optimizador solo evalúa los factores que se han incluido en el modelo. Si faltan restricciones, costes o condiciones relevantes, la solución puede ser poco representativa.
- Una solución óptima es óptima respecto a la función objetivo y las restricciones definidas; no garantiza que sea la mejor decisión empresarial en términos globales.
- No todas las propuestas expresadas en lenguaje natural pueden traducirse directamente a variables matemáticas.
- La construcción y validación del modelo requiere datos operativos consistentes y supuestos explícitos.
- El resultado puede ser sensible a los pesos de la función objetivo y a los parámetros utilizados.
- El modelo no sustituye la evaluación de la fundamentación: una propuesta puede ser viable matemáticamente y, aun así, no estar justificada por las evidencias que los agentes han recuperado.

Por tanto, la optimización matemática debe entenderse como una referencia para contrastar la dimensión operativa de las propuestas, no como un juez universal de su calidad.

### 2.7. Posibles niveles de integración

Se pueden distinguir tres formas de utilizar el optimizador:

1. **Evaluador independiente:** recibe las propuestas de los agentes y las contrasta con el modelo, sin intervenir en su generación. Es la opción que permite mantener separadas la generación y la evaluación.
2. **Generador de alternativas:** además de evaluar las propuestas, el optimizador calcula otras alternativas viables y permite compararlas con las formuladas por los agentes.
3. **Componente integrado en la generación:** el orquestador consulta el optimizador durante la elaboración de propuestas y utiliza sus resultados para construir o mejorar las recomendaciones.

Como punto de partida para la POC, la primera opción parece la más acotada: permite estudiar si las propuestas de los agentes son viables y cómo se comparan con una referencia matemática, sin ampliar inicialmente la arquitectura con un componente de optimización que participe en la toma de decisiones.

La elección entre estos niveles queda pendiente de concretar.

### 2.8. Diferencia respecto a la validación determinista y el ground truth

La optimización matemática y la validación determinista basada en *ground truth* evalúan aspectos distintos del sistema:

- **Validación determinista y ground truth:** comprueba la corrección factual de la investigación. Contrasta si los agentes han identificado los pedidos de compra relevantes, calculado correctamente el déficit de materia prima, localizado las órdenes de fabricación afectadas, reconstruido las relaciones con los pedidos de venta y utilizado cantidades y fechas correctas. La referencia se obtiene de los datos de Odoo y de criterios de negocio definidos previamente.
- **Optimización matemática:** evalúa la calidad operativa de las propuestas. Comprueba si las medidas planteadas son viables bajo las restricciones del escenario y permite comparar sus consecuencias en términos de costes, producción y cumplimiento de entregas.

Aplicado al escenario del salmón, el *ground truth* permitiría verificar que el agente ha identificado correctamente un déficit de 1.800 kg y las órdenes y pedidos afectados. El optimizador, en cambio, permitiría analizar si comprar a un proveedor alternativo, reprogramar la producción o priorizar determinados pedidos constituye una solución viable y qué impacto tendría cada alternativa.

En síntesis, el *ground truth* evalúa la **corrección del diagnóstico**, mientras que la optimización matemática evalúa la **calidad de la solución operativa**. Son mecanismos complementarios: una propuesta puede partir de un diagnóstico correcto y ser operativamente deficiente, o ser matemáticamente viable y estar mal fundamentada porque la investigación no identificó correctamente la incidencia.

## 3. Evaluación híbrida y complementaria

Las dos vías responden a preguntas diferentes y deberían utilizarse de forma complementaria:

| Aspecto evaluado | LLM-as-a-Judge | Optimización matemática |
|---|---|---|
| Relevancia de la respuesta | Sí | No directamente |
| Completitud semántica | Sí | No directamente |
| Coherencia entre evidencias y conclusiones | Sí | No directamente |
| Fundamentación de las conclusiones | Sí, contrastando las justificaciones con las evidencias | No por sí sola |
| Coherencia entre conclusiones y propuestas | Sí | Parcialmente, si la propuesta se formaliza |
| Viabilidad operativa | Puede detectar problemas de forma semántica, pero no sustituye la comprobación formal | Sí, respecto a las restricciones modeladas |
| Comparación cuantitativa de alternativas | Limitada | Sí |
| Costes, retrasos y producción satisfecha | Puede valorar la explicación, no calcularlos con garantías | Sí, si se incorporan al modelo |

En consecuencia, una propuesta podría obtener una valoración semántica alta y, sin embargo, resultar inviable al contrastarla con el optimizador. También podría ocurrir lo contrario: una alternativa matemáticamente viable y eficiente podría estar mal fundamentada porque los agentes no han identificado correctamente la causa de la incidencia o no han aportado evidencias suficientes.

La evaluación conjunta permitiría distinguir estos casos y ofrecer una valoración más completa de la calidad del sistema.

### 3.1. Presentación conjunta y decisión humana

En la POC, los resultados de la evaluación se presentarán conjuntamente en Streamlit, pero se mantendrán diferenciados para que el usuario pueda interpretar cada perspectiva:

1. **Recomendaciones del orquestador:** el contenido de IncidentAnalysis, con el diagnóstico, las evidencias y las propuestas operativas.
2. **Veredicto del LLM-as-a-Judge:** la valoración semántica de IncidentAnalysis, con las puntuaciones por dimensión, sus justificaciones y los problemas o carencias detectados.
3. **Resultado del modelado de optimización:** la evaluación cuantitativa de las propuestas que puedan formalizarse, incluyendo viabilidad, restricciones y consecuencias operativas como costes, producción y entregas.

El flujo previsto es que el orquestador complete y consolide IncidentAnalysis y, a continuación, invoque los dos componentes externos de evaluación antes de presentar el conjunto en la interfaz. El juez recibe el resultado consolidado para evaluarlo semánticamente; el optimizador recibe las propuestas formalizables junto con los datos, el horizonte y las restricciones del escenario necesarios para contrastarlas.

Los evaluadores no son agentes especializados adicionales: no investigan la incidencia, no consultan Odoo como parte de la investigación multiagente ni coordinan el trabajo de los agentes. Tampoco sustituyen ni modifican automáticamente las recomendaciones del orquestador. Sus resultados se incorporan como evaluaciones independientes y visibles junto al análisis original.

La interfaz no debe reducir las tres perspectivas a una puntuación agregada ni presentar el veredicto de un evaluador como una autorización automática. Debe conservar el detalle suficiente para que la persona pueda consultar las evidencias, las justificaciones del juez y los resultados del optimizador, comprender posibles discrepancias y tomar la decisión final. Si una propuesta no puede traducirse adecuadamente a las variables del modelo, el optimizador deberá identificarla como **no evaluable** en lugar de clasificarla automáticamente como inviable.

Este diseño mantiene el enfoque *Human-in-the-loop*: el sistema investiga, analiza y evalúa; la persona interpreta los resultados y decide si acepta, rechaza o modifica las recomendaciones. En el alcance inicial, esa decisión no desencadena modificaciones automáticas en Odoo.

Las dos vías responden a preguntas diferentes y deberían utilizarse de forma complementaria:

| Aspecto evaluado | LLM-as-a-Judge | Optimización matemática |
|---|---|---|
| Relevancia de la respuesta | Sí | No directamente |
| Completitud semántica | Sí | No directamente |
| Coherencia entre evidencias y conclusiones | Sí | No directamente |
| Fundamentación de las conclusiones | Sí, contrastando las justificaciones con las evidencias | No por sí sola |
| Coherencia entre conclusiones y propuestas | Sí | Parcialmente, si la propuesta se formaliza |
| Viabilidad operativa | Puede detectar problemas de forma semántica, pero no sustituye la comprobación formal | Sí, respecto a las restricciones modeladas |
| Comparación cuantitativa de alternativas | Limitada | Sí |
| Costes, retrasos y producción satisfecha | Puede valorar la explicación, no calcularlos con garantías | Sí, si se incorporan al modelo |

En consecuencia, una propuesta podría obtener una valoración semántica alta y, sin embargo, resultar inviable al contrastarla con el optimizador. También podría ocurrir lo contrario: una alternativa matemáticamente viable y eficiente podría estar mal fundamentada porque los agentes no han identificado correctamente la causa de la incidencia o no han aportado evidencias suficientes.

La evaluación conjunta permitiría distinguir estos casos y ofrecer una valoración más completa de la calidad del sistema.

## 4. Otros mecanismos de apoyo a la evaluación

El LLM-as-a-Judge y la optimización matemática no eliminan la necesidad de contar con referencias objetivas y controles adicionales.

### 4.1. Ground truth y reglas deterministas

Cada uno de los cinco niveles de complejidad debe disponer de un *ground truth* definido previamente: registros relevantes, relaciones esperadas, evidencias necesarias, conclusiones aceptables y condiciones operativas del escenario.

Las reglas deterministas permiten comprobar aspectos concretos frente a esa referencia, como identificadores, cantidades, fechas, estados, módulos afectados y relaciones entre registros. Cuando corresponda, pueden calcularse precisión, recall y F1.

Estas comprobaciones son especialmente útiles para validar la exactitud de los datos y evitar que el evaluador semántico acepte afirmaciones que contradicen la información de Odoo.

### 4.2. Revisión humana

La revisión humana permite contrastar las valoraciones del LLM-as-a-Judge y examinar casos en los que la rúbrica no resuelva adecuadamente la calidad de una propuesta. También permite revisar si las restricciones y los objetivos del modelo matemático representan de forma razonable el escenario empresarial.

No es necesario que todas las ejecuciones reciban una revisión manual exhaustiva, pero sí conviene definir una muestra representativa y conservar los criterios de valoración para que la comparación sea reproducible.

### 4.3. Análisis estadístico

Si se realizan varias ejecuciones por nivel, se podrán analizar las puntuaciones obtenidas, su dispersión y la estabilidad de los resultados. También se podrán estudiar relaciones entre variables cuantificables, como número de consultas, evidencias recuperadas, errores, duración y puntuaciones de calidad.

Con solo cinco escenarios —uno por nivel— no habría una muestra suficiente para extraer conclusiones estadísticas sólidas. Sería necesario realizar varias ejecuciones controladas por escenario y distinguir la variabilidad entre ejecuciones de las diferencias entre niveles de complejidad.

### 4.4. Pruebas metamórficas

Las pruebas metamórficas permiten modificar de forma controlada una condición del escenario —por ejemplo, la cantidad de salmón disponible, el retraso del proveedor o la fecha de un pedido— y comprobar si el comportamiento del sistema cambia de forma coherente.

No requieren conocer de antemano la respuesta exacta a todas las variaciones, pero sí definir qué cambios deberían producirse. Por ejemplo, si disminuye la disponibilidad de salmón y el resto de condiciones permanece constante, no debería reducirse el déficit de materia prima calculado por el sistema.

Estas pruebas pueden ayudar a evaluar la robustez de las conclusiones y propuestas ante cambios en los datos.

## 5. Propuesta de enfoque para la POC

Como orientación inicial, la evaluación podría organizarse en varias capas:

1. **Exactitud de la información:** ground truth y reglas deterministas para comprobar los datos recuperados, los registros y las relaciones identificadas.
2. **Calidad semántica:** LLM-as-a-Judge para valorar relevancia, completitud, coherencia, calidad de las conclusiones y fundamentación de las propuestas, con contraste humano.
3. **Calidad operativa:** modelo de optimización matemática como referencia independiente para comprobar la viabilidad y comparar las consecuencias de las propuestas que puedan formalizarse.
4. **Robustez y reproducibilidad:** ejecuciones repetidas, análisis de variabilidad y pruebas metamórficas sobre los escenarios.

Este enfoque evita reducir la evaluación a una única puntuación. Permite distinguir si un resultado falla por recuperar datos incorrectos, interpretar mal las evidencias, formular una conclusión poco fundamentada o proponer una actuación operativamente inviable.

La propuesta es todavía conceptual. Antes de incorporarla como metodología definitiva será necesario concretar la rúbrica, determinar qué decisiones operativas se modelarán matemáticamente, definir los parámetros y restricciones del optimizador y establecer cómo se compararán sus resultados con las propuestas de los agentes.

## 6. Decisiones pendientes

1. Definir la rúbrica definitiva del LLM-as-a-Judge, incluida la escala, las posibles ponderaciones y el formato de salida.
2. Determinar cómo se seleccionará y configurará el modelo evaluador y cómo se medirá su acuerdo con la revisión humana.
3. Definir el alcance del modelo matemático: decisiones, variables, función objetivo, restricciones, horizonte temporal y datos de entrada.
4. Establecer qué propuestas podrán traducirse a variables matemáticas y cómo se evitarán supuestos adicionales durante esa traducción.
5. Definir el número de ejecuciones por escenario y el procedimiento de revisión humana para analizar la estabilidad de los resultados.
6. Concretar el diseño de la interfaz para mostrar las tres perspectivas, sus detalles y los casos no evaluables sin fusionar sus resultados.

## Enlaces relacionados

- [[MOC - Trazabilidad y Evaluación]]
- [[Relación entre Evaluación y HNDL]]
- [[Diseño de orquestación, Jev, agentes y evaluación]]
- [[Escenarios de evaluación - cinco niveles de complejidad]]
- [[Estrategia de datos de prueba]]
- [[Observabilidad del sistema agentic]]
- [[Persistencia de IncidentAnalysis]]
