---
type: concepto
area: proyecto
status: active
project: TFG Odoo Agentic AI
tags:
  - arquitectura/multiagente
  - odoo/modulos
  - supply-chain/incidencias
---

# ==🔴Contexto, alcance y ERP del TFG[^1]==

## ==🔴1. Contexto y objetivo del== proyecto

El proyecto consiste en desarrollar una prueba de concepto (POC) de **IA agéntica para la investigación y gestión de incidencias transversales de Supply Chain**, utilizando un ERP real como sistema de información empresarial.

El sistema complementará al ERP: no lo sustituirá ni asumirá su lógica de negocio. Su función será investigar incidencias que afectan a distintas áreas funcionales, consultar y relacionar información de los procesos implicados, reunir evidencias y generar un análisis con propuestas fundamentadas para su revisión humana.

La POC se centra en comprobar cómo una arquitectura multiagente puede ayudar a investigar este tipo de incidencias, coordinando agentes especializados y utilizando información existente en el ERP. No pretende automatizar de forma autónoma la resolución de incidencias ni ejecutar decisiones operativas.

## 2. ERP seleccionado: Odoo 19 Community

Se ha seleccionado **Odoo 19 Community** como ERP de referencia. La POC se desarrolla sobre esta plataforma y no se plantea como una solución independiente del ERP ni como una arquitectura ERP-agnóstica en su alcance inicial.

Odoo mantiene los datos y ejecuta su lógica de negocio. La capa agéntica se integra con el ERP mediante su API externa JSON-2 y el ORM, respetando los permisos y las reglas de acceso de Odoo. No se contempla el acceso directo de los agentes a PostgreSQL.

### Módulos funcionales incluidos

| Área funcional | Módulo técnico |
|---|---|
| Ventas | `sale_management` |
| Compras | `purchase` |
| Inventario | `stock` |
| Fabricación | `mrp` |

Odoo puede instalar dependencias técnicas de estos módulos. Estas dependencias no se consideran áreas funcionales adicionales del proyecto.

### Entorno de referencia

- **Versión:** Odoo 19 Community.
- **Base de datos de trabajo:** `Odoo-tfg`.
- **Acceso web local:** `http://localhost:8069`.
- **API utilizada:** JSON-2.
- **Entorno de ejecución:** despliegue local mediante Docker Compose.

La configuración del entorno, la instalación de módulos y las pruebas de acceso a la API se documentan en los apartados técnicos específicos del vault.

## 3. Escenario de la prueba de concepto

La POC utiliza un escenario sintético de una empresa fabricante y distribuidora de sushi. La incidencia de referencia es una interrupción o reducción del suministro de salmón por parte de un proveedor, que puede afectar a la disponibilidad de materia prima, a las órdenes de fabricación y, finalmente, a los compromisos de entrega con los clientes.

El escenario contempla dos proveedores y cinco clientes, y una producción de referencia de 10.000 bandejas diarias. Se utilizan cinco ingredientes en la receta y se introducen progresivamente relaciones y dependencias entre Compras, Inventario, Fabricación y Ventas.

La misma tipología de incidencia se desarrolla en cinco niveles de complejidad creciente. La progresión incorpora más información y dependencias entre procesos, desde una incidencia localizada en Compras e Inventario hasta la investigación de alternativas de aprovisionamiento y sus consecuencias sobre producción y clientes.

Los datos de negocio son sintéticos y se preparan en Odoo para que los escenarios sean reproducibles y sus evidencias puedan contrastarse. La especificación detallada de los datos, las condiciones de cada nivel y los experimentos se mantiene en los documentos de evaluación y de datos de prueba.

## 4. Alcance funcional

El sistema se centra en investigar incidencias de cadena de suministro que requieren relacionar información de Compras, Inventario, Fabricación y Ventas.

A alto nivel, la solución deberá:

- Recibir el evento que inicia la investigación.
- Coordinar agentes especializados en las distintas áreas funcionales.
- Consultar información del ERP mediante herramientas controladas.
- Identificar relaciones entre registros y procesos afectados.
- Reunir evidencias, hipótesis e información pendiente.
- Consolidar los resultados en un análisis de la incidencia (IncidentAnalysis).
- Generar propuestas fundamentadas y presentarlas para su revisión humana.

La arquitectura contempla cuatro agentes especializados: PurchaseAgent, InventoryAgent, ManufacturingAgent y SalesAgent. Un orquestador coordina sus investigaciones y consolida los resultados. Los agentes no se comunican directamente entre sí.

Después de generar IncidentAnalysis, se contemplan dos evaluadores externos e independientes:

- **LLM-as-a-Judge**, para valorar la calidad semántica del análisis y de sus propuestas.
- **Optimizador matemático**, para contrastar la viabilidad y las consecuencias operativas de las propuestas que puedan formalizarse mediante un modelo de optimización.

Los resultados de ambos evaluadores se presentan por separado de las recomendaciones originales del orquestador. La interfaz Streamlit permite consultar estas perspectivas y revisar las evidencias antes de tomar una decisión.

## 5. Supervisión humana y límites de autonomía

La supervisión humana es un principio del alcance inicial. El sistema investiga y propone, pero no ejecuta decisiones con impacto operativo.

En particular:

- Los agentes dispondrán de herramientas de consulta y no ejecutarán modificaciones en Odoo.
- El sistema no creará ni modificará pedidos, movimientos de inventario u órdenes de fabricación.
- Las estimaciones probabilísticas y las evaluaciones externas no constituirán autorizaciones automáticas para actuar.
- La persona responsable podrá revisar las recomendaciones, las evidencias y los resultados de evaluación, y conservará la decisión final.

## 6. Fuera de alcance

- Sustitución de Odoo o de su lógica de negocio por el sistema agéntico.
- Generalización de la solución a otros ERP en la POC inicial.
- Acceso directo de los agentes a PostgreSQL.
- Desarrollo de módulos Python ad hoc dentro de Odoo como mecanismo de integración.
- Ejecución autónoma de cambios o transacciones en Odoo.
- Incorporación de un Software Engineer Agent.
- Incorporación de un QA Agent como agente especializado de la arquitectura inicial.

## 7. Estado y evolución del proyecto

El entorno de Odoo 19 Community y el acceso a través de la API JSON-2 se han desplegado y probado. La arquitectura multiagente, la orquestación, la integración de herramientas, los evaluadores y la interfaz forman parte del desarrollo de la POC y deben validarse progresivamente mediante los escenarios definidos.

Por tanto, las descripciones de componentes y flujos de este documento expresan el alcance y el diseño previsto; no implican que todos ellos estén ya implementados.

## 8. Documentación relacionada

- [[Decisiones arquitectónicas del sistema]] — decisiones de diseño y arquitectura general.
- [[Diseño de orquestación, Jev, agentes y evaluación]] — responsabilidades, herramientas, integración, observabilidad y evaluación.
- [[Escenarios de evaluación - cinco niveles de complejidad]] — incidencia de referencia y niveles de complejidad.
- [[Estrategia de datos de prueba]] — instanciación del escenario y datos sintéticos.
- [[Instalación de los módulos funcionales]] — instalación y configuración de los módulos.
- [[Dependencias de módulos Odoo y datos de negocio]] — dependencias técnicas y relaciones de negocio.
- [[API JSON-2 de Odoo]] — interfaz externa utilizada para la integración.
- [[Separación entre API, ORM y PostgreSQL]] — separación de responsabilidades y acceso a datos.
- [[Roadmap de integración]] — fases previstas de implementación.

[^1]: El contenido de este md ya está incluido en el analisis funcional md. Verificar y eliminar.
