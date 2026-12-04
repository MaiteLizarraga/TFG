---
type: diseño
area: trazabilidad-evaluacion
status: proposed
project: TFG Odoo Agentic AI
tags:
  - arquitectura/orquestacion
  - arquitectura/human-in-the-loop
  - evaluacion/llm-as-a-judge
  - evaluacion/optimizacion-matematica
  - evaluacion/propuestas
---

# Relación entre Evaluación y HNDL

## 1. Objetivo y alcance

Este documento describe cómo se relacionan los mecanismos de evaluación semántica y operativa con el flujo de investigación multiagente definido mediante HNDL en el diseño del TFG.

La decisión de arquitectura es tratar el **LLM-as-a-Judge** y el **optimizador matemático** como componentes externos de evaluación invocados por el flujo, no como agentes especializados adicionales. Ambos reciben información una vez que el orquestador ha consolidado el resultado de la investigación. No participan en la coordinación de los agentes ni sustituyen sus responsabilidades.

La integración descrita es una propuesta de diseño para la POC, no una funcionalidad ya implementada. La ubicación concreta de las invocaciones deberá ajustarse a la semántica y a las capacidades reales de HNDL cuando se concrete su especificación técnica.

## 2. Responsabilidades diferenciadas

El sistema genera y evalúa tres resultados complementarios:

### 2.1. Recomendaciones del orquestador

Los agentes especializados investigan sus respectivos ámbitos funcionales y devuelven evidencias y resultados al orquestador. Este consolida la información en **IncidentAnalysis**, que constituye el resultado principal de la investigación.

Incluye, según el caso:
- Diagnóstico de la incidencia.
- Evidencias y referencias a los registros de Odoo.
- Conclusiones sobre causas, consecuencias y procesos afectados.
- Riesgos e incertidumbres identificados.
- Recomendaciones operativas y su justificación.

### 2.2. Veredicto del LLM-as-a-Judge

El Judge recibe el IncidentAnalysis consolidado y evalúa su calidad semántica mediante la rúbrica definida en [[Detalle del LLM-as-a-Judge]].

Valora, entre otros aspectos, la relevancia, la completitud semántica, la coherencia, la calidad de las conclusiones y su fundamentación. Presta especial atención a las relaciones entre evidencias, conclusiones y propuestas.

El resultado contiene puntuaciones, justificaciones concisas, referencias a evidencias, contradicciones, omisiones e información que no ha podido verificarse. No realiza una nueva investigación ni genera recomendaciones alternativas. Tampoco evalúa directamente la optimalidad matemática de las propuestas.

### 2.3. Resultado del modelado de optimización

El optimizador recibe las propuestas operativas que puedan formalizarse, junto con los datos del escenario, el horizonte temporal, los parámetros y las restricciones necesarios. Su función es contrastar la viabilidad y las consecuencias cuantitativas de las decisiones representadas en el modelo.

Puede informar, según el alcance de la formulación, sobre cumplimiento de restricciones, costes, producción satisfecha, demanda atendida y retrasos de entrega. No determina si el diagnóstico está semánticamente bien fundamentado ni si una recomendación se desprende de las evidencias.

Si una propuesta no puede traducirse de forma adecuada a las variables del modelo, el resultado debe identificarla como **no evaluable** y explicar la limitación. La falta de formalización no equivale a demostrar que la propuesta sea inviable.

El nivel de integración seleccionado para la POC es el de **evaluador independiente**: el optimizador no genera alternativas ni interviene en la elaboración de las recomendaciones del orquestador. Los otros niveles de integración quedan fuera del alcance inicial.

## 3. Ubicación en el flujo HNDL

La secuencia conceptual propuesta es:

1. Odoo activa el proceso mediante el mecanismo de entrada definido para la incidencia.
2. El flujo HNDL coordina la investigación a través del orquestador y los agentes especializados, según la arquitectura descrita en [[Diseño de orquestación, Jev, agentes y evaluación]].
3. Los agentes consultan la información autorizada de Odoo mediante las herramientas MCP y devuelven sus resultados al orquestador.
4. El orquestador consolida evidencias, conclusiones y recomendaciones en IncidentAnalysis.
5. Una vez finalizada la consolidación, el flujo invoca el LLM-as-a-Judge y el optimizador como evaluadores externos e independientes.
6. Los resultados de ambos evaluadores se asocian a la misma incidencia y a la ejecución concreta de IncidentAnalysis.
7. Streamlit presenta las tres perspectivas para su revisión por una persona.

El orden de invocación entre Judge y optimizador no tiene por qué ser secuencial: conceptualmente ambos pueden ejecutarse de forma independiente una vez disponible IncidentAnalysis y los datos requeridos por el modelo matemático. La condición importante es que ninguno evalúe una versión distinta o modificada de las recomendaciones sin que esa diferencia quede registrada.

La definición anterior sitúa la evaluación después de la generación del análisis y antes de su presentación. No presupone que HNDL tenga nodos, operadores o mecanismos específicos hasta validar su especificación. La integración concreta deberá respetar su semántica, en lugar de atribuirle responsabilidades no confirmadas.

## 4. Presentación en Streamlit: tres perspectivas

La interfaz debe permitir que el humano vea claramente los tres resultados, sin convertirlos en una única puntuación ni ocultar sus diferencias.

