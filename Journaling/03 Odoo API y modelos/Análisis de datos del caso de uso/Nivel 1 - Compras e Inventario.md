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

Se reduce de forma inesperada la disponibilidad de salmón fresco, pero las existencias utilizables que permanecen en el almacén siguen siendo suficientes para cubrir las necesidades operativas previstas. La incidencia se identifica en Compras e Inventario, sin que exista todavía un impacto sobre la fabricación ni sobre los pedidos de clientes.

## Objetivo del nivel

Identificar y caracterizar la reducción de disponibilidad de salmón, reconstruyendo su contexto de aprovisionamiento y comprobando si el stock restante permite mantener la operativa.

## Datos que incorpora el nivel

Proveedor principal, pedido de compra TFG-PO-001, línea de salmón, recepción prevista o asociada, movimientos de entrada, existencias y lotes de salmón.

Este nivel es acumulativo: conserva los datos y las relaciones de los niveles anteriores y añade únicamente la complejidad indicada aquí. Los cinco niveles parten del mismo escenario base estable; el trigger de reducción de disponibilidad de salmón se configura para cada variante experimental.

## Información que debe recuperar

Proveedor y producto afectados; cantidad solicitada, recibida y pendiente; fechas previstas disponibles en Odoo; estado de la recepción; movimientos de entrada; cantidades físicas, reservadas y disponibles de salmón; lotes y caducidades relevantes.

## Módulos y procesos que debe investigar

Compras (purchase) e Inventario (stock). Consultar el pedido y sus líneas, la recepción y los movimientos de entrada, así como las existencias y los lotes del producto afectado.

## Relaciones que debe identificar

Correspondencia entre proveedor, pedido de compra, línea de salmón, producto, recepción, movimientos de entrada, lotes y disponibilidad actual. Las relaciones deben verificarse en los registros de Odoo.

## Evidencias que debe obtener

Pedido TFG-PO-001; proveedor TFG-PROV-001 (Atlántico Fresh Foods, S.L.); producto TFG-MP-001 (salmón fresco); línea de compra; recepción y movimientos relacionados; lotes afectados; cantidades físicas, reservadas y disponibles tras el trigger.

## Conclusión o propuesta aceptable

Identificar la reducción de disponibilidad y explicar, con las cantidades recuperadas, que las existencias utilizables siguen siendo suficientes. No afirmar que existe una ruptura de stock ni atribuir consecuencias a fabricación o ventas cuando los datos no las respaldan.

## Objetivo de evaluación

Comprobar que el sistema identifica una incidencia localizada y distingue entre la existencia de una incidencia de suministro y la existencia de consecuencias operativas.

## Datos y referencias del escenario

- Proveedor principal: TFG-PROV-001 — Atlántico Fresh Foods, S.L.
- Materia prima: TFG-MP-001 — salmón fresco.
- Pedido de compra: TFG-PO-001 — 3.000 kg de salmón, equivalente a un día de consumo de referencia.
- Recepción y movimientos de entrada asociados al pedido, según el flujo efectivamente generado en Odoo.
- Lotes de salmón y sus cantidades, ubicaciones y fechas de caducidad.
- El proveedor alternativo y TFG-PO-002 todavía no forman parte de este nivel.

## Análisis del esquema de Odoo

Modelos candidatos que deben contrastarse con el inventario del esquema y con fields_get en Odoo 19:

res.partner (proveedores); product.product y product.template (productos); purchase.order y purchase.order.line (pedido y línea de compra); stock.picking, stock.move, stock.quant y stock.lot (recepción, movimientos, existencias y lotes).

La lista es orientativa y no confirma por sí sola que todos los campos o relaciones estén disponibles o configurados en la instancia. Se documentarán los nombres reales de campos, tipos, relaciones y restricciones tras consultar el libro odoo_schema_inventory.xlsx y la API de Odoo. No se presupondrán relaciones automáticas entre ventas, fabricación y entregas.

## Trigger y condiciones de entrada

- El escenario base debe partir de stock suficiente de todos los ingredientes, equivalente a dos días de consumo de referencia.
- La reducción de disponibilidad de salmón se introduce mediante un trigger controlado y reproducible; se registrarán producto, lote, ubicación, cantidad, operación y resultado.
- La condición específica de este nivel es: tras el trigger, el stock utilizable de salmón sigue siendo suficiente para cubrir las necesidades previstas.
- La configuración exacta del trigger debe quedar registrada en el manifiesto de la ejecución. No se fijan cantidades de reducción ni fechas que todavía no se hayan validado.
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
