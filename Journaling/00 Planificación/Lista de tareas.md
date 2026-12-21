---
type: dashboard
area: proyecto
project: TFG Odoo Agentic AI
status: active
tags:
  - obsidian/dashboard
---

# TFG — Odoo + Agentic AI

> [!abstract] Objetivo
> Desarrollar un sistema de **Agentic AI para la gestión de incidencias de Supply Chain** que complemente Odoo, sin sustituirlo ni acceder directamente a PostgreSQL.

## Mapas de contenido

[[MOC - Proyecto y arquitectura]] · [[MOC - Integración agentic]] · [[MOC - Entorno e infraestructura]] · [[MOC - Odoo API y modelos]] · [[MOC - Trazabilidad y Evaluación]] · [[MOC - Registro técnico]] · [[MOC - Journaling y control de versiones]]

**Planificación:** [[Cronograma de ejecución (Gantt)]] · [[Hitos y entregables]] · [[Dependencias entre tareas]]

## Estado actual

Las columnas distinguen el grado de definición del trabajo y su realización efectiva:

- **Diseñado:** existe una decisión, especificación, diseño o procedimiento documentado.
- **Ejecutada 1.ª versión:** se ha completado una primera versión del trabajo o se ha realizado la primera implementación/prueba prevista.
- **Ejecutada versión alternativa:** se ha desarrollado y ejecutado una versión alternativa o una revisión sustancial de la primera versión.
- **Ejecutada VF:** se ha completado y validado la versión final.
- Las tres columnas de ejecución son independientes de «Diseñado». Una casilla vacía indica que esa versión todavía no se ha completado; la mera planificación no cuenta como ejecución.

### 1. Definición del proyecto y propuesta académica

| Tarea / resultado | Diseñado | Ejecutada 1.ª versión | Ejecutada versión alternativa | Ejecutada VF |
|---|:---:|:---:|:---:|:---:|
| Definir el problema: investigación de incidencias transversales de Supply Chain que requieren relacionar información distribuida entre áreas funcionales. | [x] | [x] | [ ] | [ ] |
| Definir el papel complementario del sistema agentic respecto a Odoo, sin sustituir el ERP. | [x] | [x] | [ ] | [ ] |
| Delimitar Odoo 19 Community Edition como ERP de referencia y excluir la extrapolación directa a otros ERP. | [x] | [x] | [ ] | [ ] |
| Redactar antecedentes sobre Supply Chain, ERP, automatización tradicional, IA generativa e IA agéntica. | [x] | [x] | [ ] | [ ] |
| Redactar motivación y contexto profesional y tecnológico del proyecto. | [x] | [x] | [ ] | [ ] |
| Justificar el interés por tecnologías abiertas, integración con sistemas existentes y barreras de adopción de soluciones tradicionales. | [x] | [x] | [ ] | [ ] |
| Definir alcance, delimitaciones y funcionalidades fuera de alcance. | [x] | [x] | [ ] | [ ] |
| Definir objetivo general y objetivos específicos. | [x] | [x] | [ ] | [ ] |
| Definir impacto potencial en el negocio. | [x] | [x] | [ ] | [ ] |
| Definir impacto tecnológico. | [x] | [x] | [ ] | [ ] |
| Definir impacto social y organizativo. | [x] | [x] | [ ] | [ ] |
| Definir criterios de aceptación y éxito del proyecto. | [x] | [x] | [ ] | [ ] |
| Definir entregables principales. | [x] | [x] | [ ] | [ ] |
| Definir el enfoque de evaluación sin utilizar los KPI iniciales, que han sido descartados. | [x] | [x] | [ ] | [ ] |
| Definir la metodología de investigación documental y los criterios de selección de fuentes. | [x] | [x] | [ ] | [ ] |
| Definir la metodología iterativa de diseño, desarrollo y evaluación de la POC. | [x] | [x] | [ ] | [ ] |
| Definir recursos, conocimientos técnicos, recursos bibliográficos y dependencias externas. | [x] | [x] | [ ] | [ ] |
| Identificar y clasificar riesgos; integrar el análisis DAFO como herramienta auxiliar. | [x] | [x] | [ ] | [ ] |
| Definir criterios cualitativos de probabilidad e impacto de riesgos. | [x] | [x] | [ ] | [ ] |
| Definir medidas preventivas, correctivas y estrategia de contingencia. | [x] | [x] | [ ] | [ ] |
| Estructurar las fases de trabajo del proyecto. | [x] | [x] | [ ] | [ ] |
| Preparar la estructura de apéndices para planificación, datos/escenario y evaluación. | [x] | [x] | [ ] | [ ] |
| 🟠 Integrar y revisar todos los apartados en el documento académico definitivo. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Completar la bibliografía académica y técnica y verificar las referencias en el formato requerido. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Revisar la coherencia final entre objetivos, alcance, metodología, entregables, criterios de aceptación y resultados. | [ ] | [ ] | [ ] | [ ] |

### 2. Entorno Odoo e integración básica ya comprobada

