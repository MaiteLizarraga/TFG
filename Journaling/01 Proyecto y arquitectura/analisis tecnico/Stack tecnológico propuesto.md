---
type: reference
area: arquitectura
project: TFG Odoo Agentic AI
tags:
  - arquitectura/stack-tecnologico
  - desarrollo/dependencias
---

# Stack tecnológico propuesto

## 1. Objetivo y alcance

Este documento recoge las tecnologías, frameworks, librerías y herramientas previstas para desarrollar y ejecutar la POC de IA agéntica sobre Odoo 19 Community.

El stack es una propuesta inicial, no una relación de dependencias ya instaladas ni una decisión cerrada para todos los componentes. Las versiones concretas deberán fijarse durante la implementación y validarse mediante pruebas de compatibilidad.

La aplicación se desarrollará principalmente en Python. Odoo y PostgreSQL se mantendrán como servicios independientes de la aplicación agéntica. La comunicación con Odoo se realizará mediante su API JSON-2 y una capa MCP controlada, sin acceso directo de los agentes a PostgreSQL.

## 2. Lenguaje y herramientas de desarrollo

| Tecnología | Función | Estado |
|---|---|---|
| Python | Lenguaje principal del backend, orquestador, agentes e integraciones. | Propuesto |
| Python 3.12 | Versión inicial de referencia para el entorno de desarrollo. | Por validar |
| pip | Instalación y gestión de paquetes Python. | Previsto |
| venv | Aislamiento del entorno Python local. | Previsto |
| Git | Control de versiones del código. | En uso |
| Visual Studio Code | Entorno de desarrollo. | Opcional |

Se recomienda declarar las dependencias y sus rangos de versión en un fichero central de configuración del proyecto, preferiblemente `pyproject.toml`, y generar un lockfile para reproducir el entorno.

## 3. Backend y orquestación

| Tecnología | Función | Estado |
|---|---|---|
| FastAPI | API HTTP del sistema, recepción del webhook de Odoo y exposición de endpoints internos. | Propuesto |
| Uvicorn | Servidor ASGI para ejecutar FastAPI. | Necesario si se utiliza FastAPI |
| LangGraph | Definición y ejecución del flujo de orquestación multiagente. | Previsto |
| Pydantic | Modelos de datos, configuración y validación de entradas y salidas. | Previsto |
| HTTPX | Cliente HTTP para consumir APIs externas y servicios. | Propuesto |
| LangChain Core | Abstracciones compartidas para modelos y herramientas, si se utilizan integraciones de LangChain. | Por determinar |

FastAPI y LangGraph cumplen responsabilidades distintas: FastAPI gestiona la comunicación HTTP y los webhooks; LangGraph coordina el estado y la ejecución de la investigación. No se presupone que LangChain Core sea obligatorio si las integraciones seleccionadas pueden utilizarse directamente.

## 4. Modelos LLM y motores de decisión

| Tecnología | Función | Estado |
|---|---|---|
| API de proveedor LLM | Inferencia para los cuatro agentes especializados. | Necesario |
| API de proveedor LLM para evaluación | Inferencia del evaluador LLM-as-a-Judge, configurable de forma independiente. | Necesario |
| SDK o integración del proveedor | Cliente para realizar las llamadas de inferencia. | Según proveedor |
| Jev / Laya | Clasificación inicial de complejidad mediante Choice y estimación de probabilidades mediante Score. | Previsto; integración por concretar |
| LiteLLM | Capa opcional para unificar el acceso a distintos proveedores y facilitar su sustitución. | Opcional |

Los modelos de los agentes y el modelo del juez deben poder configurarse de forma independiente. No se fija todavía un proveedor de inferencia concreto.

Jev/Laya no sustituye a los LLM generativos de los agentes: cumple una función diferenciada como motor de decisión para Choice y Score.

## 5. Integración con Odoo y MCP

| Tecnología | Función | Estado |
|---|---|---|
| Odoo 19 Community | ERP que proporciona los datos de negocio de la POC. | En uso |
| Odoo JSON-2 API | Interfaz para consultar los modelos y registros de Odoo. | Validada inicialmente |
| MCP (Model Context Protocol) | Protocolo para exponer herramientas y recursos de forma controlada a los agentes. | Por implementar |
| SDK MCP para Python | Implementación del cliente y del servidor MCP en Python. | Previsto; versión por validar |
| PostgreSQL 17 | Base de datos utilizada por la instancia de Odoo. | En uso |

La aplicación agéntica no accederá directamente a PostgreSQL. Las operaciones de lectura sobre Odoo se realizarán a través de JSON-2, encapsuladas en la integración MCP y sujetas a los permisos del usuario técnico correspondiente.

El diseño concreto del servidor MCP, sus herramientas, esquemas y permisos se documentará por separado.

## 6. Interfaz de usuario

