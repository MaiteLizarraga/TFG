---
type: diagramas-tecnicos
area: proyecto
status: draft
project: TFG Odoo Agentic AI
tags:
  - proyecto/analisis-tecnico
  - proyecto/diagramas
  - arquitectura/multiagente
  - integracion/odoo
---

# Análisis Técnico - Diagramas

Este documento contiene los diagramas técnicos de la POC descrita en [[Análisis Técnico]]. Representan la arquitectura y los flujos previstos; no implican que todos los componentes estén implementados.

## 1. Arquitectura técnica global

```mermaid
flowchart TB
    subgraph ERP["ERP · Odoo 19 Community"]
        ODOO["Odoo<br/>Modelos, datos y lógica de negocio"]
        RULE["Automation Rule<br/>Evento configurado"]
        ORM["ORM de Odoo"]
        PG[("PostgreSQL<br/>Persistencia del ERP")]
        RULE --> ODOO
        ODOO --> ORM --> PG
    end

    subgraph INTEGRATION["Capa de integración"]
        WEBHOOK["Webhook<br/>Recepción y validación"]
        API["FastAPI<br/>Endpoint previsto"]
        CLIENT["OdooAPIClient<br/>Autenticación · HTTP · Validación"]
    end

    subgraph ORCHESTRATION["Orquestación · LangGraph"]
        ORCH["LangGraph Orchestrator"]
        STATE[("Estado de investigación<br/>Diseño pendiente")]
        CHOICE["Jev Choice<br/>Clasificación preliminar"]
        SCORE["Jev Score<br/>Estimaciones probabilísticas"]
    end

    subgraph AGENTS["Investigación especializada"]
        PA["PurchaseAgent"]
        IA["InventoryAgent"]
        MA["ManufacturingAgent"]
        SA["SalesAgent"]
    end

    MCP["Servidor MCP<br/>Herramientas semánticas y controladas"]

    subgraph EVALUATION["Evaluación"]
        ANALYSIS["IncidentAnalysis"]
        JUDGE["LLM-as-a-Judge<br/>Calidad semántica"]
        OPT["Optimizador matemático<br/>Viabilidad formalizable"]
    end

    subgraph PRESENTATION["Presentación"]
        UI["Streamlit"]
        HUMAN["Persona responsable<br/>Revisión y decisión"]
    end

    OTEL["OpenTelemetry<br/>Trazas · Métricas · Logs"]

    RULE -->|"Evento"| WEBHOOK
    WEBHOOK --> API --> ORCH
    ORCH <--> STATE
    ORCH --> CHOICE
    ORCH --> PA
    ORCH --> IA
    ORCH --> MA
    ORCH --> SA

    PA --> MCP
    IA --> MCP
    MA --> MCP
    SA --> MCP
    MCP --> CLIENT
    CLIENT -->|"JSON-2"| ODOO

    ORCH -->|"Contexto consolidado"| SCORE
    SCORE --> ORCH
    ORCH --> ANALYSIS
    ANALYSIS --> JUDGE
    ANALYSIS --> OPT
    ANALYSIS --> UI
    JUDGE --> UI
    OPT --> UI
    UI --> HUMAN

    OTEL -.-> WEBHOOK
    OTEL -.-> API
    OTEL -.-> ORCH
    OTEL -.-> PA
    OTEL -.-> IA
    OTEL -.-> MA
    OTEL -.-> SA
    OTEL -.-> MCP
    OTEL -.-> CLIENT
    OTEL -.-> JUDGE
    OTEL -.-> OPT

    HUMAN -.->|"No ejecuta operaciones en la POC"| ODOO
```

Odoo origina el evento y conserva la propiedad de los datos. LangGraph coordina la investigación y los agentes consultan Odoo exclusivamente a través de MCP y JSON-2. El análisis se evalúa por separado y se presenta para revisión humana.

## 2. Secuencia de inicio e investigación

