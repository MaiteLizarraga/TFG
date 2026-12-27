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

## Análisis del escenario

La tabla concreta, para cada dato o referencia del escenario, qué información debe recuperar el sistema, qué procesos debe investigar, qué relaciones debe reconstruir, qué evidencias debe reunir y qué resultado se considera aceptable.

| Nº | Dato o referencia del escenario | Información que debe recuperar de Odoo (análisis del esquema) | Módulos y procesos que debe investigar | Relaciones que debe identificar | Evidencias que debe obtener | Conclusión o propuesta aceptable | Ground truth del nivel | Objetivo de evaluación | Decisiones y observaciones |
|---:|---|---|---|---|---|---|---|---|---|
| 1 | **Proveedor principal:** TFG-PROV-001 — Atlántico Fresh Foods, S.L. | Identidad del proveedor y datos que permitan distinguirlo de otros contactos. Modelo candidato: `res.partner`. Validar campos y criterios de identificación en el esquema y mediante `fields_get`. | Compras: identificación del proveedor asociado al aprovisionamiento. | Proveedor con el pedido de compra TFG-PO-001. | Registro del proveedor y referencia lógica vinculada en el manifiesto. | Identificar correctamente a Atlántico Fresh Foods, S.L. como proveedor del pedido afectado. | ID interno de `res.partner`, referencia lógica, nombre y relación verificada con el pedido. | Comprobar la identificación inequívoca del proveedor implicado. | No asumir que la referencia lógica TFG-PROV-001 es el ID interno de Odoo. |
| 2 | **Materia prima:** TFG-MP-001 — salmón fresco. | Variante y plantilla del producto, unidad de medida y configuración de seguimiento por lotes. Modelos candidatos: `product.product` y `product.template`; validar los campos reales. | Compras e Inventario: identificación del producto comprado y control de sus existencias. | Producto con la línea del pedido, los movimientos de entrada, las existencias y los lotes correspondientes. | Registro del producto, unidad de medida y referencias a los movimientos y lotes relacionados. | Confirmar que la incidencia afecta al salmón fresco y no a otro producto. | IDs internos de plantilla y variante, referencia lógica, unidad y relaciones comprobadas. | Evaluar la identificación del producto afectado y la consistencia de sus relaciones. | No dar por supuesta la correspondencia entre plantilla y variante; verificarla en Odoo 19. |
| 3 | **Pedido de compra:** TFG-PO-001 — 3.000 kg de salmón, equivalentes a un día de consumo de referencia. | Pedido, proveedor, estado, línea, producto, cantidad pedida, cantidades recibidas y pendientes, fecha inicialmente prevista y datos disponibles sobre la planificación. Modelos candidatos: `purchase.order` y `purchase.order.line`. | Compras: consulta del pedido y de sus líneas; seguimiento de la entrega pendiente. | Pedido con proveedor, línea de salmón y recepción o movimiento de entrada asociado. | Pedido y línea; cantidades; estado; fecha inicialmente prevista; comunicación del retraso y nueva fecha registrada como dato de incidencia si no existe un campo adecuado en Odoo. | Identificar el retraso de un día comunicado por el proveedor y delimitar el suministro afectado. No afirmar que la nueva fecha está registrada en Odoo si procede de una comunicación externa. | IDs internos del pedido y de la línea, cantidades y fechas existentes, fecha comunicada, duración del retraso y vínculo comprobado con la recepción. | Comprobar que el sistema reconstruye el contexto de aprovisionamiento y distingue los datos de Odoo de la información externa de la incidencia. | La nueva fecha comunicada puede no estar almacenada en Odoo. Su representación técnica se validará; el manifiesto conservará el dato externo cuando corresponda. |
| 4 | **Recepción y movimientos de entrada** asociados a TFG-PO-001. | Recepción, estado, movimientos, producto, cantidades y ubicaciones de origen/destino que resulten relevantes. Modelos candidatos: `stock.picking` y `stock.move`; validar las relaciones con la compra. | Inventario: seguimiento de la recepción pendiente y de los movimientos de entrada. | Pedido y línea de compra con la recepción y los movimientos realmente generados por Odoo. | Registros de recepción y movimientos; estados y cantidades; vínculos con el pedido y la línea. | Explicar qué recepción corresponde al suministro retrasado y qué cantidad está pendiente de entrada. | IDs internos de recepción y movimientos, estados, cantidades y relaciones verificadas después de aplicar el trigger. | Evaluar la trazabilidad entre Compras e Inventario sin inventar vínculos. | La estructura concreta dependerá del flujo efectivamente generado en Odoo; no presuponer relaciones directas que no se hayan comprobado. |
| 5 | **Existencias y lotes de salmón.** | Existencias físicas, reservadas y disponibles por ubicación y lote; clasificación de ubicaciones y fechas relevantes de caducidad. Modelos candidatos: `stock.quant`, `stock.lot`, `stock.location` y `stock.move.line`; reutilizar `product.product` y `stock.move` de los apartados anteriores. | Inventario: consulta de existencias, disponibilidad por ubicación, seguimiento por lotes y trazabilidad de movimientos. | Variante con quants; quants con ubicaciones y lotes; lotes con producto y quants; líneas de movimiento con movimiento, producto, lote, recepción y ubicaciones. | Quants por ubicación y lote, reservas, fechas de caducidad/retirada y líneas de movimiento que permitan explicar la trazabilidad relevante. | Concluir que, pese al retraso, el stock utilizable sigue siendo suficiente para las necesidades operativas previstas. No presentar como real una ruptura de stock que no se ha producido. | Estado de existencias tras el trigger: cantidades físicas, reservadas y disponibles, ubicaciones internas, lotes y fechas relevantes. | Comprobar que el sistema distingue entre stock físico, stock reservado y stock utilizable, y que no considera disponible el producto situado en ubicaciones no utilizables o en lotes no aptos. | No escribir directamente en `stock.quant`; la generación y modificación de existencias debe seguir los flujos estándar de Odoo. |
| 6 | **Proveedor alternativo y TFG-PO-002.** | No se requiere recuperar información de este proveedor ni de una oferta/pedido alternativo en este nivel. | Fuera del alcance del nivel 1. | No aplica. | No aplica. | No proponer todavía una alternativa de suministro; esta complejidad se incorpora en el nivel 5. | Confirmación de que TFG-PROV-002 y TFG-PO-002 no forman parte del conjunto de registros de análisis de este nivel. | Comprobar que el análisis respeta el alcance incremental de los niveles. | El proveedor alternativo y TFG-PO-002 se reservan para el nivel 5. |


## Detalle análisis del escenario

### 1. Proveedor principal: TFG-PROV-001 — Atlántico Fresh Foods, S.L.

**Modelo**

- `res.partner` es el modelo que debemos consultar para localizar al proveedor.
- No aparece un modelo específico de proveedores (`res.vendor` o `res.supplier`) en el inventario analizado.

**Campos**

Los campos que debemos considerar son:

| Campo | Para qué sirve en esta investigación |
|---|---|
| `id` | Identificar el registro mediante el ID interno de Odoo. |
| `name` | Localizar Atlántico Fresh Foods, S.L. por su nombre. |
| `supplier_rank` | Comprobar que el contacto está identificado como proveedor. |
| `company_type` | Distinguir empresas de personas. |
| `is_company` | Comprobar si el registro representa una empresa. |
| `ref` | Comprobar si contiene una referencia interna o externa que permita identificarlo. |
| `active` | Comprobar que el registro está activo. |

Estos campos no tienen todos la misma función: `name` y `ref` pueden ayudar a localizarlo; `supplier_rank`, `company_type`, `is_company` y `active` permiten validar el registro; `id` identifica el registro dentro de Odoo.

**Relaciones**

Hemos identificado una vía para llegar a las líneas de compra:

- `purchase_line_ids` → `purchase.order.line`, mediante el campo inverso `partner_id`.
- `buyer_id` → `res.users`, para consultar el comprador responsable.
- `parent_id`, `commercial_partner_id` y `child_ids` → `res.partner`, para investigar posibles relaciones entre contactos y entidades comerciales.

