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
