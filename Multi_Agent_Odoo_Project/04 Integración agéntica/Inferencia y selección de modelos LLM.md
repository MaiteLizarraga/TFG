---
type: referencia
area: inferencia
status: planned
project: TFG Odoo Agentic AI
tags:
  - llm/inferencia
  - llm/seleccion-modelos
  - llm/open-source
  - arquitectura/multiagente
  - observabilidad/coste
---

# Inferencia y selección de modelos LLM

## 1. Objetivo y alcance

Este documento define los criterios y el procedimiento para seleccionar los modelos y las tecnologías de inferencia que utilizará la prueba de concepto de IA agéntica integrada con Odoo 19 Community Edition.

La selección debe responder a las necesidades de los distintos componentes, manteniendo separadas sus configuraciones y evitando que los agentes o evaluadores dependan directamente de un proveedor concreto. Se priorizarán alternativas open source siempre que exista una opción que cumpla los requisitos funcionales, técnicos y de calidad.

En esta fase no se establece todavía una selección definitiva de modelos, proveedores ni infraestructura. El objetivo es identificar las alternativas, compararlas y justificar posteriormente las decisiones.

## 2. Arquitectura de inferencia

La POC contempla dos configuraciones de LLM:

| Identificador lógico | Consumidor | Función |
|---|---|---|
| `agents_llm` | PurchaseAgent, InventoryAgent, ManufacturingAgent y SalesAgent | Modelo compartido por los cuatro agentes para investigar sus respectivos dominios, utilizar herramientas y generar resultados estructurados. |
| `judge_llm` | LLM-as-a-Judge | Modelo independiente para evaluar la calidad semántica del resultado consolidado y de las propuestas. |

Las configuraciones `agents_llm` y `judge_llm` son independientes desde el punto de vista funcional y de configuración. Esto permite seleccionar modelos, parámetros, endpoints y credenciales de forma separada. No implica necesariamente que deban utilizar proveedores o familias diferentes: esa decisión dependerá de los resultados de la comparación.

#### Motor de decisión para Choice y Score

Jev es el servicio comercial de TypeSafe AI, accesible mediante API y con pesos no publicados. **Laya es una alternativa open source independiente**, desarrollada por otro equipo, que implementa el mismo enfoque de decisiones estructuradas (*System 1*) y ofrece operaciones equivalentes a `choice`, `score` y `noul`. Su licencia publicada es Apache 2.0 y dispone de ejecución local y de una interfaz HTTP compatible con el contrato `/v1/systemone` de Jev.

Por tanto, Laya no es el código ni los pesos de Jev liberados como open source: es una implementación alternativa que permite cubrir el mismo tipo de necesidad y, en determinadas configuraciones, reutilizar el contrato de integración. Para la POC se considera Laya como primera opción open source para implementar Choice y Score, manteniendo Jev como referencia comercial de comparación y posible alternativa.

Este motor de decisión no es un LLM generativo ni debe contabilizarse como una tercera configuración de LLM. Se mantendrá encapsulado en una integración específica, independiente de `agents_llm` y `judge_llm`.

## 3. Criterio de preferencia por alternativas open source

Se priorizarán modelos y tecnologías open source siempre que sea posible y que cumplan los requisitos de la POC. Esta preferencia responde principalmente a dos objetivos:

- **Reducir el coste de inferencia:** disponer de alternativas que puedan ejecutarse en infraestructura propia o controlada, comparar opciones y reducir la dependencia exclusiva de APIs comerciales cuyo coste puede crecer con el volumen de tokens y llamadas.
- **Aumentar el control sobre los datos:** limitar la exposición de consultas, evidencias y datos operativos a proveedores externos, y poder decidir dónde se procesan y almacenan las entradas y salidas de los modelos.

La preferencia por modelos abiertos no implica que la inferencia local sea siempre más barata. Deben considerarse el hardware necesario, la disponibilidad y utilización de GPU, el consumo energético, el mantenimiento, la escalabilidad y el coste de operación. Del mismo modo, que los pesos de un modelo estén disponibles no significa automáticamente que su licencia sea open source en sentido estricto. Habrá que revisar las licencias, las condiciones de uso y las restricciones de redistribución o explotación.