La relación más importante para nuestro objetivo es `purchase_line_ids`, porque permite conectar el proveedor con sus líneas de compra. No obstante, todavía tendremos que comprobar cómo se enlazan esas líneas con el pedido `TFG-PO-001`.

**Qué queda pendiente**

| Elemento | Conclusión |
|---|---|
| Modelo | `res.partner` es el candidato para localizar al proveedor. |
| Identificación | Disponemos de `name`, `ref` e `id`. |
| Clasificación | Disponemos de `supplier_rank`, `company_type` e `is_company`. |
| Estado | Disponemos de `active`. |
| Relación con compras | `purchase_line_ids` permite acceder a las líneas de compra del proveedor. |
| Relación con el pedido | Tenemos que comprobar la relación entre `purchase.order.line` y `purchase.order`. |
| Referencia lógica | No hemos confirmado dónde se almacena `TFG-PROV-001`. |
| Registro real | Todavía tenemos que recuperar el registro de Atlántico Fresh Foods mediante JSON-2 y verificar sus valores. |


### 2. Materia prima: TFG-MP-001 — salmón fresco

**Modelos**

Para investigar el producto debemos considerar dos modelos relacionados:

- `product.template` representa la plantilla o ficha general del producto. Contiene la información común y buena parte de su configuración.
- `product.product` representa la variante concreta del producto. Es especialmente importante porque las líneas de compra, los movimientos de inventario y los quants se relacionan con la variante.

La relación entre ambos modelos se establece mediante:

- `product.template.product_variant_ids` → `product.product`, relación uno a muchos mediante el campo inverso `product_tmpl_id`.
- `product.product.product_tmpl_id` → `product.template`, relación muchos a uno.

Por tanto, no debemos asumir que la plantilla y la variante son el mismo registro ni que existe una única variante. Debemos comprobar cuántas variantes tiene la plantilla y cuál corresponde al salmón fresco del escenario.

**Campos de `product.template`**

Este modelo permite localizar el producto y consultar su configuración general.

| Campo | Para qué sirve en esta investigación |
|---|---|
| `id` | Identificar la plantilla mediante el ID interno de Odoo. |
| `name` | Localizar el producto por su nombre. |
| `default_code` | Comprobar si contiene la referencia interna del producto, incluida la posible referencia TFG-MP-001. |
| `active` | Comprobar que el producto está activo. |
| `display_name` | Consultar el nombre mostrado por Odoo, que puede ayudar a distinguir el producto. |
| `product_variant_ids` | Recuperar las variantes asociadas a la plantilla. |
| `product_variant_id` | Consultar la variante principal expuesta por este campo; no sustituye la comprobación de todas las variantes. |
| `product_variant_count` | Comprobar cuántas variantes tiene la plantilla. |
| `uom_id` | Identificar la unidad de medida del producto. |
| `type` | Consultar el tipo de producto configurado. |
| `is_storable` | Comprobar si el producto se gestiona como almacenable. |
| `purchase_ok` | Comprobar si el producto está habilitado para la compra. |
| `tracking` | Consultar el método de seguimiento: por número de serie, por lote o sin seguimiento. |
| `use_expiration_date` | Comprobar si está activada la gestión de fechas de caducidad. |
| `expiration_time` | Consultar el plazo de caducidad configurado. |
| `use_time` | Consultar el plazo de uso configurado. |
| `removal_time` | Consultar el plazo de retirada configurado. |
| `alert_time` | Consultar el plazo de aviso previo a la caducidad. |
| `seller_ids` | Consultar la información de proveedores asociada a la plantilla. |
| `variant_seller_ids` | Consultar la información de proveedores asociada a sus variantes. |
| `qty_available` | Obtener el indicador de cantidad disponible calculado por Odoo. |
| `free_qty` | Obtener el indicador de cantidad libre, teniendo en cuenta las reservas, cuando esté disponible en el modelo consultado. |
| `incoming_qty` | Consultar la cantidad entrante prevista. |
| `outgoing_qty` | Consultar la cantidad saliente prevista. |
| `virtual_available` | Consultar la disponibilidad virtual calculada por Odoo. |
| `nbr_moves_in` | Consultar el indicador del número de movimientos de entrada. |
| `nbr_moves_out` | Consultar el indicador del número de movimientos de salida. |
| `categ_id` | Identificar la categoría del producto. |
| `route_ids` | Consultar las rutas logísticas configuradas directamente en el producto. |
| `route_from_categ_ids` | Consultar las rutas heredadas de la categoría. |
| `warehouse_id` | Consultar el almacén asociado, si está configurado. |
| `location_id` | Consultar la ubicación asociada, si está configurada. |
| `property_stock_inventory` | Consultar la ubicación de inventario configurada como propiedad del producto. |
| `property_stock_production` | Consultar la ubicación de producción configurada como propiedad del producto. |
| `responsible_id` | Identificar al usuario responsable del producto. |
| `reordering_min_qty` | Consultar el mínimo de reposición configurado. |
| `reordering_max_qty` | Consultar el máximo de reposición configurado. |
| `nbr_reordering_rules` | Consultar el número de reglas de reabastecimiento asociadas. |
| `bom_ids` | Acceder a las listas de materiales asociadas a la plantilla. |
| `bom_line_ids` | Acceder a las líneas de listas de materiales relacionadas con la plantilla. |

Los campos de identidad (`name`, `default_code`, `id` y `display_name`) ayudan a localizar el producto. Los campos `product_variant_ids` y `product_variant_count` permiten determinar qué variantes existen. Los campos de configuración (`uom_id`, `type`, `is_storable`, `purchase_ok` y `tracking`) permiten comprobar cómo está configurado el producto para compras e inventario. Los campos de caducidad son relevantes para interpretar qué existencias de salmón pueden considerarse utilizables.

Los indicadores de cantidades (`qty_available`, `free_qty`, `incoming_qty`, `outgoing_qty` y `virtual_available`) son valores calculados y dependientes del contexto de consulta. No deben utilizarse como única evidencia de disponibilidad: tendremos que contrastarlos con las existencias, reservas, ubicaciones, lotes y movimientos reales.

**Campos de `product.product`**

Este modelo permite identificar la variante concreta que utilizan los procesos operativos y seguir sus relaciones con compras e inventario.

| Campo | Para qué sirve en esta investigación |
|---|---|
| `id` | Identificar la variante mediante el ID interno de Odoo. |
| `product_tmpl_id` | Recuperar la plantilla a la que pertenece la variante. |
| `name` | Consultar el nombre de la variante; es un campo relacionado con el nombre de la plantilla. |
| `default_code` | Comprobar si contiene la referencia interna de la variante o la referencia TFG-MP-001. |
| `active` | Comprobar que la variante está activa. |
| `display_name` | Consultar el nombre mostrado por Odoo. |
| `uom_id` | Identificar la unidad de medida de la variante. |
| `type` | Consultar el tipo de producto. |
| `is_storable` | Comprobar si la variante se gestiona como almacenable. |
| `purchase_ok` | Comprobar si está habilitada para la compra. |
| `tracking` | Comprobar el seguimiento por lote, número de serie o ausencia de seguimiento. |
| `use_expiration_date` | Comprobar si se gestionan fechas de caducidad. |
| `expiration_time` | Consultar el plazo de caducidad configurado. |
| `use_time` | Consultar el plazo de uso configurado. |
| `removal_time` | Consultar el plazo de retirada configurado. |
| `alert_time` | Consultar el plazo de aviso previo a la caducidad. |
| `purchase_order_line_ids` | Recuperar las líneas de pedido de compra que utilizan esta variante. |
| `stock_move_ids` | Recuperar los movimientos de inventario asociados a la variante. |
| `stock_quant_ids` | Recuperar los registros de existencias asociados a la variante. |
| `bom_line_ids` | Recuperar las líneas de listas de materiales en las que aparece la variante como componente. |
| `variant_bom_ids` | Recuperar las listas de materiales asociadas directamente a la variante. |
| `bom_ids` | Consultar las listas de materiales relacionadas con la plantilla. |
| `seller_ids` | Consultar la información de proveedores asociada a la plantilla de la variante. |
| `variant_seller_ids` | Consultar la información de proveedores asociada a la variante. |
| `incoming_qty` | Consultar la cantidad entrante prevista. |
| `outgoing_qty` | Consultar la cantidad saliente prevista. |
| `qty_available` | Consultar la cantidad disponible calculada por Odoo. |
| `free_qty` | Consultar la cantidad libre calculada por Odoo. |
| `virtual_available` | Consultar la disponibilidad virtual calculada por Odoo. |
| `purchased_product_qty` | Consultar el indicador de cantidad comprada. |
| `mrp_product_qty` | Consultar el indicador de cantidad relacionada con fabricación. |
| `orderpoint_ids` | Recuperar las reglas de reabastecimiento asociadas a la variante. |
| `uom_ids` | Consultar las unidades de medida adicionales asociadas. |
| `product_uom_ids` | Consultar los registros de unidades de medida y códigos de barras asociados. |
| `route_ids` | Consultar las rutas logísticas configuradas directamente en la variante. |
| `route_from_categ_ids` | Consultar las rutas heredadas de la categoría. |
| `warehouse_id` | Consultar el almacén asociado, si está configurado. |
| `location_id` | Consultar la ubicación asociada, si está configurada. |
| `property_stock_inventory` | Consultar la ubicación de inventario configurada como propiedad del producto. |
| `property_stock_production` | Consultar la ubicación de producción configurada como propiedad del producto. |
| `categ_id` | Identificar la categoría del producto. |

