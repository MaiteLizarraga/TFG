---
type: reference
area: integracion
project: TFG Odoo Agentic AI
status: research
tags:
  - llm/inferencia
  - llm/despliegue
  - plataformas
---

# Plataformas para desplegar y consumir modelos LLM

## 1. Objetivo y alcance

Este documento recoge las principales alternativas del mercado para descubrir, consumir, desplegar y operar modelos LLM. El objetivo es identificar las opciones que podrían encajar en la POC de investigación de incidencias de Supply Chain, considerando calidad, coste, control sobre los datos, facilidad de integración, escalabilidad y esfuerzo operativo.

No se comparan aquí las capacidades intrínsecas de los modelos (véase [[Inferencia y selección de modelos LLM]]), sino las plataformas y modalidades mediante las que se puede acceder a ellos.

El mercado cambia rápidamente: catálogos, nombres comerciales, regiones, modelos, precios y condiciones pueden variar. La comparativa es una referencia tecnológica y funcional, no una cotización ni una auditoría contractual. Antes de decidir habrá que comprobar modelo y versión, región, SLA, retención de datos y precio vigente.

## 2. Cómo clasificar las alternativas

No todas las plataformas resuelven el mismo problema. Conviene distinguir cinco categorías:

1. **Plataformas cloud generalistas (hyperscalers):** ofrecen modelos como servicio y, además, identidad, redes privadas, almacenamiento, monitorización, gobierno, seguridad y capacidad de cómputo. Ejemplos: AWS, Microsoft Azure y Google Cloud.
2. **Plataformas especializadas en modelos e inferencia:** facilitan el acceso a catálogos de modelos abiertos, APIs serverless o endpoints dedicados. Ejemplos: Hugging Face, Together AI, Fireworks AI, DeepInfra y Baseten.
3. **Agregadores y gateways de APIs:** proporcionan una interfaz común para acceder a modelos de distintos proveedores, enrutar peticiones, gestionar claves, observar consumo o aplicar políticas. Ejemplos: OpenRouter, LiteLLM, Portkey y Cloudflare AI Gateway.
4. **Proveedores directos de modelos/API:** ofrecen principalmente sus propios modelos mediante una API gestionada. Ejemplos: OpenAI, Anthropic, Google Gemini, Mistral AI, DeepSeek y Cohere.
5. **Frameworks y runtimes de serving autogestionado:** permiten desplegar y servir pesos en infraestructura propia o alquilada. Ejemplos: vLLM, Hugging Face TGI, Ollama, llama.cpp y SGLang. No son plataformas cloud equivalentes a Bedrock o Vertex AI, aunque pueden ejecutarse sobre ellas.

Una misma solución puede cubrir más de una categoría. Hugging Face, por ejemplo, combina repositorio de modelos, APIs de inferencia y endpoints dedicados; AWS combina Bedrock, SageMaker AI y servicios de infraestructura.

## 3. Comparativa general de plataformas

La tabla resume alternativas relevantes para la POC. Las ventajas y limitaciones son cualitativas y dependen de la modalidad concreta contratada.