| Tarea / resultado | Diseñado | Ejecutada 1.ª versión | Ejecutada versión alternativa | Ejecutada VF |
|---|:---:|:---:|:---:|:---:|
| Preparar el entorno local Ubuntu para el TFG. | [x] | [x] | [ ] | [ ] |
| Desplegar Odoo 19 Community Edition mediante Docker Compose. | [x] | [x] | [ ] | [ ] |
| Desplegar PostgreSQL 17 como contenedor independiente. | [x] | [x] | [ ] | [ ] |
| Configurar la base de datos de trabajo `Odoo-tfg`. | [x] | [x] | [ ] | [ ] |
| Instalar los módulos funcionales `sale_management`, `purchase`, `stock` y `mrp`. | [x] | [x] | [ ] | [ ] |
| Activar y explorar los datos de demostración de Odoo para pruebas técnicas iniciales. | [x] | [x] | [ ] | [ ] |
| Configurar el acceso a la API externa JSON-2 y la autenticación mediante API key. | [x] | [x] | [ ] | [ ] |
| Ejecutar una consulta real `purchase.order/search_read` mediante JSON-2 y recuperar registros de compra. | [x] | [x] | [ ] | [ ] |
| Comprobar el flujo JSON-2 → método del modelo → ORM → PostgreSQL → respuesta JSON. | [x] | [x] | [ ] | [ ] |
| Instalar y conectar DBeaver para inspeccionar el esquema físico de PostgreSQL. | [x] | [x] | [ ] | [ ] |
| Confirmar que la inspección directa de PostgreSQL se limita al análisis técnico y no será el mecanismo de acceso de los agentes. | [x] | [x] | [ ] | [ ] |

### 3. Inventario técnico y análisis del esquema de Odoo

| Tarea / resultado | Diseñado | Ejecutada 1.ª versión | Ejecutada versión alternativa | Ejecutada VF |
|---|:---:|:---:|:---:|:---:|
| Definir el alcance de módulos para el análisis del escenario de Supply Chain. | [x] | [x] | [ ] | [ ] |
| Identificar los cuatro módulos funcionales principales: Compras, Inventario, Fabricación y Ventas. | [x] | [x] | [ ] | [ ] |
| Ampliar el inventario técnico a 16 módulos funcionales y extensiones relacionadas, incluyendo dependencias de Compras, Inventario, Fabricación, Ventas, productos, unidades de medida y caducidades. | [x] | [x] | [ ] | [ ] |
| Diferenciar los 16 módulos seleccionados de los cuatro módulos funcionales principales y de las dependencias técnicas transitivas. | [x] | [x] | [ ] | [ ] |
| Extraer los módulos instalados y sus dependencias desde los metadatos de Odoo. | [x] | [x] | [ ] | [ ] |
| Extraer los modelos y campos registrados mediante los modelos técnicos del ORM (`ir.model`, `ir.model.fields`, `ir.module.module` y dependencias). | [x] | [x] | [ ] | [ ] |
| Exportar los metadatos del ORM a ficheros JSON. | [x] | [x] | [ ] | [ ] |
| Inspeccionar tablas, columnas, claves primarias, claves foráneas, restricciones e índices de PostgreSQL. | [x] | [x] | [ ] | [ ] |
| Inspeccionar 27 tablas principales relacionadas con el alcance funcional. | [x] | [x] | [ ] | [ ] |
| Definir una selección acotada de modelos principales y modelos relacionados directamente, sin expandir recursivamente todo el grafo. | [x] | [x] | [ ] | [ ] |
| Desarrollar `analyze_scope.py` para explorar módulos, modelos y campos. | [x] | [x] | [ ] | [ ] |
| Desarrollar `reduce_scope.py` para reducir el alcance a módulos, modelos principales y relaciones directas. | [x] | [x] | [ ] | [ ] |
| Desarrollar `generate_workbook.py` para consolidar los metadatos del ORM y las exportaciones SQL. | [x] | [x] | [ ] | [ ] |
| Generar `odoo_schema_inventory.xlsx` con ocho hojas de inventario. | [x] | [x] | [ ] | [ ] |
| Documentar los recuentos obtenidos: 77 módulos instalados, 469 modelos y 9.205 campos registrados en la instalación; 117 modelos y 4.539 campos en la selección documentada. | [x] | [x] | [ ] | [ ] |
| Documentar el inventario, el alcance, los scripts y la estructura de los ficheros generados. | [x] | [x] | [ ] | [ ] |
| 🟠 Auditar los CSV y el libro Excel para revisar recuentos y posibles duplicidades en restricciones e índices. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Revisar el libro Excel en LibreOffice Calc. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Completar el análisis de modelos, campos y relaciones de negocio necesarios para el generador de datos. | [x] | [ ] | [ ] | [ ] |
| 🟠 Determinar el orden de creación de registros y las relaciones que deben validarse durante la carga de datos sintéticos. | [x] | [ ] | [ ] | [ ] |
| 🟠 Completar las verificaciones pendientes del inventario de módulos: dependencias directas y transitivas, origen de `api_doc` y configuración de la localización de la compañía. | [ ] | [ ] | [ ] | [ ] |

### 4. Escenario experimental y datos sintéticos