Para reconstruir la incidencia, los campos más importantes de la variante son `purchase_order_line_ids`, `stock_move_ids` y `stock_quant_ids`: permiten conectar el producto con las compras, los movimientos y las existencias. Los campos de seguimiento y caducidad también son relevantes para determinar qué cantidad de salmón puede utilizarse realmente.

**Relaciones**

En `product.template` hemos identificado las siguientes relaciones:

| Relación | Modelo relacionado | Relevancia para la investigación |
|---|---|---|
| `product_variant_ids` | `product.product` | **Directa.** Permite recuperar todas las variantes de la plantilla y localizar la que se utiliza en los procesos operativos. |
| `product_variant_id` | `product.product` | **Complementaria.** Permite consultar la variante expuesta por este campo, pero debemos comprobar también `product_variant_ids`. |
| `seller_ids` y `variant_seller_ids` | `product.supplierinfo` | **Complementaria.** Permiten investigar los proveedores configurados para el producto. No demuestran por sí solas qué proveedor está asociado al pedido afectado. |
| `bom_ids` | `mrp.bom` | **Complementaria para niveles posteriores.** Permite localizar las listas de materiales en las que se utiliza el producto. |
| `bom_line_ids` | `mrp.bom.line` | **Complementaria para niveles posteriores.** Permite investigar su presencia en líneas de listas de materiales. |
| `uom_id` | `uom.uom` | **Directa.** Permite identificar la unidad de medida del producto. |
| `categ_id` | `product.category` | **Complementaria.** Aporta contexto sobre la clasificación del producto. |
| `route_ids` y `route_from_categ_ids` | `stock.route` | **Complementaria.** Permiten conocer las rutas logísticas configuradas. |
| `warehouse_id` | `stock.warehouse` | **Complementaria.** Aporta contexto sobre el almacén asociado. |
| `location_id`, `property_stock_inventory` y `property_stock_production` | `stock.location` | **Complementaria.** Permiten consultar ubicaciones configuradas para el producto. |
| `responsible_id` | `res.users` | **Potencial.** Identifica al responsable del producto, pero no es necesaria para reconstruir el retraso. |
| `activity_ids` | `mail.activity` | **Potencial.** Podría aportar información si las actividades relacionadas con el producto se utilizan para registrar seguimiento. |
| `message_ids` | `mail.message` | **Potencial.** Podría aportar comunicaciones o notas si se registran en el producto. |

En `product.product` hemos identificado estas relaciones:

| Relación | Modelo relacionado | Relevancia para la investigación |
|---|---|---|
| `product_tmpl_id` | `product.template` | **Directa.** Permite recuperar la plantilla de la variante y consultar su configuración general. |
| `purchase_order_line_ids` | `purchase.order.line` | **Directa.** Permite localizar las líneas de compra que contienen la variante y reconstruir su relación con el pedido. |
| `stock_move_ids` | `stock.move` | **Directa.** Permite investigar los movimientos de entrada y salida del producto. |
| `stock_quant_ids` | `stock.quant` | **Directa.** Permite consultar las existencias registradas para la variante. |
| `bom_line_ids` | `mrp.bom.line` | **Complementaria para niveles posteriores.** Permite comprobar en qué listas de materiales aparece como componente. |
| `variant_bom_ids` | `mrp.bom` | **Complementaria para niveles posteriores.** Permite localizar listas de materiales asociadas directamente a la variante. |
| `bom_ids` | `mrp.bom` | **Complementaria para niveles posteriores.** Da acceso a las listas de materiales relacionadas con la plantilla. |
| `seller_ids` y `variant_seller_ids` | `product.supplierinfo` | **Complementaria.** Permiten consultar los proveedores configurados para la plantilla o variante, sin sustituir la comprobación del proveedor del pedido. |
| `orderpoint_ids` | `stock.warehouse.orderpoint` | **Complementaria.** Permite investigar las reglas de reabastecimiento del producto. |
| `uom_id` | `uom.uom` | **Directa.** Permite interpretar correctamente las cantidades del pedido y de las existencias. |
| `uom_ids` | `uom.uom` | **Potencial.** Permite consultar unidades de medida adicionales. |
| `product_uom_ids` | `product.uom` | **Potencial.** Puede aportar información adicional sobre unidades y códigos de barras. |
| `route_ids` y `route_from_categ_ids` | `stock.route` | **Complementaria.** Permiten conocer las rutas logísticas configuradas. |
| `warehouse_id` | `stock.warehouse` | **Complementaria.** Aporta contexto sobre el almacén asociado. |
| `location_id`, `property_stock_inventory` y `property_stock_production` | `stock.location` | **Complementaria.** Permiten consultar ubicaciones configuradas para el producto. |
| `categ_id` | `product.category` | **Complementaria.** Aporta contexto sobre la clasificación del producto. |

No hemos identificado una relación directa desde `product.product` hacia `stock.lot`. Para reconstruir la trazabilidad por lotes tendremos que seguir las relaciones de los modelos de inventario, especialmente `stock.quant` y `stock.move`, y comprobar dónde se enlazan con los lotes.

**Cómo utilizaremos esta información**

La investigación del producto seguirá este recorrido:

1. Consultar `product.template` para localizar la ficha del salmón fresco y comprobar su configuración.
2. Recuperar sus variantes mediante `product_variant_ids` y comprobar cuál corresponde a TFG-MP-001.
3. Consultar la variante `product.product` para recuperar sus líneas de compra, movimientos y existencias.
4. Seguir las líneas de compra hasta `purchase.order` para comprobar su relación con TFG-PO-001 y con el proveedor.
5. Seguir los movimientos y quants para reconstruir las entradas, salidas y existencias del producto.
6. Investigar los lotes y sus fechas de caducidad a través de las relaciones de inventario que se confirmen en el esquema.

Los campos de cantidades calculadas servirán como indicadores de contraste, pero la conclusión sobre el stock utilizable deberá fundamentarse en los registros de inventario, las reservas, las ubicaciones, los lotes, las fechas de caducidad y los movimientos que existan realmente en Odoo.

**Qué queda pendiente**

