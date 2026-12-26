---
type: referencia-tecnica
area: odoo
project: TFG Odoo Agentic AI
status: in-progress
tags:
  - odoo/modelos
  - odoo/api
  - datos/caso-de-uso
  - datos/sinteticos
---

# Inventario del esquema de Odoo

## 1. Objetivo

Se ha realizado un inventario del esquema de la instalación de Odoo 19 Community para identificar los modelos, campos, relaciones y estructuras SQL relevantes para el TFG.

El objetivo es disponer de una referencia técnica para diseñar y generar los datos sintéticos del escenario de evaluación, así como para conocer las relaciones entre los modelos funcionales de Compras, Inventario, Fabricación y Ventas.

El inventario permite contrastar los metadatos del ORM con la estructura física de PostgreSQL. No modifica los datos de negocio ni cambia el mecanismo de acceso previsto para los agentes.

## 2. Fuentes de información

Se han utilizado dos fuentes complementarias:

### 2.1. Metadatos del ORM de Odoo

La API JSON-2 ha permitido consultar los modelos y campos registrados en Odoo mediante los modelos técnicos:

- \`ir.model\`
- \`ir.model.fields\`
- \`ir.module.module\`
- \`ir.module.module.dependency\`

Se han obtenido los modelos registrados, sus campos, tipos, etiquetas, propiedades, relaciones y módulos que participan en sus definiciones.

Los datos se han exportado a JSON para analizarlos posteriormente con Python.

### 2.2. Esquema físico de PostgreSQL

Desde DBeaver se han realizado consultas de solo lectura sobre el catálogo de PostgreSQL para inspeccionar:

- Inventario de tablas.
- Columnas y tipos de datos.
- Claves primarias (PK).
- Claves foráneas (FK).
- Restricciones CHECK, UNIQUE y EXCLUSION.
- Índices únicos.

Se han inspeccionado específicamente 27 tablas principales relacionadas con los modelos funcionales del TFG.

La inspección de PostgreSQL se utiliza exclusivamente como análisis técnico del esquema. Los agentes no accederán directamente a la base de datos: utilizarán la API de Odoo y el ORM.

## 3. Alcance funcional

Se han tomado como punto de partida 16 módulos funcionales:

- \`product\`, \`uom\`
- \`purchase\`, \`purchase_stock\`, \`purchase_mrp\`
- \`stock\`, \`stock_account\`
- \`mrp\`, \`mrp_account\`
- \`sale\`, \`sale_management\`, \`sale_stock\`, \`sale_mrp\`
- \`product_expiry\`, \`mrp_product_expiry\`
- \`sale_stock_product_expiry\`

El cierre transitivo de dependencias comprende 37 módulos: los 16 funcionales y 21 dependencias técnicas adicionales.

La instalación tiene 77 módulos instalados en total.

Se han definido 34 modelos principales para el alcance del TFG. A partir de ellos se han incorporado los modelos relacionados directamente, sin realizar una expansión recursiva de todas las relaciones.

## 4. Resultados del inventario del ORM

Los datos extraídos de Odoo contienen:

| Elemento | Registros |
|---|---:|
| Modelos registrados | 469 |
| Campos registrados | 9.205 |
| Módulos instalados | 77 |
| Dependencias de módulos | 1.482 |

Tras aplicar el alcance funcional:

| Elemento | Resultado |
|---|---:|
| Modelos principales | 34 |
| Modelos relacionados directamente | 83 |
| Modelos seleccionados | 117 |
| Campos de los modelos principales | 2.456 |
| Campos de los modelos seleccionados | 4.539 |
| Campos relacionales seleccionados | 1.572 |

Los 1.572 campos relacionales corresponden a campos \`many2one\`, \`one2many\` y \`many2many\` de los modelos seleccionados.

La selección de modelos relacionados es deliberadamente directa. No se pretende incluir de forma indiscriminada todo el grafo de modelos de Odoo.

## 5. Resultados de la inspección SQL

Se han inspeccionado 27 tablas principales:

- Compras: \`purchase_order\`, \`purchase_order_line\`.
- Ventas: \`sale_order\`, \`sale_order_line\`.
- Productos: \`product_template\`, \`product_product\`, \`product_category\`, \`product_supplierinfo\`.
- Unidades de medida: \`uom_uom\`.
- Inventario: \`stock_warehouse\`, \`stock_location\`, \`stock_picking_type\`, \`stock_picking\`, \`stock_move\`, \`stock_move_line\`, \`stock_quant\`, \`stock_lot\`, \`stock_route\`, \`stock_rule\`, \`stock_warehouse_orderpoint\`, \`stock_scrap\`.
- Fabricación: \`mrp_bom\`, \`mrp_bom_line\`, \`mrp_production\`, \`mrp_workcenter\`, \`mrp_workorder\`.

La inspección ha permitido identificar las columnas físicas, las claves primarias, las claves foráneas y las restricciones e índices asociados a estas tablas.

Todas las tablas principales inspeccionadas disponen de una clave primaria simple basada en la columna \`id\`.

Las relaciones físicas de PostgreSQL complementan la información del ORM, pero no sustituyen la interpretación de las relaciones y comportamientos de negocio definidos por Odoo.

## 6. Libro Excel de referencia

Se ha generado el libro:

\`odoo_schema_inventory.xlsx\`

Contiene ocho hojas:

| Hoja | Contenido | Registros |
|---|---|---:|
| \`01_Modelos\` | Modelos seleccionados y clasificación | 117 |
| \`02_Campos\` | Diccionario de campos del ORM | 4.539 |
| \`03_Relaciones\` | Campos relacionales | 1.572 |
| \`04_Tablas_SQL\` | Inventario de tablas y columnas inspeccionadas | 1.375 |
| \`05_Claves_Foraneas\` | Claves foráneas | 291 |
| \`06_Restricciones\` | Restricciones e índices únicos | 51 |
| \`07_Modulos\` | Módulos instalados y clasificación | 77 |
| \`08_Modelos_TFG\` | Modelos principales del TFG | 34 |

Los recuentos corresponden a los registros de las hojas del libro, sin incluir las cabeceras.

La hoja \`04_Tablas_SQL\` contiene el inventario general de tablas y el detalle de columnas de las tablas seleccionadas. La clasificación de restricciones e índices queda pendiente de una auditoría final para comprobar que no se contabilizan dos veces las restricciones UNIQUE y sus índices de respaldo.

## 7. Scripts desarrollados

Se han creado tres scripts Python en \`scripts/odoo_schema_inventory/\`:

### \`analyze_scope.py\`

Analiza los metadatos extraídos de Odoo y permite explorar el alcance de modelos, campos y módulos.

### \`reduce_scope.py\`

Aplica la selección de módulos funcionales, calcula sus dependencias y obtiene los modelos principales y sus relaciones directas.

No genera archivos: presenta el resumen del alcance por consola.

### \`generate_workbook.py\`

Combina los metadatos JSON y las exportaciones SQL CSV para generar el libro Excel con las ocho hojas descritas.

Utiliza \`openpyxl\`.

## 8. Organización de los datos generados

Los datos de trabajo se conservan fuera del repositorio:

\`~/odoo-tfg/data/odoo_schema_inventory/\`

Estructura:

- \`raw/\`: metadatos originales extraídos de Odoo en JSON.
- \`sql_exports/\`: exportaciones CSV realizadas desde DBeaver.
- \`odoo_schema_inventory.xlsx\`: libro Excel consolidado.

Los scripts de análisis y generación sí forman parte del repositorio. Los datos extraídos y el Excel no se versionan para evitar incorporar exportaciones voluminosas y copias de información del entorno.

## 9. Implicaciones para el TFG

El inventario proporciona una base para:

- Identificar los campos reales disponibles en Odoo 19.
- Diseñar las entidades sintéticas y sus relaciones.
- Preparar las operaciones de creación y consulta mediante JSON-2.
- Comprobar las relaciones entre Compras, Inventario, Fabricación y Ventas.
- Identificar los campos de trazabilidad por lotes y caducidad.
- Evitar asumir nombres de campos o relaciones que no estén presentes en la instalación.
- Validar los datos creados mediante el ORM y contrastarlos con la estructura SQL.

La generación de datos de negocio seguirá realizándose mediante la API JSON-2 y los flujos estándar de Odoo. No se utilizarán escrituras directas en PostgreSQL.

## 10. Estado y tareas pendientes

El inventario y el libro Excel se han generado correctamente y se ha comprobado que el archivo puede abrirse mediante \`openpyxl\`.

Queda pendiente:

1. Ejecutar la auditoría de los CSV y del libro para confirmar los recuentos y la clasificación de restricciones e índices.
2. Revisar el contenido del Excel con LibreOffice Calc.
3. Utilizar el diccionario de modelos y campos para preparar la generación de los datos sintéticos.
4. Contrastar las relaciones del escenario con los modelos y campos reales de Odoo.

## 11. Análisis del esquema según los niveles del caso de uso

El inventario general recoge un conjunto amplio de modelos de Compras, Inventario, Fabricación y Ventas. Para diseñar los datos del escenario y concretar qué parte del esquema se necesita, el análisis se realizará de forma incremental, siguiendo los cinco niveles de complejidad definidos para el caso de uso.

El objetivo no es analizar los 117 modelos seleccionados con el mismo nivel de detalle, sino identificar, para cada nivel, los datos de negocio necesarios, los modelos que los representan, los campos que deben consultarse y las relaciones que permiten reconstruir el flujo. La selección definitiva deberá contrastarse con el libro Excel y con el comportamiento real de Odoo 19.

### 11.1. Escenario de referencia

El caso de uso se sitúa en una empresa que fabrica y distribuye bandejas de sushi. Se produce una incidencia en el suministro de salmón: el proveedor principal, Atlántico Fresh Foods, S.L., comunica un retraso en la entrega de un pedido de compra confirmado. En el nivel 1, el retraso es de un día. Los niveles posteriores utilizarán el mismo trigger reutilizable, cuya duración se parametrizará en cada variante experimental.

El escenario global contempla:

- Una demanda de referencia de 10.000 bandejas al día.
- Dos proveedores y cinco clientes.
- Dos productos terminados y cinco materias primas.
- Listas de materiales (BoM) para relacionar los productos terminados con sus componentes.
- Existencias, movimientos, pedidos de compra, operaciones de fabricación y pedidos de venta, según el nivel analizado.
- Trazabilidad por lotes y fechas de caducidad cuando sea necesaria para el análisis.

La composición de referencia de una bandeja es:

| Materia prima | Cantidad por bandeja |
|---|---:|
| Salmón | 0,30 kg |
| Arroz | 0,25 kg |
| Alga nori | 2 unidades |
| Aguacate | 0,20 kg |
| Queso crema | 0,10 kg |

Estos datos describen el escenario global. No todos deben intervenir necesariamente en los niveles iniciales.

### 11.2. Niveles de complejidad

| Nivel | Ámbito funcional | Análisis que se incorpora |
|---|---|---|
| 1 | Compras e Inventario | Proveedor, pedido de compra, salmón y recepción pendiente. Detección de un retraso de un día en la entrega y delimitación del suministro afectado. |
| 2 | Inventario y disponibilidad | Existencias, movimientos y necesidades de material. Evaluación del déficit o de la cobertura disponible. |
| 3 | Fabricación | Productos terminados, listas de materiales y órdenes de fabricación. Análisis de la repercusión sobre la producción. |
| 4 | Ventas y compromisos | Pedidos de venta, clientes y fechas comprometidas. Análisis de los pedidos que podrían verse afectados. |
| 5 | Alternativas de suministro | Evaluación de un proveedor alternativo y de las opciones de aprovisionamiento para mitigar la incidencia. |

Cada nivel amplía el contexto disponible para investigar la misma incidencia. La definición detallada de entidades, registros y relaciones se documentará en su correspondiente nota de nivel.

### 11.3. Primer análisis: nivel 1 — Compras e Inventario

El primer nivel se limita a detectar y caracterizar una incidencia de suministro. Se parte de un pedido de compra confirmado de salmón cuya entrega está pendiente y cuyo proveedor principal, Atlántico Fresh Foods, S.L., comunica un retraso de un día respecto a la fecha prevista. Pese al retraso, las existencias utilizables de salmón siguen siendo suficientes para cubrir las necesidades operativas previstas; por tanto, todavía no se espera impacto sobre fabricación ni ventas.

La investigación debe permitir responder, como mínimo, a estas preguntas:

- ¿Qué proveedor está asociado al pedido?
- ¿Qué pedido de compra y qué línea contienen el salmón afectado?
- ¿Qué cantidad se ha pedido y qué cantidad está pendiente de recibir?
- ¿Cuál es la fecha prevista de entrega registrada en Odoo?
- ¿Existe una recepción asociada al pedido? ¿En qué estado se encuentra?
- ¿Qué información permite identificar el suministro afectado y delimitar la incidencia?

En este nivel todavía no se evalúa el impacto sobre órdenes de fabricación ni sobre compromisos con clientes. Esos elementos se incorporan progresivamente en los niveles posteriores.

#### Modelos candidatos que deben comprobarse

| Modelo | Función en el análisis | Comprobaciones pendientes |
|---|---|---|
| \`res.partner\` | Identificar al proveedor. | Confirmar el campo de proveedor utilizado y la relación desde el pedido. |
| \`product.product\` | Identificar la variante de producto correspondiente al salmón. | Comprobar cómo se representa el producto en la línea de compra y su relación con la plantilla. |
| \`product.template\` | Consultar información general del producto. | Determinar qué atributos son necesarios y cuáles están en la variante. |
| \`purchase.order\` | Identificar el pedido de compra y su estado. | Confirmar proveedor, estado y fechas relevantes. |
| \`purchase.order.line\` | Consultar producto, cantidad y planificación de la línea. | Confirmar cantidades pedidas/recibidas y fecha prevista aplicable. |
| \`stock.picking\` | Identificar la recepción vinculada al pedido. | Confirmar la relación con el pedido y los estados de recepción. |
| \`stock.move\` | Seguir el movimiento de entrada asociado al producto. | Confirmar la relación con la línea de compra y las cantidades pendientes. |

Esta lista es una hipótesis inicial basada en los modelos funcionales de Odoo. No constituye todavía una selección validada de modelos ni de campos. La hoja \`08_Modelos_TFG\` permitirá comprobar qué modelos están incluidos en el alcance y las hojas \`01_Modelos\`, \`02_Campos\` y \`03_Relaciones\` permitirán verificar sus definiciones.

#### Recorrido funcional que se debe reconstruir

\`Proveedor → Pedido de compra → Línea de compra → Recepción de almacén → Movimiento de entrada\`

Este recorrido es una guía de análisis, no una afirmación de que todas las relaciones sean directas. Deben comprobarse las relaciones del ORM y los vínculos que Odoo genera en el flujo estándar de compras y recepciones.

El retraso comunicado por el proveedor puede ser información externa que todavía no esté registrada en Odoo. En ese caso, debe distinguirse entre la fecha prevista que consta en el pedido y la nueva fecha comunicada como dato de la incidencia. No se debe asumir que Odoo contiene automáticamente esa nueva fecha.

#### Criterio de alcance

Para el nivel 1 se analizarán únicamente los modelos y campos necesarios para identificar el proveedor, el pedido, la línea de salmón y su recepción pendiente. No se incorporarán todavía modelos de fabricación o ventas por el mero hecho de que formen parte del escenario global.

### 11.4. Método de análisis del libro Excel

El análisis de cada nivel seguirá este orden:

1. **\`08_Modelos_TFG\`**: localizar los modelos principales previstos para el alcance del TFG.
2. **\`01_Modelos\`**: comprobar la existencia, descripción y clasificación de los modelos candidatos.
3. **\`02_Campos\`**: identificar los campos necesarios, sus tipos, etiquetas y propiedades.
4. **\`03_Relaciones\`**: reconstruir las relaciones entre los modelos y determinar cómo se conectan los registros.
5. **\`07_Modulos\`**: comprobar los módulos que aportan los modelos y campos utilizados.
6. **\`05_Claves_Foraneas\` y \`06_Restricciones\`**: contrastar las relaciones y restricciones físicas relevantes.
7. **\`04_Tablas_SQL\`**: consultar la estructura física cuando sea necesario aclarar tipos, columnas o correspondencias con PostgreSQL.

La revisión debe partir de las necesidades funcionales y no de la estructura SQL. Las claves foráneas y las tablas físicas sirven como contraste, pero la interpretación principal debe apoyarse en el ORM y en los flujos de negocio de Odoo.

#### Matriz de trazabilidad

Para cada nivel se elaborará una matriz que relacione la necesidad funcional con su representación técnica:

| Dato o necesidad | Modelo Odoo | Campo | Relación con otros modelos | Uso en el análisis |
|---|---|---|---|---|
| Pendiente de completar | Pendiente | Pendiente | Pendiente | Pendiente |

La matriz permitirá distinguir entre datos necesarios para investigar la incidencia, datos contextuales y datos que no se necesitan en ese nivel.

### 11.5. Criterios y cautelas

- No se deben dar por válidos nombres de campos o relaciones hasta comprobarlos en el inventario de Odoo 19.
- Los nombres de modelos candidatos no implican que todos sean necesarios para el nivel.
- No se debe asumir que una fecha comunicada por un proveedor se actualiza automáticamente en el pedido de compra.
- No se debe inferir una relación entre ventas y fabricación sin comprobar las rutas, reglas y flujos configurados en la instalación.
- La preparación de los datos debe respetar los flujos estándar de Odoo y no modificar datos de demostración.
- Las consultas y operaciones de negocio se realizarán mediante la API JSON-2 y el ORM. La inspección SQL seguirá siendo una actividad de análisis de solo lectura.
- Las notas de cada nivel recogerán las decisiones, modelos, campos, relaciones y datos de prueba que se vayan validando.

## Enlaces

- [[Estrategia de datos de prueba]]
- [[ORM de Odoo y PostgreSQL]]
- [[API JSON-2 de Odoo]]
- [[Dependencias de módulos Odoo y datos de negocio]]
- [[Nivel 1 - Compras e Inventario]]
- [[Nivel 2 - Disponibilidad de Inventario]]
- [[Nivel 3 - Fabricación]]
- [[Nivel 4 - Ventas y compromisos]]
- [[Nivel 5 - Alternativas de suministro]]