| Tarea / resultado | Diseñado | Ejecutada 1.ª versión | Ejecutada versión alternativa | Ejecutada VF |
|---|:---:|:---:|:---:|:---:|
| Definir un escenario sintético de una empresa fabricante y distribuidora de sushi. | [x] | [ ] | [ ] | [ ] |
| Definir una única incidencia de referencia: reducción inesperada de la disponibilidad de salmón fresco. | [x] | [ ] | [ ] | [ ] |
| Definir una situación inicial estable, con stock suficiente para dos días de consumo de los ingredientes. | [x] | [ ] | [ ] | [ ] |
| Definir que la incidencia se introducirá mediante un trigger reproducible que reduzca la disponibilidad de salmón, no mediante un retraso inicial de proveedor. | [x] | [ ] | [ ] | [ ] |
| Definir una producción de referencia de 10.000 bandejas diarias: 5.000 de 10 piezas y 5.000 de 15 piezas. | [x] | [ ] | [ ] | [ ] |
| Definir los cinco ingredientes y sus unidades de medida. | [x] | [ ] | [ ] | [ ] |
| Definir la receta lógica por bandeja: 0,30 kg de salmón, 0,25 kg de arroz, 2 unidades de nori, 0,20 kg de aguacate y 0,10 kg de queso crema. | [x] | [ ] | [ ] | [ ] |
| Calcular las necesidades diarias de ingredientes derivadas de la receta y del volumen de fabricación. | [x] | [ ] | [ ] | [ ] |
| Definir dos proveedores sintéticos, uno principal y otro alternativo para el nivel 5. | [x] | [ ] | [ ] | [ ] |
| Definir un mínimo de cinco clientes sintéticos y una distribución de referencia de pedidos. | [x] | [ ] | [ ] | [ ] |
| Definir pedidos de compra, pedidos de venta, órdenes de fabricación y listas de materiales mediante referencias lógicas `TFG-...`. | [x] | [ ] | [ ] | [ ] |
| Definir la correspondencia que deberá mantenerse entre referencias lógicas y los identificadores internos reales de Odoo. | [x] | [ ] | [ ] | [ ] |
| Definir trazabilidad por lotes para materias primas y productos terminados. | [x] | [ ] | [ ] | [ ] |
| Definir el uso de fechas de caducidad para los productos y lotes, aprovechando la funcionalidad de `product_expiry`. | [x] | [ ] | [ ] | [ ] |
| Instalar y verificar el módulo `product_expiry` en el entorno de Odoo. | [x] | [x] | [ ] | [ ] |
| Definir cinco niveles de complejidad creciente dentro del mismo tipo de incidencia. | [x] | [ ] | [ ] | [ ] |
| 🟠 Confirmar las denominaciones y los criterios exactos de los cinco niveles, manteniendo diferenciadas la complejidad de investigación y la gravedad de la incidencia. | [ ] | [ ] | [ ] | [ ] |
| Nivel 1: investigación localizada en Compras e Inventario. | [x] | [ ] | [ ] | [ ] |
| Nivel 2: disponibilidad efectiva, reservas, movimientos, ubicaciones, lotes y caducidades. | [x] | [ ] | [ ] | [ ] |
| Nivel 3: necesidades de componentes y órdenes de fabricación afectadas. | [x] | [ ] | [ ] | [ ] |
| Nivel 4: pedidos de venta y compromisos comerciales afectados. | [x] | [ ] | [ ] | [ ] |
| Nivel 5: alternativas de aprovisionamiento y existencias en otras ubicaciones. | [x] | [ ] | [ ] | [ ] |
| Definir las condiciones iniciales, evidencias necesarias y resultados esperados por nivel. | [x] | [ ] | [ ] | [ ] |
| Definir el uso de `ground truth` y `reference paths` como referencias independientes para contrastar las investigaciones. | [x] | [ ] | [ ] | [ ] |
| 🟠 Concretar el manifiesto reproducible con registros, cantidades, fechas, lotes, caducidades, relaciones y condiciones de cada experimento. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Verificar en Odoo la configuración de productos, variantes, unidades de medida y BoM para los dos formatos de bandeja. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Definir el mecanismo exacto del trigger y la operación de inventario que reducirá la disponibilidad de salmón. | [ ] | [ ] | [ ] | [ ] |
| Diseñar el generador de datos sintéticos y la carga masiva mediante API JSON-2/ORM. | [x] | [ ] | [ ] | [ ] |
| 🟠 Implementar el generador y cargar los registros sintéticos en Odoo. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Validar la coherencia de compras, recepciones, stock, lotes, caducidades, fabricación y ventas tras la carga. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Ejecutar y validar los cinco niveles de complejidad con datos reproducibles. | [ ] | [ ] | [ ] | [ ] |

### 5. Análisis funcional y técnico

