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
| 5 | **Existencias y lotes de salmón.** | Cantidad física, reservada y utilizable por ubicación; lotes, cantidades y fechas de caducidad. Modelos candidatos: `stock.quant` y `stock.lot`; comprobar los campos y reglas de disponibilidad. | Inventario: consulta de existencias, trazabilidad por lotes y cálculo de disponibilidad utilizable. | Producto con quants, ubicaciones y lotes; movimientos que expliquen entradas y salidas relevantes. | Cantidades por ubicación y lote, reservas, caducidades y cálculo reproducible del stock utilizable. | Concluir que, pese al retraso, el stock utilizable sigue siendo suficiente para las necesidades operativas previstas. No presentar como real una ruptura de stock que no se ha producido. | Estado real de existencias tras el trigger: cantidades físicas, reservadas y utilizables, ubicaciones, lotes y fechas de caducidad. | Comprobar que el sistema distingue entre retraso de suministro, stock físico y disponibilidad efectiva. | No escribir directamente en `stock.quant`; la generación y modificación de existencias debe seguir los flujos estándar de Odoo. |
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