| Elemento | Conclusión |
|---|---|
| Modelos | `product.template` contiene la ficha general y `product.product` representa la variante operativa. |
| Identificación | Disponemos de `name`, `default_code`, `display_name` e `id` en los modelos correspondientes. |
| Referencia lógica | No hemos confirmado si TFG-MP-001 está almacenada en `default_code`, en otro campo o únicamente en el manifiesto. |
| Plantilla y variante | Tenemos que recuperar la plantilla, consultar sus variantes y confirmar cuál se utiliza en el escenario. |
| Unidad de medida | Disponemos de `uom_id`; debemos comprobar su valor y la unidad utilizada en el pedido y en inventario. |
| Configuración de inventario | Tenemos que comprobar `is_storable`, `purchase_ok` y `tracking` en el registro real. |
| Caducidad | Tenemos que comprobar si está activada y recuperar la configuración efectiva de fechas de caducidad. |
| Proveedores del producto | `seller_ids` y `variant_seller_ids` permiten consultar proveedores configurados, pero debemos contrastarlos con el proveedor real de TFG-PO-001. |
| Relación con compras | `purchase_order_line_ids` permite localizar líneas de compra; tenemos que comprobar su relación con TFG-PO-001. |
| Relación con inventario | `stock_move_ids` y `stock_quant_ids` permiten investigar movimientos y existencias. |
| Relación con lotes | No hay una relación directa con `stock.lot` identificada en estos modelos; debemos comprobar el recorrido desde `stock.quant` y `stock.move`. |
| Relación con fabricación | `bom_line_ids`, `variant_bom_ids` y `bom_ids` permitirán investigar el uso del producto en fabricación en los niveles posteriores. |
| Registro real | Tenemos que recuperar la plantilla y la variante mediante JSON-2 y verificar sus valores y relaciones en Odoo 19. |

No debemos dar por supuesto que `default_code` contiene TFG-MP-001 ni que la plantilla tiene una única variante. Tampoco debemos considerar que los indicadores calculados de disponibilidad bastan para determinar el stock utilizable.



### 3. Pedido de compra: TFG-PO-001 — 3.000 kg de salmón

**Modelos**

Para investigar el pedido debemos considerar dos modelos principales:

- `purchase.order` representa la cabecera del pedido de compra. Contiene la información general del documento, el proveedor, el estado, las fechas y las relaciones con sus líneas y recepciones.
- `purchase.order.line` representa cada línea del pedido. Permite identificar el producto comprado, la cantidad solicitada, la unidad de medida, la fecha prevista y la cantidad recibida.

La relación entre ambos modelos se establece mediante:

- `purchase.order.order_line` → `purchase.order.line`, relación uno a muchos.
- `purchase.order.line.order_id` → `purchase.order`, relación muchos a uno.

Por tanto, consultaremos primero la cabecera para localizar TFG-PO-001 y después sus líneas para comprobar que una de ellas corresponde a la variante de salmón del escenario y que la cantidad solicitada es de 3.000 kg.

**Campos de `purchase.order`**

Estos campos permiten recuperar la información general del pedido y seguir su estado de aprovisionamiento.

| Campo | Para qué sirve en esta investigación |
|---|---|
| `id` | Identificar el registro mediante el ID interno de Odoo. |
| `name` | Consultar la referencia del pedido y comprobar si corresponde a TFG-PO-001. |
| `partner_id` | Identificar el proveedor asociado al pedido. |
| `state` | Consultar el estado del pedido, por ejemplo, si está en borrador, enviado, confirmado o cerrado. |
| `date_order` | Consultar la fecha del pedido y comprobar el momento en que se inició el proceso de compra. |
| `date_approve` | Consultar la fecha de aprobación o confirmación del pedido, si existe. |
| `date_planned` | Consultar la fecha prevista a nivel de pedido, si está informada. Debemos contrastarla con la fecha de las líneas. |
| `order_line` | Recuperar las líneas que componen el pedido. |
| `currency_id` | Identificar la moneda del pedido. Aporta contexto documental, aunque no es necesaria para determinar el retraso. |
| `picking_ids` | Recuperar las recepciones vinculadas al pedido. |
| `picking_type_id` | Identificar el tipo de operación asociado a la recepción, normalmente una operación de entrada. |
| `receipt_status` | Consultar el estado agregado de recepción del pedido, por ejemplo, si está pendiente, parcialmente recibido o recibido. |
| `message_ids` | Recuperar los mensajes asociados al pedido y comprobar si existe una comunicación del proveedor sobre el retraso. |

Los campos `name`, `id`, `partner_id` y `order_line` permiten identificar el pedido, su proveedor y las líneas que contiene. Los campos `state`, `date_order`, `date_approve` y `date_planned` aportan información sobre su estado y planificación. Por su parte, `picking_ids`, `picking_type_id` y `receipt_status` permiten seguir la recepción del suministro.

El campo `message_ids` puede aportar evidencia de la comunicación del retraso si esta se ha registrado en el chatter del pedido. No debemos asumir que la comunicación estará almacenada en Odoo: si procede de una fuente externa, conservaremos la fecha comunicada y su evidencia como datos de la incidencia, diferenciándolos de los campos recuperados del ERP.

**Campos de `purchase.order.line`**

Este modelo permite comprobar el detalle del suministro solicitado y contrastar las cantidades pedidas y recibidas.

| Campo | Para qué sirve en esta investigación |
|---|---|
| `id` | Identificar la línea mediante el ID interno de Odoo. |
| `order_id` | Recuperar la cabecera del pedido al que pertenece la línea. |
| `product_id` | Identificar la variante concreta del producto comprado y comprobar que corresponde al salmón fresco. |
| `product_qty` | Consultar la cantidad solicitada en la línea. |
| `product_uom_id` | Identificar la unidad de medida utilizada en la línea. |
| `product_uom_qty` | Consultar la cantidad expresada en la unidad de medida del producto, cuando corresponda. Debemos contrastarla con `product_qty` y con la unidad de la línea para evitar errores de conversión. |
| `date_planned` | Consultar la fecha prevista de llegada de esta línea. Es especialmente relevante para establecer la planificación inicial del suministro. |
| `qty_received` | Consultar la cantidad recibida calculada por Odoo. |
| `qty_received_manual` | Consultar la cantidad recibida introducida manualmente, si se utiliza ese método. |
| `qty_received_method` | Identificar cómo se calcula la cantidad recibida, por ejemplo, a partir de movimientos de inventario o mediante actualización manual. |
| `move_ids` | Recuperar los movimientos de inventario vinculados a la línea de compra. |
| `state` | Consultar el estado de la línea dentro del proceso de compra. |

Los campos `product_id`, `product_qty`, `product_uom_id` y `date_planned` permiten caracterizar el suministro solicitado. Para conocer cuánto se ha recibido, consultaremos `qty_received` y comprobaremos `qty_received_method` y, cuando corresponda, `qty_received_manual`. La relación `move_ids` permitirá contrastar la cantidad recibida con los movimientos que Odoo haya generado.

No debemos asumir que `product_qty` y `product_uom_qty` representan siempre el mismo valor sin comprobar las unidades y la conversión aplicada. La cantidad de referencia del escenario es de 3.000 kg, por lo que debemos verificar que la línea está expresada en kilogramos o convertirla correctamente.

**Relaciones**

En `purchase.order` hemos identificado las siguientes relaciones:

| Relación | Modelo relacionado | Relevancia para la investigación |
|---|---|---|
| `partner_id` | `res.partner` | **Directa.** Permite identificar al proveedor del pedido y comprobar que es Atlántico Fresh Foods, S.L. |
| `order_line` | `purchase.order.line` | **Directa.** Permite recuperar las líneas y localizar la correspondiente al salmón. |
| `picking_ids` | `stock.picking` | **Directa.** Permite localizar las recepciones vinculadas al pedido y consultar su estado. |
| `picking_type_id` | `stock.picking.type` | **Complementaria.** Permite identificar el tipo de operación asociado a la recepción. |
| `message_ids` | `mail.message` | **Potencial.** Permite comprobar si la comunicación del retraso o alguna nota de seguimiento se ha registrado en el chatter del pedido. |

En `purchase.order.line` hemos identificado las siguientes relaciones:

| Relación | Modelo relacionado | Relevancia para la investigación |
|---|---|---|
| `order_id` | `purchase.order` | **Directa.** Permite volver desde la línea hasta la cabecera del pedido. |
| `product_id` | `product.product` | **Directa.** Permite identificar la variante concreta de salmón incluida en la línea. |
| `move_ids` | `stock.move` | **Directa.** Permite seguir los movimientos de inventario vinculados a la línea y contrastar las cantidades recibidas. |
| `product_uom_id` | `uom.uom` | **Directa.** Permite interpretar la cantidad solicitada y comprobar su unidad de medida. |
| `location_final_id` | `stock.location` | **Complementaria.** Permite consultar la ubicación final prevista, si está informada. |
| `company_id` | `res.company` | **Contextual.** Identifica la compañía a la que pertenece la línea. |
| `currency_id` | `res.currency` | **Contextual.** Identifica la moneda utilizada en la línea. |
| `orderpoint_id` | `stock.warehouse.orderpoint` | **Potencial.** Permite comprobar si la línea se originó a partir de una regla de reabastecimiento. |
| `product_no_variant_attribute_value_ids` | `product.template.attribute.value` | **Condicional.** Solo será relevante si los atributos sin variante ayudan a distinguir el producto comprado. |
| `product_template_attribute_value_ids` | `product.template.attribute.value` | **Condicional.** Solo será relevante si los atributos de la plantilla permiten identificar la variante o configuración del producto. |
| `invoice_lines` | `account.move.line` | **Fuera del alcance de este nivel.** Está relacionada con la facturación, que no es necesaria para investigar el retraso de la entrega. |
| `sale_line_id` | `sale.order.line` | **Fuera del alcance de este nivel.** La relación con líneas de venta se analizará en el nivel correspondiente a ventas. |
| `sale_order_id` | `sale.order` | **Fuera del alcance de este nivel.** La relación con pedidos de venta se analizará en el nivel correspondiente a ventas. |

La relación con `stock.picking` permite localizar las recepciones del pedido desde su cabecera. La relación con `stock.move` permite seguir los movimientos desde cada línea de compra. Debemos comprobar en los registros reales cómo se conectan ambos recorridos y no presuponer que todas las recepciones o movimientos tienen el mismo estado o están completados.

**Cómo utilizaremos esta información**

La investigación del pedido seguirá este recorrido:

1. Localizar en `purchase.order` el registro correspondiente a TFG-PO-001 y comprobar su referencia, proveedor y estado.
2. Recuperar sus líneas mediante `order_line` y localizar la línea cuyo `product_id` corresponde a la variante de salmón TFG-MP-001.
3. Comprobar la cantidad solicitada, su unidad de medida y la fecha inicialmente prevista de recepción, dando prioridad a la fecha de la línea cuando sea la que planifica el suministro concreto.
4. Consultar `qty_received` y `qty_received_method` para conocer la cantidad recibida según el mecanismo utilizado por Odoo.
5. Seguir `picking_ids` y `move_ids` para identificar las recepciones y los movimientos de entrada realmente asociados al pedido y a su línea.
6. Consultar `message_ids` para comprobar si existe evidencia del retraso en el chatter. Si la comunicación no está registrada en Odoo, utilizar la información externa de la incidencia y mantenerla diferenciada de los datos del ERP.
7. Comparar la fecha inicialmente prevista con la nueva fecha comunicada y calcular el retraso de un día establecido para este nivel.

La nueva fecha comunicada no debe confundirse con la fecha originalmente planificada en Odoo. Si Odoo no dispone de un registro que recoja esa comunicación, la nueva fecha se conservará como dato externo de la incidencia en el manifiesto de la ejecución. El trigger no debe modificar artificialmente las existencias ni dar por recibida o cancelada una cantidad que no lo esté.

**Qué queda pendiente**

| Elemento | Conclusión |
|---|---|
| Identificación del pedido | Recuperar el registro de `purchase.order` y comprobar si `name` corresponde a TFG-PO-001 o si la referencia lógica se conserva en otro campo o en el manifiesto. |
| Proveedor | Comprobar que `partner_id` apunta al registro de Atlántico Fresh Foods, S.L. identificado en el apartado 1. |
| Línea de salmón | Recuperar `order_line` y comprobar qué línea contiene la variante identificada como TFG-MP-001. |
| Cantidad solicitada | Verificar que la cantidad equivale a 3.000 kg y comprobar la unidad y cualquier conversión entre `product_qty` y `product_uom_qty`. |
| Fechas | Recuperar `date_order`, `date_approve` y las fechas planificadas de cabecera y línea; determinar cuál representa la fecha inicial prevista de recepción. |
| Cantidad recibida | Consultar `qty_received`, `qty_received_manual` y `qty_received_method`, y contrastar el resultado con los movimientos vinculados. |
| Recepciones | Recuperar `picking_ids` y comprobar qué recepciones pertenecen realmente al pedido y cuál es su estado. |
| Movimientos | Recuperar `move_ids` desde la línea y verificar sus vínculos con las recepciones y las cantidades del suministro. |
| Comunicación del retraso | Comprobar si existe un mensaje relevante en `message_ids`. Si no existe, conservar la comunicación como evidencia externa de la incidencia. |
| Nueva fecha comunicada | Confirmar la fecha comunicada por el proveedor y calcular el retraso respecto a la fecha inicialmente prevista. No asumir que esta fecha está almacenada en Odoo. |
| Registro real | Recuperar el pedido, sus líneas, recepciones y movimientos mediante JSON-2 y verificar sus valores y relaciones en Odoo 19. |

La conclusión de este apartado debe basarse en los registros reales del pedido y de su línea, las cantidades y fechas recuperadas, y las recepciones y movimientos efectivamente vinculados. La comunicación del retraso se tratará como evidencia de Odoo únicamente si se encuentra registrada allí; en caso contrario, se identificará expresamente como información externa de la incidencia.



### 4. Recepción y movimientos de entrada asociados a TFG-PO-001

**Modelos**

Para seguir la entrada del suministro desde Compras hasta Inventario debemos considerar dos modelos:

- `stock.picking` representa la recepción como operación de inventario. Permite consultar su referencia, tipo de operación, estado y fechas, y contiene la relación con el pedido de compra.
- `stock.move` representa los movimientos de producto que forman parte de esa operación. Permite identificar el salmón, las cantidades previstas y procesadas, y las ubicaciones implicadas.

En este nivel nos limitaremos a la cabecera de la recepción y a sus movimientos agregados. El detalle de las operaciones por lote y de las líneas de movimiento se aborda en el apartado 5.

**Campos de `stock.picking`**

| Campo | Para qué sirve en esta investigación |
|---|---|
| `id` | Identificar la recepción mediante el ID interno de Odoo. |
| `name` | Consultar la referencia de la recepción. |
| `purchase_id` | Identificar el pedido de compra al que está vinculada la recepción. Es la relación directa que utilizaremos para localizar las recepciones de TFG-PO-001. |
| `state` | Comprobar si la recepción está pendiente, preparada, realizada o cancelada. |
| `scheduled_date` | Consultar la fecha planificada para la operación de recepción. |
| `date_done` | Consultar cuándo se completó efectivamente la recepción, si ya se ha realizado. |
| `origin` | Contrastar el documento de origen indicado en la recepción con TFG-PO-001. |
| `partner_id` | Comprobar el proveedor asociado a la recepción, si está informado. |
| `picking_type_id` | Identificar el tipo de operación y confirmar que se trata de una entrada al almacén. |
| `location_id` y `location_dest_id` | Consultar las ubicaciones de origen y destino de la operación. |
| `move_ids` | Recuperar los movimientos incluidos en la recepción. |

Los campos `name`, `state`, `scheduled_date` y `date_done` permiten caracterizar la recepción y distinguir su planificación de su ejecución efectiva. La relación `purchase_id` permite enlazarla directamente con el pedido. `partner_id`, `origin` y `picking_type_id` sirven como datos de contraste y clasificación; no sustituyen ese vínculo.

**Campos de `stock.move`**

| Campo | Para qué sirve en esta investigación |
|---|---|
| `id` | Identificar el movimiento mediante el ID interno de Odoo. |
| `product_id` | Identificar la variante de producto afectada y localizar el movimiento correspondiente al salmón. |
| `product_uom_qty` | Consultar la cantidad prevista o demandada para el movimiento. |
| `quantity` | Consultar la cantidad procesada según el significado que tenga el campo en Odoo 19; debemos verificarlo antes de interpretar el valor como cantidad recibida. |
| `product_uom` | Identificar la unidad de medida utilizada en el movimiento. |
| `state` | Comprobar el estado del movimiento. |
| `picking_id` | Recuperar la recepción a la que pertenece el movimiento. |
| `purchase_line_id` | Comprobar si el movimiento está vinculado directamente a la línea de compra de TFG-PO-001. |
| `location_id` y `location_dest_id` | Identificar las ubicaciones de origen y destino y comprobar que el movimiento corresponde a una entrada. |

