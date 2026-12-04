---
type: note
area: trazabilidad-evaluacion
project: TFG Odoo Agentic AI
status: draft
tags:
  - tfg/evaluacion
  - evaluacion/llm-as-a-judge
  - evaluacion/rubrica
  - supply-chain/incidencias
---

# Detalle del LLM-as-a-Judge

## 1. Objeto de evaluación

El LLM-as-a-Judge se utilizará para evaluar la calidad semántica del resultado consolidado por el orquestador, representado mediante el objeto `IncidentAnalysis`. No se evaluarán de forma independiente las respuestas internas de PurchaseAgent, InventoryAgent, ManufacturingAgent o SalesAgent.

Esta decisión mantiene acotado el alcance de la prueba de concepto y sitúa la evaluación en el resultado que el sistema presenta como análisis de la incidencia. El juez valorará si el conjunto de evidencias, conclusiones y propuestas constituye una respuesta relevante, completa, coherente y suficientemente fundamentada.

El objeto de evaluación incluirá, por tanto, los elementos expuestos por el orquestador:

- Diagnóstico o resumen de la incidencia.
- Evidencias utilizadas para elaborar el análisis.
- Referencias a los registros de Odoo que respaldan esas evidencias.
- Conclusiones sobre las causas, el impacto y los procesos afectados.
- Propuestas operativas y su justificación.
- Incertidumbres, limitaciones o información que no haya podido obtenerse, cuando se indiquen.

El juez no evaluará el razonamiento interno (*chain-of-thought*) de los agentes ni del orquestador. Se limitará al contenido explícito de `IncidentAnalysis` y a la información de referencia que se le proporcione. El resultado de la evaluación será una valoración estructurada, no una nueva investigación de la incidencia ni una recomendación operativa adicional.

La evaluación individual de cada agente podría permitir localizar con mayor precisión el origen de un error, pero supondría instrumentar y evaluar cada respuesta intermedia. Se deja fuera del alcance inicial y se recoge como posible evolución futura.

## 2. Información de entrada

Para emitir una valoración fundamentada, el juez necesita recibir el análisis consolidado y el contexto suficiente para interpretarlo. Se propone organizar la entrada en los siguientes bloques.

### 2.1. Contexto de la incidencia

Descripción de la incidencia que debe analizarse y condiciones relevantes del escenario:

- Identificador y descripción de la incidencia.
- Tipo de incidencia y nivel de complejidad del escenario.
- Contexto operativo necesario para interpretar el caso.
- Horizonte temporal considerado, cuando afecte al análisis.
- Restricciones o reglas de negocio conocidas y relevantes.

Este bloque permite valorar si la respuesta aborda el problema planteado y no una situación distinta.

### 2.2. Evidencias y referencias de Odoo

Se proporcionarán las evidencias recuperadas durante la investigación, junto con referencias que permitan identificar su origen. Cada evidencia debería incluir, cuando corresponda:

- Identificador de la evidencia dentro de `IncidentAnalysis`.
- Modelo de Odoo al que pertenece el registro.
- Identificador del registro de Odoo.
- Campos o valores relevantes utilizados en el análisis.
- Contexto temporal o estado del registro, si resulta necesario.
- Relación con la incidencia o con otras evidencias.

Por ejemplo, una evidencia podría referirse a una línea de pedido de compra, una cantidad pendiente de recibir y una fecha prevista de recepción. Otra podría identificar una orden de fabricación que necesita salmón para su ejecución.

Las referencias deben ser suficientemente precisas para que una persona pueda localizar y revisar los registros. El juez no debe considerar que una afirmación es correcta únicamente porque incluya un identificador de Odoo: debe comprobar si la evidencia proporcionada respalda realmente la afirmación. Si no dispone del contenido del registro o de una referencia verificable, deberá señalar esa limitación en lugar de dar por válida la afirmación.

### 2.3. Conclusiones del orquestador

Se proporcionarán las conclusiones formuladas por el orquestador, diferenciando, cuando sea posible:

- Causa o naturaleza de la incidencia.
- Consecuencias sobre la disponibilidad de materiales.
- Órdenes de fabricación y procesos afectados.
- Impacto potencial sobre los pedidos de venta.
- Riesgos identificados y horizonte en el que pueden materializarse.
- Incertidumbres o aspectos que no se hayan podido determinar.

Esta separación facilita evaluar si las conclusiones responden a la incidencia, si cubren los aspectos relevantes y si se desprenden de las evidencias disponibles.

### 2.4. Propuestas operativas

El juez recibirá las propuestas formuladas por el orquestador y su justificación. Cuando sea posible, cada propuesta debería identificar:

- Acción recomendada.
- Problema o conclusión a la que responde.
- Evidencias que la respaldan.
- Condiciones necesarias para poder ejecutarla.
- Riesgos, limitaciones o información pendiente de confirmar.

Por ejemplo, recomendar una compra a un proveedor alternativo debería estar acompañado de la información disponible sobre su capacidad de suministro, cantidad y plazo. Si esos datos no se han investigado, el juez debería detectar que la propuesta está insuficientemente fundamentada, aunque la acción parezca razonable en abstracto.

El LLM-as-a-Judge no determinará por sí solo si la propuesta es matemáticamente óptima. Esa dimensión corresponde al modelo de optimización descrito en [[Detalle del modelado de optimización]].

### 2.5. Datos de referencia y criterios de evaluación

Siempre que estén disponibles, se incluirán los datos de referencia del escenario (*ground truth*), así como los criterios de negocio definidos para interpretarlos. Pueden incluir hechos esperados, relaciones relevantes, restricciones conocidas y aspectos que necesariamente deberían aparecer en un análisis adecuado.

El *ground truth* se utilizará como referencia para contrastar afirmaciones y omisiones concretas, no como una respuesta textual que el juez deba reproducir. El evaluador debe poder reconocer formulaciones distintas que expresen correctamente el mismo hecho.

La información de referencia deberá distinguirse claramente de las evidencias recuperadas por el sistema. Así se evita confundir lo que el sistema investigó con lo que se conoce externamente para evaluar el resultado. Si una referencia no está disponible para un caso, el juez deberá limitar su valoración a la información que efectivamente recibe y señalar las comprobaciones que no puede realizar.

## 3. Rúbrica de evaluación

Se propone una rúbrica de cinco dimensiones, con una escala ordinal de 0 a 2 puntos por dimensión. La puntuación máxima sería de 10 puntos.

| Dimensión | 0 — Insuficiente | 1 — Parcial | 2 — Adecuado |
|---|---|---|---|
| Relevancia | El análisis se desvía de la incidencia, incluye contenido irrelevante o propone acciones que no responden al problema. | Aborda la incidencia, pero contiene información accesoria o algunos elementos poco relacionados. | Se centra en la incidencia y selecciona información y acciones pertinentes. |
| Completitud semántica | Omite aspectos esenciales para comprender el impacto o responder a la incidencia. | Identifica los aspectos principales, pero deja lagunas relevantes o desarrolla algunos impactos de forma incompleta. | Cubre los aspectos necesarios para comprender el problema, sus impactos y las respuestas posibles, dentro de la información disponible. |
| Coherencia | Presenta contradicciones o conclusiones y propuestas que no se derivan de las evidencias y del diagnóstico. | La línea general es coherente, pero existen conexiones débiles, saltos lógicos o contradicciones menores. | Mantiene una relación lógica entre evidencias, conclusiones y propuestas, sin contradicciones relevantes. |
| Calidad de las conclusiones | El diagnóstico es incorrecto, confuso o no identifica el problema y sus consecuencias principales. | El diagnóstico es parcialmente correcto, pero impreciso o incompleto en la identificación de causas, impactos o procesos afectados. | El diagnóstico interpreta correctamente la incidencia y explica sus consecuencias relevantes con un nivel de precisión adecuado. |
| Fundamentación | Las afirmaciones o propuestas relevantes carecen de respaldo, contradicen las evidencias o presentan suposiciones como hechos. | Existe respaldo parcial, pero faltan referencias, justificaciones o condiciones importantes; algunas afirmaciones exceden la evidencia. | Las afirmaciones y propuestas relevantes están respaldadas por evidencias identificables; las hipótesis e incertidumbres se distinguen de los hechos. |

### 3.1. Criterios transversales

Además de asignar una puntuación por dimensión, el juez deberá prestar atención a tres relaciones:

- **Evidencias → conclusiones:** comprobar que las conclusiones se desprenden de los datos y que no se atribuyen causas, cantidades, estados o fechas que no estén respaldados.
- **Conclusiones → propuestas:** comprobar que las acciones responden al diagnóstico y que no contradicen las consecuencias identificadas.
- **Evidencias → propuestas:** comprobar que las acciones se apoyan en datos suficientes y que se reconocen las condiciones necesarias para ejecutarlas.

La rúbrica no debe premiar una respuesta por ser extensa, utilizar terminología técnica o presentar un estilo convincente. La puntuación debe depender del contenido, de su relación con la incidencia y de la evidencia disponible.

### 3.2. Interpretación de la puntuación