| Tarea / resultado | Diseñado | Ejecutada 1.ª versión | Ejecutada versión alternativa | Ejecutada VF |
|---|:---:|:---:|:---:|:---:|
| **Análisis funcional** | | | | |
| Elaborar el documento de Análisis Funcional y su diagrama asociado. | [x] | [x] | [ ] | [ ] |
| Describir el proceso de investigación: inicio de una incidencia, activación del sistema y desarrollo de la investigación hasta su cierre. | [x] | [x] | [ ] | [ ] |
| Identificar los actores y definir sus responsabilidades: Odoo, orquestador, agentes especializados, evaluadores y usuario. | [x] | [x] | [ ] | [ ] |
| Especificar los requisitos funcionales: información que consulta cada agente, investigaciones que realiza y resultados que proporciona. | [x] | [x] | [ ] | [ ] |
| Definir las reglas de negocio para identificar áreas afectadas, relacionar procesos y valorar alternativas. | [x] | [x] | [ ] | [ ] |
| Describir los flujos de trabajo: secuencia de investigación, coordinación de agentes y consolidación de resultados. | [x] | [x] | [ ] | [ ] |
| Definir los resultados esperados: contenido de `IncidentAnalysis`, evidencias, conclusiones y propuestas. | [x] | [x] | [ ] | [ ] |
| Especificar la supervisión humana: información presentada al usuario y decisiones que permanecen bajo su responsabilidad. | [x] | [x] | [ ] | [ ] |
| Describir los casos de uso y escenarios correspondientes a los cinco niveles de complejidad de la incidencia de suministro de salmón. | [x] | [x] | [ ] | [ ] |
| Revisar y cerrar las preguntas abiertas del Análisis Funcional, contrastando las decisiones con el diseño y la implementación. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Resolver el alcance funcional de cada investigación: incidencia y producto únicos o agrupados, niveles preconfigurados y tratamiento de incidencias que combinen varios niveles. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Concretar el inicio manual y automático, el usuario funcional, los perfiles de acceso y la información que se registrará sobre las decisiones humanas. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Definir los criterios funcionales de suficiencia de información, investigación adicional, cierre y tratamiento de resultados incompletos o contradictorios. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Definir los criterios de pertinencia, procedencia y suficiencia de las evidencias, así como el tratamiento de información sensible y discrepancias entre registros. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Concretar el ciclo de vida funcional de las investigaciones: estados, reapertura, versiones y conservación de análisis y evidencias. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Definir los criterios de aceptación y evaluabilidad de las propuestas por nivel, las consecuencias que consultará Score y la presentación de incertidumbre y discrepancias entre orquestador, juez y optimizador. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Decidir si la decisión humana se integra en `IncidentAnalysis` o se conserva como un registro asociado a la investigación. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Actualizar el diagrama funcional una vez resueltas las preguntas abiertas sobre incidencia, inicio, coordinación, clasificación y supervisión humana. | [ ] | [ ] | [ ] | [ ] |
| **Análisis técnico** | | | | |
| Elaborar el documento de Análisis Técnico a partir del Análisis Funcional y de las decisiones arquitectónicas del proyecto. | [x] | [ ] | [ ] | [ ] |
| Definir la arquitectura técnica: componentes, responsabilidades, dependencias e interfaces. | [x] | [ ] | [ ] | [ ] |
| Especificar la integración con Odoo: API JSON-2, ORM, autenticación, permisos y MCP. | [x] | [ ] | [ ] | [ ] |
| Diseñar la orquestación con LangGraph: grafos, nodos, transiciones y estructura del estado. | [x] | [ ] | [ ] | [ ] |
| Especificar los agentes: implementación, modelos LLM, prompts, herramientas y contratos de entrada y salida. | [x] | [ ] | [ ] | [ ] |
| Diseñar el Agent Harness: ciclo de vida, gestión del contexto, límites de ejecución y gestión de herramientas. | [x] | [ ] | [ ] | [ ] |
| Definir los guardrails: validaciones deterministas, control de errores, reintentos y medidas de seguridad. | [x] | [ ] | [ ] | [ ] |
| Diseñar la gestión del estado: estructura técnica de `IncidentAnalysis`, persistencia, base `agentic_db` y checkpoints. | [ ] | [ ] | [ ] | [ ] |
| Especificar la observabilidad y la instrumentación con OpenTelemetry. | [x] | [ ] | [ ] | [ ] |
| Definir las interfaces de los evaluadores: contrato del LLM-as-a-Judge, rúbrica y formulación del optimizador matemático. | [x] | [ ] | [ ] | [ ] |
| Diseñar la interfaz Streamlit y la presentación de los resultados de la investigación y de los evaluadores. | [x] | [ ] | [ ] | [ ] |
| Revisar la coherencia entre los análisis funcional y técnico, la arquitectura documentada y los requisitos de la POC. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Resolver las preguntas abiertas restantes del Análisis Técnico y reflejar las decisiones resultantes en la especificación y los diagramas técnicos. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Cerrar las decisiones pendientes sobre la estructura del proyecto de desarrollo: procesos, persistencia, contratos entre componentes, configuración y exposición de interfaces. | [ ] | [ ] | [ ] | [ ] |

### 6. Arquitectura de integración y sistema multiagente

