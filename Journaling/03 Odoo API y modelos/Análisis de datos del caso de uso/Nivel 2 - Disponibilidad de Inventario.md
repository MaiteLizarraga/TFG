---
type: analisis-caso-uso
area: odoo
project: TFG Odoo Agentic AI
status: pending
tags:
  - datos/caso-de-uso
  - evaluacion/escenarios
---

# Nivel 2 — Disponibilidad de Inventario

## Situación del escenario

La reducción de disponibilidad de salmón hace que las existencias utilizables sean insuficientes para cubrir las necesidades previstas. La investigación debe distinguir entre stock físico, cantidades reservadas, movimientos pendientes y disponibilidad efectiva, teniendo en cuenta ubicaciones, lotes y caducidades.

## Objetivo del nivel

Determinar la disponibilidad efectiva de salmón y cuantificar el déficit o riesgo de ruptura, considerando las reservas, los movimientos pendientes, las ubicaciones y la trazabilidad por lotes.

## Datos que incorpora el nivel

Toda la información del nivel 1, ampliada con movimientos pendientes, reservas, ubicaciones y fechas de caducidad de los cinco ingredientes.

Este nivel es acumulativo: conserva los datos y las relaciones de los niveles anteriores y añade únicamente la complejidad indicada aquí. Los cinco niveles parten del mismo escenario base estable; el trigger de reducción de disponibilidad de salmón se configura para cada variante experimental.

## Información que debe recuperar

Existencias por producto, ubicación y lote; cantidades reservadas; entradas y salidas pendientes; stock previsto; fechas de caducidad; necesidades previstas de salmón; cantidades físicas y realmente utilizables; diferencia entre disponibilidad y necesidad.

## Módulos y procesos que debe investigar

Compras e Inventario (purchase, stock). Investigar recepciones, ubicaciones internas, reservas, movimientos de entrada y salida, lotes, caducidades y disponibilidad para los procesos posteriores.

## Relaciones que debe identificar

Relación entre el trigger y los lotes/ubicaciones afectados; relación entre stock físico, cantidades reservadas, movimientos pendientes y disponibilidad efectiva; correspondencia entre necesidades previstas y existencias utilizables.

## Evidencias que debe obtener

Toda la evidencia del nivel 1, más cantidades por ubicación y lote, reservas, movimientos pendientes, fechas de caducidad y cálculo del déficit de salmón. Debe quedar claro qué cantidades se consideran utilizables y por qué.

## Conclusión o propuesta aceptable

Determinar si existe una ruptura de stock real o potencial y cuantificar el déficit, explicando las diferencias entre stock físico y disponible. Puede señalar medidas de gestión de inventario, pero no considerar confirmada una alternativa de suministro que no está incluida en este nivel.

## Objetivo de evaluación

Comprobar que el sistema distingue entre existencias físicas y disponibilidad efectiva, interpreta las restricciones de lotes y caducidades y reconstruye correctamente el déficit de inventario.

## Datos y referencias del escenario

- Se mantienen TFG-PROV-001, TFG-MP-001 y TFG-PO-001 del nivel 1.
- Existencias iniciales de referencia para dos días: 6.000 kg de salmón, 5.000 kg de arroz, 40.000 unidades de nori, 4.000 kg de aguacate y 2.000 kg de queso crema.
- Necesidad diaria de salmón: 3.000 kg.
- Lotes de los cinco ingredientes, ubicaciones, cantidades y fechas de caducidad.
- Reservas y movimientos de inventario pendientes que existan realmente en Odoo.
- El trigger debe dejar una disponibilidad utilizable de salmón insuficiente para cubrir la necesidad prevista. Su cantidad exacta se definirá y registrará en la configuración experimental.

## Análisis del esquema de Odoo

Modelos candidatos que deben contrastarse con el inventario del esquema y con fields_get en Odoo 19:

Se mantienen los modelos del nivel 1 y se amplía el análisis de stock.quant, stock.move, stock.picking y stock.lot, incluyendo las ubicaciones, reservas, fechas de caducidad y cantidades previstas/disponibles que estén expuestas por la instancia.

La lista es orientativa y no confirma por sí sola que todos los campos o relaciones estén disponibles o configurados en la instancia. Se documentarán los nombres reales de campos, tipos, relaciones y restricciones tras consultar el libro odoo_schema_inventory.xlsx y la API de Odoo. No se presupondrán relaciones automáticas entre ventas, fabricación y entregas.

## Trigger y condiciones de entrada

- El escenario base debe partir de stock suficiente de todos los ingredientes, equivalente a dos días de consumo de referencia.
- La reducción de disponibilidad de salmón se introduce mediante un trigger controlado y reproducible; se registrarán producto, lote, ubicación, cantidad, operación y resultado.
- La condición específica de este nivel es: tras el trigger, el stock utilizable de salmón resulta insuficiente para cubrir las necesidades previstas.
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
