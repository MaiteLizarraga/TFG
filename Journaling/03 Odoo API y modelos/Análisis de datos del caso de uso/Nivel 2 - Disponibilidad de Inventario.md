---
type: analisis-caso-uso
area: odoo
project: TFG Odoo Agentic AI
status: pending
tags:
  - datos/caso-de-uso
  - evaluacion/escenarios
---

# Nivel 2 — Disponibilidad de Inventario

## Situación del escenario

### Nivel 2. Incidencia con impacto en la disponibilidad de inventario

**Situación:** el retraso comunicado por Atlántico Fresh Foods, S.L. reduce la disponibilidad prevista de salmón hasta hacer que las existencias utilizables sean insuficientes para cubrir las necesidades previstas. La investigación debe distinguir entre stock físico, cantidades reservadas, movimientos pendientes y disponibilidad efectiva.

## Objetivo del nivel

Determinar la disponibilidad efectiva de salmón y cuantificar el déficit o riesgo de ruptura, considerando las reservas, los movimientos pendientes, las ubicaciones y la trazabilidad por lotes.

## Datos que incorpora el nivel

Toda la información del nivel 1, ampliada con movimientos pendientes, reservas, ubicaciones y fechas de caducidad de los cinco ingredientes.

Este nivel es acumulativo: conserva los datos y las relaciones de los niveles anteriores y añade únicamente la complejidad indicada aquí. Los cinco niveles parten del mismo escenario base estable. Se utiliza un único trigger reutilizable para introducir el retraso en cada experimento, ejecutándolo sobre el estado base restaurado. La duración del retraso es un parámetro configurable del mismo trigger y puede variar según la variante experimental.

## Información que debe recuperar

toda la información del nivel 1, además de existencias por ubicación y lote, cantidades reservadas, movimientos de inventario pendientes y necesidades previstas de salmón.

## Módulos y procesos que debe investigar

Compras e Inventario, incluyendo recepciones, ubicaciones, reservas, movimientos y trazabilidad por lotes y caducidades.

## Relaciones que debe identificar

relación entre la reducción introducida por el trigger, el stock físico, las cantidades reservadas y la disponibilidad efectiva para los procesos posteriores.

## Evidencias que debe obtener

cantidades físicas y disponibles, reservas existentes, movimientos pendientes, lotes afectados y diferencia entre la demanda prevista y el stock utilizable.

## Conclusión o propuesta aceptable

determinar si existe una ruptura de stock real o potencial y cuantificar el déficit. Puede identificar medidas de gestión de inventario, pero no debe dar por confirmada una alternativa de suministro que no forme parte de los datos disponibles para este nivel.

## Objetivo de evaluación

comprobar que el sistema distingue entre existencias físicas y disponibilidad efectiva, y que reconstruye correctamente las restricciones de inventario.

## Datos y referencias del escenario

- Se mantienen TFG-PROV-001, TFG-MP-001 y TFG-PO-001 del nivel 1.
- Existencias iniciales de referencia para dos días: 6.000 kg de salmón, 5.000 kg de arroz, 40.000 unidades de nori, 4.000 kg de aguacate y 2.000 kg de queso crema.
- Necesidad diaria de salmón: 3.000 kg.
- Lotes de los cinco ingredientes, ubicaciones, cantidades y fechas de caducidad.
- Reservas y movimientos de inventario pendientes que existan realmente en Odoo.
- El trigger debe dejar una disponibilidad utilizable de salmón insuficiente para cubrir la necesidad prevista. Su cantidad exacta se definirá y registrará en la configuración experimental.

## Análisis del esquema de Odoo

Modelos candidatos que deben contrastarse con el inventario del esquema y con fields_get en Odoo 19:

Se mantienen los modelos del nivel 1 y se amplía el análisis de stock.quant, stock.move, stock.picking y stock.lot, incluyendo las ubicaciones, reservas, fechas de caducidad y cantidades previstas/disponibles que estén expuestas por la instancia.

La lista es orientativa y no confirma por sí sola que todos los campos o relaciones estén disponibles o configurados en la instancia. Se documentarán los nombres reales de campos, tipos, relaciones y restricciones tras consultar el libro odoo_schema_inventory.xlsx y la API de Odoo. No se presupondrán relaciones automáticas entre ventas, fabricación y entregas.

## Trigger y condiciones de entrada

- El escenario base debe partir de stock suficiente de todos los ingredientes, equivalente a dos días de consumo de referencia.
- Se utilizará el mismo trigger reutilizable para representar el retraso comunicado por Atlántico Fresh Foods, S.L. en la entrega de salmón. La duración será un parámetro de la ejecución y se definirá para alcanzar la condición de entrada de este nivel. Se registrarán la fecha inicialmente prevista, la nueva fecha comunicada, la recepción asociada y el efecto sobre la disponibilidad prevista.
- La condición específica de este nivel es: tras el trigger, el stock utilizable de salmón resulta insuficiente para cubrir las necesidades previstas.
- El manifiesto registrará los parámetros de la ejecución del trigger reutilizable, incluida su duración, las fechas aplicadas, la recepción afectada y el efecto observado sobre la disponibilidad. Así se podrá reproducir cada variante desde el mismo escenario base.
- El proveedor alternativo TFG-PROV-002 y el documento TFG-PO-002 solo se incorporan en el nivel 5.

## Ground truth del nivel

Para cada ejecución se conservarán las condiciones de entrada, los IDs internos y referencias lógicas de los registros relevantes, las relaciones verificadas, las cantidades y fechas esperadas, las evidencias necesarias y las conclusiones aceptables. El ground truth se construirá a partir del estado real de Odoo después de aplicar el trigger, no únicamente de las cantidades de diseño.

## Decisiones y observaciones

- Los agentes investigan y formulan recomendaciones; no confirman compras, reservas, cambios de planificación ni otras operaciones con impacto operativo.
- Las relaciones funcionales deben apoyarse en registros y movimientos reales de Odoo o identificarse expresamente como correspondencias lógicas del manifiesto.
- Los campos y métodos de negocio se validarán en Odoo 19 antes de cerrar el diseño técnico del nivel.

## Documentos relacionados

- [[Caso de Uso a Implementar]]
- [[Escenarios de evaluación - cinco niveles de complejidad]]
- [[Inventario del esquema de Odoo]]
- [[MCP como capa semántica y controlada]]