| Plataforma | Categoría | Qué ofrece | Ventajas principales | Limitaciones y riesgos |
|---|---|---|---|---|
| **Amazon Bedrock (AWS)** | Cloud / plataforma gestionada | Catálogo de modelos, APIs gestionadas, seguridad, guardrails, agentes y Knowledge Bases. | Integración con IAM, VPC, CloudWatch y AWS; inferencia bajo demanda y capacidad aprovisionada; servicios empresariales consolidados. | Catálogo, funciones y precios varían por región y modelo; dependencia de AWS; no todos los modelos ofrecen las mismas funciones ni condiciones. |
| **Amazon SageMaker AI (AWS)** | Cloud / ML gestionado | Entrenamiento, personalización y despliegue de modelos propios o abiertos en endpoints gestionados. | Más control sobre runtime, hardware, configuración y ciclo de vida; adecuado para modelos personalizados o endpoints dedicados. | Más complejidad operativa que una API serverless; coste de instancias y capacidad ociosa; requiere conocimientos de ML/infraestructura. |
| **Microsoft Foundry (Azure)** | Cloud / plataforma gestionada | Catálogo de modelos Microsoft, OpenAI, Anthropic y otros; APIs serverless, cómputo gestionado, evaluación, seguridad y gobierno. | Integración con Azure, Entra ID, redes privadas y servicios empresariales; opciones de procesamiento regional/global y capacidad aprovisionada. | Disponibilidad, características y soporte varían por modelo, región y despliegue; dependencia de Azure y complejidad de cuotas/capacidad. |
| **Vertex AI / Model Garden (Google Cloud)** | Cloud / plataforma gestionada | Descubrimiento, prueba, personalización y despliegue de modelos Google y partners; endpoints gestionados. | Integración con IAM, redes, datos y observabilidad de GCP; acceso a Gemini y a modelos abiertos/terceros. | Disponibilidad por región y modalidad; requiere familiaridad con GCP, cuotas, endpoints y costes. |
| **Hugging Face Hub + Inference Providers** | Ecosistema / agregación de inferencia | Catálogo de modelos y datasets; API unificada que enruta peticiones a proveedores compatibles. | Muy útil para descubrir y experimentar con modelos abiertos; un acceso común a múltiples proveedores; traslada el precio del proveedor sin recargo propio de Hugging Face. | No es un único motor de inferencia: el proveedor efectivo puede cambiar; revisar quién procesa datos, región, retención, SLA y capacidades. |
| **Hugging Face Inference Endpoints** | Inferencia gestionada | Despliegues dedicados y gestionados, seleccionando modelo y hardware. | Control sobre modelo y configuración sin administrar directamente toda la infraestructura; permite endpoints de producción. | Se factura por recursos y tiempo activo, no simplemente por tokens; puede resultar caro con baja utilización; requiere dimensionamiento. |
| **Together AI** | Inferencia especializada | APIs serverless y endpoints dedicados para modelos abiertos, personalizados o ajustados. | Catálogo orientado a modelos abiertos; API sencilla; transición de serverless a capacidad dedicada; opciones de ajuste. | Proveedor adicional que evaluar en seguridad, residencia, SLA, soporte y continuidad. |
| **Fireworks AI** | Inferencia especializada | APIs optimizadas y despliegues dedicados para modelos abiertos y personalizados. | Orientación a rendimiento y producción; serving optimizado y endpoints dedicados. | Catálogo, optimizaciones y garantías varían por modelo y modalidad; validar herramientas, formatos y regiones. |
| **DeepInfra** | Inferencia especializada | APIs gestionadas para numerosos modelos abiertos. | Alternativa para comparar coste por token y variedad de modelos abiertos. | Menor integración corporativa que un hyperscaler; revisar SLA, soporte, estabilidad y garantías de datos. |
| **Baseten** | Serving gestionado | APIs y despliegues dedicados para modelos propios o abiertos. | Control del despliegue, optimización de serving y capacidad dedicada. | Requiere dimensionamiento y validación del coste; condiciones de producción pueden depender del contrato. |
| **GroqCloud** | Inferencia con hardware especializado | API gestionada para un catálogo seleccionado de modelos ejecutados en hardware Groq. | Latencia y throughput competitivos en modelos compatibles. | Catálogo y flexibilidad más limitados; no permite elegir cualquier modelo o runtime. |
| **Cerebras Inference** | Inferencia con hardware especializado | API de inferencia para modelos compatibles, optimizada para velocidad y throughput. | Interesante cuando la velocidad de generación es crítica. | Catálogo, disponibilidad, límites y modalidades de producción deben validarse. |
| **Replicate** | Ejecución de modelos | API para ejecutar modelos publicados y desplegar modelos propios con endpoints dedicados. | Experimentación rápida, catálogo amplio y despliegues con escalado configurable. | Coste y rendimiento dependen del modelo y hardware; validar cold starts, SLA y cargas sostenidas. |
| **RunPod** | Infraestructura GPU / serving | GPU cloud, Pods y opciones serverless para ejecutar modelos y contenedores propios. | Flexibilidad sobre hardware y software; útil para autogestionar vLLM u otros runtimes. | Mayor responsabilidad sobre infraestructura, seguridad, escalado y observabilidad; el coste no es solo la GPU/hora. |
| **Modal** | Infraestructura para cargas de IA | Ejecución de código y contenedores cloud con GPU, jobs y endpoints. | Flexibilidad para desplegar servicios de inferencia propios y automatizar cargas. | Requiere construir y mantener parte de la solución; no equivale a un catálogo de modelos gestionados. |
| **OpenRouter** | Agregador/router | API unificada para modelos de distintos proveedores y selección de rutas. | Facilita comparar modelos, cambiar de proveedor y centralizar integración; útil para pruebas y fallback. | Añade un intermediario; verificar proveedor efectivo, datos, precios, límites y rutas. |
| **Cloudflare AI Gateway** | Gateway y observabilidad | Capa delante de APIs para gestionar tráfico, analítica, caché y reintentos. | Centraliza observabilidad y políticas sin sustituir el proveedor de inferencia. | No es por sí mismo un catálogo ni un hosting universal de modelos. |
| **LiteLLM** | Gateway open source / compatibilidad | SDK y proxy para unificar APIs, routing, fallback, límites y seguimiento de costes. | Reduce acoplamiento; puede autodesplegarse y facilita portabilidad. | Hay que operar y asegurar el gateway; no proporciona modelos ni infraestructura de inferencia. |
| **Portkey** | Gateway gestionado | Routing, políticas, observabilidad y gobierno de llamadas LLM. | Centraliza controles en arquitecturas multi-proveedor. | Coste y dependencia adicionales; revisar modalidad cloud/self-hosted, retención y soporte. |
| **APIs directas (OpenAI, Anthropic, Google, Mistral, DeepSeek, Cohere)** | Proveedor directo | API oficial del fabricante del modelo. | Acceso directo a capacidades nativas, documentación y soporte del proveedor; menos intermediarios. | Integración, claves, límites, facturación, observabilidad y fallback distintos por proveedor; mayor acoplamiento. |

