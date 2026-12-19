---
type: esquema
area: proyecto
status: draft
project: TFG Odoo Agentic AI
tags:
  - proyecto/analisis-funcional
  - proyecto/esquema
---

# Análisis Funcional - Esquema

Este documento resume la estructura y los contenidos principales del [[Análisis Funcional]]. Sirve como índice de consulta rápida y como mapa para revisar si el análisis funcional está completo.

## 1. Propósito y contexto

- Definir qué debe hacer el sistema, qué información necesita y qué resultados debe producir.
- Investigar incidencias complejas de Supply Chain que requieren relacionar información distribuida entre áreas del ERP.
- Complementar Odoo, sin sustituirlo ni asumir sus operaciones.

## 2. Objetivo funcional

El sistema debe recibir una incidencia, caracterizarla, determinar las áreas que deben investigarse, recuperar y relacionar información, identificar evidencias e incertidumbres, reconstruir consecuencias, generar propuestas y presentar el resultado para revisión humana.

## 3. Alcance

### Áreas funcionales
- Compras — `purchase`.
- Inventario — `stock`.
- Fabricación — `mrp`.
- Ventas — `sale_management`.

### Incluido
- Inicio y clasificación preliminar de la investigación.
- Coordinación de agentes especializados.
- Consulta y correlación de información.
- Diagnóstico, evidencias, hipótesis y propuestas.
- Jev Choice y Jev Score.
- `IncidentAnalysis`.
- LLM-as-a-Judge.
- Optimización matemática.
- Presentación y revisión humana.

### Excluido
- Modificaciones y transacciones en Odoo.
- Ejecución automática de propuestas.
- Comunicación automática con proveedores o clientes.
- Otros escenarios y ERP.
- Software Engineer Agent y QA Agent.

## 4. Actores y responsabilidades

| Actor o componente | Responsabilidad funcional |
|---|---|
| Odoo | Fuente de información operativa y origen potencial del evento. |
| Persona usuaria | Revisa evidencias y propuestas y conserva la decisión final. |
| LangGraph Orchestrator | Coordina la investigación, activa agentes y consolida resultados. |
| PurchaseAgent | Investiga compras y aprovisionamiento. |
| InventoryAgent | Investiga existencias y disponibilidad efectiva. |
| ManufacturingAgent | Investiga órdenes y necesidades de fabricación. |
| SalesAgent | Investiga pedidos y compromisos comerciales. |
| Jev Choice | Clasificación preliminar de complejidad. |
| Jev Score | Estimaciones probabilísticas de consecuencias concretas. |
| LLM-as-a-Judge | Evaluación semántica independiente. |
| Optimizador | Evaluación operativa de propuestas formalizables. |

Los agentes no se comunican directamente. El orquestador coordina y consolida.

## 5. Proceso funcional

1. Inicio mediante evento o solicitud.
2. Caracterización de la incidencia.
3. Clasificación preliminar mediante Choice.
4. Planificación de la investigación y selección de agentes.
5. Consultas y análisis por áreas.
6. Correlación y consolidación transversal.
7. Estimaciones de consecuencias mediante Score.
8. Elaboración de propuestas.
9. Evaluación semántica y operativa independientes.
10. Presentación en Streamlit y revisión humana.

## 6. Escenario de referencia

Empresa sintética fabricante y distribuidora de sushi:

- 10.000 bandejas diarias: 5.000 de 10 piezas y 5.000 de 15.
- Consumos por bandeja: 0,30 kg de salmón, 0,25 kg de arroz, 2 unidades de nori, 0,20 kg de aguacate y 0,10 kg de queso crema.
- Dos proveedores y cinco clientes.
- Trazabilidad por lotes y caducidades.
- Escenario base estable y trigger reproducible de reducción de disponibilidad de salmón.

### Cinco niveles