```mermaid
sequenceDiagram
    autonumber
    participant O as Odoo
    participant W as Webhook / FastAPI
    participant G as LangGraph Orchestrator
    participant C as Jev Choice
    participant A as Agentes
    participant M as Servidor MCP
    participant API as OdooAPIClient
    participant J as Jev Score

    O->>W: Evento de incidencia
    W->>W: Validar estructura y autenticidad
    W->>G: Solicitud normalizada + event_id
    G->>G: Crear investigation_id y estado
    G->>C: Solicitar clasificación preliminar
    C-->>G: Nivel de complejidad
    G->>G: Planificar tareas y seleccionar agentes

    loop Mientras falte información y no se alcance el límite
        G->>A: Asignar tareas delimitadas
        par Investigaciones independientes
            A->>M: Invocar herramientas de consulta
            M->>API: Operación de lectura
            API->>O: Petición JSON-2
            O-->>API: Respuesta JSON
            API-->>M: Datos validados
            M-->>A: Resultado estructurado
        and Otros agentes
            A->>M: Consultas de su dominio
            M->>API: Operación de lectura
            API->>O: Petición JSON-2
            O-->>API: Respuesta JSON
            API-->>M: Datos validados
            M-->>A: Resultado estructurado
        end
        A-->>G: Hallazgos, evidencias y limitaciones
        G->>G: Consolidar y comprobar suficiencia
    end

    G->>J: Preguntas sobre consecuencias
    J-->>G: Estimaciones probabilísticas
    G->>G: Elaborar diagnóstico y propuestas
    G->>G: Construir IncidentAnalysis
```

La ejecución paralela efectiva, el número de iteraciones y los criterios de suficiencia están pendientes de definición.

## 3. Grafo lógico de LangGraph

```mermaid
flowchart TD
    START([Inicio]) --> RECEIVE["Recepción del evento"]
    RECEIVE --> VALIDATE{"¿Evento válido?"}
    VALIDATE -- No --> REJECT["Rechazar / registrar error"]
    REJECT --> END_ERROR([Fin con error])
    VALIDATE -- Sí --> INIT["Inicializar estado e identificadores"]
    INIT --> CHOICE["Jev Choice<br/>Clasificación preliminar"]
    CHOICE --> PLAN["Planificar investigación"]
    PLAN --> ROUTE{"¿Qué áreas investigar?"}

    ROUTE --> PURCHASE["PurchaseAgent"]
    ROUTE --> INVENTORY["InventoryAgent"]
    ROUTE --> MANUFACTURING["ManufacturingAgent"]
    ROUTE --> SALES["SalesAgent"]

    PURCHASE --> MERGE["Recibir y validar resultados"]
    INVENTORY --> MERGE
    MANUFACTURING --> MERGE
    SALES --> MERGE

    MERGE --> CHECK{"¿Información suficiente<br/>y coherente?"}
    CHECK -- No --> LIMIT{"¿Quedan iteraciones<br/>y presupuesto?"}
    LIMIT -- Sí --> PLAN
    LIMIT -- No --> PARTIAL["Marcar investigación parcial<br/>y registrar limitaciones"]
    CHECK -- Sí --> SCORE["Preparar preguntas y ejecutar Jev Score"]
    PARTIAL --> SCORE

    SCORE --> SYNTH["Consolidar diagnóstico y propuestas"]
    SYNTH --> BUILD["Construir IncidentAnalysis"]
    BUILD --> EVAL["Invocar evaluadores independientes"]
    EVAL --> OUTPUT["Preparar resultados para Streamlit"]
    OUTPUT --> END([Fin])
```

El grafo es conceptual. Los nodos, condiciones y mecanismos de recuperación concretos se decidirán al implementar el flujo.

## 4. Separación entre agentes y herramientas MCP