Cuando una alternativa abierta no alcance la calidad requerida o no resulte viable técnica o económicamente, podrá utilizarse un servicio propietario. La excepción deberá justificarse atendiendo a los requisitos que no cubren las alternativas abiertas.

## 4. Modalidades de inferencia y despliegue

Se estudiarán distintas modalidades, sin asumir de antemano que una de ellas sea la más adecuada:

- **Inferencia local:** el modelo se ejecuta en una máquina o servidor bajo control del proyecto. Puede aumentar el control sobre los datos y evitar el pago por token, pero requiere recursos de hardware y gestión de la infraestructura.
- **Infraestructura cloud propia o gestionada:** el modelo se ejecuta en recursos cloud contratados o administrados por el proyecto. Permite controlar el entorno de ejecución, aunque introduce costes de infraestructura y operación.
- **API de inferencia de terceros:** el proveedor gestiona el despliegue y expone el modelo mediante una API. Reduce la carga de operación, pero implica dependencia del proveedor, costes variables y la necesidad de revisar sus condiciones de tratamiento de datos.
- **Modelo abierto servido por un proveedor externo:** permite utilizar pesos abiertos sin asumir directamente toda la infraestructura, aunque el procesamiento sigue teniendo lugar fuera del entorno propio y deben evaluarse las condiciones del servicio.

La comparación deberá considerar coste total, privacidad, latencia, escalabilidad, disponibilidad, facilidad de integración, mantenimiento y control sobre las versiones.

## 5. Requisitos y criterios de selección de modelos

### 5.1. Requisitos de `agents_llm`

El modelo utilizado por los agentes debe poder:

- Seguir instrucciones y prompts de sistema con precisión.
- Analizar información procedente de distintas consultas y relacionar evidencias.
- Utilizar herramientas mediante mecanismos de *tool calling* o *function calling*.
- Generar respuestas estructuradas y compatibles con los esquemas definidos por el proyecto.
- Distinguir hechos observados, inferencias, hipótesis, contradicciones e información pendiente.
- Mantener un contexto suficiente para trabajar con resultados de varias consultas.
- Responder en español con terminología funcional adecuada.

También se valorarán la latencia, el consumo de tokens, la estabilidad de las llamadas a herramientas y la capacidad de mantener un comportamiento consistente entre ejecuciones.

### 5.2. Requisitos de `judge_llm`

El modelo del juez debe poder:

- Interpretar el análisis consolidado y sus evidencias.
- Evaluar relevancia, completitud semántica, coherencia y fundamentación.
- Identificar conclusiones que no estén respaldadas por la información disponible.
- Detectar omisiones, contradicciones y propuestas insuficientemente justificadas.
- Devolver una evaluación estructurada conforme a los criterios y escalas definidos.
- Mantener criterios de evaluación suficientemente estables entre ejecuciones.

No se presupone que el modelo con mejor rendimiento como agente sea también el más adecuado como juez. Su selección deberá considerar específicamente la calidad y consistencia de sus evaluaciones.

### 5.3. Criterios transversales

Para comparar modelos se tendrán en cuenta:

- Calidad de razonamiento y comprensión.
- Seguimiento de instrucciones.
- Uso de herramientas y fiabilidad del *tool calling*.
- Generación de JSON y salidas estructuradas.
- Tamaño de la ventana de contexto.
- Rendimiento en español.
- Latencia y rendimiento bajo concurrencia.
- Consumo de tokens y coste.
- Estabilidad y reproducibilidad.
- Requisitos de memoria, CPU y GPU.
- Licencia y condiciones de uso.
- Madurez del ecosistema, documentación y soporte.
- Opciones de despliegue y garantías de privacidad.

Los criterios podrán tener ponderaciones diferentes para agentes y juez, ya que sus responsabilidades no son equivalentes.

## 6. Alternativas de modelos y ecosistema open source

La investigación de alternativas tendrá dos líneas diferenciadas:

- Modelos generativos para `agents_llm` y `judge_llm`.
- Motores de decisión estructurada para las operaciones Choice y Score.