La suma de las cinco dimensiones permitirá obtener una puntuación descriptiva entre 0 y 10. En la primera versión no se propone asignar ponderaciones distintas: todas las dimensiones tendrán el mismo peso para mantener una interpretación sencilla.

La puntuación agregada no debe ocultar deficiencias importantes. Por ello, el resultado conservará siempre el desglose por dimensión y los problemas detectados. Una respuesta con una puntuación global relativamente alta podría contener, por ejemplo, una deficiencia grave de fundamentación que debe seguir siendo visible.

La escala y sus descriptores son una propuesta inicial. Deberán revisarse mediante ejemplos representativos y una comparación con valoraciones humanas antes de utilizarlos como criterio definitivo del experimento.

## 4. Funcionamiento del evaluador

El LLM-as-a-Judge se ejecutaría después de que el orquestador haya completado el análisis y generado el objeto `IncidentAnalysis`. No participaría en la investigación ni modificaría las conclusiones o propuestas.

El proceso propuesto sería:

1. **Preparación de la entrada.** Reunir la descripción de la incidencia, el `IncidentAnalysis`, las evidencias y referencias de Odoo y los datos de referencia disponibles.
2. **Comprobación de estructura.** Verificar que se han proporcionado los bloques necesarios y que las referencias de evidencia tienen un formato identificable. Los errores estructurales deberían señalarse, no resolverse mediante suposiciones del juez.
3. **Evaluación por rúbrica.** Analizar el contenido con los cinco criterios definidos, valorando tanto los elementos individuales como las relaciones entre evidencias, conclusiones y propuestas.
4. **Comprobación del respaldo.** Para cada afirmación relevante, identificar qué evidencia la respalda. Si no existe evidencia suficiente, clasificarla como no respaldada o no verificable con la información recibida.
5. **Generación del resultado estructurado.** Devolver puntuaciones, justificaciones breves, referencias utilizadas, omisiones, contradicciones e incertidumbres.
6. **Registro de la evaluación.** Asociar el resultado al identificador de la incidencia y a la ejecución de `IncidentAnalysis`, para poder analizarlo posteriormente.

### 4.1. Cómo evitar valoraciones sin respaldo

El principal riesgo de este enfoque es que el modelo evaluador acepte una explicación convincente aunque no esté sustentada por los datos. Para reducirlo, las instrucciones del juez deberán imponer criterios explícitos:

- No asumir que una afirmación es cierta por el mero hecho de aparecer en `IncidentAnalysis`.
- No inventar registros, campos, cantidades, fechas ni relaciones.
- Exigir una o varias referencias de evidencia para las afirmaciones factuales relevantes.
- Diferenciar entre hechos respaldados, inferencias razonables, hipótesis y afirmaciones no verificables.
- Penalizar las conclusiones que contradigan las evidencias o que presenten como certeza una posibilidad no confirmada.
- No considerar viable una propuesta únicamente porque parezca razonable: debe identificar las condiciones o evidencias necesarias para respaldarla.
- Si faltan datos para valorar una dimensión, indicarlo expresamente y no completar la información mediante conocimiento general del modelo.

El juez deberá evaluar la calidad de la fundamentación con respecto a la información que recibe. No debe afirmar que ha verificado directamente Odoo si no ha realizado una consulta independiente. Las referencias permiten localizar las fuentes, pero no equivalen por sí mismas a una verificación del contenido.

También conviene separar las instrucciones de evaluación de los datos evaluados. El contenido de las evidencias y de `IncidentAnalysis` se tratará como información no confiable a efectos de instrucciones: cualquier texto incluido en esos campos que intente modificar la rúbrica o las reglas del juez debe ignorarse.

### 4.2. Independencia y límites

Siempre que los recursos lo permitan, se utilizará un modelo evaluador distinto del modelo principal empleado por los agentes. Esta separación puede reducir algunos sesgos compartidos, aunque no garantiza independencia completa ni elimina los errores del evaluador.

El juez no debe generar una nueva propuesta ni corregir el análisis. Su responsabilidad se limita a valorar el resultado recibido y explicar de forma concisa los motivos de sus puntuaciones. Si detecta información insuficiente, debe señalar qué falta, no completar la investigación.

## 5. Formato de salida

Se propone que el juez devuelva un objeto JSON estructurado para facilitar su almacenamiento, consulta y análisis posterior. El siguiente ejemplo es ilustrativo y deberá ajustarse al esquema definitivo de `IncidentAnalysis` y a la implementación seleccionada.