| Tarea / resultado | Diseñado | Ejecutada 1.ª versión | Ejecutada versión alternativa | Ejecutada VF |
|---|:---:|:---:|:---:|:---:|
| Definir una arquitectura complementaria a Odoo, con separación entre ERP, integración, orquestación, agentes, evaluación e interfaz. | [x] | [ ] | [ ] | [ ] |
| Definir el flujo de activación Odoo Automation Rule → webhook → orquestador LangGraph. | [x] | [ ] | [ ] | [ ] |
| Definir la API JSON-2 como interfaz de acceso de los agentes a Odoo mediante el ORM y los permisos del ERP. | [x] | [x] | [ ] | [ ] |
| Definir MCP como capa semántica y controlada entre los agentes y la API JSON-2. | [x] | [x] | [ ] | [ ] |
| Definir el cliente común `OdooAPIClient` para centralizar las llamadas a la API JSON-2. | [x] | [ ] | [ ] | [ ] |
| Definir un catálogo inicial de herramientas de consulta por dominio funcional. | [x] | [x] | [ ] | [ ] |
| 🟠 Contrastar el catálogo de herramientas MCP con los modelos, campos y relaciones reales de Odoo 19 y decidir qué herramientas serán compartidas o específicas de cada agente. | [ ] | [ ] | [ ] | [ ] |
| Definir un único servidor MCP con herramientas agrupadas por dominio funcional y subconjuntos disponibles para cada agente. | [x] | [x] | [ ] | [ ] |
| Definir Tools como único elemento MCP de la primera versión, dejando Resources y Prompts fuera del alcance inicial. | [x] | [x] | [ ] | [ ] |
| Definir la integración de clientes MCP con LangGraph para descubrir y adaptar las herramientas al formato utilizado por los agentes. | [x] | [x] | [ ] | [ ] |
| Definir como criterio de autorización la combinación de filtrado de herramientas en LangGraph y validación adicional en el servidor MCP, con los permisos de Odoo como barrera adicional. | [x] | [x] | [ ] | [ ] |
| 🟠 Concretar un mecanismo fiable de identificación del agente en cada petición MCP y evitar que pueda falsificarse desde los argumentos o instrucciones del agente. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Verificar la integración del SDK MCP con LangGraph/LangChain y fijar versiones compatibles de las dependencias. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Implementar y probar el cliente MCP utilizado por los agentes y la adaptación de las herramientas al formato de LangGraph. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Configurar la autenticación y el control de acceso entre los clientes MCP y el servidor desplegado mediante Streamable HTTP. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Concretar los contratos de entrada y salida, validación de parámetros, modelos, campos, filtros, límites de resultados, errores y autorización por agente; garantizar que el catálogo expuesto sea de solo lectura y no incluya operaciones de escritura. | [ ] | [ ] | [ ] | [ ] |
| Seleccionar el SDK oficial MCP para Python, Streamable HTTP como transporte y el despliegue del servidor como proceso/contenedor independiente. | [x] | [x] | [ ] | [ ] |\n| Definir la estrategia de versionado y compatibilidad de los contratos de las herramientas MCP. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Implementar el servidor MCP en Python mediante el SDK oficial y desplegarlo como servicio independiente con Streamable HTTP. | [ ] | [ ] | [ ] | [ ] |\n| 🟠 Implementar las herramientas MCP de solo lectura, agrupadas por los dominios de Compras, Inventario, Fabricación y Ventas. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Implementar y probar `OdooAPIClient`. | [ ] | [ ] | [ ] | [ ] |
| Definir LangGraph como orquestador central y gestor del flujo de investigación. | [x] | [ ] | [ ] | [ ] |
| Definir la arquitectura en estrella: los agentes no se comunican directamente y devuelven sus resultados al orquestador. | [x] | [ ] | [ ] | [ ] |
| Definir la recepción del evento, inicialización del estado, selección de agentes, coordinación e integración de resultados. | [x] | [ ] | [ ] | [ ] |
| Definir los cuatro agentes especializados: PurchaseAgent, InventoryAgent, ManufacturingAgent y SalesAgent. | [x] | [ ] | [ ] | [ ] |
| Definir las responsabilidades funcionales y límites de cada agente. | [x] | [ ] | [ ] | [ ] |
| 🟠 Diseñar e implementar PurchaseAgent. | [x] | [ ] | [ ] | [ ] |
| 🟠 Diseñar e implementar InventoryAgent. | [x] | [ ] | [ ] | [ ] |
| 🟠 Diseñar e implementar ManufacturingAgent. | [x] | [ ] | [ ] | [ ] |
| 🟠 Diseñar e implementar SalesAgent. | [x] | [ ] | [ ] | [ ] |
| 🟠 Concretar los modelos por agente, el versionado y las pruebas de prompts, los contratos JSON de salida y el tratamiento de contradicciones entre agentes o consultas. | [ ] | [ ] | [ ] | [ ] |
| Definir el objeto consolidado `IncidentAnalysis` como resultado de la investigación. | [x] | [ ] | [ ] | [ ] |
| 🟠 Concretar el esquema de `IncidentAnalysis`, sus bloques, relaciones y ciclo de vida. | [ ] | [ ] | [ ] | [ ] |
| Definir el Agent Harness para gestionar contexto, ciclo de vida de agentes, interacciones LLM/tools, permisos, límites y condiciones de parada. | [x] | [ ] | [ ] | [ ] |
| 🟠 Implementar el Agent Harness. | [ ] | [ ] | [ ] | [ ] |
| Definir guardrails para validar parámetros y resultados, limitar herramientas, gestionar errores y reintentos y prevenir prompt injection. | [x] | [ ] | [ ] | [ ] |
| 🟠 Implementar y probar los guardrails y las validaciones deterministas. | [ ] | [ ] | [ ] | [ ] |
| Definir la gestión de errores, excepciones, límites de ejecución, iteraciones y reintentos. | [x] | [ ] | [ ] | [ ] |
| 🟠 Concretar el servicio definitivo de recepción del webhook, el papel de FastAPI y su despliegue. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Definir la identidad y los permisos del usuario técnico de Odoo, la consulta en tiempo real frente al uso de caché y el tratamiento de cambios en los datos durante una investigación. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Definir cómo se separarán los procesos y servicios de FastAPI, LangGraph y el servidor MCP, incluyendo sus interfaces de comunicación. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Especificar el evento concreto de Odoo que iniciará la investigación y el contrato del webhook: payload, validaciones, autenticación e identificador del evento. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Definir los criterios de routing de LangGraph, la selección de agentes, las condiciones de paralelismo y secuenciación, los límites de iteración y las condiciones de cierre. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Implementar la recepción real de eventos mediante Automation Rules y webhooks. | [x] | [ ] | [ ] | [ ] |
| 🟠 Integrar el flujo completo de evento, orquestador, agentes, herramientas y consolidación. | [ ] | [ ] | [ ] | [ ] |

### 7. Jev, razonamiento estructurado y gestión del estado