Para los LLM convencionales, la comparación no se limitará al rendimiento general o a benchmarks publicados: será necesario probar los modelos con tareas representativas del escenario de la POC.

### 6.1. Motores de decisión: Laya y alternativas a Jev

La primera candidata open source es **Laya**, publicada bajo licencia Apache 2.0. La versión 0.6.0 incorpora dos vías de ejecución: los encoders clásicos de Laya y el motor Vega, que puede utilizar lectores LLM congelados y añade mecanismos como abstención, conjuntos de predicción y decisión de revisión. La configuración por defecto vuelve a utilizar el encoder clásico; Vega se activa de forma explícita o mediante el router para determinados tipos de entrada y tareas. Por tanto, no debe asumirse que la versión más reciente implica que todas las peticiones utilicen automáticamente el motor nuevo.

También han aparecido otras alternativas open source, entre ellas **Kev**, **Decider** y **Cloudflare Clef**. Se incorporarán a la comparación si sus licencias, interfaces, disponibilidad de pesos y requisitos de despliegue encajan con la POC. La existencia de estas alternativas no demuestra que sean superiores a Laya.

Los resultados publicados por los proyectos no son directamente comparables si utilizan datasets, idiomas, configuraciones o procedimientos de evaluación distintos. La selección deberá realizarse con las mismas preguntas de Choice y Score, los mismos datos del escenario y un conjunto de resultados de referencia. Se prestará especial atención al español, a la calibración de probabilidades, a la estabilidad frente al orden de las opciones, al comportamiento con información incompleta y a la capacidad de abstenerse cuando no exista evidencia suficiente.

La versión de Laya y las alternativas consideradas deberán revisarse antes de cerrar la implementación, porque este ecosistema está evolucionando rápidamente.

Para cada alternativa se documentarán, como mínimo:

- Nombre y versión exacta del modelo.
- Organización responsable y disponibilidad de los pesos.
- Licencia y restricciones de uso.
- Tamaño y variantes disponibles.
- Ventana de contexto.
- Capacidades de *tool calling* y salida estructurada.
- Requisitos de hardware y opciones de cuantización.
- Idiomas y resultados relevantes en español.
- Modalidades de inferencia disponibles.
- Limitaciones conocidas y resultados de pruebas propias.

Se distinguirá entre modelos con pesos abiertos y modelos cuya licencia permita considerarlos open source en sentido estricto. La clasificación deberá basarse en la licencia y no únicamente en la disponibilidad de descarga.

### 6.2. Benchmark preliminar de LLM generativos (diciembre de 2026)

Se ha realizado una primera comparación documental de modelos disponibles mediante API, priorizando la relación entre coste, capacidades para tareas agénticas y adecuación a las funciones de la POC. No es todavía un benchmark empírico ejecutado con el escenario de sushi: los precios y las capacidades se han obtenido de la documentación pública de los proveedores y deberán comprobarse de nuevo antes de contratar o desplegar los modelos.

#### Criterio de comparación de precios

Los precios se expresan en USD por millón de tokens, sin impuestos, y corresponden a las tarifas estándar publicadas. Para facilitar una comparación orientativa se calcula un coste combinado suponiendo un 75 % de tokens de entrada y un 25 % de salida:

\[
C_{combinado}=0,75\times C_{entrada}+0,25\times C_{salida}
\]

Esta proporción es una hipótesis de comparación, no una estimación del consumo real de la POC. El coste efectivo dependerá de la longitud de los prompts, las respuestas, el contexto reutilizado, la caché, los reintentos y el número de llamadas por incidencia.

