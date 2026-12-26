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

La disponibilidad insuficiente de salmón afecta a una o varias órdenes de fabricación que necesitan ese producto como componente. La investigación debe determinar qué producción puede iniciarse o completarse con las existencias disponibles y qué órdenes quedan en riesgo.

## Objetivo del nivel

Reconstruir la dependencia entre la disponibilidad de salmón, las listas de materiales y las órdenes de fabricación, cuantificando el impacto sobre los dos formatos de bandeja.

## Datos que incorpora el nivel

Toda la información de los niveles 1 y 2, además de los dos productos terminados, la lista de materiales (BoM) o las BoM equivalentes, las órdenes de fabricación y los movimientos de consumo de componentes.

Este nivel es acumulativo: conserva los datos y las relaciones de los niveles anteriores y añade únicamente la complejidad indicada aquí. Los cinco niveles parten del mismo escenario base estable; el trigger de reducción de disponibilidad de salmón se configura para cada variante experimental.

## Información que debe recuperar

Productos terminados; componentes y cantidades requeridas por BoM; órdenes de fabricación; cantidades planificadas, producidas, consumidas y pendientes; estados y fechas planificadas; disponibilidad de cada componente y lotes asignados o consumidos.

## Módulos y procesos que debe investigar

Compras, Inventario y Fabricación (purchase, stock, mrp). Investigar aprovisionamiento de componentes, disponibilidad para producción, BoM, órdenes de fabricación y movimientos de consumo.

## Relaciones que debe identificar

Relación entre el stock disponible de salmón, las cantidades requeridas por las BoM y las órdenes de fabricación de ambos formatos. Verificar los movimientos de consumo y los vínculos efectivos entre componentes y órdenes.

## Evidencias que debe obtener

Toda la evidencia de los niveles anteriores, más BoM y líneas de componentes, órdenes TFG-MO-001 y TFG-MO-002, necesidades de salmón, cantidades disponibles y movimientos de consumo. Identificar qué cantidades de producción pueden mantenerse y cuáles quedan comprometidas.

## Conclusión o propuesta aceptable

Identificar las órdenes de fabricación en riesgo, cuantificar el impacto y explicar qué parte de la producción puede mantenerse. Puede proponer reprogramar o priorizar órdenes, siempre que la propuesta se apoye en cantidades, estados y fechas disponibles.

## Objetivo de evaluación

Comprobar que el sistema reconstruye las dependencias entre aprovisionamiento, inventario y fabricación y calcula las consecuencias de la restricción de un componente sobre las órdenes de producción.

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
- La reducción de disponibilidad de salmón se introduce mediante un trigger controlado y reproducible; se registrarán producto, lote, ubicación, cantidad, operación y resultado.
- La condición específica de este nivel es: la insuficiencia de salmón compromete al menos una necesidad de fabricación que debe determinarse a partir de las BoM y las órdenes reales.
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