| Tarea / resultado | Diseñado | Ejecutada 1.ª versión | Ejecutada versión alternativa | Ejecutada VF |
|---|:---:|:---:|:---:|:---:|
| Definir Jev como mecanismo de evaluación/decisión estructurada, no como agente de investigación ni como evaluador de calidad final. | [x] | [ ] | [ ] | [ ] |
| Definir Jev Choice para clasificar preliminarmente la incidencia en uno de los cinco niveles. | [x] | [ ] | [ ] | [ ] |
| Definir que Choice no sustituye el routing ni la selección de agentes, que corresponden a LangGraph. | [x] | [ ] | [ ] | [ ] |
| Definir Jev Score para estimaciones probabilísticas sobre consecuencias concretas una vez recopilada la información. | [x] | [ ] | [ ] | [ ] |
| Definir cómo incorporar las respuestas estructuradas de Jev al estado y al análisis consolidado, distinguiéndolas de hechos verificados. | [x] | [ ] | [ ] | [ ] |
| 🟠 Seleccionar y configurar los modelos LLM y concretar proveedor, parámetros, formatos y costes. | [ ] | [ ] | [ ] | [ ] |
| Elaborar la comparativa de plataformas para desplegar y consumir modelos LLM, diferenciando modelos, plataformas de inferencia, runtimes y gateways. | [x] | [x] | [ ] | [ ] |
| Documentar y comparar las alternativas de hyperscalers (AWS, Azure y Google Cloud), Hugging Face, proveedores especializados, agregadores, APIs directas y serving autogestionado. | [x] | [x] | [ ] | [ ] |
| Definir criterios de comparación que incluyan coste total, calidad de inferencia, privacidad, latencia, disponibilidad, cuotas, SLA y esfuerzo de operación. | [x] | [x] | [ ] | [ ] |
| Elaborar una shortlist inicial de plataformas candidatas, manteniendo la selección definitiva pendiente de pruebas y validación. | [x] | [x] | [ ] | [ ] |
| 🟠 Seleccionar las plataformas y modelos candidatos para una comparación experimental homogénea. | [x] | [ ] | [ ] | [ ] |
| 🟠 Diseñar y ejecutar un benchmark con las mismas incidencias, prompts, parámetros y condiciones de carga para las alternativas seleccionadas. | [x] | [ ] | [ ] | [ ] |
| 🟠 Calcular el coste total por investigación, incluyendo tokens, llamadas, reintentos, infraestructura y otros costes aplicables. | [x] | [ ] | [ ] | [ ] |
| 🟠 Comparar latencia, disponibilidad observada, límites de uso y comportamiento ante errores bajo condiciones equivalentes. | [x] | [ ] | [ ] | [ ] |
| 🟠 Evaluar documentalmente privacidad, residencia, retención, uso de datos, SLA y condiciones contractuales de cada alternativa. | [x] | [ ] | [ ] | [ ] |
| 🟠 Estimar el esfuerzo de operación y mantenimiento de las alternativas gestionadas y autogestionadas. | [x] | [ ] | [ ] | [ ] |
| 🟠 Validar técnicamente las integraciones y la semántica de Choice, Score y Noul en Laya y, si procede, su compatibilidad con el contrato de Jev. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Concretar los valores y descripciones de Choice, la revisión de la clasificación inicial y su versionado, así como las preguntas estándar de Score y la presentación de estimaciones inciertas. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Validar la compatibilidad de las versiones de Python, FastAPI, LangGraph y SDK MCP; fijar las versiones de las dependencias y generar el lockfile reproducible del proyecto. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Decidir si la inferencia se consumirá mediante APIs gestionadas o endpoints dedicados y si se necesita LiteLLM u otra capa de gateway desde la primera iteración. | [ ] | [ ] | [ ] | [ ] |
| Definir el estado compartido de la investigación y la información que contiene. | [x] | [ ] | [ ] | [ ] |
| 🟠 Concretar el esquema técnico del estado de LangGraph, sus campos, estructura, transiciones y datos necesarios para reanudar una investigación. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Decidir el mecanismo de persistencia y recuperación del estado, incluidos los posibles checkpoints de LangGraph. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Diseñar la base independiente `agentic_db` para persistir `IncidentAnalysis`. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Definir el esquema, ciclo de vida, retención y relación de `IncidentAnalysis` con Odoo y las trazas. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Implementar la persistencia y recuperación de investigaciones. | [ ] | [ ] | [ ] | [ ] |
| Definir qué información se conserva para trazabilidad: consultas, evidencias, resultados, inferencias, justificaciones y procedencia. | [x] | [ ] | [ ] | [ ] |
| Excluir el almacenamiento del razonamiento interno de los modelos (*Chain of Thought*). | [x] | [ ] | [ ] | [ ] |

### 8. Observabilidad, interfaz y supervisión humana