| Modelo | Entrada ($/1M) | Salida ($/1M) | Coste combinado ($/1M) | Modalidad y observaciones |
|---|---:|---:|---:|---|
| Mistral 5 Nano | 0,105 | 0,30 | **0,154** | API y pesos abiertos. Diseñado para tareas agénticas de alto volumen y sensibles a latencia/coste. Licencia Mistral Ecosystem Open Weight License; no debe etiquetarse automáticamente como open source en sentido estricto. |
| GPT-6 Luna | 0,10 | 0,50 | **0,200** | API propietaria. Modelo eficiente para tareas focalizadas y de alto volumen; admite function calling y Responses API. |
| Claude Haiku 5.5 | 0,10 | 0,50 | **0,200** | API propietaria. Opción económica de Anthropic para tareas rápidas; permite comparar calidad y uso de herramientas frente a los modelos de menor coste. |
| DeepSeek V4.1 Flash | 0,15 | 0,60 | **0,263** | API. Contexto de 1M, JSON Output y Tool Calls. La tarifa de entrada varía según caché y franja horaria; la tabla utiliza la tarifa de entrada sin caché en hora punta. |
| Mistral 5 Flash | 0,21 | 0,60 | **0,308** | API y pesos abiertos bajo la licencia Mistral Ecosystem Open Weight License. Variante de mayor capacidad que Nano, orientada a tareas agénticas y de programación. |
| DeepSeek V4.1 Pro | 0,66 | 1,98 | **0,990** | API. Alternativa de mayor capacidad dentro de la familia DeepSeek; admite JSON Output y Tool Calls. |
| GPT-6.1 Terra | 1,00 | 5,00 | **2,000** | API propietaria. Candidato de mayor capacidad para tareas complejas y para evaluar si un modelo más potente mejora el resultado. |
| Gemini 4 Hydrogen | 1,50 | 7,50 | **3,000** | API propietaria. Alternativa de Google para comparar calidad, contexto y coste en tareas complejas. |
| Claude Sonnet 5.5 | 2,00 | 10,00 | **4,000** | API propietaria. Candidato de gama alta para evaluar tareas agénticas y como posible juez cuando la calidad adicional justifique el coste. |

