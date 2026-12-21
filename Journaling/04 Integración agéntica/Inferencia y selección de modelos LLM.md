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