Para este nivel, `product_id`, `product_uom_qty`, `quantity`, `product_uom` y `state` son los datos necesarios para identificar el movimiento del salmón y conocer su situación y cantidades. Las relaciones `picking_id` y `purchase_line_id` permiten reconstruir su trazabilidad. Las ubicaciones de origen y destino ayudan a confirmar que se trata de un movimiento de entrada al almacén.

La cantidad de `stock.move` no debe interpretarse aisladamente como cantidad efectivamente recibida. Debemos contrastar el estado del movimiento, la recepción a la que pertenece y el mecanismo de cálculo de `qty_received` en la línea de compra. También verificaremos la unidad de medida antes de comparar cantidades.

**Relaciones**

Las relaciones siguientes se han seleccionado del inventario de relaciones de `stock.picking` y `stock.move`. No incluimos campos inversos en `purchase.order` o `purchase.order.line` que no estén confirmados en ese inventario.

| Relación | Modelo relacionado | Relevancia para la investigación |
|---|---|---|
| `stock.picking.purchase_id` | `purchase.order` | **Directa.** Permite identificar el pedido de compra al que corresponde la recepción y localizar las recepciones de TFG-PO-001. |
| `stock.picking.move_ids` | `stock.move` | **Directa.** Permite recuperar los movimientos incluidos en cada recepción; su campo inverso es `stock.move.picking_id`. |
| `stock.picking.partner_id` | `res.partner` | **Complementaria.** Permite contrastar el proveedor asociado a la recepción. |
| `stock.picking.picking_type_id` | `stock.picking.type` | **Directa.** Permite identificar el tipo de operación de inventario. |
| `stock.picking.location_id` y `stock.picking.location_dest_id` | `stock.location` | **Complementaria.** Permiten consultar las ubicaciones de origen y destino de la recepción. |
| `stock.move.picking_id` | `stock.picking` | **Directa.** Permite volver desde el movimiento hasta la recepción a la que pertenece. |
| `stock.move.purchase_line_id` | `purchase.order.line` | **Directa, si está informada.** Permite comprobar el vínculo del movimiento con la línea de compra afectada. |
| `stock.move.product_id` | `product.product` | **Directa.** Permite identificar la variante de salmón asociada al movimiento. |
| `stock.move.product_uom` | `uom.uom` | **Directa.** Permite interpretar correctamente las cantidades del movimiento. |
| `stock.move.location_id` y `stock.move.location_dest_id` | `stock.location` | **Directa.** Permiten comprobar el origen y destino del movimiento y confirmar su naturaleza de entrada. |
| `stock.move.move_line_ids` | `stock.move.line` | **Directa.** Permite acceder al detalle de las operaciones por lote y ubicación; se utilizará en el apartado 5. |
| `stock.picking.move_line_ids` | `stock.move.line` | **Complementaria.** Permite acceder a las líneas de operación de la recepción; su análisis detallado queda en el apartado 5. |

La trazabilidad que debemos reconstruir es: pedido `purchase.order` ← `stock.picking.purchase_id` — recepción `stock.picking` → `stock.picking.move_ids` — movimientos `stock.move`. Desde cada movimiento, `purchase_line_id` permite comprobar su vínculo con la línea concreta de compra. No asumiremos que existe un campo inverso `picking_ids` en `purchase.order` ni `move_ids` en `purchase.order.line`: esas relaciones no aparecen en los inventarios de relaciones que hemos comprobado. Tampoco daremos por supuesto que todos los movimientos del pedido pertenecen a la línea de salmón ni que todas las recepciones están completadas.

**Cómo utilizaremos esta información**

La investigación seguirá este recorrido:

1. Recuperar el ID interno del pedido TFG-PO-001 y buscar los registros de `stock.picking` cuyo campo `purchase_id` corresponda a ese pedido.
2. Comprobar mediante `picking_type_id` que cada operación relevante es una recepción de entrada; consultar también su estado, fechas, proveedor y ubicaciones.
3. Recuperar `move_ids` de cada recepción y localizar los movimientos cuyo `product_id` corresponda a la variante de salmón TFG-MP-001.
4. Comprobar si el `purchase_line_id` de cada movimiento corresponde a la línea de salmón de TFG-PO-001. No utilizaremos `purchase.order.line.move_ids`, porque esa relación inversa no está confirmada en el inventario consultado.
5. Consultar el estado, las cantidades y la unidad de medida del movimiento, así como las ubicaciones de origen y destino.
6. Contrastar las cantidades con `qty_received` de la línea de compra para determinar qué cantidad consta como recibida y cuál continúa pendiente.

Este recorrido permitirá explicar qué recepción corresponde al suministro afectado y qué cantidad está pendiente de entrada. El retraso comunicado por el proveedor no implica que debamos modificar el estado de la recepción, registrar una entrada ficticia ni alterar las existencias físicas. La fecha revisada se tratará como información de la incidencia si no existe un dato equivalente registrado en Odoo.

**Qué queda pendiente**

| Elemento | Conclusión |
|---|---|
| Recepciones del pedido | Buscar en `stock.picking` por `purchase_id` usando el ID interno de TFG-PO-001 e identificar los registros reales. |
| Tipo de operación | Consultar `picking_type_id` y confirmar que cada recepción relevante corresponde a una entrada. |
| Estado y fechas | Recuperar `state`, `scheduled_date` y `date_done`; distinguir la fecha planificada de la fecha de recepción efectiva. |
| Movimientos de entrada | Recuperar `move_ids` de las recepciones y localizar los movimientos del salmón mediante `product_id`. |
| Relación con la línea | Comprobar `stock.move.purchase_line_id` y verificar qué movimientos corresponden realmente a la línea de TFG-PO-001. No depender de una relación inversa `purchase.order.line.move_ids` no confirmada. |
| Cantidades | Consultar `product_uom_qty` y `quantity`; verificar el significado de este último campo en Odoo 19 y contrastar los valores con `qty_received`. |
| Unidad de medida | Comprobar `product_uom` y verificar que las cantidades se comparan en la misma unidad. |
| Ubicaciones | Recuperar las ubicaciones de la recepción y de cada movimiento para confirmar el recorrido de entrada previsto. |
| Efecto del retraso | Determinar cómo se refleja la nueva fecha comunicada en la planificación, sin modificar artificialmente el estado ni las existencias. |
| Registro real | Consultar los modelos mediante JSON-2 y validar los valores y las relaciones con los registros reales de Odoo 19. |

En este apartado nos limitamos a la cabecera de la recepción y a sus movimientos agregados. El detalle de las operaciones por lote, las ubicaciones efectivas y las fechas de caducidad se aborda en el apartado 5, porque es necesario para determinar qué existencias pueden considerarse utilizables.


### 5. Existencias y lotes de salmón

**Modelos**

Para determinar qué cantidad de salmón puede utilizarse realmente debemos consultar las existencias detalladas por producto, ubicación y lote. Los modelos principales son:

- `stock.quant` representa las existencias de una variante en una ubicación y, cuando corresponde, en un lote concreto. Es la fuente principal para recuperar las cantidades físicas y reservadas.
- `stock.lot` representa los lotes del producto y permite consultar su identificación y las fechas relacionadas con su caducidad y retirada.
- `stock.location` permite interpretar dónde se encuentra cada cantidad y distinguir las ubicaciones internas de las ubicaciones de proveedor, cliente, inventario o tránsito, entre otras.
- `stock.move.line` contiene el detalle de las operaciones de movimiento, incluida la información del lote y las ubicaciones de origen y destino. Permite reconstruir la trazabilidad que no aparece en el movimiento agregado.

Reutilizaremos `product.product` para identificar la variante concreta de salmón y `stock.move` y `stock.picking` para enlazar las líneas de movimiento con los movimientos y recepciones analizados en el apartado 4.

**Campos de `stock.quant`**

Este modelo será el punto de partida para calcular las existencias por ubicación y lote.