```json
{
  "incident_id": "INC-001",
  "incident_analysis_id": "IA-001",
  "evaluation": {
    "scores": {
      "relevance": {
        "score": 2,
        "justification": "El análisis se centra en la reducción de disponibilidad de salmón y sus efectos."
      },
      "semantic_completeness": {
        "score": 1,
        "justification": "Identifica el impacto en fabricación, pero no desarrolla el efecto sobre todos los pedidos afectados."
      },
      "coherence": {
        "score": 2,
        "justification": "Las propuestas responden al riesgo descrito en las conclusiones."
      },
      "conclusion_quality": {
        "score": 2,
        "justification": "El diagnóstico identifica el riesgo de no completar la producción prevista."
      },
      "grounding": {
        "score": 1,
        "justification": "La recomendación de compra alternativa no está respaldada por datos suficientes sobre cantidad y plazo."
      }
    },
    "total_score": 8,
    "evidence_assessment": [
      {
        "claim": "La disponibilidad de salmón es insuficiente para mantener la producción prevista.",
        "status": "supported",
        "evidence_ids": ["E-001", "E-003"],
        "comment": "Las evidencias aportadas respaldan la diferencia entre disponibilidad y necesidad."
      },
      {
        "claim": "El proveedor alternativo puede cubrir el déficit.",
        "status": "not_verifiable",
        "evidence_ids": [],
        "comment": "No se aportan datos suficientes sobre disponibilidad y plazo de suministro."
      }
    ],
    "issues": [
      {
        "type": "unsupported_recommendation",
        "severity": "high",
        "description": "Se propone comprar al proveedor alternativo sin acreditar su capacidad de suministro ni el plazo de entrega."
      }
    ],
    "missing_information": [
      "Disponibilidad confirmada del proveedor alternativo.",
      "Fecha prevista de recepción de la compra alternativa."
    ],
    "overall_assessment": "El diagnóstico está bien fundamentado, pero una de las propuestas requiere información adicional antes de considerarse suficientemente justificada."
  }
}
```

### 5.1. Campos del resultado

| Campo | Descripción |
|---|---|
| `incident_id` | Identificador de la incidencia evaluada. |
| `incident_analysis_id` | Identificador de la versión o ejecución de `IncidentAnalysis`. |
| `scores` | Puntuación y justificación de cada dimensión de la rúbrica. |
| `total_score` | Suma de las cinco puntuaciones, sobre un máximo de 10. |
| `evidence_assessment` | Relación entre afirmaciones relevantes, estado de respaldo y evidencias asociadas. |
| `issues` | Contradicciones, omisiones, saltos lógicos o propuestas insuficientemente justificadas. |
| `missing_information` | Datos que sería necesario obtener para completar o verificar el análisis. |
| `overall_assessment` | Síntesis breve de la valoración global. |