## 4. Comparación de los tres grandes proveedores cloud

AWS, Azure y Google Cloud son las opciones más consolidadas para un despliegue empresarial integrado. Sus productos de IA gestionada tienen enfoques comparables, pero no idénticos.

| Aspecto | AWS | Microsoft Azure | Google Cloud |
|---|---|---|---|
| Plataforma principal | Amazon Bedrock | Microsoft Foundry | Vertex AI / Model Garden |
| Consumo gestionado | API de Bedrock | Serverless API de Foundry Models | APIs gestionadas de Gemini y modelos de Model Garden |
| Modelos propios/abiertos | SageMaker AI y opciones de importación en Bedrock para modelos compatibles | Managed Compute de Foundry y Azure Machine Learning | Model Garden y endpoints gestionados |
| Ecosistema | IAM, VPC, S3, CloudWatch, EKS, SageMaker | Entra ID, Virtual Network, Azure Monitor, Storage, Azure ML | IAM, VPC, Cloud Storage, Cloud Logging/Monitoring, GKE |
| Principal ventaja | Amplitud de AWS y acceso gestionado a modelos de distintos proveedores | Integración empresarial Microsoft, gobierno y variedad de despliegues | Integración de datos/ML de GCP, Model Garden y ecosistema Gemini |
| Principal inconveniente | Complejidad de servicios, cuotas y diferencias regionales | Catálogo y modalidades variables; producto y nomenclatura en evolución | Dependencia de GCP y necesidad de conocer sus servicios, cuotas y configuración |

No hay un ganador universal. Si la organización ya utiliza uno de estos clouds, la integración con identidad, redes, datos, facturación y gobierno puede pesar más que una pequeña diferencia en precio por token. Si no existe esa dependencia previa, conviene comparar coste y portabilidad con plataformas especializadas.

### 4.1. AWS: Bedrock y SageMaker AI

