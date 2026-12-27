---
type: moc
area: arquitectura
project: TFG Odoo Agentic AI
tags:
  - documentacion/moc
  - obsidian/moc
---

# MOC — Proyecto y arquitectura

Este índice reúne la documentación principal del contexto, las decisiones de diseño, la arquitectura, la implementación conceptual y la evaluación del TFG.

## Contexto y alcance
- [[Contexto y alcance del TFG]] — objetivo, Odoo 19 Community, módulos funcionales y límites del proyecto.

## Decisiones y arquitectura
- [[Decisiones arquitectónicas del sistema]] — decisiones registradas y arquitectura objetivo.
- [[Diseño de orquestación, Jev, agentes y evaluación]] — visión global de la orquestación, Jev, agentes, MCP, observabilidad y evaluación.
- [[Funcionamiento del orquestador con LangGraph]] — estado, nodos, routing, ciclos, ejecución paralela, consolidación y gestión de errores.
- [[Stack tecnológico propuesto]] — lenguajes, frameworks, librerías, servicios y herramientas previstos para desarrollar y ejecutar la POC.

## Evaluación
- [[Escenarios de evaluación - cinco niveles de complejidad]] — incidencia de referencia, cinco niveles, progresión y condiciones para construir el ground truth.

## Documentación técnica relacionada
- [[API JSON-2 de Odoo]]
- [[ORM de Odoo y PostgreSQL]]
- [[MCP como capa semántica y controlada]]
- [[Agentes especializados]]
- [[Human-in-the-loop y rol del FDE]]
- [[Observabilidad del sistema agentic]]
- [[Persistencia de IncidentAnalysis]]
- [[Dependencias de módulos Odoo y datos de negocio]]
- [[Roadmap de integración]]

> [!note] Estado
> La arquitectura documentada es el diseño objetivo. No implica que todos sus componentes estén implementados.
