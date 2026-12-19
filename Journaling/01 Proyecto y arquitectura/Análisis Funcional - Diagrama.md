---
type: diagrama
area: proyecto
status: draft
project: TFG Odoo Agentic AI
tags:
  - proyecto/analisis-funcional
  - proyecto/diagrama
  - arquitectura/multiagente
---

# Análisis Funcional - Diagrama

Este documento representa gráficamente el comportamiento funcional descrito en [[Análisis Funcional]]. No es un diagrama de arquitectura técnica ni especifica protocolos, clases, nodos de software o contratos de implementación.

## 1. Flujo funcional de investigación

```mermaid
flowchart TD
    A["Incidencia detectada o solicitud de investigación"] --> B["Inicio e identificación de la investigación"]
    B --> C["Caracterización inicial de la incidencia"]
    C --> D["Jev Choice<br/>Clasificación preliminar de complejidad"]
    D --> E["Orquestador planifica la investigación"]
    
    E --> F["Determina áreas y tareas necesarias"]
    F --> G1["PurchaseAgent<br/>Compras y aprovisionamiento"]
    F --> G2["InventoryAgent<br/>Existencias y disponibilidad efectiva"]
    F --> G3["ManufacturingAgent<br/>Órdenes y necesidades de fabricación"]
    F --> G4["SalesAgent<br/>Pedidos y compromisos comerciales"]

    G1 --> H["Resultados de agentes:<br/>hallazgos, evidencias, relaciones,<br/>inferencias y datos pendientes"]
    G2 --> H
    G3 --> H
    G4 --> H

    H --> I{"¿Información suficiente<br/>y coherente?"}
    I -- "No" --> J["Identificar lagunas,<br/>contradicciones o nuevas dependencias"]
    J --> E
    I -- "Sí" --> K["Consolidación transversal<br/>por el orquestador"]

    K --> L["Jev Score<br/>Estimación de consecuencias concretas"]
    L --> M["Diagnóstico y propuestas<br/>fundamentadas"]
    M --> N["IncidentAnalysis<br/>Análisis consolidado y trazable"]

    N --> O["LLM-as-a-Judge<br/>Evaluación de calidad semántica"]
    N --> P["Optimizador matemático<br/>Viabilidad de propuestas formalizables"]
    
    O --> Q["Presentación de resultados"]
    P --> Q
    N --> Q
    
    Q --> R["Revisión humana"]
    R --> S["Decisión de la persona responsable"]
    S --> T["Fin de la investigación<br/>sin ejecutar operaciones en Odoo"]

    ERP[("Odoo<br/>Fuente de información operativa")] -. "Consultas de información" .-> G1
    ERP -. "Consultas de información" .-> G2
    ERP -. "Consultas de información" .-> G3
    ERP -. "Consultas de información" .-> G4
    ERP -. "Evento de origen, si aplica" .-> A
```

### Lectura del flujo

1. Una incidencia o solicitud inicia una investigación identificable.
2. El sistema caracteriza la incidencia y obtiene una clasificación preliminar de complejidad.
3. El orquestador decide qué áreas necesitan investigación y coordina a los agentes especializados.
4. Los agentes consultan la información pertinente de Odoo y devuelven hallazgos estructurados. No existe comunicación directa entre ellos.
5. El orquestador comprueba si la información es suficiente. Si aparecen lagunas o dependencias nuevas, puede solicitar investigación adicional.
6. Cuando dispone de información suficiente, consolida los hallazgos y puede incorporar estimaciones probabilísticas de Jev Score.
7. El orquestador elabora el diagnóstico y las propuestas, que quedan recogidos en `IncidentAnalysis`.
8. Dos evaluadores independientes analizan aspectos diferentes: calidad semántica y viabilidad operativa de propuestas formalizables.
9. La interfaz presenta el análisis y las evaluaciones para revisión humana. La persona responsable conserva la decisión final.

**Límite esencial:** las consultas a Odoo son de lectura en esta POC. El flujo termina con la presentación y revisión de propuestas; no ejecuta operaciones ni modifica registros del ERP.

## 2. Ámbitos de investigación de los agentes

