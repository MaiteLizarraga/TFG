---
type: moc
area: odoo
project: TFG Odoo Agentic AI
status: active
tags:
  - documentacion/moc
  - obsidian/moc
  - odoo/api
  - odoo/modelos
---

# MOC — Odoo API y modelos

## API y persistencia
- [[API JSON-2 de Odoo]]
- [[ORM de Odoo y PostgreSQL]]
- [[Primera consulta a la API JSON-2]]

## Modelos y estructura de Odoo
- [[Modelos de compras - purchase.order]]
- [[Dependencias de módulos Odoo y datos de negocio]]
- [[Inventario del esquema de Odoo]]

## Datos de prueba
- [[Estrategia de datos de prueba]]
- [[Carga de datos dummy]]

## Modelos de interés
- `res.partner`
- `product.template` y `product.product`
- `uom.uom`
- `purchase.order` y `purchase.order.line`
- `sale.order` y `sale.order.line`
- `mrp.bom` y `mrp.bom.line`
- `mrp.production`
- `stock.picking`, `stock.move`, `stock.quant` y `stock.lot`

## Reglas de diseño
- Los agentes acceden a Odoo mediante herramientas semánticas MCP y la API JSON-2; no consultan ni modifican directamente PostgreSQL.
- Los datos sintéticos se crean mediante la API JSON-2/ORM y los flujos estándar de Odoo.
- No se presume una vinculación automática entre pedidos de venta y órdenes de fabricación: se verifican rutas y reglas; si no existe, la correspondencia se conserva en el manifiesto.
