---
type: analisis-caso-uso
area: odoo
project: TFG Odoo Agentic AI
status: pending
tags:
  - datos/caso-de-uso
  - evaluacion/escenarios
---

# Nivel 4 — Ventas y compromisos

## Situación del escenario

### Nivel 4. Incidencia con impacto en los compromisos comerciales

**Situación:** el retraso comunicado por Atlántico Fresh Foods, S.L. reduce la disponibilidad prevista de salmón y afecta a la producción de productos terminados necesarios para satisfacer pedidos de varios clientes. Algunas entregas pueden incumplirse si no se modifica la planificación.

## Objetivo del nivel

Identificar los pedidos y clientes afectados por la restricción de suministro y fabricación, y estimar las consecuencias sobre cantidades y fechas comprometidas.

## Datos que incorpora el nivel

Toda la información de los niveles 1, 2 y 3, ampliada con cinco clientes, cinco pedidos de venta, cantidades por formato, fechas comprometidas y movimientos de salida asociados.

Este nivel es acumulativo: conserva los datos y las relaciones de los niveles anteriores y añade únicamente la complejidad indicada aquí. Los cinco niveles parten del mismo escenario base estable. Se utiliza un único trigger reutilizable para introducir el retraso en cada experimento, ejecutándolo sobre el estado base restaurado. La duración del retraso es un parámetro configurable del mismo trigger y puede variar según la variante experimental.

## Información que debe recuperar

toda la información anterior, además de pedidos de venta, productos solicitados, cantidades pendientes de entrega, fechas comprometidas y movimientos de salida asociados.

## Módulos y procesos que debe investigar

los cuatro módulos: Compras, Inventario, Fabricación y Ventas. Deberá analizar el aprovisionamiento, la producción y los compromisos de entrega a clientes.

## Relaciones que debe identificar

relación entre la disponibilidad de salmón, las órdenes de fabricación afectadas, los productos terminados y los pedidos de venta que dependen de ellos.

## Evidencias que debe obtener

pedidos de venta afectados, cantidades pendientes, fechas comprometidas, órdenes de fabricación vinculadas y estimación del retraso potencial de las entregas.

## Conclusión o propuesta aceptable

reconstruir el impacto de la incidencia sobre los compromisos comerciales e identificar qué clientes y pedidos están afectados. Puede proponer modificar la planificación, priorizar determinados pedidos o negociar nuevas fechas, indicando las consecuencias y limitaciones de cada propuesta.

## Objetivo de evaluación

comprobar que el sistema reconstruye el impacto transversal de la incidencia desde el inventario y la fabricación hasta los compromisos con los clientes.

## Datos y referencias del escenario

- Cinco clientes: TFG-CLI-001 a TFG-CLI-005.
- Pedidos de venta: TFG-SO-001 a TFG-SO-005, uno por cliente.
- Cada cliente recibe 2.000 bandejas diarias: 1.000 unidades de TFG-PT-001 y 1.000 unidades de TFG-PT-002.
- Volumen total de ventas de referencia: 10.000 bandejas diarias.
- Se utilizarán las fechas y estados que consten en los pedidos y movimientos reales de Odoo. No se fija aquí una fecha D0 ni una cronología de retraso.
- La relación entre pedidos de venta, órdenes de fabricación y entregas debe comprobarse en la configuración y en los registros. Si no existe relación nativa, se conservará la correspondencia lógica documentada en el manifiesto, sin presentarla como vínculo ERP.

## Análisis del esquema de Odoo

Modelos candidatos que deben contrastarse con el inventario del esquema y con fields_get en Odoo 19:

Se mantienen los modelos de niveles anteriores y se incorporan sale.order y sale.order.line para pedidos y líneas de venta. Se verifican además las relaciones efectivas con mrp.production, stock.move y stock.picking.

La lista es orientativa y no confirma por sí sola que todos los campos o relaciones estén disponibles o configurados en la instancia. Se documentarán los nombres reales de campos, tipos, relaciones y restricciones tras consultar el libro odoo_schema_inventory.xlsx y la API de Odoo. No se presupondrán relaciones automáticas entre ventas, fabricación y entregas.

## Trigger y condiciones de entrada

- El escenario base debe partir de stock suficiente de todos los ingredientes, equivalente a dos días de consumo de referencia.
- Se utilizará el mismo trigger reutilizable para representar el retraso comunicado por Atlántico Fresh Foods, S.L. en la entrega de salmón. La duración será un parámetro de la ejecución y se definirá para alcanzar la condición de entrada de este nivel. Se registrarán la fecha inicialmente prevista, la nueva fecha comunicada, la recepción asociada y el efecto sobre la disponibilidad prevista.
- La condición específica de este nivel es: la insuficiencia de salmón repercute en la producción necesaria para atender uno o varios pedidos de clientes, según las relaciones y fechas verificadas.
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