```mermaid
flowchart TB
    ORQ["Orquestador<br/>Coordina y consolida"]

    subgraph AREAS["Áreas funcionales investigadas"]
        direction LR
        PC["Compras<br/>PurchaseAgent<br/><br/>Proveedores<br/>Pedidos de compra<br/>Cantidades y fechas<br/>Recepciones pendientes"]
        IN["Inventario<br/>InventoryAgent<br/><br/>Stock físico y reservado<br/>Movimientos<br/>Ubicaciones<br/>Lotes y caducidades"]
        MF["Fabricación<br/>ManufacturingAgent<br/><br/>Órdenes de fabricación<br/>Listas de materiales<br/>Componentes y consumos"]
        VE["Ventas<br/>SalesAgent<br/><br/>Pedidos de clientes<br/>Cantidades pendientes<br/>Fechas comprometidas"]
    end

    ORQ --> PC
    ORQ --> IN
    ORQ --> MF
    ORQ --> VE

    PC --> CONS["Consolidación transversal"]
    IN --> CONS
    MF --> CONS
    VE --> CONS
    CONS --> OUT["IncidentAnalysis"]

    NOTE["Los agentes no se llaman ni se coordinan entre sí.<br/>La coordinación y la visión global corresponden al orquestador."]
    ORQ -.-> NOTE
```

## 3. Progresión de los cinco niveles experimentales

Los cinco niveles representan una misma incidencia con una investigación progresivamente más amplia. No son cinco tipos de incidencia independientes.

```mermaid
flowchart TD
    N1["Nivel 1 · Compras e Inventario<br/>Identificar incidencia y relacionar proveedor,<br/>pedido de compra, recepción y existencias"]
    N2["Nivel 2 · Disponibilidad efectiva<br/>Profundizar en stock físico, reservas, movimientos,<br/>ubicaciones, lotes y caducidades"]
    N3["Nivel 3 · Fabricación<br/>Relacionar disponibilidad con órdenes,<br/>listas de materiales y necesidades de componentes"]
    N4["Nivel 4 · Ventas<br/>Relacionar producción con pedidos de clientes<br/>y compromisos de entrega"]
    N5["Nivel 5 · Alternativas<br/>Investigar proveedor alternativo, otras ubicaciones<br/>y consecuencias de las opciones"]

    N1 --> N2 --> N3 --> N4 --> N5
```

| Nivel | Ampliación de la investigación | Pregunta funcional principal |
|---|---|---|
| 1 | Compras e Inventario | ¿Qué ha ocurrido en el aprovisionamiento y qué registros están relacionados? |
| 2 | Disponibilidad efectiva | ¿Qué cantidad del ingrediente está realmente disponible y utilizable? |
| 3 | Fabricación | ¿Qué órdenes y necesidades de producción pueden verse afectadas? |
| 4 | Ventas | ¿Qué pedidos y compromisos comerciales pueden verse afectados? |
| 5 | Alternativas | ¿Qué opciones respaldadas por los datos pueden valorarse y qué consecuencias tienen? |

## 4. Separación entre análisis y evaluaciones

```mermaid
flowchart LR
    IA["IncidentAnalysis<br/>Diagnóstico y propuestas del orquestador"]

    IA --> J["LLM-as-a-Judge"]
    IA --> OPT["Optimizador matemático"]

    J --> JR["Calidad semántica<br/>Relevancia, completitud,<br/>coherencia, conclusiones<br/>y fundamentación"]
    OPT --> OR["Viabilidad operativa<br/>y consecuencias de propuestas<br/>formalizables"]

    IA --> UI["Presentación"]
    JR --> UI
    OR --> UI
    UI --> HUMAN["Revisión y decisión humana"]

    HUMAN -. "No ejecuta automáticamente" .-> ERP[("Odoo")]
```

- El orquestador genera el análisis y las propuestas.
- El juez evalúa la calidad semántica del análisis; no genera ni modifica recomendaciones.
- El optimizador evalúa propuestas que puedan formalizarse; no genera ni modifica recomendaciones.
- Los resultados de los evaluadores se presentan separados de las propuestas originales.
- Ningún resultado automático autoriza una operación en Odoo.

## 5. Aspectos pendientes de confirmación

El diagrama representa el flujo acordado hasta ahora. Debe actualizarse cuando se resuelvan, al menos, estas cuestiones del [[Análisis Funcional]]:

1. Naturaleza exacta de la incidencia desencadenante: reducción de disponibilidad de salmón, retraso/incumplimiento del proveedor o combinación.
2. Inicio automático mediante evento de Odoo, inicio manual o ambos.
3. Criterios para activar agentes, repetir investigaciones y declarar la investigación completa.
4. Tratamiento de la clasificación de complejidad cuando el análisis revele un alcance distinto del inicial.
5. Registro de la decisión y comentarios de la persona usuaria.