**Amazon Bedrock** es la opción más directa para consumir modelos gestionados mediante API sin administrar servidores de inferencia. Proporciona un catálogo de modelos de distintos proveedores y servicios complementarios para aplicaciones generativas, agentes, guardrails y bases de conocimiento.

**SageMaker AI** encaja mejor cuando se necesita más control sobre el ciclo de vida del modelo, personalización, hardware, contenedores o endpoints dedicados. Puede implicar más configuración y operación que Bedrock.

Documentación:
- [Amazon Bedrock — Overview](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)
- [Amazon Bedrock — Pricing](https://aws.amazon.com/bedrock/pricing/)
- [Amazon SageMaker AI](https://aws.amazon.com/sagemaker/)

### 4.2. Azure: Microsoft Foundry

Microsoft Foundry (denominado Azure AI Foundry en documentación y materiales anteriores) reúne catálogo, evaluación, despliegue y gobierno de modelos. Distingue modelos comercializados por Azure de modelos de partners y comunidad. Según el modelo, puede ofrecer API serverless facturada por uso o despliegue en cómputo gestionado dedicado.

Es interesante si se busca integración con Microsoft Entra ID, redes privadas, servicios Azure y controles empresariales. No debe suponerse que todos los modelos del catálogo tienen el mismo SLA, soporte, región o modalidad de facturación.

Documentación:
- [Microsoft Foundry Models — Overview](https://learn.microsoft.com/en-us/azure/foundry/concepts/foundry-models-overview)
- [Deployment overview](https://learn.microsoft.com/en-us/azure/foundry/concepts/deployments-overview)
- [Azure pricing](https://azure.microsoft.com/pricing/)

### 4.3. Google Cloud: Vertex AI y Model Garden

**Vertex AI Model Garden** permite descubrir, probar, personalizar y desplegar modelos de Google y partners, incluidos modelos abiertos. Vertex AI aporta endpoints gestionados y conexión con los servicios de datos, identidad, monitorización y seguridad de Google Cloud.

Es una opción a valorar si se quiere combinar Gemini con modelos abiertos y mantener la infraestructura de inferencia dentro de GCP. Hay que comprobar qué modelos pueden desplegarse en cada región y bajo qué modalidad.

Documentación:
- [Model Garden overview](https://cloud.google.com/vertex-ai/generative-ai/docs/model-garden/explore-models)
- [Vertex AI pricing](https://cloud.google.com/vertex-ai/pricing)
- [Google Cloud Model Garden](https://cloud.google.com/model-garden)

## 5. Hugging Face: ecosistema, proveedores y endpoints

Hugging Face no debe entenderse como un único proveedor de inferencia. Su propuesta combina varias capas:

- **Hugging Face Hub:** repositorio y catálogo de modelos, datasets y Spaces. Permite consultar tarjetas, licencias, pesos y formatos.
- **Inference Providers:** interfaz común para consumir modelos mediante proveedores asociados. Hugging Face centraliza el acceso y la facturación, pero la inferencia la ejecuta el proveedor seleccionado; la tarifa se traslada sin recargo propio de Hugging Face.
- **Inference Endpoints:** despliegues dedicados y gestionados. Se elige el modelo y hardware y se factura por el tiempo/recursos del endpoint activo.
- **Jobs y Spaces:** herramientas complementarias para ejecutar trabajos y aplicaciones relacionadas con modelos.

**Ventajas**
- Gran ecosistema para descubrir y comparar modelos abiertos.
- Permite experimentar con varios proveedores sin integrar cada API desde cero.
- Facilita una transición desde pruebas serverless a endpoints dedicados.
- Facilita revisar licencias, pesos y documentación técnica.

**Limitaciones**
- Inference Providers no implica que Hugging Face ejecute directamente todas las inferencias: hay que identificar el proveedor efectivo.
- Disponibilidad, latencia, SLA, región y política de datos dependen del proveedor y del modelo.
- Inference Endpoints puede resultar costoso si permanece activo con poca carga.
- Un modelo disponible en Hub no necesariamente es desplegable en cualquier proveedor o región.

Documentación:
- [Inference Providers](https://huggingface.co/docs/inference-providers/index)
- [Pricing and billing — Inference Providers](https://huggingface.co/docs/inference-providers/main/pricing)
- [Inference Endpoints](https://huggingface.co/docs/inference-endpoints/index)
- [Inference Endpoints pricing](https://huggingface.co/docs/inference-endpoints/main/pricing)

## 6. Proveedores especializados de inferencia

Estas plataformas pueden ser competitivas en precio, rendimiento o facilidad de despliegue, especialmente con modelos abiertos. No sustituyen necesariamente al cloud corporativo: pueden ejecutarse junto a él o sobre infraestructura propia.

### 6.1. Together AI

Ofrece inferencia serverless para modelos abiertos y endpoints dedicados para modelos abiertos, personalizados o ajustados.

- Ventajas: catálogo orientado a modelos abiertos, APIs sencillas, opciones de despliegue dedicado y herramientas de personalización.
- Inconvenientes: proveedor adicional que evaluar desde el punto de vista de seguridad, residencia, SLA, soporte y continuidad.

Documentación: [Together AI](https://www.together.ai/) · [Dedicated Inference](https://www.together.ai/dedicated-inference).

### 6.2. Fireworks AI

Se centra en servir modelos con optimizaciones de rendimiento y ofrecer APIs y despliegues dedicados.

- Ventajas: rendimiento, serving optimizado y opciones de producción.
- Inconvenientes: catálogo, optimizaciones y garantías pueden variar por modelo y modalidad.

Documentación: [Fireworks AI](https://fireworks.ai/).

### 6.3. DeepInfra

Ofrece APIs gestionadas para distintos modelos abiertos, con una propuesta orientada a simplificar el consumo y competir en coste.

- Ventajas: variedad de modelos y alternativa para comparar precios de inferencia.
- Inconvenientes: evaluar soporte empresarial, SLA, regiones, retención y continuidad de cada modelo.

Documentación: [DeepInfra](https://deepinfra.com/).

### 6.4. Baseten

Plataforma especializada en despliegue y serving de modelos, incluidos modelos propios o ajustados.

- Ventajas: endpoints de producción, control del despliegue y optimización de serving.
- Inconvenientes: mayor necesidad de dimensionar y validar el coste de capacidad; algunas condiciones pueden requerir oferta comercial.

Documentación: [Baseten](https://www.baseten.co/).

### 6.5. GroqCloud y Cerebras

Proveedores de inferencia especializados en hardware diseñado para acelerar la ejecución de modelos compatibles.

- Ventajas: pueden ofrecer latencia y velocidad de generación competitivas en su catálogo.
- Inconvenientes: catálogo más acotado y menor flexibilidad para desplegar cualquier modelo o runtime; no sustituyen a una plataforma cloud generalista.

Documentación: [GroqCloud](https://console.groq.com/docs/overview) · [Cerebras Inference](https://www.cerebras.ai/inference).

### 6.6. Replicate

Permite ejecutar modelos publicados mediante API y desplegar modelos propios con endpoints dedicados.

- Ventajas: experimentación rápida y variedad de modelos; facilita pasar de una prueba a un despliegue con mayor control.
- Inconvenientes: coste y rendimiento dependen del modelo, hardware, arranque y patrón de uso; validar SLA y latencia de arranque para cargas continuas.

Documentación: [Replicate deployments](https://replicate.com/docs/topics/deployments).

### 6.7. RunPod y Modal

Son alternativas de infraestructura para ejecutar cargas de IA, especialmente cuando se quiere desplegar un runtime propio como vLLM.

- **RunPod:** ofrece GPUs, Pods y opciones serverless. Aporta flexibilidad y control, pero requiere responsabilizarse de configuración, seguridad, escalado y observabilidad.
- **Modal:** permite ejecutar código y contenedores en infraestructura gestionada, con acceso a GPU y despliegue de endpoints. Reduce parte del trabajo de infraestructura, pero el serving y la configuración del modelo siguen siendo responsabilidad de la aplicación.

Documentación: [RunPod](https://www.runpod.io/) · [Modal](https://modal.com/).

## 7. Agregadores, gateways y capas de compatibilidad

Estas herramientas no deben confundirse con el proveedor que ejecuta el modelo. Se sitúan entre la aplicación y uno o varios proveedores para simplificar integración, routing, observabilidad y control.

| Solución | Tipo | Función principal | Ventajas | Limitaciones |
|---|---|---|---|---|
| **OpenRouter** | Agregador de APIs | API común para modelos y proveedores diferentes, con selección de rutas. | Útil para probar modelos y cambiar de proveedor rápidamente. | Añade un intermediario; comprobar proveedor efectivo, privacidad, precios y disponibilidad. |
| **LiteLLM** | SDK y proxy open source | Unifica APIs, routing, fallback, límites y seguimiento de uso/coste. | Portabilidad y control; puede autodesplegarse. | Requiere operar, proteger y actualizar el gateway; no aloja modelos por sí mismo. |
| **Portkey** | Gateway gestionado | Routing, políticas, observabilidad y gobierno de llamadas LLM. | Centraliza controles para arquitecturas multi-proveedor. | Coste y dependencia adicionales; revisar modalidad, retención y soporte. |
| **Cloudflare AI Gateway** | Gateway de APIs | Analítica, caché, reintentos y gestión de tráfico hacia proveedores. | Aporta una capa común de observabilidad y control sin cambiar el proveedor de modelo. | No reemplaza un proveedor de inferencia ni ofrece necesariamente un catálogo completo. |

Documentación:
- [OpenRouter](https://openrouter.ai/docs/overview)
- [LiteLLM Proxy](https://docs.litellm.ai/docs/)
- [Portkey](https://portkey.ai/docs/)
- [Cloudflare AI Gateway](https://developers.cloudflare.com/ai-gateway/)

Para la POC, LiteLLM merece atención como posible capa de abstracción si queremos cambiar de proveedor sin modificar la lógica de los agentes. No es obligatorio incorporarlo desde el principio: también podemos implementar un adaptador pequeño con una interfaz común y añadir un gateway cuando haya una necesidad real de routing, fallback, políticas o control centralizado.

## 8. Serving autogestionado: cuándo desplegar los pesos

Si se decide ejecutar modelos abiertos en infraestructura propia o alquilada, se necesita un runtime de inferencia. Algunas opciones habituales:

| Runtime | Enfoque | Ventajas | Limitaciones |
|---|---|---|---|
| **vLLM** | Serving de alto rendimiento | Throughput, batching continuo, uso eficiente de GPU y APIs compatibles con OpenAI en numerosos escenarios. | Requiere GPU y configuración; compatibilidad y rendimiento dependen de arquitectura, cuantización y versión. |
| **SGLang** | Serving optimizado para LLM | Optimización de ejecución, caching y rendimiento para modelos compatibles. | Verificar compatibilidad para el modelo y hardware elegidos. |
| **Hugging Face TGI** | Servidor de inferencia Transformer | Integración con el ecosistema Hugging Face y serving dedicado. | Revisar estado de mantenimiento, arquitecturas soportadas y recomendación vigente para cada modelo. |
| **Ollama** | Ejecución local simplificada | Cómodo para desarrollo, pruebas y despliegues locales pequeños. | No necesariamente es la mejor opción para cargas de producción con alta concurrencia o máximo throughput. |
| **llama.cpp** | Inferencia eficiente en CPU/GPU y modelos cuantizados | Flexibilidad, cuantización y ejecución en hardware variado, incluso sin GPU potente. | Rendimiento y funciones dependen de arquitectura, cuantización y hardware; requiere ajuste para producción. |

El coste de esta modalidad no se mide únicamente por tokens. Debe incluir GPU/CPU, memoria, almacenamiento, transferencia de datos, réplicas, disponibilidad, monitorización, mantenimiento, actualizaciones, seguridad y capacidad ociosa.

## 9. Criterios para elegir plataforma

La selección debe hacerse en función del escenario de uso y no únicamente por el precio publicado.

| Criterio | Qué comprobar |
|---|---|
| Compatibilidad del modelo | Modelo y versión exactos, cuantización, contexto, tool calling, JSON/structured outputs y streaming. |
| Calidad y estabilidad | Mismo modelo y configuración en el escenario; comprobar si el proveedor aplica cambios o versiones no fijadas. |
| Coste total | Tokens de entrada/salida, caché, batch, mínimos, capacidad reservada, horas GPU, almacenamiento, red y soporte. |
| Latencia y throughput | Tiempo hasta primer token, tokens/s, concurrencia, colas, cold starts y variabilidad. |
| Disponibilidad | Regiones, cuotas, rate limits, SLA, redundancia y fallback. |
| Privacidad y datos | Retención de prompts/respuestas, uso para entrenamiento, ubicación y transferencia internacional, cifrado, aislamiento y borrado. |
| Seguridad e identidad | IAM/RBAC, claves, secretos, identidad de servicio, redes privadas y auditoría. |
| Observabilidad | Tokens, latencia, errores, identificador del modelo/proveedor, trazas, costes y exportación de métricas. |
| Portabilidad | Compatibilidad OpenAI API, SDK propietario, formatos de herramientas, posibilidad de cambiar proveedor y restricciones contractuales. |
| Operación | Despliegue, actualizaciones, escalado, mantenimiento, soporte y esfuerzo requerido. |
| Licencia | Licencia del modelo y de sus pesos, restricciones de uso, redistribución, fine-tuning y obligaciones de atribución. |

### 9.1. Coste por incidencia

Para comparar plataformas con justicia se utilizará el mismo conjunto de incidencias y el mismo modelo siempre que sea posible. Se registrará el consumo de tokens de entrada/salida y se calculará:

$$
Coste_{incidencia}=\\sum_{i=1}^{n}\\left(
\\frac{tokens^{(i)}_{entrada}}{10^6} precio^{(i)}_{entrada}
+
\\frac{tokens^{(i)}_{salida}}{10^6} precio^{(i)}_{salida}
\\right)
+ coste_{infraestructura}
+ coste_{adicional}
$$

En APIs serverless, el coste suele calcularse por tokens o unidades de consumo. En endpoints dedicados y serving propio, hay que imputar el coste de la capacidad reservada o activa al volumen real de incidencias. Se deben separar coste variable, coste fijo y coste de capacidad ociosa.

## 10. Aplicación a la arquitectura de la POC

La arquitectura mantiene dos configuraciones de LLM:

- `agents_llm`: modelo compartido por PurchaseAgent, InventoryAgent, ManufacturingAgent y SalesAgent.
- `judge_llm`: modelo independiente para LLM-as-a-Judge.

Laya se mantiene fuera de estas configuraciones: es la primera candidata open source para las operaciones Choice y Score del motor de decisión, no un LLM generativo.

La plataforma de inferencia podría ser común a ambos LLM o diferente. Por ejemplo, los agentes podrían consumir un modelo abierto mediante Hugging Face Inference Providers o Together AI, mientras que el juez podría utilizar una API propietaria o un endpoint gestionado. No es necesario que ambos modelos compartan proveedor.

Se recomienda encapsular el acceso a los modelos detrás de adaptadores propios, de forma que la lógica de agentes y juez no dependa de un SDK concreto. La interfaz común debería contemplar, como mínimo:

- Identificador lógico (`agents_llm` o `judge_llm`).
- Proveedor y plataforma efectiva.
- Identificador y versión exacta del modelo.
- Endpoint y modalidad de despliegue.
- Parámetros de inferencia.
- Tool calling y salida estructurada.
- Tokens de entrada/salida, latencia, errores y reintentos.
- Metadatos de coste, cuando estén disponibles.

No se recomienda introducir desde el primer momento una infraestructura compleja de gateway o serving propio si una API gestionada satisface los requisitos. La abstracción en el código debe permitir evolucionar hacia LiteLLM, un gateway gestionado o vLLM sin obligar a adoptar esas piezas antes de necesitarlas.

## 11. Shortlist inicial para evaluar

Para una primera prueba de concepto, la lista de plataformas puede reducirse a:

| Prioridad | Plataforma | Motivo para incluirla |
|---|---|---|
| Alta | **Hugging Face Inference Providers** | Acceso sencillo a distintos modelos abiertos y proveedores con una integración común. |
| Alta | **Together AI** o **Fireworks AI** | Comparar proveedores especializados en serving de modelos abiertos, coste y rendimiento. |
| Alta | **Amazon Bedrock, Microsoft Foundry o Vertex AI** | Elegir al menos una plataforma hyperscaler para contrastar gobierno, integración empresarial y despliegue gestionado. La elección dependerá de la nube disponible y los requisitos de la POC. |
| Media | **DeepInfra** | Añadir una referencia de coste para modelos abiertos. |
| Media | **OpenRouter** | Facilitar pruebas comparativas y cambios de proveedor durante la experimentación. |
| Media | **LiteLLM** | Evaluar si aporta valor como gateway y capa de portabilidad cuando existan varios proveedores. |
| Posterior | **vLLM sobre RunPod, Modal o infraestructura cloud** | Medir coste y control del serving propio cuando haya un modelo finalista y un patrón de consumo conocido. |

No es necesario probar todas las plataformas. Se recomienda seleccionar dos o tres modalidades representativas y ejecutar sobre ellas el mismo benchmark de modelos y tareas.

## 12. Decisiones pendientes

- Elegir si la primera fase se realizará con APIs gestionadas o si se necesita probar desde el principio un endpoint dedicado.
- Seleccionar una plataforma hyperscaler de referencia, si la integración empresarial forma parte de los objetivos de la POC.
- Comparar Hugging Face Inference Providers con uno o dos proveedores especializados (por ejemplo, Together AI, Fireworks AI o DeepInfra).
- Decidir si una capa de abstracción propia es suficiente o si LiteLLM/gateway aporta valor desde la primera iteración.
- Definir requisitos de residencia, retención y tratamiento de datos antes de enviar información de Odoo a proveedores externos.
- Medir coste por incidencia, latencia, errores y calidad con el mismo conjunto de pruebas.
- Comprobar condiciones contractuales, SLA, cuotas y precios oficiales en el momento de la selección.

## 13. Fuentes y documentación oficial

- [Amazon Bedrock](https://docs.aws.amazon.com/bedrock/latest/userguide/what-is-bedrock.html)
- [Amazon SageMaker AI](https://aws.amazon.com/sagemaker/)
- [Microsoft Foundry Models](https://learn.microsoft.com/en-us/azure/foundry/concepts/foundry-models-overview)
- [Microsoft Foundry deployment options](https://learn.microsoft.com/en-us/azure/foundry/concepts/deployments-overview)
- [Google Cloud Model Garden](https://cloud.google.com/vertex-ai/generative-ai/docs/model-garden/explore-models)
- [Hugging Face Inference Providers](https://huggingface.co/docs/inference-providers/index)
- [Hugging Face Inference Endpoints](https://huggingface.co/docs/inference-endpoints/index)
- [Together AI](https://www.together.ai/)
- [Fireworks AI](https://fireworks.ai/)
- [DeepInfra](https://deepinfra.com/)
- [Baseten](https://www.baseten.co/)
- [GroqCloud](https://console.groq.com/docs/overview)
- [Cerebras Inference](https://www.cerebras.ai/inference)
- [Replicate deployments](https://replicate.com/docs/topics/deployments)
- [RunPod](https://www.runpod.io/)
- [Modal](https://modal.com/)
- [OpenRouter](https://openrouter.ai/docs/overview)
- [LiteLLM](https://docs.litellm.ai/docs/)
- [Portkey](https://portkey.ai/docs/)
- [Cloudflare AI Gateway](https://developers.cloudflare.com/ai-gateway/)
- [vLLM](https://docs.vllm.ai/)
- [SGLang](https://docs.sglang.ai/)
- [Hugging Face TGI](https://huggingface.co/docs/text-generation-inference/index)
- [Ollama](https://ollama.com/)
- [llama.cpp](https://github.com/ggml-org/llama.cpp)