```mermaid
flowchart TB
    ORCH["LangGraph Orchestrator"]

    subgraph AGENTS["Agentes especializados"]
        P["PurchaseAgent"]
        I["InventoryAgent"]
        M["ManufacturingAgent"]
        S["SalesAgent"]
    end

    subgraph MCP_SERVER["Servidor MCP"]
        subgraph SHARED["Herramientas compartidas"]
            PRODUCT["Consulta de productos"]
            PARTNER["Consulta de proveedores / clientes"]
            STOCK["Consulta de existencias"]
            MOVES["Consulta de movimientos"]
        end
        subgraph DOMAIN["Herramientas de dominio"]
            PURCHASE["Pedidos y líneas de compra"]
            MRP["Órdenes y listas de materiales"]
            SALES["Pedidos y líneas de venta"]
        end
    end

    CLIENT["OdooAPIClient"]
    JSON2["Odoo JSON-2 API"]
    ORM["Odoo ORM"]

    ORCH --> P
    ORCH --> I
    ORCH --> M
    ORCH --> S

    P --> PURCHASE
    P --> PARTNER
    P --> PRODUCT
    I --> STOCK
    I --> MOVES
    I --> PRODUCT
    M --> MRP
    M --> STOCK
    M --> PRODUCT
    S --> SALES
    S --> PARTNER
    S --> PRODUCT

    PURCHASE --> CLIENT
    MRP --> CLIENT
    SALES --> CLIENT
    PRODUCT --> CLIENT
    PARTNER --> CLIENT
    STOCK --> CLIENT
    MOVES --> CLIENT

    CLIENT --> JSON2 --> ORM

    NOTE["No existe comunicación directa entre agentes.<br/>La reutilización de una herramienta no implica permisos ilimitados."]
    ORCH -.-> NOTE
```

La distribución es una propuesta inicial. El catálogo final y la autorización por agente deberán fijarse mediante contratos.

## 5. Flujo técnico de consulta a Odoo

```mermaid
sequenceDiagram
    autonumber
    participant Agent as Agente LLM
    participant MCP as Herramienta MCP
    participant Client as OdooAPIClient
    participant Odoo as API JSON-2
    participant ORM as ORM de Odoo
    participant DB as PostgreSQL

    Agent->>MCP: Solicitud + parámetros
    MCP->>MCP: Validar esquema y límites
    MCP->>Client: Invocar operación permitida
    Client->>Odoo: HTTP + Authorization + JSON
    Odoo->>Odoo: Autenticar y autorizar
    Odoo->>ORM: Ejecutar método del modelo
    ORM->>ORM: Aplicar ACL, reglas y lógica
    ORM->>DB: Consultar datos
    DB-->>ORM: Registros
    ORM-->>Odoo: Resultado
    Odoo-->>Client: Respuesta JSON
    Client->>Client: Validar y normalizar
    Client-->>MCP: Datos estructurados
    MCP-->>Agent: Resultado limitado y trazable
```

PostgreSQL aparece únicamente como persistencia interna de Odoo; no existe conexión directa desde agentes o MCP.

## 6. Estado de ejecución e IncidentAnalysis

```mermaid
flowchart TB
    EVENT["Evento inicial<br/>event_id · source · payload"] --> STATE

    subgraph EXECUTION["Estado de ejecución · LangGraph"]
        STATE["InvestigationState"]
        META["Identificadores<br/>investigation_id · correlation_id"]
        TASKS["Tareas y estado de agentes"]
        ITER["Iteraciones y routing"]
        ERRORS["Errores y estado de ejecución"]
        STATE --> META
        STATE --> TASKS
        STATE --> ITER
        STATE --> ERRORS
    end

    TASKS --> RESULTS["Resultados de agentes"]
    RESULTS --> EVIDENCE["Hechos · evidencias · relaciones"]
    RESULTS --> UNCERTAINTY["Hipótesis · contradicciones<br/>información pendiente"]
    EVIDENCE --> IA["IncidentAnalysis"]
    UNCERTAINTY --> IA
    ITER --> IA

    subgraph BUSINESS["Resultado de negocio"]
        IA
        DIAG["Diagnóstico consolidado"]
        PROPOSALS["Propuestas y condiciones"]
        SCORE["Estimaciones Jev Score"]
        REFERENCES["Referencias a registros Odoo"]
        IA --> DIAG
        IA --> PROPOSALS
        IA --> SCORE
        IA --> REFERENCES
    end

    IA --> JUDGE["Resultado LLM-as-a-Judge"]
    IA --> OPT["Resultado del optimizador"]

    subgraph TELEMETRY["OpenTelemetry"]
        TRACE["Trazas"]
        METRICS["Métricas"]
        LOGS["Logs"]
    end

    STATE -.-> TRACE
    RESULTS -.-> TRACE
    IA -.-> TRACE
    JUDGE -.-> TRACE
    OPT -.-> TRACE
    STATE -.-> METRICS
    STATE -.-> LOGS

    PERSIST[("Persistencia agentic<br/>tecnología pendiente")]
    STATE -.-> PERSIST
    IA -.-> PERSIST
    JUDGE -.-> PERSIST
    OPT -.-> PERSIST
```