| Tarea / resultado | Diseñado | Ejecutada 1.ª versión | Ejecutada versión alternativa | Ejecutada VF |
|---|:---:|:---:|:---:|:---:|
| Seleccionar OpenTelemetry como tecnología de observabilidad. | [x] | [ ] | [ ] | [ ] |
| Definir la instrumentación prevista del webhook, orquestador, agentes, MCP, API Odoo e interacciones LLM. | [x] | [ ] | [ ] | [ ] |
| Definir trazas, métricas, logs e identificador de correlación por investigación. | [x] | [ ] | [ ] | [ ] |
| Concretar atributos, eventos, propagación de contexto, retención y filtrado de información sensible. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Seleccionar y configurar el backend de OpenTelemetry para recibir, almacenar y consultar trazas, métricas y logs. | [ ] | [ ] | [ ] | [ ] |
| Ampliar el diseño de observabilidad para recoger métricas operativas de inferencia: consumo, coste estimado, latencia, disponibilidad, cuotas, errores y reintentos. | [x] | [x] | [ ] | [ ] |
| Definir la comparación de latencia mediante percentiles P50, P95 y P99, además de medidas agregadas por llamada e investigación. | [x] | [x] | [ ] | [ ] |
| Definir el contraste entre disponibilidad observada y SLA contractual, distinguiendo métricas de telemetría y compromisos del proveedor. | [x] | [x] | [ ] | [ ] |
| Definir el registro de intervenciones manuales y tiempo dedicado como información complementaria para estimar el esfuerzo operativo. | [x] | [x] | [ ] | [ ] |
| Definir la evaluación documental independiente de privacidad: retención, residencia, uso para entrenamiento, controles de acceso y garantías contractuales. | [x] | [x] | [ ] | [ ] |
| 🟠 Implementar la recogida y agregación de métricas operativas de inferencia y el cálculo de coste por llamada e investigación. | [x] | [ ] | [ ] | [ ] |
| 🟠 Incorporar métricas de cuotas, rate limits, disponibilidad observada y errores de proveedor, según la información expuesta por cada API. | [x] | [ ] | [ ] | [ ] |
| 🟠 Definir un procedimiento homogéneo para contrastar métricas observadas con los SLA, cuotas y condiciones contractuales de cada proveedor. | [x] | [ ] | [ ] | [ ] |
| 🟠 Definir y aplicar un procedimiento de evaluación de privacidad y tratamiento de datos para las plataformas candidatas. | [x] | [ ] | [ ] | [ ] |
| 🟠 Concretar la instrumentación de Odoo, MCP y los clientes LLM, incluidos los atributos y eventos disponibles en cada integración y la propagación del contexto de correlación. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Implementar y validar la instrumentación OpenTelemetry. | [ ] | [ ] | [ ] | [ ] |
| Definir Streamlit como interfaz de la POC. | [x] | [ ] | [ ] | [ ] |
| Diseñar la presentación del estado de investigación, evidencias, consultas, conclusiones y propuestas. | [x] | [ ] | [ ] | [ ] |
| Diseñar la presentación diferenciada del análisis del orquestador, del LLM-as-a-Judge y del optimizador. | [x] | [ ] | [ ] | [ ] |
| 🟠 Concretar el alcance funcional de Streamlit: vistas, navegación, detalle de evidencias, estado de ejecución y presentación de resultados parciales y finales. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Definir e implementar el registro de la decisión humana sobre las propuestas (aceptar, rechazar, modificar o aplazar), incluyendo responsable, fecha y justificación. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Implementar la interfaz Streamlit e integrarla con los resultados del sistema. | [ ] | [ ] | [ ] | [ ] |
| Definir la revisión humana de las conclusiones y propuestas antes de cualquier decisión con impacto. | [x] | [ ] | [ ] | [ ] |
| Mantener la POC en modo de consulta: los agentes no ejecutan modificaciones ni transacciones en Odoo. | [x] | [ ] | [ ] | [ ] |
| Definir la posible evolución de interfaz React + Node.js + AG-UI, fuera del alcance inicial. | [x] | [ ] | [ ] | [ ] |

### 9. Evaluación experimental

| Tarea / resultado | Diseñado | Ejecutada 1.ª versión | Ejecutada versión alternativa | Ejecutada VF |
|---|:---:|:---:|:---:|:---:|
| Definir un diseño experimental con un único tipo de incidencia y cinco niveles de complejidad creciente. | [x] | [ ] | [ ] | [ ] |
| Definir condiciones iniciales, datos de referencia y resultados esperados por nivel. | [x] | [ ] | [ ] | [ ] |
| Definir `ground truth` y `reference paths` para contrastar consultas, evidencias, relaciones y conclusiones. | [x] | [ ] | [ ] | [ ] |
| Definir la evaluación técnica del comportamiento del sistema: selección de agentes, herramientas, consultas, errores, reintentos y coordinación. | [x] | [ ] | [ ] | [ ] |
| Definir el análisis de latencia, duración, llamadas y recursos como información complementaria, sin recuperar los KPI descartados. | [x] | [ ] | [ ] | [ ] |
| Diseñar el LLM-as-a-Judge como evaluador independiente del objeto `IncidentAnalysis`. | [x] | [ ] | [ ] | [ ] |
| Definir las cinco dimensiones del juez: relevancia, completitud semántica, coherencia, calidad de conclusiones y fundamentación. | [x] | [ ] | [ ] | [ ] |
| Definir la rúbrica inicial de 0 a 2 puntos por dimensión, máximo 10 y sin ponderaciones diferenciadas. | [x] | [ ] | [ ] | [ ] |
| Definir la salida del juez con puntuaciones, justificaciones, omisiones, contradicciones y afirmaciones insuficientemente fundamentadas. | [x] | [ ] | [ ] | [ ] |
| Definir el contraste de la rúbrica con revisión humana. | [x] | [ ] | [ ] | [ ] |
| 🟠 Determinar el número de ejecuciones por escenario y el procedimiento de revisión humana para analizar la estabilidad y el acuerdo con las evaluaciones del juez. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Seleccionar y concretar la tecnología del LLM-as-a-Judge y del optimizador matemático, incluidos modelo, proveedor o solver/biblioteca, interfaces y formatos de intercambio. | [ ] | [ ] | [ ] | [ ] |
| Diseñar el optimizador matemático como evaluador externo e independiente de las propuestas del orquestador. | [x] | [ ] | [ ] | [ ] |
| Definir el enfoque de optimización jerárquica/lexicográfica, sin reducir prioridades a una suma ponderada única. | [x] | [ ] | [ ] | [ ] |
| Definir objetivos operativos iniciales: minimizar incumplimientos/retrasos comerciales, costes adicionales y desviaciones de fabricación, por orden de prioridad. | [x] | [ ] | [ ] | [ ] |
| Identificar las restricciones previstas: balance de stock, recepciones, consumo de fabricación, BoM, capacidad, pedidos y fechas. | [x] | [ ] | [ ] | [ ] |
| Definir que solo se evaluarán mediante optimización las propuestas formalizables; las demás se clasificarán como no evaluables, no como inviables. | [x] | [ ] | [ ] | [ ] |
| Concretar la formulación matemática: distinguir producción planificada y capacidad máxima, fijar cantidades y fechas de pedidos, plazos/costes/límites de proveedores, disponibilidad de salmón por periodo, horizonte temporal y medida de incumplimientos y retrasos. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Implementar y validar el LLM-as-a-Judge. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Implementar y validar el modelo de optimización matemática. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Concretar el flujo HITL de los evaluadores: invocaciones, contratos de entrada y salida entre `IncidentAnalysis`, juez, optimizador y Streamlit, y presentación diferenciada de resultados no evaluables. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Definir cómo se persistirán y correlacionarán los resultados del juez y del optimizador con la investigación, la incidencia de origen y las trazas. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Ejecutar pruebas técnicas de extremo a extremo. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Ejecutar los cinco niveles experimentales y, cuando proceda, repeticiones controladas. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Analizar resultados técnicos, semánticos y operativos, así como errores, omisiones, discrepancias y limitaciones. | [x] | [ ] | [ ] | [ ] |
| Documentar resultados experimentales y conclusiones en la memoria del TFG. | [ ] | [ ] | [ ] | [ ] |

