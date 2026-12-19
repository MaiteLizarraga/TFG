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

### Proyecto y arquitectura
- [[MOC - Proyecto y arquitectura]]
- [[MOC - Integración agentic]]

### Entorno y datos
- [[MOC - Entorno e infraestructura]]
- [[MOC - Odoo API y modelos]]

### Evaluación y seguimiento
- [[MOC - Trazabilidad y Evaluación]]
- [[MOC - Registro técnico]]
- [[MOC - Journaling y control de versiones]]

### Planificación
- [[Cronograma de ejecución (Gantt)]]
- [[Hitos y entregables]]
- [[Dependencias entre tareas]]

## Estado actual

- [x] Entorno base de Odoo 19 Community desplegado con Docker Compose.
- [x] PostgreSQL 17 operativo.
- [x] Módulos funcionales `sale_management`, `purchase`, `stock` y `mrp` instalados.
- [x] Primera consulta a la API JSON-2 ejecutada correctamente.
- [x] DBeaver conectado a la base de datos para inspección.
- [ ] Explorar tablas y relacionarlas con los modelos ORM.
- [ ] Diseñar la carga masiva de datos mediante API/ORM.
- [ ] Probar operaciones de escritura mediante JSON-2.
- [ ] Diseñar herramientas MCP semánticas.
- [ ] Integrar herramientas con LangGraph.
- [ ] Implementar el flujo de incidencias y los disparadores.
- [ ] Añadir persistencia de `IncidentAnalysis` en `agentic_db`.
- [ ] Incorporar observabilidad con Langfuse.