El estado de ejecución, el resultado de negocio y la telemetría son conceptos diferentes. La tecnología y el esquema de persistencia todavía deben decidirse.

## 7. Evaluación independiente y presentación

```mermaid
flowchart LR
    ORCH["Orquestador"] --> IA["IncidentAnalysis<br/>Diagnóstico y propuestas"]

    IA --> JUDGE["LLM-as-a-Judge"]
    IA --> OPT["Optimizador matemático"]

    subgraph SEMANTIC["Evaluación semántica"]
        DIM["Relevancia<br/>Completitud<br/>Coherencia<br/>Conclusiones<br/>Fundamentación"]
        SCOREJ["Puntuación 0–10<br/>+ justificaciones"]
        DIM --> SCOREJ
    end
    JUDGE --> DIM

    subgraph OPERATIONAL["Evaluación operativa"]
        FORM["¿Propuesta formalizable?"]
        MODEL["Modelo lexicográfico<br/>variables · objetivos · restricciones"]
        RESULT["Viable / no viable / no evaluable"]
        FORM --> MODEL
        MODEL --> RESULT
    end
    OPT --> FORM

    IA --> UI["Streamlit"]
    SCOREJ --> UI
    RESULT --> UI
    UI --> HUMAN["Revisión humana"]
    HUMAN --> DECISION["Decisión de la persona responsable"]

    DECISION -.->|"No ejecuta cambios en la POC"| ODOO[("Odoo")]
```

Las salidas de los evaluadores se presentan separadas de las propuestas originales. El resultado del optimizador está condicionado por el modelo y los datos; no constituye una autorización operativa.

## 8. Observabilidad y correlación

```mermaid
flowchart TB
    ID["investigation_id / correlation_id"]

    subgraph FLOW["Componentes instrumentados"]
        WEB["Webhook"]
        ORCH["LangGraph"]
        AGENTS["Agentes"]
        MCP["Herramientas MCP"]
        API["OdooAPIClient"]
        JEV["Jev"]
        EVAL["Judge y optimizador"]
        UI["Streamlit"]
    end

    ID -.-> WEB
    ID -.-> ORCH
    ID -.-> AGENTS
    ID -.-> MCP
    ID -.-> API
    ID -.-> JEV
    ID -.-> EVAL
    ID -.-> UI

    WEB --> OTEL["OpenTelemetry"]
    ORCH --> OTEL
    AGENTS --> OTEL
    MCP --> OTEL
    API --> OTEL
    JEV --> OTEL
    EVAL --> OTEL
    UI --> OTEL

    OTEL --> TRACES["Trazas"]
    OTEL --> METRICS["Métricas"]
    OTEL --> LOGS["Logs"]

    TRACES --> BACKEND[("Backend pendiente")]
    METRICS --> BACKEND
    LOGS --> BACKEND

    NOTE["La telemetría permite reconstruir la ejecución.<br/>No sustituye la persistencia de IncidentAnalysis."]
    BACKEND -.-> NOTE
```

## 9. Gestión de errores y recuperación

```mermaid
flowchart TD
    START["Operación de cualquier componente"] --> CALL["Ejecutar operación"]
    CALL --> RESULT{"¿Resultado válido?"}
    RESULT -- Sí --> CONTINUE["Validar y continuar"]
    RESULT -- No --> CLASSIFY{"Clasificar error"}

    CLASSIFY --> TRANSIENT{"¿Error recuperable?"}
    TRANSIENT -- Sí --> RETRIES{"¿Quedan reintentos<br/>y tiempo disponible?"}
    RETRIES -- Sí --> WAIT["Backoff / espera"]
    WAIT --> CALL
    RETRIES -- No --> PARTIAL["Registrar fallo y marcar tarea incompleta"]

    TRANSIENT -- No --> FAIL["Detener operación afectada"]
    PARTIAL --> STATE["Actualizar estado de investigación"]
    FAIL --> STATE
    STATE --> DECIDE{"¿Puede continuar<br/>con información parcial?"}
    DECIDE -- Sí --> CONTINUE
    DECIDE -- No --> STOP["Cerrar como parcial o fallida"]
    CONTINUE --> END["Continuar flujo"]
    STOP --> END
```