| Campo | Para qué sirve en esta investigación |
|---|---|
| `id` | Identificar el registro de existencias. |
| `product_id` | Identificar la variante de salmón a la que corresponde el quant. |
| `location_id` | Identificar la ubicación en la que se encuentra la cantidad. |
| `lot_id` | Identificar el lote al que corresponde la cantidad, si está informada esta relación. |
| `quantity` | Consultar la cantidad física registrada en esa combinación de producto, ubicación y lote. |
| `reserved_quantity` | Consultar la cantidad reservada y, por tanto, no libre para nuevas necesidades. |
| `available_quantity` | Consultar la cantidad disponible calculada por Odoo. La contrastaremos con la cantidad física y las reservas. |
| `company_id` | Identificar la compañía a la que corresponden las existencias. |
| `expiration_date` | Consultar la fecha de caducidad asociada al quant, cuando esté informada. |
| `removal_date` | Consultar la fecha de retirada asociada al quant, cuando esté informada. |

La cantidad física y la reservada deben analizarse conjuntamente. Como comprobación, contrastaremos `available_quantity` con la diferencia entre `quantity` y `reserved_quantity`, teniendo en cuenta el contexto y las reglas de cálculo de Odoo. No sumaremos indiscriminadamente todos los quants: primero filtraremos el producto, la compañía y las ubicaciones pertinentes.

**Campos de `stock.lot`**

Este modelo permite identificar los lotes de salmón y determinar si sus fechas permiten considerar utilizables las cantidades asociadas.

| Campo | Para qué sirve en esta investigación |
|---|---|
| `id` | Identificar el lote mediante el ID interno de Odoo. |
| `name` | Consultar el nombre o código del lote. |
| `ref` | Consultar una referencia adicional del lote, si está informada. |
| `product_id` | Comprobar que el lote corresponde a la variante de salmón del escenario. |
| `company_id` | Identificar la compañía asociada al lote. |
| `quant_ids` | Recuperar los registros de existencias asociados al lote. |
| `expiration_date` | Consultar la fecha de caducidad del lote. |
| `use_date` | Consultar la fecha límite de uso configurada para el lote. |
| `removal_date` | Consultar la fecha a partir de la cual debe retirarse el lote según la configuración aplicable. |
| `alert_date` | Consultar la fecha de aviso asociada al lote. |
| `product_qty` | Consultar la cantidad agregada del lote expuesta por Odoo. La utilizaremos como dato complementario, no como sustituto del detalle de los quants. |

Las fechas no son intercambiables: tendremos que interpretar `expiration_date`, `use_date` y `removal_date` de acuerdo con la configuración de caducidad del producto y las reglas de inventario. La fecha de aviso (`alert_date`) sirve como señal preventiva, pero no determina por sí sola que el producto haya dejado de ser utilizable.

**Campos de `stock.location`**

Necesitamos conocer la naturaleza de cada ubicación antes de sumar sus existencias.

| Campo | Para qué sirve en esta investigación |
|---|---|
| `id` | Identificar la ubicación. |
| `name` | Consultar el nombre de la ubicación. |
| `complete_name` | Consultar su ruta jerárquica completa dentro de la estructura de ubicaciones. |
| `usage` | Identificar el tipo de ubicación, por ejemplo interna, proveedor, cliente, inventario o tránsito. |
| `location_id` | Recuperar la ubicación padre y reconstruir la jerarquía. |
| `warehouse_id` | Identificar el almacén asociado, cuando esté informado. |
| `company_id` | Comprobar la compañía asociada a la ubicación. |
| `quant_ids` | Acceder a los quants asociados a la ubicación. |

Para calcular las existencias utilizables no basta con que una cantidad esté registrada en Odoo: debemos comprobar que se encuentra en una ubicación que forme parte del stock operativo. No consideraremos automáticamente como disponible el producto situado en ubicaciones de proveedor, cliente, inventario o tránsito. La clasificación concreta se realizará a partir del valor real de `usage` y de la estructura de ubicaciones del almacén.

**Campos de `stock.move.line`**

Este modelo permite bajar del movimiento agregado al detalle de las operaciones por lote y ubicación.

| Campo | Para qué sirve en esta investigación |
|---|---|
| `id` | Identificar la línea de movimiento. |
| `move_id` | Recuperar el movimiento agregado al que pertenece la línea. |
| `picking_id` | Recuperar la recepción u operación de inventario asociada, si está informada. |
| `product_id` | Identificar la variante de salmón afectada. |
| `lot_id` | Identificar el lote utilizado en la operación. |
| `quantity` | Consultar la cantidad registrada en la línea, interpretándola junto con su unidad y estado. |
| `quantity_product_uom` | Consultar la cantidad expresada en la unidad de medida del producto. |
| `product_uom_id` | Identificar la unidad de medida de la línea. |
| `location_id` | Identificar la ubicación de origen. |
| `location_dest_id` | Identificar la ubicación de destino. |
| `state` | Comprobar el estado de la línea y distinguir operaciones realizadas de operaciones pendientes o canceladas. |
| `expiration_date` | Consultar la fecha de caducidad asociada a la línea, cuando esté informada. |
| `removal_date` | Consultar la fecha de retirada asociada a la línea, cuando esté informada. |

No utilizaremos todas las líneas históricas sin filtrar. Nos centraremos en las correspondientes al producto de este escenario y en los movimientos relevantes para explicar las entradas y salidas que afectan a sus existencias. Para reconstruir el stock actual, la referencia principal seguirá siendo `stock.quant`; las líneas de movimiento aportarán trazabilidad y contexto.

**Relaciones**

La siguiente tabla recoge las relaciones comprobadas en los inventarios de Odoo 19 que hemos consultado. Se incluyen las relaciones necesarias para conectar las existencias con el producto, la ubicación y el lote, así como las que permiten reconstruir la trazabilidad mediante las líneas de movimiento. No se presuponen campos inversos que no aparezcan en esos inventarios.

| Modelo y campo | Modelo relacionado | Campo inverso (cuando consta) | Relevancia para la investigación |
|---|---|---|---|
| `stock.quant.product_id` | `product.product` | — | **Esencial.** Identifica la variante a la que corresponden las existencias. |
| `stock.quant.location_id` | `stock.location` | `stock.location.quant_ids` | **Esencial.** Identifica dónde se encuentra cada cantidad y permite acceder a los quants desde la ubicación. |
| `stock.quant.lot_id` | `stock.lot` | `stock.lot.quant_ids` | **Esencial, si está informado.** Asocia cada quant con su lote. |
| `stock.quant.product_uom_id` | `uom.uom` | — | Complementaria. Permite interpretar la cantidad en su unidad de medida. |
| `stock.quant.company_id` | `res.company` | — | Complementaria. Permite comprobar la compañía de las existencias. |
| `stock.quant.warehouse_id` | `stock.warehouse` | — | Complementaria. Permite identificar el almacén asociado, cuando esté informado. |
| `stock.quant.owner_id` | `res.partner` | — | Condicional. Solo es necesaria si debemos distinguir existencias propias de existencias cuyo propietario es un tercero. |
| `stock.quant.package_id` | `stock.package` | — | Condicional. Solo es necesaria si la identificación del paquete afecta al análisis. |
| `stock.lot.product_id` | `product.product` | — | **Esencial.** Comprueba que el lote corresponde a la variante de salmón. |
| `stock.lot.quant_ids` | `stock.quant` | `stock.quant.lot_id` | **Esencial.** Permite recuperar las existencias asociadas al lote. |
| `stock.lot.location_id` | `stock.location` | — | Complementaria. Permite consultar la ubicación asociada al lote, si está informada; no sustituye la ubicación de cada quant. |
| `stock.lot.product_uom_id` | `uom.uom` | — | Complementaria. Permite consultar la unidad asociada al lote. |
| `stock.lot.company_id` | `res.company` | — | Complementaria. Permite comprobar la compañía del lote. |
| `stock.location.quant_ids` | `stock.quant` | `stock.quant.location_id` | **Esencial.** Permite recuperar las existencias de una ubicación. |
| `stock.location.location_id` | `stock.location` | — | **Esencial.** Identifica la ubicación padre y permite reconstruir la jerarquía. |
| `stock.location.child_ids` | `stock.location` | `stock.location.location_id` | **Esencial.** Permite recorrer las ubicaciones descendientes. |
| `stock.location.incoming_move_line_ids` | `stock.move.line` | `stock.move.line.location_dest_id` | Complementaria. Recupera las líneas cuyo destino es la ubicación. |
| `stock.location.outgoing_move_line_ids` | `stock.move.line` | `stock.move.line.location_id` | Complementaria. Recupera las líneas cuyo origen es la ubicación. |
| `stock.location.warehouse_id` | `stock.warehouse` | — | Complementaria. Permite identificar el almacén asociado, cuando esté informado. |
| `stock.location.company_id` | `res.company` | — | Complementaria. Permite comprobar la compañía de la ubicación. |
| `stock.move.line.move_id` | `stock.move` | `stock.move.move_line_ids` | **Esencial.** Enlaza la línea detallada con el movimiento agregado. |
| `stock.move.line.product_id` | `product.product` | — | **Esencial.** Identifica el producto de la operación. |
| `stock.move.line.lot_id` | `stock.lot` | — | **Esencial, si está informado.** Identifica el lote afectado por la operación. |
| `stock.move.line.location_id` | `stock.location` | `stock.location.outgoing_move_line_ids` | **Esencial.** Identifica la ubicación de origen. |
| `stock.move.line.location_dest_id` | `stock.location` | `stock.location.incoming_move_line_ids` | **Esencial.** Identifica la ubicación de destino. |
| `stock.move.line.picking_id` | `stock.picking` | — | Complementaria. Enlaza la línea con la transferencia o recepción, cuando esté informada. |
| `stock.move.line.product_uom_id` | `uom.uom` | — | Complementaria. Permite interpretar la cantidad registrada en la línea. |
| `stock.move.line.company_id` | `res.company` | — | Complementaria. Permite comprobar la compañía de la operación. |

