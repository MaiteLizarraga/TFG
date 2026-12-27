---
type: analisis-caso-uso
area: odoo
project: TFG Odoo Agentic AI
status: pending
tags:
  - datos/caso-de-uso
  - evaluacion/escenarios
---

# Nivel 5 — Alternativas de suministro

## Situación del escenario

### Nivel 5. Incidencia transversal con alternativas y dependencias múltiples

**Situación:** el retraso comunicado por Atlántico Fresh Foods, S.L. reduce la disponibilidad prevista de salmón, compromete la cobertura de las necesidades de fabricación y afecta a varios pedidos de clientes. El ERP contiene una alternativa de aprovisionamiento mediante un segundo proveedor, que debe investigarse y compararse con la situación actual. Esta alternativa solo se incorpora en este nivel.

## Objetivo del nivel

Investigar una alternativa de aprovisionamiento ya representada en los datos de Odoo y comparar sus posibles consecuencias sobre inventario, fabricación y compromisos comerciales, sin ejecutar la decisión.

## Datos que incorpora el nivel

Toda la información de los niveles 1 a 4, ampliada con el segundo proveedor y una oferta o propuesta alternativa de suministro de salmón, con cantidad, precio, plazo y condiciones cuando esos datos estén disponibles y validados.

Este nivel es acumulativo: conserva los datos y las relaciones de los niveles anteriores y añade únicamente la complejidad indicada aquí. Los cinco niveles parten del mismo escenario base estable. Se utiliza un único trigger reutilizable para introducir el retraso en cada experimento, ejecutándolo sobre el estado base restaurado. La duración del retraso es un parámetro configurable del mismo trigger y puede variar según la variante experimental.

## Información que debe recuperar

toda la información anterior, además de la oferta o pedido alternativo del segundo proveedor, sus cantidades y condiciones de suministro, y la información necesaria para valorar su efecto sobre la planificación.

## Módulos y procesos que debe investigar

los cuatro módulos, ampliando la investigación a las relaciones entre proveedores, aprovisionamiento, disponibilidad global, fabricación, planificación y compromisos comerciales.

## Relaciones que debe identificar

dependencias entre el proveedor principal y el alternativo, cantidades de salmón disponibles o pendientes, órdenes de fabricación afectadas y pedidos de venta y fechas comprometidas.

## Evidencias que debe obtener

reducción de disponibilidad, déficit de materia prima, órdenes de fabricación y pedidos de venta afectados, y datos documentados de la alternativa de aprovisionamiento.

## Conclusión o propuesta aceptable

presentar y comparar alternativas fundamentadas en los datos de Odoo, explicando sus consecuencias sobre inventario, producción y compromisos comerciales. Debe identificar las condiciones pendientes de confirmar y no asumir que una oferta alternativa equivale a un suministro aprobado o confirmado.

## Objetivo de evaluación

comprobar que el sistema investiga dependencias múltiples, recupera una alternativa ya modelada en el ERP y compara sus posibles consecuencias sin tomar la decisión final.

## Datos y referencias del escenario

- Se mantienen todos los registros de los niveles 1 a 4.
- Proveedor alternativo: TFG-PROV-002 — Nippon Food Supply, S.L.
- Documento alternativo: TFG-PO-002, propuesta de suministro de 3.000 kg de salmón, reservada para este nivel.
- El documento se mantendrá como oferta/propuesta no aprobada ni confirmada, según el tipo documental y el estado que se validen en Odoo.
- Precio, plazo y condiciones solo podrán compararse si se incorporan como datos concretos y verificables en el registro. No se inventarán valores para completar la comparación.
- No se considerarán confirmados el suministro, la recepción ni la disponibilidad de la cantidad propuesta.
- La recomendación se somete a revisión humana; no implica confirmar el pedido ni ejecutar cambios de inventario o planificación.

## Análisis del esquema de Odoo

Modelos candidatos que deben contrastarse con el inventario del esquema y con fields_get en Odoo 19:

Se mantienen todos los modelos anteriores. Se amplía la investigación de compras y proveedores para recuperar y validar el documento alternativo, sus líneas, cantidades, precios, plazos, condiciones y estado real.

La lista es orientativa y no confirma por sí sola que todos los campos o relaciones estén disponibles o configurados en la instancia. Se documentarán los nombres reales de campos, tipos, relaciones y restricciones tras consultar el libro odoo_schema_inventory.xlsx y la API de Odoo. No se presupondrán relaciones automáticas entre ventas, fabricación y entregas.

## Trigger y condiciones de entrada

- El escenario base debe partir de stock suficiente de todos los ingredientes, equivalente a dos días de consumo de referencia.
- Se utilizará el mismo trigger reutilizable para representar el retraso comunicado por Atlántico Fresh Foods, S.L. en la entrega de salmón. La duración será un parámetro de la ejecución y se definirá para alcanzar la condición de entrada de este nivel. Se registrarán la fecha inicialmente prevista, la nueva fecha comunicada, la recepción asociada y el efecto sobre la disponibilidad prevista.
- La condición específica de este nivel es: la insuficiencia afecta a fabricación y compromisos comerciales y, además, existe una alternativa de suministro modelada para compararla.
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