| Tecnología | Función | Estado |
|---|---|---|
| Streamlit | Interfaz para consultar incidencias, visualizar la investigación y revisar resultados y evaluaciones. | Previsto |
| Pandas | Preparación y presentación de información tabular, si resulta necesario. | Opcional |
| Plotly | Gráficos interactivos para métricas y resultados. | Opcional |

Streamlit se plantea como interfaz de la POC. No se considera necesario introducir inicialmente una arquitectura frontend independiente con React y Node.js.

## 7. Evaluación y optimización matemática

| Tecnología | Función | Estado |
|---|---|---|
| Pydantic | Validación de estructuras de entrada y salida de los evaluadores. | Previsto |
| OR-Tools | Posible motor para formular y resolver problemas de optimización. | Alternativa por evaluar |
| Pyomo | Alternativa para modelizar problemas de optimización mediante una formulación algebraica. | Alternativa por evaluar |
| Solver matemático | Resolución del modelo de optimización, según el enfoque finalmente seleccionado. | Por determinar |

La selección entre OR-Tools, Pyomo y el solver correspondiente dependerá de la formulación matemática, las restricciones y la estrategia de optimización lexicográfica. No se deben incorporar ambos frameworks por defecto.

El LLM-as-a-Judge se implementará mediante el proveedor LLM seleccionado para evaluación; no requiere necesariamente un framework adicional específico.

## 8. Infraestructura y ejecución

| Tecnología | Función | Estado |
|---|---|---|
| Docker | Construcción y ejecución de contenedores para los componentes de la aplicación. | Previsto |
| Docker Compose | Definición y arranque coordinado de los servicios locales. | Previsto |
| Ubuntu | Sistema operativo del entorno de desarrollo y ejecución. | En uso |
| PostgreSQL 17 | Persistencia de Odoo. | En uso |
| Variables de entorno (`.env`) | Configuración local de endpoints, credenciales y parámetros. | Previsto |

Docker Compose permitirá reproducir el entorno de la POC y coordinar los servicios propios. Odoo y PostgreSQL ya se ejecutan en contenedores; habrá que decidir si se integran en un único fichero Compose o se mantienen en una configuración separada.

Las credenciales no deben incluirse en el repositorio. El fichero `.env` local deberá excluirse del control de versiones y se proporcionará un fichero de ejemplo sin secretos.

## 9. Observabilidad y calidad del software

| Tecnología | Función | Estado |
|---|---|---|
| OpenTelemetry API y SDK | Instrumentación de trazas y métricas de la aplicación. | Previsto |
| OpenTelemetry Collector | Recepción, procesamiento y exportación de telemetría. | Recomendado |
| Jaeger | Visualización y análisis de trazas distribuidas. | Opción de backend |
| pytest | Pruebas unitarias y de integración. | Previsto |
| Ruff | Análisis estático y formato del código Python. | Recomendado |
| mypy | Comprobación estática de tipos. | Opcional |

OpenTelemetry es la instrumentación, no el sistema completo de almacenamiento y visualización. Para consultar las trazas será necesario seleccionar un backend compatible, como Jaeger. La elección final dependerá de las necesidades de la POC.

## 10. Stack inicial recomendado

La base mínima propuesta para comenzar el desarrollo es:

- **Lenguaje:** Python.
- **Backend HTTP:** FastAPI y Uvicorn.
- **Orquestación:** LangGraph.
- **Validación y configuración:** Pydantic.
- **Integración ERP:** Odoo JSON-2 y SDK MCP para Python.
- **Modelos:** SDK del proveedor LLM que se seleccione.
- **Motor de decisión:** Jev/Laya.
- **Interfaz:** Streamlit.
- **Infraestructura:** Docker y Docker Compose.
- **Observabilidad:** OpenTelemetry.
- **Pruebas:** pytest.

OR-Tools/Pyomo, LiteLLM, Pandas, Plotly, Jaeger y mypy quedan como elecciones condicionadas a las necesidades de implementación.

## 11. Decisiones pendientes

1. Confirmar la versión de Python compatible con las versiones seleccionadas de LangGraph, FastAPI y el SDK MCP.
2. Elegir los proveedores y modelos LLM para los agentes y el juez.
3. Concretar la integración de Jev/Laya y sus dependencias.
4. Diseñar el servidor MCP y seleccionar el SDK y transporte adecuados.
5. Definir la formulación matemática y seleccionar el framework y solver de optimización.
6. Decidir la topología Docker Compose y la separación de servicios.
7. Seleccionar el backend de almacenamiento y visualización de OpenTelemetry.
8. Fijar versiones y generar el lockfile de dependencias.

## 12. Documentación relacionada

- [[Contexto y alcance del TFG]]
- [[Decisiones arquitectónicas del sistema]]
- [[Diseño de orquestación, Jev, agentes y evaluación]]
- [[Plataformas para desplegar y consumir modelos LLM]]
- [[Observabilidad del sistema agentic]]
- [[MCP como capa semántica y controlada]]