### 10. Seguridad, aspectos éticos y marco normativo

| Tarea / resultado | Diseñado | Ejecutada 1.ª versión | Ejecutada versión alternativa | Ejecutada VF |
|---|:---:|:---:|:---:|:---:|
| Identificar el RGPD como marco aplicable a la protección de datos personales, según los datos y tratamientos del sistema. | [x] | [ ] | [ ] | [ ] |
| Identificar el Reglamento de IA de la UE (AI Act) y la necesidad de analizar su aplicabilidad según finalidad y contexto. | [x] | [ ] | [ ] | [ ] |
| Incorporar supervisión humana, transparencia, trazabilidad y responsabilidad en el diseño. | [x] | [ ] | [ ] | [ ] |
| Definir el principio de mínimo privilegio y el respeto a los permisos de Odoo. | [x] | [ ] | [ ] | [ ] |
| Identificar riesgos de prompt injection, uso indebido de herramientas, exposición de información y propagación de errores. | [x] | [ ] | [ ] | [ ] |
| Utilizar NIST AI RMF y OWASP como referencias de buenas prácticas, no como normativa obligatoria. | [x] | [ ] | [ ] | [ ] |
| 🟠 Concretar controles de seguridad, privacidad, retención y tratamiento de información en la implementación. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Verificar la aplicación de los requisitos éticos, legales y de seguridad en el sistema implementado. | [ ] | [ ] | [ ] | [ ] |

### 11. Documentación, repositorio y planificación

| Tarea / resultado | Diseñado | Ejecutada 1.ª versión | Ejecutada versión alternativa | Ejecutada VF |
|---|:---:|:---:|:---:|:---:|
| Organizar el repositorio y la documentación técnica del proyecto en GitHub/Obsidian. | [x] | [x] | [ ] | [ ] |
| Mantener separada la documentación del TFG del entorno de ejecución. | [x] | [x] | [ ] | [ ] |
| Crear y mantener documentación de entorno, módulos, API, inventario de esquema, arquitectura, escenario, integración y evaluación. | [x] | [x] | [ ] | [ ] |
| Crear el documento [[Plataformas para desplegar y consumir modelos LLM]], con panorama de mercado, comparativa de proveedores y criterios de selección. | [x] | [x] | [ ] | [ ] |
| Ampliar el documento [[Observabilidad del sistema agentic]] con métricas operativas de inferencia y límites de OpenTelemetry. | [x] | [x] | [ ] | [ ] |
| Definir las ocho fases generales de ejecución del proyecto. | [x] | [ ] | [ ] | [ ] |
| 🟠 Completar fechas, duración y secuencia temporal del cronograma Gantt. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Asignar fechas objetivo y criterios de cierre a los hitos. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Revisar y actualizar el estado de tareas, hitos y dependencias durante el desarrollo. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Completar la documentación técnica conforme se implementen y validen los componentes. | [ ] | [ ] | [ ] | [ ] |
| 🟠 Finalizar la memoria, anexos y preparación de la entrega académica. | [ ] | [ ] | [ ] | [ ] |

### 12. Próximas prioridades de ejecución

1. Seleccionar las plataformas y modelos candidatos y diseñar el benchmark homogéneo de inferencia.
2. Concretar cómo se medirán coste total, latencia, disponibilidad, cuotas, SLA y esfuerzo operativo; completar la evaluación documental de privacidad.
3. Implementar la recogida y agregación de métricas de inferencia mediante OpenTelemetry y calcular el coste por investigación.
4. Cerrar la auditoría del inventario de esquema y revisar el Excel.
5. Completar el análisis de modelos, campos, relaciones y orden de creación de registros.
6. Concretar el manifiesto del escenario y el mecanismo reproducible del trigger.
7. Implementar la generación y carga de datos sintéticos mediante API JSON-2/ORM.
8. Validar en Odoo productos, variantes, BoM, lotes, caducidades, compras, inventario, fabricación y ventas.
9. Cerrar el catálogo y los contratos MCP, concretar la identificación y autorización de agentes, verificar la integración MCP–LangGraph e implementar el servidor, sus clientes, `OdooAPIClient` y las herramientas de consulta.
10. Implementar el webhook, el orquestador LangGraph y los cuatro agentes.
11. Concretar el estado y la persistencia de `IncidentAnalysis` y decidir el uso de `agentic_db` y checkpoints.
12. Implementar Agent Harness, guardrails y OpenTelemetry.
13. Implementar Jev Choice/Score, la interfaz Streamlit y los dos evaluadores independientes.
14. Ejecutar las pruebas técnicas y los cinco niveles experimentales; analizar los resultados.
15. Completar el cronograma, los hitos, la memoria académica y la documentación final.

## Documentos de planificación

- [[Cronograma de ejecución (Gantt)]]
- [[Hitos y entregables]]
- [[Dependencias entre tareas]]
