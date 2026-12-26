---
type: analisis-caso-uso
area: odoo
project: TFG Odoo Agentic AI
status: pending
tags:
  - datos/caso-de-uso
  - evaluacion/escenarios
---

# Nivel 1 — Compras e Inventario

## Situación del escenario

### Nivel 1. Incidencia localizada sin impacto operativo

**Situación:** Atlántico Fresh Foods, S.L. comunica un retraso de un día en la entrega del pedido principal de salmón fresco. Aunque este retraso reduce la disponibilidad de suministro prevista, las existencias utilizables siguen siendo suficientes para cubrir las necesidades operativas previstas. La incidencia puede identificarse en Compras e Inventario, pero todavía no compromete la fabricación ni los pedidos de clientes.

## Objetivo del nivel

Identificar y caracterizar el retraso de un día comunicado por el proveedor principal, reconstruyendo su contexto de aprovisionamiento y comprobando si el stock utilizable restante permite mantener la operativa.

## Datos que incorpora el nivel

Proveedor principal, pedido de compra TFG-PO-001, línea de salmón, fecha de entrega prevista, nueva fecha comunicada por el proveedor, recepción asociada, movimientos de entrada, existencias y lotes de salmón.

Este nivel es acumulativo: conserva los datos y las relaciones de los niveles anteriores y añade únicamente la complejidad indicada aquí. Los cinco niveles parten del mismo escenario base estable; el trigger del retraso en la entrega de salmón por parte del proveedor principal se configura para cada variante experimental.

## Información que debe recuperar

pedido de compra principal, proveedor, producto, cantidad solicitada, cantidad recibida o pendiente, fecha de entrega inicialmente prevista, retraso comunicado de un día, nueva fecha prevista y existencias actuales de salmón.

## Módulos y procesos que debe investigar

Compras, para consultar el pedido y sus líneas; e Inventario, para comprobar las recepciones, los movimientos y las existencias.

## Relaciones que debe identificar

correspondencia entre el pedido de compra, el producto afectado, la recepción cuyo plazo se retrasa, los movimientos de entrada y la disponibilidad actual.

## Evidencias que debe obtener

pedido de compra, línea de salmón, fecha inicialmente prevista y fecha comunicada por el proveedor, estado de recepción, movimientos relacionados y cantidades disponibles.

## Conclusión o propuesta aceptable

identificar el retraso de un día y explicar que, con las existencias utilizables actuales, no se aprecia todavía un impacto operativo sobre la fabricación o las entregas. Debe evitar presentar como real una ruptura de stock que no se ha producido.

## Objetivo de evaluación

comprobar que el sistema identifica una incidencia localizada y distingue entre la existencia de una incidencia y la existencia de consecuencias operativas.

## Datos y referencias del escenario

- Proveedor principal: TFG-PROV-001 — Atlántico Fresh Foods, S.L.
- Materia prima: TFG-MP-001 — salmón fresco.
- Pedido de compra: TFG-PO-001 — 3.000 kg de salmón, equivalente a un día de consumo de referencia. En el nivel 1, Atlántico Fresh Foods, S.L. comunica un retraso de un día respecto a la fecha de entrega inicialmente prevista.
- Recepción y movimientos de entrada asociados al pedido, según el flujo efectivamente generado en Odoo.
- Lotes de salmón y sus cantidades, ubicaciones y fechas de caducidad.
- El proveedor alternativo y TFG-PO-002 todavía no forman parte de este nivel.

## Análisis del esquema de Odoo

Modelos candidatos que deben contrastarse con el inventario del esquema y con fields_get en Odoo 19:

res.partner (proveedores); product.product y product.template (productos); purchase.order y purchase.order.line (pedido y línea de compra); stock.picking, stock.move, stock.quant y stock.lot (recepción, movimientos, existencias y lotes).

La lista es orientativa y no confirma por sí sola que todos los campos o relaciones estén disponibles o configurados en la instancia. Se documentarán los nombres reales de campos, tipos, relaciones y restricciones tras consultar el libro odoo_schema_inventory.xlsx y la API de Odoo. No se presupondrán relaciones automáticas entre ventas, fabricación y entregas.

## Trigger y condiciones de entrada

- El escenario base debe partir de stock suficiente de todos los ingredientes, equivalente a dos días de consumo de referencia.
- El trigger representará el retraso de un día comunicado por Atlántico Fresh Foods, S.L. en la entrega de TFG-PO-001. Se registrarán la fecha inicialmente prevista, la nueva fecha comunicada, la recepción asociada y el efecto sobre la disponibilidad prevista.
- El retraso afecta a la disponibilidad de suministro prevista, pero no implica eliminar físicamente existencias del almacén.
- La condición específica de este nivel es: tras aplicar el trigger, el stock utilizable de salmón sigue siendo suficiente para cubrir las necesidades operativas previstas.
- La configuración del trigger y la evidencia de la comunicación del proveedor quedarán registradas en el manifiesto de la ejecución.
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