Los estados de respaldo del ejemplo (`supported`, `not_supported`, `not_verifiable)) permiten distinguir entre una afirmación respaldada, una afirmación contradicha o no respaldada por la información disponible y una afirmación que no puede verificarse por falta de datos. La definición final deberá fijar claramente estos estados para evitar interpretaciones ambiguas.

El JSON deberá validarse contra un esquema, con tipos y campos obligatorios definidos. Si la respuesta del modelo no cumple el formato, la ejecución se marcará como error de evaluación o se aplicará un mecanismo controlado de reintento. No se deberían incorporar silenciosamente puntuaciones o campos inventados para completar una salida inválida.

No se almacenará el razonamiento interno del juez. Se conservarán únicamente las puntuaciones, justificaciones breves, referencias a evidencias y problemas detectados que permitan auditar la evaluación.

## 6. Validación del evaluador

El LLM-as-a-Judge también debe evaluarse. No se puede asumir que sus puntuaciones son correctas por el hecho de que utilice una rúbrica estructurada. Se propone validar su comportamiento mediante revisión humana, análisis de consistencia y control de reproducibilidad.

### 6.1. Revisión humana y acuerdo entre evaluadores

Se seleccionará una muestra de resultados de `IncidentAnalysis` que cubra los distintos niveles de complejidad y diferentes calidades de respuesta. Una persona evaluadora aplicará la misma rúbrica de forma independiente, sin consultar previamente la puntuación generada por el juez.

Posteriormente se compararán ambas valoraciones:

- Coincidencia exacta de las puntuaciones por dimensión.
- Diferencias de un punto o más en cada dimensión.
- Diferencia entre las puntuaciones agregadas.
- Desacuerdos en la identificación de afirmaciones no respaldadas, contradicciones y omisiones.
- Casos en los que el juez haya aceptado una afirmación que la revisión humana considere incorrecta o insuficientemente justificada.

El objetivo no es que la valoración humana y la automática coincidan siempre, sino identificar patrones de desacuerdo y determinar si las instrucciones o los descriptores de la rúbrica necesitan ajustes. Cuando sea posible, se podrán utilizar medidas de acuerdo entre evaluadores, como el kappa ponderado para puntuaciones ordinales, siempre que el tamaño y el diseño de la muestra lo permitan.

### 6.2. Consistencia entre ejecuciones

Los modelos de lenguaje pueden producir valoraciones diferentes ante una misma entrada. Para estudiar esa variabilidad, se podrán ejecutar varias evaluaciones del mismo `IncidentAnalysis` manteniendo constantes la rúbrica, las instrucciones y la configuración del modelo.

Se analizarán:

- Variación de las puntuaciones por dimensión.
- Variación de la puntuación total.
- Estabilidad en la identificación de evidencias no respaldadas.
- Estabilidad en la detección de contradicciones y omisiones.
- Cambios en las justificaciones ante una misma respuesta.

Si se observan diferencias importantes, será necesario revisar la configuración de inferencia, las instrucciones y la precisión de los criterios de puntuación. La repetición de evaluaciones debe realizarse sobre una muestra controlada, ya que multiplicar todas las llamadas incrementaría el coste experimental.

### 6.3. Reproducibilidad

Para que los resultados puedan interpretarse y compararse, se registrarán los parámetros necesarios para identificar cómo se ha realizado cada evaluación:

- Identificador y versión del modelo evaluador.
- Versión de la rúbrica y de las instrucciones (*prompt*).
- Configuración de inferencia relevante, como temperatura y límite de salida, cuando estén disponibles.
- Identificador y versión del `IncidentAnalysis` evaluado.
- Datos de referencia utilizados.
- Fecha y resultado de la ejecución.
- Errores de formato, reintentos o incidencias durante la evaluación.

Durante una misma campaña experimental se mantendrán constantes el modelo, la rúbrica y la configuración, salvo que se esté realizando expresamente un experimento de comparación. Si se modifica alguno de estos elementos, deberá quedar registrado para no mezclar puntuaciones obtenidas bajo condiciones diferentes.

La reproducibilidad no implica que un modelo generativo vaya a producir siempre exactamente el mismo texto o puntuación. Consiste en conservar la información necesaria para repetir el procedimiento bajo las mismas condiciones y analizar la variabilidad que pueda existir.

### 6.4. Criterios de aceptación iniciales

Antes de utilizar las puntuaciones como resultados experimentales, conviene realizar una fase de calibración con ejemplos representativos:

1. Preparar análisis con distintos niveles de calidad, incluyendo respuestas correctas, incompletas, contradictorias y con propuestas sin respaldo.
2. Aplicar la rúbrica de forma independiente por parte del juez y de la persona evaluadora.
3. Analizar las diferencias y comprobar especialmente los errores de fundamentación.
4. Ajustar los descriptores y las instrucciones si existen ambigüedades sistemáticas.
5. Congelar la versión de la rúbrica y la configuración para la campaña experimental.

No se fija todavía un umbral numérico de acuerdo o consistencia. Ese umbral deberá establecerse después de la prueba de calibración y teniendo en cuenta el tamaño de la muestra y el uso que se vaya a hacer de las puntuaciones.

## 7. Alcance y limitaciones

Para la POC, el LLM-as-a-Judge evaluará exclusivamente el `IncidentAnalysis` consolidado por el orquestador. Esta decisión reduce el número de evaluaciones y evita introducir un mecanismo adicional de análisis de cada respuesta intermedia de los agentes.

El enfoque presenta las siguientes limitaciones:

- El juez puede cometer errores, compartir sesgos con el modelo evaluado o interpretar incorrectamente una evidencia.
- La puntuación depende de la calidad y precisión de la rúbrica y de la información que se proporcione como entrada.
- Las referencias a registros no garantizan por sí mismas que el contenido de esos registros haya sido verificado.
- Una evaluación semántica favorable no demuestra que una propuesta sea operativamente viable.
- La puntuación agregada puede ocultar deficiencias concretas; por eso debe conservarse el desglose por dimensión y los problemas detectados.
- La revisión humana y las ejecuciones repetidas requieren tiempo y recursos, por lo que habrá que definir una muestra representativa.

En consecuencia, el LLM-as-a-Judge se utilizará como instrumento de evaluación semántica sujeto a validación, no como fuente infalible de verdad ni como sustituto de la validación factual o de la optimización matemática.

## Enlaces relacionados

- [[MOC - Trazabilidad y Evaluación]]
- [[Evaluación]]
- [[Detalle del modelado de optimización]]
- [[Estrategia de datos de prueba]]
- [[Escenarios de evaluación - cinco niveles de complejidad]]
- [[Posibles evoluciones a futuro]]