| Bloque de la interfaz | Contenido principal | Pregunta a la que responde |
|---|---|---|
| **1. Recomendaciones del orquestador** | Diagnóstico, evidencias, conclusiones, riesgos y propuestas de IncidentAnalysis. | ¿Qué ha investigado y qué recomienda el sistema? |
| **2. Veredicto del Judge** | Puntuaciones por dimensión, justificaciones, evidencias de respaldo, contradicciones y carencias detectadas. | ¿Está bien construido y fundamentado el análisis? |
| **3. Resultado de optimización** | Viabilidad, restricciones, costes, producción, demanda y entregas; o indicación de no evaluable cuando corresponda. | ¿Son operativamente viables las propuestas formalizadas y qué consecuencias tienen? |

Cada bloque debe permitir consultar el detalle que sustenta su resultado. En particular, el humano debe poder revisar las referencias a Odoo del análisis original, las justificaciones del Judge y los parámetros, restricciones y resultados relevantes del optimizador.

La presentación conjunta permite identificar discrepancias. Por ejemplo:
- Una recomendación puede estar bien fundamentada según el Judge, pero resultar inviable al contrastarla con las restricciones del optimizador.
- Una alternativa puede ser matemáticamente viable y eficiente, pero estar mal fundamentada porque el análisis no ha identificado correctamente la incidencia.
- El Judge puede detectar información insuficiente para justificar una recomendación, aunque el optimizador pueda evaluar una versión formalizada de esa decisión con los datos de referencia del escenario.

Estos resultados no deben interpretarse como contradicciones que haya que resolver automáticamente. Representan perspectivas distintas y aportan información para la revisión humana.

## 5. Papel del humano y límites de autonomía

La decisión final corresponde a la persona que revisa el resultado. La interfaz debe proporcionarle información suficiente para aceptar, rechazar o modificar las recomendaciones, pero no debe convertir las evaluaciones en una aprobación automática.

En el alcance inicial:
- El orquestador genera las recomendaciones; el Judge y el optimizador las evalúan desde perspectivas distintas.
- Ninguno de los evaluadores modifica automáticamente IncidentAnalysis.
- Ninguno ejecuta acciones en Odoo ni autoriza su ejecución.
- Una puntuación alta del Judge no garantiza la viabilidad operativa.
- Una solución viable del optimizador no demuestra que el diagnóstico sea correcto ni que esté respaldado por las evidencias.
- Una propuesta no evaluable matemáticamente no debe presentarse como inviable.
- La persona conserva la responsabilidad de interpretar los resultados y decidir qué hacer.

Este planteamiento es coherente con el enfoque *Human-in-the-loop* del TFG: el sistema amplía la información disponible para decidir, pero no sustituye el criterio humano ni elimina la supervisión.

## 6. Trazabilidad de las evaluaciones

Para poder interpretar y reproducir los resultados, las tres perspectivas deben quedar vinculadas a la misma incidencia y a la misma ejecución de IncidentAnalysis.

Como mínimo, conviene conservar:
- Identificador de la incidencia.
- Identificador o versión de IncidentAnalysis.
- Resultado original del orquestador.
- Resultado estructurado del Judge y versión de la rúbrica/configuración utilizada.
- Resultado del optimizador y versión del modelo, datos, horizonte y restricciones aplicados.
- Estado de cada evaluación: completada, error o no evaluable, según corresponda.
- Referencias temporales y de correlación necesarias para reconstruir la ejecución.

No se almacenará el *chain-of-thought* de los agentes, del orquestador ni de los evaluadores. Se conservarán resultados explícitos, evidencias, referencias, puntuaciones y justificaciones concisas que permitan auditar la ejecución.

## 7. Decisiones fijadas y aspectos pendientes

### Decisiones fijadas

1. El LLM-as-a-Judge y el optimizador son componentes externos de evaluación, no agentes especializados.
2. Ambos se invocan después de que el orquestador haya consolidado IncidentAnalysis.
3. El Judge evalúa el resultado consolidado, no las respuestas individuales de cada agente.
4. El optimizador actúa como evaluador independiente en la POC; no genera ni ajusta recomendaciones.
5. Streamlit presenta por separado las recomendaciones del orquestador, el veredicto del Judge y el resultado del optimizador.
6. Los evaluadores no modifican automáticamente las recomendaciones ni ejecutan acciones en Odoo.
7. La decisión final corresponde al humano.

### Aspectos pendientes

- Verificar la especificación y la semántica exactas de HNDL y concretar cómo representar en su flujo las invocaciones a los evaluadores.
- Definir el contrato de entrada y salida entre IncidentAnalysis, el Judge, el optimizador y Streamlit.
- Determinar cómo se traducirán las propuestas a variables del modelo y cómo se marcarán las propuestas no evaluables.
- Concretar el diseño de la interfaz y el nivel de detalle visible para cada resultado.
- Definir el mecanismo de persistencia y correlación de los resultados de evaluación.

## Enlaces relacionados

- [[MOC - Trazabilidad y Evaluación]]
- [[Evaluación]]
- [[Detalle del LLM-as-a-Judge]]
- [[Detalle del modelado de optimización]]
- [[Diseño de orquestación, Jev, agentes y evaluación]]
- [[Human-in-the-loop y rol del FDE]]
- [[Persistencia de IncidentAnalysis]]