| Nivel | Alcance de investigación | Resultado esperado |
|---|---|---|
| 1 | Compras e Inventario | Identificar la incidencia y correlacionar registros. |
| 2 | Compras e Inventario | Determinar disponibilidad efectiva, reservas, movimientos, ubicaciones, lotes y caducidades. |
| 3 | Añade Fabricación | Identificar órdenes y necesidades afectadas. |
| 4 | Añade Ventas | Reconstruir impacto en pedidos y compromisos comerciales. |
| 5 | Las cuatro áreas | Identificar y comparar alternativas respaldadas por datos. |

**Decisión pendiente prioritaria:** reconciliar la descripción genérica de retraso/incumplimiento de proveedor con la instanciación experimental actual de reducción inesperada de disponibilidad de salmón.

## 7. Información y calidad de datos

- Productos, proveedores, compras y recepciones.
- Existencias, reservas, movimientos, ubicaciones, lotes y caducidades.
- Órdenes de fabricación, BoM y componentes.
- Clientes, pedidos de venta y fechas comprometidas.
- Diferenciación entre hechos, evidencias, inferencias e información pendiente.
- Tratamiento explícito de datos incompletos, contradictorios o insuficientes.

## 8. Resultado: IncidentAnalysis

Contenido funcional esperado:

- Identificación y caracterización.
- Alcance y áreas investigadas.
- Consultas, agentes y resultados.
- Evidencias y procedencia.
- Hechos, inferencias e hipótesis.
- Relaciones y dependencias.
- Consecuencias y estimaciones.
- Propuestas y justificaciones.
- Limitaciones e información pendiente.
- Evaluaciones independientes.
- Estado de investigación y, si se decide, revisión humana.

No se almacenará Chain of Thought.

## 9. Evaluación funcional

- Cinco niveles experimentales.
- Ground truth y reference paths.
- Comprobación de áreas, consultas, evidencias, relaciones y conclusiones.
- LLM-as-a-Judge: relevancia, completitud semántica, coherencia, calidad de conclusiones y fundamentación; escala inicial 0–2 por dimensión, máximo 10.
- Optimizador: evaluación lexicográfica de propuestas formalizables.
- Revisión humana y análisis de limitaciones.

## 10. Requisitos funcionales

RF-01 a RF-25 cubren:
- Inicio e identificación de investigaciones.
- Caracterización y clasificación.
- Coordinación de agentes.
- Consultas y correlación transversal.
- Evidencias, hechos, inferencias e incertidumbres.
- Diagnóstico y propuestas.
- Jev Score.
- IncidentAnalysis.
- Evaluadores independientes.
- Presentación, supervisión y ausencia de escrituras en Odoo.

## 11. Preguntas abiertas principales

1. ¿La incidencia es reducción de disponibilidad, retraso de proveedor o ambas?
2. ¿Qué evento exacto inicia la investigación y qué datos contiene?
3. ¿Se permite iniciar investigaciones manualmente?
4. ¿Quién es el usuario funcional principal?
5. ¿Qué reglas activan a cada agente y cuándo se considera completa la investigación?
6. ¿Qué campos, relaciones y evidencias son imprescindibles por nivel?
7. ¿Qué propuestas son aceptables y cuáles se pueden formalizar?
8. ¿Qué consecuencias se consultan a Jev Score?
9. ¿Qué estados y ciclo de vida tendrá IncidentAnalysis?
10. ¿Se registrará la decisión humana?
11. ¿Cómo se presentarán discrepancias entre orquestador y evaluadores?
12. ¿Qué datos se conservan y durante cuánto tiempo?

El detalle completo de preguntas se encuentra en la sección 15 de [[Análisis Funcional]].

## 12. Criterios de aceptación

La POC debe iniciar y caracterizar una investigación, activar agentes pertinentes, consultar y relacionar las áreas necesarias, producir evidencias y propuestas fundamentadas, consolidar IncidentAnalysis, presentar las evaluaciones y mantener la decisión final en manos humanas, sin modificar Odoo.

## 13. Paso siguiente

Resolver las preguntas abiertas que condicionan el comportamiento funcional y, a partir de los requisitos acordados, elaborar el [[Análisis Técnico del Sistema]].