Los reintentos y la continuación con resultados parciales dependerán del tipo de operación y de la criticidad de la información ausente.

## 10. Límites de confianza y seguridad

```mermaid
flowchart TB
    subgraph UNTRUSTED["Entradas no confiables"]
        EVENT["Evento / webhook"]
        RECORDS["Textos y registros de Odoo"]
        LLM["Respuestas de modelos"]
        EXTERNAL["Respuestas externas"]
    end

    subgraph CONTROLS["Controles"]
        VALIDATE["Validación de entrada"]
        AUTHZ["Autorización y mínimo privilegio"]
        GUARD["Guardrails y defensa frente a prompt injection"]
        SCHEMA["Validación de esquemas de salida"]
        TOOLS["Herramientas MCP permitidas"]
    end

    subgraph TRUSTED["Operaciones controladas"]
        ORCH["Orquestador"]
        CLIENT["OdooAPIClient"]
        READ["Consultas de solo lectura"]
    end

    EVENT --> VALIDATE --> ORCH
    RECORDS --> GUARD
    LLM --> SCHEMA
    EXTERNAL --> SCHEMA
    GUARD --> ORCH
    SCHEMA --> ORCH
    ORCH --> AUTHZ --> TOOLS --> CLIENT --> READ

    ODOO[("Odoo<br/>ACL y reglas de registro")]
    READ --> ODOO

    DENY["Denegar escrituras<br/>y herramientas no autorizadas"]
    AUTHZ -.-> DENY
```

La seguridad no depende exclusivamente de instrucciones en prompts. Los permisos, las operaciones disponibles y la validación deben imponerse técnicamente.

## 11. Relación entre los cinco niveles y las áreas investigadas

```mermaid
flowchart TB
    L1["Nivel 1<br/>Compras + Inventario<br/>Incidencia localizada"]
    L2["Nivel 2<br/>Compras + Inventario<br/>Disponibilidad efectiva"]
    L3["Nivel 3<br/>+ Fabricación<br/>Necesidades y órdenes"]
    L4["Nivel 4<br/>+ Ventas<br/>Compromisos comerciales"]
    L5["Nivel 5<br/>Alternativas<br/>Proveedor y otras ubicaciones"]

    L1 --> L2 --> L3 --> L4 --> L5

    P["PurchaseAgent"]
    I["InventoryAgent"]
    M["ManufacturingAgent"]
    S["SalesAgent"]

    L1 -.-> P
    L1 -.-> I
    L2 -.-> P
    L2 -.-> I
    L3 -.-> M
    L4 -.-> S
    L5 -.-> P
    L5 -.-> I
    L5 -.-> M
    L5 -.-> S
```

Los niveles representan una ampliación progresiva de la investigación de una misma incidencia. Choice es una clasificación preliminar y no debe bloquear consultas adicionales cuando el orquestador detecte nuevas dependencias.

## 12. Preguntas que afectan a los diagramas

Los diagramas deberán revisarse cuando se cierren:

1. Servicio definitivo de recepción del webhook y despliegue de FastAPI.
2. Separación de procesos entre FastAPI, LangGraph y servidor MCP.
3. Evento concreto de Odoo y contrato del webhook.
4. Criterios de routing, paralelismo, iteraciones y cierre.
5. Esquemas definitivos de estado e IncidentAnalysis.
6. Tecnología de persistencia y posible checkpointer.
7. Integración real con Jev.
8. Backend y propagación de OpenTelemetry.
9. Tecnología de modelos LLM, juez y optimizador.
10. Registro de decisión humana y alcance de Streamlit.
