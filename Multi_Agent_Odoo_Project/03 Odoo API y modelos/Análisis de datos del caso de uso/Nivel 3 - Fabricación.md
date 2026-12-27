---
type: analisis-caso-uso
area: odoo
project: TFG Odoo Agentic AI
status: pending
tags:
  - datos/caso-de-uso
  - evaluacion/escenarios
---

# Nivel 3 — Fabricación

## Situación del escenario

### Nivel 3. Incidencia con impacto en Fabricación

**Situación:** el retraso comunicado por Atlántico Fresh Foods, S.L. reduce la disponibilidad prevista de salmón y compromete una o varias órdenes de fabricación que necesitan ese producto como componente. La investigación debe determinar qué producción puede iniciarse o completarse con las existencias disponibles y qué órdenes quedan en riesgo.

## Objetivo del nivel

Reconstruir la dependencia entre la disponibilidad de salmón, las listas de materiales y las órdenes de fabricación, cuantificando el impacto sobre los dos formatos de bandeja.

## Datos que incorpora el nivel

Toda la información de los niveles 1 y 2, además de los dos productos terminados, la lista de materiales (BoM) o las BoM equivalentes, las órdenes de fabricación y los movimientos de consumo de componentes.

Este nivel es acumulativo: conserva los datos y las relaciones de los niveles anteriores y añade únicamente la complejidad indicada aquí. Los cinco niveles parten del mismo escenario base estable. Se utiliza un único trigger reutilizable para introducir el retraso en cada experimento, ejecutándolo sobre el estado base restaurado. La duración del retraso es un parámetro configurable del mismo trigger y puede variar según la variante experimental.

## Información que debe recuperar

toda la información anterior, además de listas de materiales (BoM), órdenes de fabricación, cantidades de componentes requeridas, cantidades consumidas y pendientes, fechas planificadas y estado de las órdenes.

## Módulos y procesos que debe investigar

Compras, Inventario y Fabricación, incluyendo aprovisionamiento de componentes, disponibilidad para producción y planificación de órdenes de fabricación.

## Relaciones que debe identificar

relación entre el stock disponible de salmón, las cantidades requeridas por las BoM y las órdenes de fabricación de los dos formatos de bandeja.

## Evidencias que debe obtener

órdenes de fabricación afectadas, necesidades de salmón, disponibilidad utilizable, movimientos de consumo y fechas de producción que podrían verse comprometidas.

## Conclusión o propuesta aceptable

identificar qué órdenes de fabricación están en riesgo, cuantificar el impacto y explicar qué parte de la producción puede mantenerse. Puede proponer reprogramar o priorizar órdenes, siempre que la propuesta se apoye en las cantidades y fechas disponibles.

## Objetivo de evaluación

comprobar que el sistema reconstruye las dependencias entre aprovisionamiento, inventario y fabricación.

## Datos y referencias del escenario

- Productos terminados: TFG-PT-001 (5.000 bandejas diarias de 10 piezas) y TFG-PT-002 (5.000 bandejas diarias de 15 piezas).
- BoM lógica: TFG-BOM-001, con salmón (0,30 kg), arroz (0,25 kg), nori (2 unidades), aguacate (0,20 kg) y queso crema (0,10 kg) por bandeja.
- Si Odoo exige una BoM por producto, se crearán dos registros técnicos equivalentes que representen la misma receta lógica.
- Órdenes de fabricación: TFG-MO-001 (5.000 bandejas de 10 piezas) y TFG-MO-002 (5.000 bandejas de 15 piezas).
- Necesidad diaria agregada de salmón: 3.000 kg para 10.000 bandejas. La cantidad realmente fabricable dependerá de la disponibilidad resultante del trigger y de las cantidades de los demás componentes.
- No se presupone una relación automática entre pedidos de venta y órdenes de fabricación; se verificará la configuración de rutas y reglas de Odoo.

## Análisis del esquema de Odoo

Modelos candidatos que deben contrastarse con el inventario del esquema y con fields_get en Odoo 19:

Se mantienen los modelos de niveles anteriores y se incorporan mrp.bom, mrp.bom.line y mrp.production para listas de materiales, componentes y órdenes de fabricación.

La lista es orientativa y no confirma por sí sola que todos los campos o relaciones estén disponibles o configurados en la instancia. Se documentarán los nombres reales de campos, tipos, relaciones y restricciones tras consultar el libro odoo_schema_inventory.xlsx y la API de Odoo. No se presupondrán relaciones automáticas entre ventas, fabricación y entregas.

## Trigger y condiciones de entrada

- El escenario base debe partir de stock suficiente de todos los ingredientes, equivalente a dos días de consumo de referencia.
- Se utilizará el mismo trigger reutilizable para representar el retraso comunicado por Atlántico Fresh Foods, S.L. en la entrega de salmón. La duración será un parámetro de la ejecución y se definirá para alcanzar la condición de entrada de este nivel. Se registrarán la fecha inicialmente prevista, la nueva fecha comunicada, la recepción asociada y el efecto sobre la disponibilidad prevista.
- La condición específica de este nivel es: la insuficiencia de salmón compromete al menos una necesidad de fabricación que debe determinarse a partir de las BoM y las órdenes reales.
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