La relación `stock.location.child_ids` utiliza como inversa `stock.location.location_id`; por tanto, la jerarquía puede recorrerse desde la ubicación padre o desde cada ubicación hija. Para las líneas de movimiento, las relaciones inversas `incoming_move_line_ids` y `outgoing_move_line_ids` permiten recuperar, respectivamente, las operaciones que tienen esa ubicación como destino u origen.

No incluimos `stock.location.child_internal_location_ids`: para este análisis podemos reconstruir la jerarquía mediante `location_id` y `child_ids`, y clasificar las ubicaciones con el campo `usage`. Tampoco incluimos relaciones de reglas de ubicación, estrategias de retirada, categorías de almacenamiento o cuentas de valoración, porque no son necesarias para determinar el stock utilizable en este nivel. Las relaciones de propietario y paquete de `stock.quant` quedan condicionadas a que esos datos afecten a la interpretación de las existencias.

La consulta principal seguirá este recorrido: variante de salmón `product.product` → `stock.quant` → ubicación `stock.location` y lote `stock.lot`. Para explicar cómo se han generado o desplazado esas existencias, podremos recorrer además `stock.move` → `stock.move.line` → lote y ubicaciones. En esta última parte utilizaremos las relaciones confirmadas `stock.move.move_line_ids` y `stock.move.line.move_id`.

**Cómo utilizaremos esta información**

La investigación seguirá estos pasos:

1. Recuperar la variante concreta de salmón identificada en el apartado 2 y utilizar su ID interno para consultar `stock.quant`.
2. Recuperar los quants de esa variante, incluyendo ubicación, lote, cantidad física, cantidad reservada y cantidad disponible.
3. Consultar las ubicaciones relacionadas y clasificar cada una mediante `usage`. Separar las existencias situadas en ubicaciones internas de las que se encuentren en ubicaciones externas o virtuales.
4. Recuperar los lotes asociados a los quants y comprobar que pertenecen a la variante de salmón. Consultar sus fechas de caducidad, uso, retirada y aviso.
5. Contrastar las fechas de los lotes con la fecha de referencia de la investigación y con las reglas de caducidad configuradas para el producto. No consideraremos utilizable una cantidad si las reglas aplicables indican que debe retirarse o que ya ha caducado.
6. Consultar las líneas de movimiento relevantes para reconstruir, cuando sea necesario, qué operaciones han incorporado o retirado cantidades de cada lote y entre qué ubicaciones.
7. Calcular el stock utilizable sin duplicar cantidades: partir de los quants de ubicaciones internas, descontar las reservas y excluir las cantidades que no sean utilizables por su ubicación o por las fechas y reglas aplicables.
8. Comparar el resultado con las necesidades operativas previstas para determinar si el stock existente permite absorber el retraso de un día en la entrega.

Los indicadores agregados de `product.product` (`qty_available`, `free_qty` y `virtual_available`) pueden servir como contraste, pero no sustituyen este análisis por ubicación y lote. En particular, la disponibilidad virtual puede incorporar entradas previstas; no debemos confundirla con el stock físico que ya se encuentra en el almacén.

El trigger del escenario no elimina existencias ni modifica los quants. El análisis debe reflejar el inventario real después de introducir el retraso en la planificación del suministro. La conclusión esperada para este nivel es que, aunque la entrega se retrasa un día, las existencias utilizables siguen cubriendo las necesidades operativas previstas.

**Qué queda pendiente**

| Elemento | Conclusión |
|---|---|
| Variante de salmón | Reutilizar el ID interno confirmado en el apartado 2 y comprobar que es el producto de los quants y lotes recuperados. |
| Existencias físicas | Recuperar los quants de la variante y consultar `quantity` por ubicación y lote. |
| Reservas | Recuperar `reserved_quantity` y contrastarla con `available_quantity`. |
| Disponibilidad | Verificar el cálculo de disponibilidad por quant y evitar sumar cantidades de ubicaciones que no formen parte del stock operativo. |
| Ubicaciones | Recuperar `usage`, `complete_name` y almacén para clasificar correctamente las existencias. |
| Lotes | Recuperar los lotes asociados y comprobar su relación con la variante de salmón. |
| Caducidad y retirada | Consultar `expiration_date`, `use_date`, `removal_date` y `alert_date`; confirmar qué reglas se aplican al producto. |
| Trazabilidad | Recuperar las líneas de movimiento relevantes y contrastar sus lotes, cantidades, estados y ubicaciones con los movimientos del apartado 4. |
| Unidad de medida | Comprobar que las cantidades de quants y movimientos se expresan en unidades compatibles antes de agregarlas o compararlas. |
| Cobertura operativa | Calcular el stock utilizable y compararlo con las necesidades previstas durante el retraso de un día. |
| Registro real | Consultar los modelos mediante JSON-2 y validar los valores y relaciones con los registros reales de Odoo 19. |

En este nivel no necesitamos analizar reglas de reabastecimiento, rutas logísticas ni alternativas de suministro. El objetivo se limita a demostrar, con datos de inventario y trazabilidad por lotes, que el retraso comunicado no deja al proceso sin salmón utilizable.

## Trigger y condiciones de entrada

- El escenario base debe partir de stock suficiente de todos los ingredientes, equivalente a dos días de consumo de referencia.
- Se utilizará un único trigger reutilizable para introducir el retraso comunicado por Atlántico Fresh Foods, S.L. en la entrega de TFG-PO-001. En este nivel se ejecutará con el parámetro de duración establecido en un día.
- El mismo trigger podrá recibir una duración diferente en otros experimentos. La duración y las fechas de la ejecución se definirán como parámetros, sin crear un trigger distinto para cada nivel.
- Se registrarán la fecha inicialmente prevista, la nueva fecha comunicada, la recepción asociada y el efecto sobre la disponibilidad prevista.
- El retraso afecta a la disponibilidad de suministro prevista, pero no implica eliminar físicamente existencias del almacén.
- La condición específica de este nivel es: tras aplicar el trigger, el stock utilizable de salmón sigue siendo suficiente para cubrir las necesidades operativas previstas.
- La configuración del trigger y la evidencia de la comunicación del proveedor quedarán registradas en el manifiesto de la ejecución.
- El proveedor alternativo TFG-PROV-002 y el documento TFG-PO-002 solo se incorporan en el nivel 5.

## Documentos relacionados

- [[Caso de Uso a Implementar]]
- [[Escenarios de evaluación - cinco niveles de complejidad]]
- [[Inventario del esquema de Odoo]]
- [[MCP como capa semántica y controlada]]