Fuentes de precios y capacidades: [OpenAI API Pricing](https://developers.openai.com/api/docs/pricing), [GPT-6 Luna](https://developers.openai.com/api/docs/models/gpt-6-luna), [Anthropic Pricing](https://claude.com/pricing), [Google Cloud Model Garden Pricing](https://cloud.google.com/model-garden/pricing), [DeepSeek Models & Pricing](https://api-docs.deepseek.com/quick_start/pricing/) y [Mistral Pricing](https://docs.mistral.ai/inference/pricing/). La disponibilidad y las tarifas pueden cambiar; se deberán consultar las páginas oficiales antes de tomar una decisión.

#### Lectura inicial y candidatos por función

**Para `agents_llm`**, interesa priorizar modelos con buen seguimiento de instrucciones, llamadas a herramientas fiables, salidas estructuradas y coste reducido, porque los cuatro agentes pueden generar varias llamadas durante una investigación. La primera lista de comparación sería:

1. **Mistral 5 Nano:** candidato inicial por coste, orientación agéntica y disponibilidad de pesos. Es importante validar la calidad real en español y el rendimiento de tool calling; la licencia de pesos es propia de Mistral y no equivale a Apache 2.0.
2. **DeepSeek V4.1 Flash:** candidato API de bajo coste, con contexto amplio y soporte explícito de JSON y herramientas. La variación de tarifas por caché y franja horaria debe incorporarse al cálculo económico.
3. **GPT-6 Luna:** referencia propietaria de bajo coste para contrastar calidad, estabilidad y facilidad de integración.
4. **Claude Haiku 5.5:** segunda referencia propietaria económica, útil para comprobar si ofrece una mejora apreciable en el uso de herramientas y la calidad de las investigaciones.
5. **Mistral 5 Flash:** alternativa de mayor capacidad dentro de la opción de pesos abiertos, si Nano no alcanza la calidad necesaria.

**Para `judge_llm`**, no conviene seleccionar automáticamente el modelo más barato. El juez debe detectar omisiones, contradicciones y conclusiones no respaldadas, por lo que interesa comparar modelos de mayor capacidad y comprobar su consistencia. La lista inicial sería:

1. **DeepSeek V4.1 Pro:** punto de partida por coste combinado moderado y soporte de salidas estructuradas.
2. **GPT-6.1 Terra:** referencia de mayor capacidad y coste intermedio frente a los modelos de gama alta.
3. **Claude Sonnet 5.5:** referencia premium para comprobar si aporta una mejora significativa en la evaluación semántica.
4. **GPT-6 Luna o Claude Haiku 5.5:** modelos económicos de control para medir cuánto se pierde al reducir el coste del juez.

Estas listas son candidatas para probar, no una clasificación definitiva de calidad. Los precios no permiten deducir por sí solos la capacidad de razonamiento ni la precisión de las evaluaciones.

#### Consideraciones sobre despliegue con pesos abiertos

Mistral 5 Nano y Mistral 5 Flash se ofrecen tanto mediante API como con pesos abiertos. La licencia publicada es Mistral Ecosystem Open Weight License, por lo que se debe revisar su texto y no describirlos sin matices como software open source. El coste de ejecutar los pesos en infraestructura propia no es comparable directamente con el coste por tokens de una API: requiere conocer el hardware disponible, la cuantización, el rendimiento, la concurrencia y el coste de operación.

Para esta POC, la comparación inicial puede realizarse con APIs para aislar la calidad del modelo y simplificar la puesta en marcha. En una segunda fase se podrá evaluar el despliegue propio de los modelos con pesos abiertos si la reducción de coste o el control de datos justifican la infraestructura.

#### Conclusión provisional

Como punto de partida, se propone probar **Mistral 5 Nano y DeepSeek V4.1 Flash para los agentes**, junto con **GPT-6 Luna y Claude Haiku 5.5 como referencias propietarias de bajo coste**. Para el juez, se propone comparar **DeepSeek V4.1 Pro, GPT-6.1 Terra y Claude Sonnet 5.5**, manteniendo un modelo económico como control.

No se selecciona todavía ningún modelo. La decisión dependerá de las pruebas con las mismas incidencias, prompts, herramientas y esquemas de salida. Se compararán calidad de investigación, precisión de tool calling, validez estructurada, calidad del español, latencia, tokens consumidos y coste por incidencia. Para el juez se añadirá la concordancia con una evaluación humana de referencia y la capacidad de identificar errores y omisiones conocidos.

## 7. Frameworks y servicios de inferencia

La elección del modelo debe separarse de la elección de la tecnología que lo sirve. Se investigarán herramientas y servicios para desplegar modelos y exponerlos a través de interfaces compatibles con la aplicación.

La comparación podrá incluir:

- Servidores de inferencia para modelos desplegados localmente.
- Frameworks de serving y gestión de modelos.
- APIs compatibles con interfaces ampliamente utilizadas.
- Integraciones disponibles con LangChain y el resto de la arquitectura.
- Gestión de versiones, parámetros, endpoints y credenciales.
- Soporte para concurrencia, streaming, límites y métricas de uso.

La capa `llms/` deberá encapsular estas integraciones. Los agentes y el juez consumirán sus configuraciones lógicas sin depender directamente de las particularidades del proveedor o servidor seleccionado.

## 8. Coste de inferencia y seguimiento del uso

El coste de inferencia debe analizarse tanto desde la perspectiva de la selección tecnológica como desde la observabilidad de las ejecuciones.

Para cada llamada se intentará registrar, cuando la tecnología lo permita:

- Identificador y versión del modelo.
- Componente que realiza la llamada: agente, juez u otro consumidor.
- Número de tokens de entrada y salida.
- Número de llamadas y reintentos.
- Latencia y estado de la petición.
- Errores, límites y respuestas incompletas.
- Coste estimado de la llamada, si se dispone de tarifas o datos de infraestructura suficientes.

En servicios facturados por uso, el coste podrá estimarse aplicando las tarifas vigentes a los tokens de entrada y salida, teniendo en cuenta posibles diferencias entre modelos, tipos de token o modalidades de servicio. En inferencia propia, habrá que estimar el coste de infraestructura y operación y definir un criterio razonable para imputarlo a cada ejecución o incidencia.

OpenTelemetry permitirá instrumentar y correlacionar métricas de uso, latencia y errores con las trazas de cada investigación. Sin embargo, OpenTelemetry no determina por sí mismo el precio de una llamada ni sustituye al sistema de facturación del proveedor. El cálculo económico requerirá datos adicionales, como las tarifas aplicables o los costes de infraestructura.

La comparación final debería incluir el coste estimado por incidencia, no solo el precio unitario por millón de tokens. También deberá considerar el número de llamadas que realizan los agentes, las iteraciones del orquestador, las evaluaciones del juez y los posibles reintentos.

## 9. Privacidad y control de los datos

La selección de modelos y proveedores deberá tener en cuenta qué información se envía durante la inferencia, dónde se procesa y qué datos conserva el servicio.

Se prestará especial atención a:

- Datos de proveedores y clientes procedentes de Odoo.
- Pedidos, cantidades, fechas y demás información operativa.
- Consultas y resultados de los agentes.
- Evidencias utilizadas para justificar las conclusiones.
- Logs, trazas y métricas de ejecución.
- Políticas de retención y uso de datos por parte del proveedor.

Se evitará enviar información que no sea necesaria para la tarea y se aplicarán medidas para no registrar credenciales ni datos sensibles en logs o trazas. Cuando se utilicen servicios externos, deberán revisarse sus condiciones de tratamiento, retención y utilización de datos.

La preferencia por alternativas abiertas y despliegues controlados busca aumentar la capacidad de decisión sobre estos aspectos, pero la privacidad deberá evaluarse en la configuración concreta y no deducirse únicamente de que el modelo sea open source.

## 10. Metodología de comparación

La selección se realizará mediante pruebas con tareas representativas del escenario de la POC. Para que la comparación sea válida, las alternativas deberán recibir las mismas entradas y trabajar con los mismos criterios de evaluación.

El procedimiento propuesto es:

1. Definir un conjunto de tareas de investigación representativas para los cuatro agentes.
2. Definir ejemplos de análisis y criterios de evaluación para el juez.
3. Preparar prompts, esquemas de salida y condiciones de ejecución equivalentes.
4. Ejecutar las pruebas con cada modelo candidato.
5. Evaluar la calidad de las respuestas y la corrección de las salidas estructuradas.
6. Medir llamadas a herramientas, tokens, latencia, errores y reintentos.
7. Estimar el coste por tarea y por incidencia.
8. Repetir ejecuciones cuando sea necesario para analizar estabilidad y variabilidad.
9. Comparar resultados y documentar las limitaciones de cada alternativa.

La evaluación de `agents_llm` deberá considerar tanto la calidad de la investigación como su capacidad para utilizar correctamente las herramientas. Para `judge_llm`, se analizará la consistencia de sus valoraciones y su capacidad para detectar omisiones y conclusiones no fundamentadas.

## 11. Decisiones y configuración final

Una vez completada la comparación, se documentarán las decisiones para cada configuración:

- Modelo, familia y versión.
- Proveedor o infraestructura de despliegue.
- Endpoint y mecanismo de integración.
- Parámetros de inferencia.
- Límites de contexto, tokens, tiempo y reintentos.
- Licencia y condiciones de uso.
- Coste estimado y modalidad de cálculo.
- Consideraciones de privacidad y tratamiento de datos.
- Resultados de las pruebas que justifican la elección.

Las decisiones deberán poder revisarse si cambian los requisitos, aparecen modelos con mejores prestaciones o se modifican los costes y las condiciones de los proveedores.

## 12. Relación con otros componentes

- [[Diseño de orquestación, Jev, agentes y evaluación]] — asignación funcional de `agents_llm` y `judge_llm`, y uso de Laya como motor de decisión open source para Choice y Score.
- [[Agentes especializados]] — responsabilidades y necesidades de inferencia de los agentes.
- [[Funcionamiento del orquestador con LangGraph]] — coordinación, routing e iteraciones que condicionan el número de llamadas.
- [[Observabilidad del sistema agentic]] — instrumentación de llamadas, tokens, latencia, errores y métricas de ejecución.
- [[Evaluación]] — criterios de evaluación de los resultados del sistema.
- [[MCP como capa semántica y controlada]] — herramientas que utilizan los agentes durante la investigación.
