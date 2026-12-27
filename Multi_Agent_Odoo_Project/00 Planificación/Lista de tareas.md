---
type: dashboard
area: proyecto
project: TFG Odoo Agentic AI
status: active
tags:
  - obsidian/dashboard
---

# TFG — Odoo + Agentic AI

> [!abstract] Objetivo
> Desarrollar un sistema de **Agentic AI para la gestión de incidencias de Supply Chain** que complemente Odoo, sin sustituirlo ni acceder directamente a PostgreSQL.

## Mapas de contenido

[[MOC - Proyecto y arquitectura]] · [[MOC - Integración agentic]] · [[MOC - Entorno e infraestructura]] · [[MOC - Odoo API y modelos]] · [[MOC - Trazabilidad y Evaluación]] · [[MOC - Registro técnico]] · [[MOC - Journaling y control de versiones]]

**Planificación:** [[Cronograma de ejecución (Gantt)]] · [[Hitos y entregables]] · [[Dependencias entre tareas]]

## Estado actual

Las columnas distinguen el grado de definición, realización y calendario estimado del trabajo. Las fechas se han reconstruido a partir del diario y del historial de GitHub para las actividades ya realizadas, y se estiman para las pendientes. Las PEC indicadas por el tutor corresponden al segundo semestre y se planifican desde el 21/02/2027 hasta el 11/06/2027; las tareas fechadas antes de ese día son trabajo preparatorio, no entregas PEC. Son ventanas de planificación, no fechas oficiales de entrega ni sustituyen los estados de las casillas:

- **Diseñado:** existe una decisión, especificación, diseño o procedimiento documentado.
- **Ejecutada 1.ª versión:** se ha completado una primera versión del trabajo o se ha realizado la primera implementación/prueba prevista.
- **Ejecutada versión alternativa:** se ha desarrollado y ejecutado una versión alternativa o una revisión sustancial de la primera versión.
- **Ejecutada VF:** se ha completado y validado la versión final.
- Las tres columnas de ejecución son independientes de «Diseñado». Una casilla vacía indica que esa versión todavía no se ha completado; la mera planificación no cuenta como ejecución.
- «Inicio estimado» y «Fin estimado» indican la ventana prevista o el periodo aproximado de trabajo. Las subtareas heredan la ventana de su tarea principal; las fechas se revisarán conforme avance el TFG.

### ==🟡1. Definición del proyecto y propuesta académica==

| Tarea | Subtarea | Diseñado | Ejecutada 1.ª versión | Ejecutada versión alternativa | Ejecutada VF | Inicio estimado | Fin estimado |
|:---|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| Definir el problema: investigación de incidencias transversales de Supply Chain que requieren relacionar información distribuida entre áreas funcionales. | — | [x] | [x] | [ ] | [ ] | 27/09/2026 | 26/12/2026 |
| Definir el papel complementario del sistema agentic respecto a Odoo, sin sustituir el ERP. | — | [x] | [x] | [ ] | [ ] | 27/09/2026 | 26/12/2026 |
| Delimitar Odoo 19 Community Edition como ERP de referencia y excluir la extrapolación directa a otros ERP. | — | [x] | [x] | [ ] | [ ] | 27/09/2026 | 26/12/2026 |
| Redactar antecedentes sobre Supply Chain, ERP, automatización tradicional, IA generativa e IA agéntica. | — | [x] | [x] | [ ] | [ ] | 27/09/2026 | 26/12/2026 |
| Redactar motivación y contexto profesional y tecnológico del proyecto. | — | [x] | [x] | [ ] | [ ] | 27/09/2026 | 26/12/2026 |
| Justificar el interés por tecnologías abiertas, integración con sistemas existentes y barreras de adopción de soluciones tradicionales. | — | [x] | [x] | [ ] | [ ] | 27/09/2026 | 26/12/2026 |
| Definir alcance, delimitaciones y funcionalidades fuera de alcance. | — | [x] | [x] | [ ] | [ ] | 27/09/2026 | 26/12/2026 |
| Definir objetivo general y objetivos específicos. | — | [x] | [x] | [ ] | [ ] | 27/09/2026 | 26/12/2026 |
| Desglosar el objetivo general en resultados verificables. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Comprobar que cada objetivo específico responde a una necesidad del problema. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Relacionar cada objetivo específico con una fase y un entregable. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Comprobar que los objetivos son alcanzables dentro del alcance y calendario. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Definir impacto potencial en el negocio. | — | [x] | [x] | [ ] | [ ] | 27/09/2026 | 26/12/2026 |
| Definir impacto tecnológico. | — | [x] | [x] | [ ] | [ ] | 27/09/2026 | 26/12/2026 |
| Definir impacto social y organizativo. | — | [x] | [x] | [ ] | [ ] | 27/09/2026 | 26/12/2026 |
| Definir criterios de aceptación y éxito del proyecto. | — | [x] | [x] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Definir criterios de aceptación funcionales de la investigación. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Definir criterios de aceptación de la integración con Odoo. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Definir criterios de aceptación de seguridad y solo lectura. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Definir criterios de aceptación de la evaluación semántica. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Definir criterios de aceptación del optimizador matemático. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Definir criterios de aceptación de reproducibilidad experimental. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Definir evidencias observables para verificar cada criterio. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Definir entregables principales. | — | [x] | [x] | [ ] | [ ] | 27/09/2026 | 26/12/2026 |
| Definir el enfoque de evaluación sin utilizar los KPI iniciales, que han sido descartados. | — | [x] | [x] | [ ] | [ ] | 27/09/2026 | 26/12/2026 |
| Definir la metodología de investigación documental y los criterios de selección de fuentes. | — | [x] | [x] | [ ] | [ ] | 27/09/2026 | 31/03/2027 |
| Identificar las áreas temáticas que requieren revisión bibliográfica. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Definir bases de datos, repositorios y documentación técnica de referencia. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Definir palabras clave y combinaciones de búsqueda. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Definir criterios de inclusión y exclusión de fuentes. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Priorizar documentación oficial, artículos revisados y publicaciones recientes. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Registrar autoría, fecha, versión y URL de cada fuente. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Contrastar afirmaciones técnicas relevantes con documentación primaria. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Definir la metodología iterativa de diseño, desarrollo y evaluación de la POC. | — | [x] | [x] | [ ] | [ ] | 27/09/2026 | 26/12/2026 |
| Definir las iteraciones de trabajo y sus objetivos. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Definir los artefactos de entrada y salida de cada iteración. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Establecer criterios para pasar de diseño a implementación. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Establecer criterios para pasar de implementación a pruebas. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Definir cómo se registrarán incidencias, cambios y decisiones técnicas. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Definir cómo se incorporarán los resultados de las pruebas a la siguiente iteración. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Definir recursos, conocimientos técnicos, recursos bibliográficos y dependencias externas. | — | [x] | [x] | [ ] | [ ] | 27/09/2026 | 26/12/2026 |
| Identificar y clasificar riesgos; integrar el análisis DAFO como herramienta auxiliar. | — | [x] | [x] | [ ] | [ ] | 27/09/2026 | 26/12/2026 |
| Identificar riesgos técnicos de integración y compatibilidad. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Identificar riesgos de calidad y disponibilidad de datos sintéticos. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Identificar riesgos de inferencia, coste y dependencia de proveedores. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Identificar riesgos de seguridad, privacidad y uso de herramientas. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Identificar riesgos de planificación y disponibilidad de recursos. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Valorar probabilidad e impacto de cada riesgo. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Definir medidas preventivas y señales tempranas. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Definir medidas correctivas y contingencias. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Definir criterios cualitativos de probabilidad e impacto de riesgos. | — | [x] | [x] | [ ] | [ ] | 27/09/2026 | 26/12/2026 |
| Definir medidas preventivas, correctivas y estrategia de contingencia. | — | [x] | [x] | [ ] | [ ] | 27/12/2026 | 17/01/2027 |
| Estructurar las fases de trabajo del proyecto. | — | [x] | [x] | [ ] | [ ] | 27/09/2026 | 26/12/2026 |
| Preparar la estructura de apéndices para planificación, datos/escenario y evaluación. | — | [x] | [x] | [ ] | [ ] | 27/09/2026 | 26/12/2026 |
| Integrar y revisar todos los apartados en el documento académico definitivo. | — | [ ] | [ ] | [ ] | [ ] | 03/05/2027 | 30/05/2027 |
| Integrar y revisar todos los apartados en el documento académico definitivo. | Consolidar la introducción y el contexto del problema. | [ ] | [ ] | [ ] | [ ] | 03/05/2027 | 30/05/2027 |
| Integrar y revisar todos los apartados en el documento académico definitivo. | Consolidar objetivos, alcance y justificación. | [ ] | [ ] | [ ] | [ ] | 03/05/2027 | 30/05/2027 |
| Integrar y revisar todos los apartados en el documento académico definitivo. | Consolidar antecedentes y marco conceptual. | [ ] | [ ] | [ ] | [ ] | 03/05/2027 | 30/05/2027 |
| Integrar y revisar todos los apartados en el documento académico definitivo. | Consolidar metodología y diseño de la POC. | [ ] | [ ] | [ ] | [ ] | 03/05/2027 | 30/05/2027 |
| Integrar y revisar todos los apartados en el documento académico definitivo. | Consolidar arquitectura, implementación y decisiones técnicas. | [ ] | [ ] | [ ] | [ ] | 03/05/2027 | 30/05/2027 |
| Integrar y revisar todos los apartados en el documento académico definitivo. | Consolidar escenario experimental y datos. | [ ] | [ ] | [ ] | [ ] | 03/05/2027 | 30/05/2027 |
| Integrar y revisar todos los apartados en el documento académico definitivo. | Consolidar evaluación, resultados y discusión. | [ ] | [ ] | [ ] | [ ] | 03/05/2027 | 30/05/2027 |
| Integrar y revisar todos los apartados en el documento académico definitivo. | Redactar conclusiones, limitaciones y posibles evoluciones. | [ ] | [ ] | [ ] | [ ] | 03/05/2027 | 30/05/2027 |
| Integrar y revisar todos los apartados en el documento académico definitivo. | Revisar consistencia terminológica, figuras, tablas y referencias cruzadas. | [ ] | [ ] | [ ] | [ ] | 03/05/2027 | 30/05/2027 |
| Integrar y revisar todos los apartados en el documento académico definitivo. | Comprobar correspondencia entre objetivos, resultados y conclusiones. | [ ] | [ ] | [ ] | [ ] | 03/05/2027 | 30/05/2027 |
| Integrar y revisar todos los apartados en el documento académico definitivo. | Realizar una revisión ortográfica y de formato de la memoria completa. | [ ] | [ ] | [ ] | [ ] | 03/05/2027 | 30/05/2027 |
| Completar la bibliografía académica y técnica y verificar las referencias en el formato requerido. | — | [ ] | [ ] | [ ] | [ ] | 03/05/2027 | 30/05/2027 |
| Completar la bibliografía académica y técnica y verificar las referencias en el formato requerido. | Reunir las referencias citadas en todos los apartados. | [ ] | [ ] | [ ] | [ ] | 03/05/2027 | 30/05/2027 |
| Completar la bibliografía académica y técnica y verificar las referencias en el formato requerido. | Completar metadatos bibliográficos de artículos y libros. | [ ] | [ ] | [ ] | [ ] | 03/05/2027 | 30/05/2027 |
| Completar la bibliografía académica y técnica y verificar las referencias en el formato requerido. | Registrar versión y fecha de consulta de documentación técnica. | [ ] | [ ] | [ ] | [ ] | 03/05/2027 | 30/05/2027 |
| Completar la bibliografía académica y técnica y verificar las referencias en el formato requerido. | Comprobar que toda cita en el texto tiene su entrada bibliográfica. | [ ] | [ ] | [ ] | [ ] | 03/05/2027 | 30/05/2027 |
| Completar la bibliografía académica y técnica y verificar las referencias en el formato requerido. | Comprobar que no hay entradas bibliográficas sin cita. | [ ] | [ ] | [ ] | [ ] | 03/05/2027 | 30/05/2027 |
| Completar la bibliografía académica y técnica y verificar las referencias en el formato requerido. | Normalizar las referencias según el estilo exigido por la UOC. | [ ] | [ ] | [ ] | [ ] | 03/05/2027 | 30/05/2027 |
| Completar la bibliografía académica y técnica y verificar las referencias en el formato requerido. | Verificar enlaces y disponibilidad de las fuentes. | [ ] | [ ] | [ ] | [ ] | 03/05/2027 | 30/05/2027 |
| Revisar la coherencia final entre objetivos, alcance, metodología, entregables, criterios de aceptación y resultados. | — | [ ] | [ ] | [ ] | [ ] | 03/05/2027 | 30/05/2027 |

### ==🟡2. Entorno Odoo e integración básica ya comprobada[^1]==

| Tarea | Subtarea | Diseñado | Ejecutada 1.ª versión | Ejecutada versión alternativa | Ejecutada VF | Inicio estimado | Fin estimado |
|:---|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| Preparar el entorno local Ubuntu para el TFG. | — | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Preparar el entorno local Ubuntu para el TFG. | Comprobar la versión de Ubuntu y actualizar los paquetes del sistema. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Preparar el entorno local Ubuntu para el TFG. | Instalar y verificar Git. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Preparar el entorno local Ubuntu para el TFG. | Configurar la identidad de Git y la autenticación con GitHub. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Preparar el entorno local Ubuntu para el TFG. | Clonar el repositorio del TFG en el entorno Ubuntu. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Preparar el entorno local Ubuntu para el TFG. | Crear y verificar la estructura local de directorios del proyecto. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Preparar el entorno local Ubuntu para el TFG. | Instalar Docker Engine y el complemento Docker Compose. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Preparar el entorno local Ubuntu para el TFG. | Añadir el usuario de trabajo al grupo docker y comprobar los permisos. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Preparar el entorno local Ubuntu para el TFG. | Verificar que Docker puede ejecutar contenedores y que Docker Compose está operativo. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Preparar el entorno local Ubuntu para el TFG. | Instalar Python y comprobar la versión disponible. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Preparar el entorno local Ubuntu para el TFG. | Preparar el entorno virtual Python para las herramientas auxiliares del proyecto. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Preparar el entorno local Ubuntu para el TFG. | Instalar y verificar las herramientas de edición y administración necesarias. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Preparar el entorno local Ubuntu para el TFG. | Comprobar la conectividad entre el host Ubuntu, los contenedores y los servicios publicados. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Preparar el entorno local Ubuntu para el TFG. | Documentar los comandos de arranque, parada, inspección de logs y recuperación del entorno. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Desplegar Odoo 19 Community Edition mediante Docker Compose. | — | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Desplegar Odoo 19 Community Edition mediante Docker Compose. | Definir el servicio de Odoo en el fichero Docker Compose. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Desplegar Odoo 19 Community Edition mediante Docker Compose. | Seleccionar y fijar la imagen/versión Odoo 19.0. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Desplegar Odoo 19 Community Edition mediante Docker Compose. | Configurar el puerto HTTP publicado y comprobar su accesibilidad. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Desplegar Odoo 19 Community Edition mediante Docker Compose. | Configurar las variables de entorno y parámetros de arranque de Odoo. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Desplegar Odoo 19 Community Edition mediante Docker Compose. | Configurar el volumen persistente de datos y addons, cuando corresponda. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Desplegar Odoo 19 Community Edition mediante Docker Compose. | Arrancar el servicio y comprobar que el contenedor permanece operativo. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Desplegar Odoo 19 Community Edition mediante Docker Compose. | Revisar los logs de inicio y resolver errores de arranque. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Desplegar Odoo 19 Community Edition mediante Docker Compose. | Acceder a la interfaz web y completar la configuración inicial. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Desplegar Odoo 19 Community Edition mediante Docker Compose. | Comprobar el reinicio del contenedor y la persistencia de los datos. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Desplegar PostgreSQL 17 como contenedor independiente. | — | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Desplegar PostgreSQL 17 como contenedor independiente. | Definir el servicio PostgreSQL en Docker Compose. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Desplegar PostgreSQL 17 como contenedor independiente. | Fijar la versión mayor PostgreSQL 17. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Desplegar PostgreSQL 17 como contenedor independiente. | Configurar usuario, contraseña y base de datos inicial. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Desplegar PostgreSQL 17 como contenedor independiente. | Configurar el volumen persistente de PostgreSQL. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Desplegar PostgreSQL 17 como contenedor independiente. | Definir la red interna compartida entre Odoo y PostgreSQL. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Desplegar PostgreSQL 17 como contenedor independiente. | Configurar la dependencia y el orden de arranque de Odoo respecto a PostgreSQL. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Desplegar PostgreSQL 17 como contenedor independiente. | Comprobar la resolución del servicio PostgreSQL desde el contenedor Odoo. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Desplegar PostgreSQL 17 como contenedor independiente. | Verificar la conexión y la disponibilidad de PostgreSQL. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Desplegar PostgreSQL 17 como contenedor independiente. | Comprobar la persistencia de la base de datos tras reiniciar los contenedores. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Configurar la base de datos de trabajo `Odoo-tfg`. | — | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Configurar la base de datos de trabajo `Odoo-tfg`. | Crear la base de datos de trabajo. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Configurar la base de datos de trabajo `Odoo-tfg`. | Completar el asistente inicial de configuración de Odoo. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Configurar la base de datos de trabajo `Odoo-tfg`. | Configurar idioma, zona horaria y datos básicos de la compañía. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Configurar la base de datos de trabajo `Odoo-tfg`. | Verificar el acceso con el usuario administrador. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Configurar la base de datos de trabajo `Odoo-tfg`. | Comprobar que la base de datos se mantiene disponible tras reiniciar Odoo. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Instalar los módulos funcionales `sale_management`, `purchase`, `stock` y `mrp`. | — | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Instalar los módulos funcionales `sale_management`, `purchase`, `stock` y `mrp`. | Localizar los módulos funcionales en el catálogo de aplicaciones. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Instalar los módulos funcionales `sale_management`, `purchase`, `stock` y `mrp`. | Instalar el módulo de Compras. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Instalar los módulos funcionales `sale_management`, `purchase`, `stock` y `mrp`. | Instalar el módulo de Inventario. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Instalar los módulos funcionales `sale_management`, `purchase`, `stock` y `mrp`. | Instalar el módulo de Fabricación. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Instalar los módulos funcionales `sale_management`, `purchase`, `stock` y `mrp`. | Instalar el módulo de Ventas. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Instalar los módulos funcionales `sale_management`, `purchase`, `stock` y `mrp`. | Comprobar que las dependencias se instalan correctamente. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Instalar los módulos funcionales `sale_management`, `purchase`, `stock` y `mrp`. | Verificar que los menús y modelos funcionales están disponibles. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Instalar los módulos funcionales `sale_management`, `purchase`, `stock` y `mrp`. | Activar y explorar los datos de demostración de Odoo para pruebas técnicas iniciales. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Configurar el acceso a la API externa JSON-2 y la autenticación mediante API key. | — | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Configurar el acceso a la API externa JSON-2 y la autenticación mediante API key. | Identificar el endpoint JSON-2 de la instancia Odoo 19. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Configurar el acceso a la API externa JSON-2 y la autenticación mediante API key. | Identificar el mecanismo de autenticación requerido por JSON-2. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Configurar el acceso a la API externa JSON-2 y la autenticación mediante API key. | Generar una API key para el usuario técnico de pruebas. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Configurar el acceso a la API externa JSON-2 y la autenticación mediante API key. | Configurar la API key fuera del código fuente y evitar su inclusión en Git. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Configurar el acceso a la API externa JSON-2 y la autenticación mediante API key. | Preparar una petición HTTP autenticada contra el endpoint JSON-2. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Configurar el acceso a la API externa JSON-2 y la autenticación mediante API key. | Comprobar el tratamiento de respuestas HTTP satisfactorias y errores de autenticación. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Ejecutar una consulta real `purchase.order/search_read` mediante JSON-2 y recuperar registros de compra. | — | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Ejecutar una consulta real `purchase.order/search_read` mediante JSON-2 y recuperar registros de compra. | Construir el payload de una llamada `search_read` para `purchase.order`. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Ejecutar una consulta real `purchase.order/search_read` mediante JSON-2 y recuperar registros de compra. | Seleccionar campos de compra que puedan recuperarse con los permisos disponibles. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Ejecutar una consulta real `purchase.order/search_read` mediante JSON-2 y recuperar registros de compra. | Ejecutar la petición contra la instancia local. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Ejecutar una consulta real `purchase.order/search_read` mediante JSON-2 y recuperar registros de compra. | Comprobar el código HTTP y la estructura de la respuesta JSON. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Ejecutar una consulta real `purchase.order/search_read` mediante JSON-2 y recuperar registros de compra. | Verificar que los registros devueltos corresponden a datos existentes en Odoo. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Ejecutar una consulta real `purchase.order/search_read` mediante JSON-2 y recuperar registros de compra. | Comprobar el flujo JSON-2 → método del modelo → ORM → PostgreSQL → respuesta JSON. | [x] | [x] | [ ] | [ ] | 27/09/2026 | 29/09/2026 |
| Instalar y conectar DBeaver para inspeccionar el esquema físico de PostgreSQL. | — | [x] | [x] | [ ] | [ ] | 20/11/2026 | 23/11/2026 |
| Instalar y conectar DBeaver para inspeccionar el esquema físico de PostgreSQL. | Instalar DBeaver en el entorno de trabajo. | [x] | [x] | [ ] | [ ] | 20/11/2026 | 23/11/2026 |
| Instalar y conectar DBeaver para inspeccionar el esquema físico de PostgreSQL. | Configurar la conexión a PostgreSQL con los parámetros del contenedor. | [x] | [x] | [ ] | [ ] | 20/11/2026 | 23/11/2026 |
| Instalar y conectar DBeaver para inspeccionar el esquema físico de PostgreSQL. | Comprobar la conectividad y la autenticación desde DBeaver. | [x] | [x] | [ ] | [ ] | 20/11/2026 | 23/11/2026 |
| Instalar y conectar DBeaver para inspeccionar el esquema físico de PostgreSQL. | Localizar el esquema y las tablas de la base de datos de Odoo. | [x] | [x] | [ ] | [ ] | 20/11/2026 | 23/11/2026 |
| Instalar y conectar DBeaver para inspeccionar el esquema físico de PostgreSQL. | Verificar que la herramienta se utiliza únicamente para inspección técnica. | [x] | [x] | [ ] | [ ] | 20/11/2026 | 23/11/2026 |
| Instalar y conectar DBeaver para inspeccionar el esquema físico de PostgreSQL. | Confirmar que la inspección directa de PostgreSQL se limita al análisis técnico y no será el mecanismo de acceso de los agentes. | [x] | [x] | [ ] | [ ] | 20/11/2026 | 23/11/2026 |

### 3. Inventario técnico y análisis del esquema de Odoo

| Tarea | Subtarea | Diseñado | Ejecutada 1.ª versión | Ejecutada versión alternativa | Ejecutada VF | Inicio estimado | Fin estimado |
|:---|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| Inventariar la estructura funcional y técnica de Odoo para el escenario. | — | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Inventariar la estructura funcional y técnica de Odoo para el escenario. | Definir el alcance de módulos para el análisis del escenario de Supply Chain. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Inventariar la estructura funcional y técnica de Odoo para el escenario. | Identificar los cuatro módulos funcionales principales: Compras, Inventario, Fabricación y Ventas. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Inventariar la estructura funcional y técnica de Odoo para el escenario. | Ampliar el inventario técnico a 16 módulos funcionales y extensiones relacionadas, incluyendo dependencias de Compras, Inventario, Fabricación, Ventas, productos, unidades de medida y caducidades. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Inventariar la estructura funcional y técnica de Odoo para el escenario. | Diferenciar los 16 módulos seleccionados de los cuatro módulos funcionales principales y de las dependencias técnicas transitivas. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Inventariar la estructura funcional y técnica de Odoo para el escenario. | Extraer los módulos instalados y sus dependencias desde los metadatos de Odoo. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Inventariar la estructura funcional y técnica de Odoo para el escenario. | Extraer los modelos y campos registrados mediante los modelos técnicos del ORM (`ir.model`, `ir.model.fields`, `ir.module.module` y dependencias). | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Inventariar la estructura funcional y técnica de Odoo para el escenario. | Exportar los metadatos del ORM a ficheros JSON. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Inventariar la estructura funcional y técnica de Odoo para el escenario. | Inspeccionar tablas, columnas, claves primarias, claves foráneas, restricciones e índices de PostgreSQL. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Inventariar la estructura funcional y técnica de Odoo para el escenario. | Inspeccionar 27 tablas principales relacionadas con el alcance funcional. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Inventariar la estructura funcional y técnica de Odoo para el escenario. | Definir una selección acotada de modelos principales y modelos relacionados directamente, sin expandir recursivamente todo el grafo. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Desarrollar `analyze_scope.py` para explorar módulos, modelos y campos. | — | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Desarrollar `analyze_scope.py` para explorar módulos, modelos y campos. | Definir los parámetros de entrada y el alcance del análisis. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Desarrollar `analyze_scope.py` para explorar módulos, modelos y campos. | Consultar los módulos instalados y sus metadatos. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Desarrollar `analyze_scope.py` para explorar módulos, modelos y campos. | Consultar los modelos registrados en el ORM. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Desarrollar `analyze_scope.py` para explorar módulos, modelos y campos. | Consultar los campos registrados para cada modelo. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Desarrollar `analyze_scope.py` para explorar módulos, modelos y campos. | Extraer dependencias y relaciones relevantes. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Desarrollar `analyze_scope.py` para explorar módulos, modelos y campos. | Serializar los resultados en JSON. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Desarrollar `analyze_scope.py` para explorar módulos, modelos y campos. | Comprobar que la ejecución es repetible y que los ficheros se generan correctamente. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Desarrollar `reduce_scope.py` para reducir el alcance a módulos, modelos principales y relaciones directas. | — | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Desarrollar `reduce_scope.py` para reducir el alcance a módulos, modelos principales y relaciones directas. | Definir los módulos funcionales incluidos en el alcance. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Desarrollar `reduce_scope.py` para reducir el alcance a módulos, modelos principales y relaciones directas. | Identificar los modelos principales de cada dominio. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Desarrollar `reduce_scope.py` para reducir el alcance a módulos, modelos principales y relaciones directas. | Identificar los modelos relacionados directamente con los modelos principales. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Desarrollar `reduce_scope.py` para reducir el alcance a módulos, modelos principales y relaciones directas. | Evitar la expansión recursiva indiscriminada del grafo de relaciones. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Desarrollar `reduce_scope.py` para reducir el alcance a módulos, modelos principales y relaciones directas. | Generar los ficheros reducidos de módulos, modelos, campos y relaciones. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Desarrollar `reduce_scope.py` para reducir el alcance a módulos, modelos principales y relaciones directas. | Verificar que la reducción conserva las dependencias necesarias para el escenario. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Desarrollar `generate_workbook.py` para consolidar los metadatos del ORM y las exportaciones SQL. | — | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Desarrollar `generate_workbook.py` para consolidar los metadatos del ORM y las exportaciones SQL. | Definir las fuentes JSON y SQL que consume el generador. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Desarrollar `generate_workbook.py` para consolidar los metadatos del ORM y las exportaciones SQL. | Normalizar identificadores y nombres de módulos, modelos y campos. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Desarrollar `generate_workbook.py` para consolidar los metadatos del ORM y las exportaciones SQL. | Consolidar metadatos del ORM con tablas y columnas físicas. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Desarrollar `generate_workbook.py` para consolidar los metadatos del ORM y las exportaciones SQL. | Incorporar relaciones, restricciones e índices disponibles. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Desarrollar `generate_workbook.py` para consolidar los metadatos del ORM y las exportaciones SQL. | Generar las hojas del libro Excel. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Desarrollar `generate_workbook.py` para consolidar los metadatos del ORM y las exportaciones SQL. | Comprobar nombres de hojas, encabezados, tipos y recuentos. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Desarrollar `generate_workbook.py` para consolidar los metadatos del ORM y las exportaciones SQL. | Generar `odoo_schema_inventory.xlsx` con ocho hojas de inventario. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Desarrollar `generate_workbook.py` para consolidar los metadatos del ORM y las exportaciones SQL. | Documentar los recuentos obtenidos: 77 módulos instalados, 469 modelos y 9.205 campos registrados en la instalación; 117 modelos y 4.539 campos en la selección documentada. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Desarrollar `generate_workbook.py` para consolidar los metadatos del ORM y las exportaciones SQL. | Documentar el inventario, el alcance, los scripts y la estructura de los ficheros generados. | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Auditar los CSV y el libro Excel para revisar recuentos y posibles duplicidades en restricciones e índices. | — | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 12/01/2027 |
| Auditar los CSV y el libro Excel para revisar recuentos y posibles duplicidades en restricciones e índices. | Revisar el libro Excel en LibreOffice Calc. | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 12/01/2027 |
| Completar el análisis de modelos, campos y relaciones de negocio necesarios para el generador de datos. | — | [x] | [ ] | [ ] | [ ] | 23/11/2026 | 17/01/2027 |
| Completar el análisis de modelos, campos y relaciones de negocio necesarios para el generador de datos. | Determinar el orden de creación de registros y las relaciones que deben validarse durante la carga de datos sintéticos. | [x] | [ ] | [ ] | [ ] | 23/11/2026 | 17/01/2027 |
| Completar las verificaciones pendientes del inventario de módulos: dependencias directas y transitivas, origen de `api_doc` y configuración de la localización de la compañía. | — | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 12/01/2027 |

### 4. Escenario experimental y datos sintéticos

| Tarea | Subtarea | Diseñado | Ejecutada 1.ª versión | Ejecutada versión alternativa | Ejecutada VF | Inicio estimado | Fin estimado |
|:---|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| Definir un escenario sintético de una empresa fabricante y distribuidora de sushi. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Definir una única incidencia de referencia: reducción inesperada de la disponibilidad de salmón fresco. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Definir una situación inicial estable, con stock suficiente para dos días de consumo de los ingredientes. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Definir que la incidencia se introducirá mediante un trigger reproducible que reduzca la disponibilidad de salmón, no mediante un retraso inicial de proveedor. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Definir una producción de referencia de 10.000 bandejas diarias: 5.000 de 10 piezas y 5.000 de 15 piezas. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Definir los cinco ingredientes y sus unidades de medida. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Definir la receta lógica por bandeja: 0,30 kg de salmón, 0,25 kg de arroz, 2 unidades de nori, 0,20 kg de aguacate y 0,10 kg de queso crema. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Calcular las necesidades diarias de ingredientes derivadas de la receta y del volumen de fabricación. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Separar el volumen diario por formato de bandeja. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Calcular el consumo diario de salmón. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Calcular el consumo diario de arroz. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Calcular el consumo diario de nori. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Calcular el consumo diario de aguacate. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Calcular el consumo diario de queso crema. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Comprobar las unidades de medida y las conversiones aplicables. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Contrastar las necesidades calculadas con el stock inicial previsto. | — | [ ] | [ ] | [ ] | [ ] | 21/02/2027 | 21/03/2027 |
| Definir dos proveedores sintéticos, uno principal y otro alternativo para el nivel 5. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Definir un mínimo de cinco clientes sintéticos y una distribución de referencia de pedidos. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Definir pedidos de compra, pedidos de venta, órdenes de fabricación y listas de materiales mediante referencias lógicas `TFG-...`. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Definir la correspondencia que deberá mantenerse entre referencias lógicas y los identificadores internos reales de Odoo. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Definir trazabilidad por lotes para materias primas y productos terminados. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Definir el uso de fechas de caducidad para los productos y lotes, aprovechando la funcionalidad de `product_expiry`. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Instalar y verificar el módulo `product_expiry` en el entorno de Odoo. | — | [x] | [x] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Definir cinco niveles de complejidad creciente dentro del mismo tipo de incidencia. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Confirmar las denominaciones y los criterios exactos de los cinco niveles, manteniendo diferenciadas la complejidad de investigación y la gravedad de la incidencia. | — | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Confirmar las denominaciones y los criterios exactos de los cinco niveles, manteniendo diferenciadas la complejidad de investigación y la gravedad de la incidencia. | Nivel 1: investigación localizada en Compras e Inventario. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Confirmar las denominaciones y los criterios exactos de los cinco niveles, manteniendo diferenciadas la complejidad de investigación y la gravedad de la incidencia. | Nivel 2: disponibilidad efectiva, reservas, movimientos, ubicaciones, lotes y caducidades. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Confirmar las denominaciones y los criterios exactos de los cinco niveles, manteniendo diferenciadas la complejidad de investigación y la gravedad de la incidencia. | Nivel 3: necesidades de componentes y órdenes de fabricación afectadas. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Confirmar las denominaciones y los criterios exactos de los cinco niveles, manteniendo diferenciadas la complejidad de investigación y la gravedad de la incidencia. | Nivel 4: pedidos de venta y compromisos comerciales afectados. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Confirmar las denominaciones y los criterios exactos de los cinco niveles, manteniendo diferenciadas la complejidad de investigación y la gravedad de la incidencia. | Nivel 5: alternativas de aprovisionamiento y existencias en otras ubicaciones. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Confirmar las denominaciones y los criterios exactos de los cinco niveles, manteniendo diferenciadas la complejidad de investigación y la gravedad de la incidencia. | Definir las condiciones iniciales, evidencias necesarias y resultados esperados por nivel. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Confirmar las denominaciones y los criterios exactos de los cinco niveles, manteniendo diferenciadas la complejidad de investigación y la gravedad de la incidencia. | Definir el uso de `ground truth` y `reference paths` como referencias independientes para contrastar las investigaciones. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Concretar el manifiesto reproducible con registros, cantidades, fechas, lotes, caducidades, relaciones y condiciones de cada experimento. | — | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Concretar el manifiesto reproducible con registros, cantidades, fechas, lotes, caducidades, relaciones y condiciones de cada experimento. | Definir identificadores lógicos únicos para cada registro sintético. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Concretar el manifiesto reproducible con registros, cantidades, fechas, lotes, caducidades, relaciones y condiciones de cada experimento. | Enumerar los productos, variantes y unidades de medida del escenario. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Concretar el manifiesto reproducible con registros, cantidades, fechas, lotes, caducidades, relaciones y condiciones de cada experimento. | Enumerar proveedores y condiciones de aprovisionamiento. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Concretar el manifiesto reproducible con registros, cantidades, fechas, lotes, caducidades, relaciones y condiciones de cada experimento. | Enumerar clientes y pedidos de venta previstos. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Concretar el manifiesto reproducible con registros, cantidades, fechas, lotes, caducidades, relaciones y condiciones de cada experimento. | Definir pedidos de compra y líneas de compra. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Concretar el manifiesto reproducible con registros, cantidades, fechas, lotes, caducidades, relaciones y condiciones de cada experimento. | Definir recepciones y movimientos de inventario iniciales. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Concretar el manifiesto reproducible con registros, cantidades, fechas, lotes, caducidades, relaciones y condiciones de cada experimento. | Definir lotes, fechas de recepción y caducidades. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Concretar el manifiesto reproducible con registros, cantidades, fechas, lotes, caducidades, relaciones y condiciones de cada experimento. | Definir listas de materiales y operaciones de fabricación. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Concretar el manifiesto reproducible con registros, cantidades, fechas, lotes, caducidades, relaciones y condiciones de cada experimento. | Definir órdenes de fabricación y consumos previstos. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Concretar el manifiesto reproducible con registros, cantidades, fechas, lotes, caducidades, relaciones y condiciones de cada experimento. | Definir pedidos de venta, cantidades y fechas comprometidas. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Concretar el manifiesto reproducible con registros, cantidades, fechas, lotes, caducidades, relaciones y condiciones de cada experimento. | Definir relaciones entre registros y referencias lógicas. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Concretar el manifiesto reproducible con registros, cantidades, fechas, lotes, caducidades, relaciones y condiciones de cada experimento. | Definir las diferencias de datos entre los cinco niveles. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Concretar el manifiesto reproducible con registros, cantidades, fechas, lotes, caducidades, relaciones y condiciones de cada experimento. | Definir los resultados esperados y las evidencias que permiten verificarlos. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Concretar el manifiesto reproducible con registros, cantidades, fechas, lotes, caducidades, relaciones y condiciones de cada experimento. | Guardar una versión identificable del manifiesto y comprobar su consistencia. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Verificar en Odoo la configuración de productos, variantes, unidades de medida y BoM para los dos formatos de bandeja. | — | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Definir el mecanismo exacto del trigger y la operación de inventario que reducirá la disponibilidad de salmón. | — | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Definir el mecanismo exacto del trigger y la operación de inventario que reducirá la disponibilidad de salmón. | Diseñar el generador de datos sintéticos y la carga masiva mediante API JSON-2/ORM. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Definir el mecanismo exacto del trigger y la operación de inventario que reducirá la disponibilidad de salmón. | Definir la estructura del generador y separar datos maestros de datos transaccionales. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Definir el mecanismo exacto del trigger y la operación de inventario que reducirá la disponibilidad de salmón. | Definir la configuración externa de cantidades, fechas y referencias. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Definir el mecanismo exacto del trigger y la operación de inventario que reducirá la disponibilidad de salmón. | Definir el orden de creación respetando dependencias entre modelos. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Definir el mecanismo exacto del trigger y la operación de inventario que reducirá la disponibilidad de salmón. | Definir la estrategia de resolución de identificadores internos de Odoo. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Definir el mecanismo exacto del trigger y la operación de inventario que reducirá la disponibilidad de salmón. | Definir la estrategia de idempotencia para evitar duplicados en ejecuciones repetidas. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Definir el mecanismo exacto del trigger y la operación de inventario que reducirá la disponibilidad de salmón. | Definir la validación de respuestas y errores de API. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Definir el mecanismo exacto del trigger y la operación de inventario que reducirá la disponibilidad de salmón. | Definir un mecanismo de registro de resultados de carga y errores. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Implementar el generador y cargar los registros sintéticos en Odoo. | — | [ ] | [ ] | [ ] | [ ] | 21/02/2027 | 21/03/2027 |
| Validar la coherencia de compras, recepciones, stock, lotes, caducidades, fabricación y ventas tras la carga. | — | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |
| Ejecutar y validar los cinco niveles de complejidad con datos reproducibles. | — | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 23/11/2026 |

### 5. Análisis funcional y técnico

| Tarea | Subtarea | Diseñado | Ejecutada 1.ª versión | Ejecutada versión alternativa | Ejecutada VF | Inicio estimado | Fin estimado |
|:---|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| **Análisis funcional** | — |  |  |  |  | 30/10/2026 | 17/01/2027 |
| Elaborar el documento de Análisis Funcional y su diagrama asociado. | — | [x] | [x] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Describir el proceso de investigación: inicio de una incidencia, activación del sistema y desarrollo de la investigación hasta su cierre. | — | [x] | [x] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Identificar los actores y definir sus responsabilidades: Odoo, orquestador, agentes especializados, evaluadores y usuario. | — | [x] | [x] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Especificar los requisitos funcionales: información que consulta cada agente, investigaciones que realiza y resultados que proporciona. | — | [x] | [x] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir las reglas de negocio para identificar áreas afectadas, relacionar procesos y valorar alternativas. | — | [x] | [x] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Describir los flujos de trabajo: secuencia de investigación, coordinación de agentes y consolidación de resultados. | — | [x] | [x] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir los resultados esperados: contenido de `IncidentAnalysis`, evidencias, conclusiones y propuestas. | — | [x] | [x] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Especificar la supervisión humana: información presentada al usuario y decisiones que permanecen bajo su responsabilidad. | — | [x] | [x] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Describir los casos de uso y escenarios correspondientes a los cinco niveles de complejidad de la incidencia de suministro de salmón. | — | [x] | [x] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Revisar y cerrar las preguntas abiertas del Análisis Funcional, contrastando las decisiones con el diseño y la implementación. | — | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Resolver el alcance funcional de cada investigación: incidencia y producto únicos o agrupados, niveles preconfigurados y tratamiento de incidencias que combinen varios niveles. | — | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Resolver el alcance funcional de cada investigación: incidencia y producto únicos o agrupados, niveles preconfigurados y tratamiento de incidencias que combinen varios niveles. | Definir qué entidad representa una incidencia. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Resolver el alcance funcional de cada investigación: incidencia y producto únicos o agrupados, niveles preconfigurados y tratamiento de incidencias que combinen varios niveles. | Definir si una investigación puede incluir varios productos. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Resolver el alcance funcional de cada investigación: incidencia y producto únicos o agrupados, niveles preconfigurados y tratamiento de incidencias que combinen varios niveles. | Definir si una investigación puede agrupar varias incidencias relacionadas. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Resolver el alcance funcional de cada investigación: incidencia y producto únicos o agrupados, niveles preconfigurados y tratamiento de incidencias que combinen varios niveles. | Definir cómo se asigna el nivel de complejidad. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Resolver el alcance funcional de cada investigación: incidencia y producto únicos o agrupados, niveles preconfigurados y tratamiento de incidencias que combinen varios niveles. | Definir el tratamiento de incidencias que requieren capacidades de varios niveles. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Resolver el alcance funcional de cada investigación: incidencia y producto únicos o agrupados, niveles preconfigurados y tratamiento de incidencias que combinen varios niveles. | Definir cómo se evita duplicar investigaciones sobre un mismo evento. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Concretar el inicio manual y automático, el usuario funcional, los perfiles de acceso y la información que se registrará sobre las decisiones humanas. | — | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Concretar el inicio manual y automático, el usuario funcional, los perfiles de acceso y la información que se registrará sobre las decisiones humanas. | Definir el inicio manual de una investigación. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Concretar el inicio manual y automático, el usuario funcional, los perfiles de acceso y la información que se registrará sobre las decisiones humanas. | Definir el evento que permitirá el inicio automático. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Concretar el inicio manual y automático, el usuario funcional, los perfiles de acceso y la información que se registrará sobre las decisiones humanas. | Definir los roles funcionales que pueden iniciar y consultar investigaciones. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Concretar el inicio manual y automático, el usuario funcional, los perfiles de acceso y la información que se registrará sobre las decisiones humanas. | Definir los permisos de lectura de resultados. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Concretar el inicio manual y automático, el usuario funcional, los perfiles de acceso y la información que se registrará sobre las decisiones humanas. | Definir qué usuario queda asociado a cada intervención humana. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Concretar el inicio manual y automático, el usuario funcional, los perfiles de acceso y la información que se registrará sobre las decisiones humanas. | Definir los datos mínimos de auditoría de una decisión humana. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir los criterios funcionales de suficiencia de información, investigación adicional, cierre y tratamiento de resultados incompletos o contradictorios. | — | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir los criterios funcionales de suficiencia de información, investigación adicional, cierre y tratamiento de resultados incompletos o contradictorios. | Definir cuándo una evidencia se considera suficiente para una conclusión. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir los criterios funcionales de suficiencia de información, investigación adicional, cierre y tratamiento de resultados incompletos o contradictorios. | Definir cuándo debe solicitarse una consulta adicional. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir los criterios funcionales de suficiencia de información, investigación adicional, cierre y tratamiento de resultados incompletos o contradictorios. | Definir cuándo debe intervenir otro agente especializado. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir los criterios funcionales de suficiencia de información, investigación adicional, cierre y tratamiento de resultados incompletos o contradictorios. | Definir cuándo se considera finalizada una investigación. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir los criterios funcionales de suficiencia de información, investigación adicional, cierre y tratamiento de resultados incompletos o contradictorios. | Definir cómo se presentan resultados parciales. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir los criterios funcionales de suficiencia de información, investigación adicional, cierre y tratamiento de resultados incompletos o contradictorios. | Definir cómo se resuelven o exponen contradicciones no resueltas. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir los criterios funcionales de suficiencia de información, investigación adicional, cierre y tratamiento de resultados incompletos o contradictorios. | Definir cuándo una investigación debe finalizar con estado inconcluso. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir los criterios de pertinencia, procedencia y suficiencia de las evidencias, así como el tratamiento de información sensible y discrepancias entre registros. | — | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Concretar el ciclo de vida funcional de las investigaciones: estados, reapertura, versiones y conservación de análisis y evidencias. | — | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir los criterios de aceptación y evaluabilidad de las propuestas por nivel, las consecuencias que consultará Score y la presentación de incertidumbre y discrepancias entre orquestador, juez y optimizador. | — | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Decidir si la decisión humana se integra en `IncidentAnalysis` o se conserva como un registro asociado a la investigación. | — | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Actualizar el diagrama funcional una vez resueltas las preguntas abiertas sobre incidencia, inicio, coordinación, clasificación y supervisión humana. | — | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Actualizar el diagrama funcional una vez resueltas las preguntas abiertas sobre incidencia, inicio, coordinación, clasificación y supervisión humana. | **Análisis técnico** |  |  |  |  | 30/10/2026 | 17/01/2027 |
| Actualizar el diagrama funcional una vez resueltas las preguntas abiertas sobre incidencia, inicio, coordinación, clasificación y supervisión humana. | Elaborar el documento de Análisis Técnico a partir del Análisis Funcional y de las decisiones arquitectónicas del proyecto. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Actualizar el diagrama funcional una vez resueltas las preguntas abiertas sobre incidencia, inicio, coordinación, clasificación y supervisión humana. | Definir la arquitectura técnica: componentes, responsabilidades, dependencias e interfaces. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Actualizar el diagrama funcional una vez resueltas las preguntas abiertas sobre incidencia, inicio, coordinación, clasificación y supervisión humana. | Especificar la integración con Odoo: API JSON-2, ORM, autenticación, permisos y MCP. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Actualizar el diagrama funcional una vez resueltas las preguntas abiertas sobre incidencia, inicio, coordinación, clasificación y supervisión humana. | Diseñar la orquestación con LangGraph: grafos, nodos, transiciones y estructura del estado. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Actualizar el diagrama funcional una vez resueltas las preguntas abiertas sobre incidencia, inicio, coordinación, clasificación y supervisión humana. | Especificar los agentes: implementación, modelos LLM, prompts, herramientas y contratos de entrada y salida. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Actualizar el diagrama funcional una vez resueltas las preguntas abiertas sobre incidencia, inicio, coordinación, clasificación y supervisión humana. | Diseñar el Agent Harness: ciclo de vida, gestión del contexto, límites de ejecución y gestión de herramientas. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Actualizar el diagrama funcional una vez resueltas las preguntas abiertas sobre incidencia, inicio, coordinación, clasificación y supervisión humana. | Definir los guardrails: validaciones deterministas, control de errores, reintentos y medidas de seguridad. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Actualizar el diagrama funcional una vez resueltas las preguntas abiertas sobre incidencia, inicio, coordinación, clasificación y supervisión humana. | Diseñar la gestión del estado: estructura técnica de `IncidentAnalysis`, persistencia, base `agentic_db` y checkpoints. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Actualizar el diagrama funcional una vez resueltas las preguntas abiertas sobre incidencia, inicio, coordinación, clasificación y supervisión humana. | Especificar la observabilidad y la instrumentación con OpenTelemetry. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Actualizar el diagrama funcional una vez resueltas las preguntas abiertas sobre incidencia, inicio, coordinación, clasificación y supervisión humana. | Definir las interfaces de los evaluadores: contrato del LLM-as-a-Judge, rúbrica y formulación del optimizador matemático. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Actualizar el diagrama funcional una vez resueltas las preguntas abiertas sobre incidencia, inicio, coordinación, clasificación y supervisión humana. | Diseñar la interfaz Streamlit y la presentación de los resultados de la investigación y de los evaluadores. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Actualizar el diagrama funcional una vez resueltas las preguntas abiertas sobre incidencia, inicio, coordinación, clasificación y supervisión humana. | Revisar la coherencia entre los análisis funcional y técnico, la arquitectura documentada y los requisitos de la POC. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Resolver las preguntas abiertas restantes del Análisis Técnico y reflejar las decisiones resultantes en la especificación y los diagramas técnicos. | — | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Cerrar las decisiones pendientes sobre la estructura del proyecto de desarrollo: procesos, persistencia, contratos entre componentes, configuración y exposición de interfaces. | — | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |

### 6. Arquitectura de integración y sistema multiagente

| Tarea | Subtarea | Diseñado | Ejecutada 1.ª versión | Ejecutada versión alternativa | Ejecutada VF | Inicio estimado | Fin estimado |
|:---|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| Definir una arquitectura complementaria a Odoo, con separación entre ERP, integración, orquestación, agentes, evaluación e interfaz. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Definir el flujo de activación Odoo Automation Rule → webhook → orquestador LangGraph. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Definir la API JSON-2 como interfaz de acceso de los agentes a Odoo mediante el ORM y los permisos del ERP. | — | [x] | [x] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Definir MCP como capa semántica y controlada entre los agentes y la API JSON-2. | — | [x] | [x] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Delimitar MCP como interfaz de herramientas y no como acceso directo a la base de datos. | — | [x] | [x] | [ ] | [ ] | 30/10/2026 | 15/03/2027 |
| Definir el servidor MCP único para la primera versión. | — | [x] | [x] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Definir el transporte Streamable HTTP. | — | [x] | [x] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Definir Tools como única primitiva MCP inicial. | — | [x] | [x] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Excluir Resources y Prompts del alcance inicial. | — | [x] | [x] | [ ] | [ ] | 30/10/2026 | 15/03/2027 |
| Definir la agrupación de herramientas por dominio funcional. | — | [x] | [x] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Definir el filtrado de herramientas disponibles para cada agente. | — | [x] | [x] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Definir la validación de autorización también en el servidor MCP. | — | [x] | [x] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Mantener los permisos de Odoo como control adicional. | — | [x] | [x] | [ ] | [ ] | 30/10/2026 | 15/03/2027 |
| Definir el cliente común `OdooAPIClient` para centralizar las llamadas a la API JSON-2. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Definir un catálogo inicial de herramientas de consulta por dominio funcional. | — | [x] | [x] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Contrastar el catálogo de herramientas MCP con los modelos, campos y relaciones reales de Odoo 19 y decidir qué herramientas serán compartidas o específicas de cada agente. | — | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Contrastar el catálogo de herramientas MCP con los modelos, campos y relaciones reales de Odoo 19 y decidir qué herramientas serán compartidas o específicas de cada agente. | Definir un único servidor MCP con herramientas agrupadas por dominio funcional y subconjuntos disponibles para cada agente. | [x] | [x] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Contrastar el catálogo de herramientas MCP con los modelos, campos y relaciones reales de Odoo 19 y decidir qué herramientas serán compartidas o específicas de cada agente. | Definir Tools como único elemento MCP de la primera versión, dejando Resources y Prompts fuera del alcance inicial. | [x] | [x] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Contrastar el catálogo de herramientas MCP con los modelos, campos y relaciones reales de Odoo 19 y decidir qué herramientas serán compartidas o específicas de cada agente. | Definir la integración de clientes MCP con LangGraph para descubrir y adaptar las herramientas al formato utilizado por los agentes. | [x] | [x] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Contrastar el catálogo de herramientas MCP con los modelos, campos y relaciones reales de Odoo 19 y decidir qué herramientas serán compartidas o específicas de cada agente. | Definir como criterio de autorización la combinación de filtrado de herramientas en LangGraph y validación adicional en el servidor MCP, con los permisos de Odoo como barrera adicional. | [x] | [x] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Concretar un mecanismo fiable de identificación del agente en cada petición MCP y evitar que pueda falsificarse desde los argumentos o instrucciones del agente. | — | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Verificar la integración del SDK MCP con LangGraph/LangChain y fijar versiones compatibles de las dependencias. | — | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 15/03/2027 |
| Implementar y probar el cliente MCP utilizado por los agentes y la adaptación de las herramientas al formato de LangGraph. | — | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Configurar la autenticación y el control de acceso entre los clientes MCP y el servidor desplegado mediante Streamable HTTP. | — | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 15/03/2027 |
| Concretar los contratos de entrada y salida, validación de parámetros, modelos, campos, filtros, límites de resultados, errores y autorización por agente; garantizar que el catálogo expuesto sea de solo lectura y no incluya operaciones de escritura. | — | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Concretar los contratos de entrada y salida, validación de parámetros, modelos, campos, filtros, límites de resultados, errores y autorización por agente; garantizar que el catálogo expuesto sea de solo lectura y no incluya operaciones de escritura. | Seleccionar el SDK oficial MCP para Python, Streamable HTTP como transporte y el despliegue del servidor como proceso/contenedor independiente. | [x] | [x] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Concretar los contratos de entrada y salida, validación de parámetros, modelos, campos, filtros, límites de resultados, errores y autorización por agente; garantizar que el catálogo expuesto sea de solo lectura y no incluya operaciones de escritura. | Definir la estrategia de versionado y compatibilidad de los contratos de las herramientas MCP. | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Implementar el servidor MCP en Python mediante el SDK oficial y desplegarlo como servicio independiente con Streamable HTTP. | — | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar las herramientas MCP de solo lectura, agrupadas por los dominios de Compras, Inventario, Fabricación y Ventas. | — | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar las herramientas MCP de solo lectura, agrupadas por los dominios de Compras, Inventario, Fabricación y Ventas. | Crear el módulo de servidor MCP y su punto de entrada. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar las herramientas MCP de solo lectura, agrupadas por los dominios de Compras, Inventario, Fabricación y Ventas. | Configurar el SDK oficial MCP para Python. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar las herramientas MCP de solo lectura, agrupadas por los dominios de Compras, Inventario, Fabricación y Ventas. | Registrar las herramientas de consulta del servidor. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar las herramientas MCP de solo lectura, agrupadas por los dominios de Compras, Inventario, Fabricación y Ventas. | Conectar las herramientas con `OdooAPIClient`. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar las herramientas MCP de solo lectura, agrupadas por los dominios de Compras, Inventario, Fabricación y Ventas. | Configurar el transporte Streamable HTTP. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar las herramientas MCP de solo lectura, agrupadas por los dominios de Compras, Inventario, Fabricación y Ventas. | Configurar host, puerto y parámetros de despliegue. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar las herramientas MCP de solo lectura, agrupadas por los dominios de Compras, Inventario, Fabricación y Ventas. | Añadir comprobación de salud y logs del servicio. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar las herramientas MCP de solo lectura, agrupadas por los dominios de Compras, Inventario, Fabricación y Ventas. | Desplegar el servidor como proceso o contenedor independiente. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar las herramientas MCP de solo lectura, agrupadas por los dominios de Compras, Inventario, Fabricación y Ventas. | Comprobar el descubrimiento de herramientas desde un cliente MCP. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar y probar `OdooAPIClient`. | — | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar y probar `OdooAPIClient`. | Definir la configuración del endpoint, base de datos y credenciales. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar y probar `OdooAPIClient`. | Cargar secretos desde variables de entorno o mecanismo seguro equivalente. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar y probar `OdooAPIClient`. | Implementar el cliente HTTP y la autenticación JSON-2. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar y probar `OdooAPIClient`. | Implementar la invocación genérica de métodos de modelos Odoo. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar y probar `OdooAPIClient`. | Implementar validación de parámetros y serialización JSON. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar y probar `OdooAPIClient`. | Implementar timeout y tratamiento de errores HTTP/API. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar y probar `OdooAPIClient`. | Implementar logs sin registrar credenciales ni datos sensibles. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar y probar `OdooAPIClient`. | Probar métodos de lectura con modelos de Compras. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar y probar `OdooAPIClient`. | Probar métodos de lectura con modelos de Inventario, Fabricación y Ventas. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar y probar `OdooAPIClient`. | Comprobar que el cliente no expone operaciones de escritura a los agentes. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar y probar `OdooAPIClient`. | Definir LangGraph como orquestador central y gestor del flujo de investigación. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar y probar `OdooAPIClient`. | Definir el estado compartido de la investigación. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar y probar `OdooAPIClient`. | Definir los nodos principales del grafo. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar y probar `OdooAPIClient`. | Definir las transiciones entre recepción, clasificación, investigación y consolidación. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar y probar `OdooAPIClient`. | Definir el routing desde el orquestador hacia los agentes especializados. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar y probar `OdooAPIClient`. | Definir qué tareas pueden ejecutarse en paralelo y cuáles requieren secuenciación. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar y probar `OdooAPIClient`. | Definir la agregación de resultados de los agentes. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar y probar `OdooAPIClient`. | Definir las condiciones de finalización y los límites de iteración. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar y probar `OdooAPIClient`. | Definir el tratamiento de errores y resultados parciales. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar y probar `OdooAPIClient`. | Definir la arquitectura en estrella: los agentes no se comunican directamente y devuelven sus resultados al orquestador. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar y probar `OdooAPIClient`. | Definir la recepción del evento, inicialización del estado, selección de agentes, coordinación e integración de resultados. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar y probar `OdooAPIClient`. | Definir los cuatro agentes especializados: PurchaseAgent, InventoryAgent, ManufacturingAgent y SalesAgent. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar y probar `OdooAPIClient`. | Definir las responsabilidades funcionales y límites de cada agente. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar PurchaseAgent. | — | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar PurchaseAgent. | Definir el objetivo y los límites funcionales de PurchaseAgent. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar PurchaseAgent. | Identificar las entidades de Compras que debe consultar. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar PurchaseAgent. | Seleccionar las herramientas MCP permitidas para el agente. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar PurchaseAgent. | Definir las preguntas de investigación sobre pedidos, proveedores, plazos y recepciones. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar PurchaseAgent. | Definir el contrato de entrada del agente. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar PurchaseAgent. | Definir el esquema JSON de salida y sus evidencias. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar PurchaseAgent. | Implementar la invocación del modelo LLM. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar PurchaseAgent. | Implementar la consulta de herramientas MCP. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar PurchaseAgent. | Validar el resultado contra el esquema de salida. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar PurchaseAgent. | Probar el agente con consultas conocidas y resultados esperados. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar InventoryAgent. | — | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar InventoryAgent. | Definir el objetivo y los límites funcionales de InventoryAgent. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar InventoryAgent. | Identificar las entidades de inventario que debe consultar. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar InventoryAgent. | Seleccionar las herramientas MCP permitidas para el agente. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar InventoryAgent. | Definir el análisis de stock físico, disponible, reservado y previsto. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar InventoryAgent. | Definir el análisis de ubicaciones, movimientos, lotes y caducidades. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar InventoryAgent. | Definir el contrato de entrada y el esquema JSON de salida. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar InventoryAgent. | Implementar la invocación del modelo LLM. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar InventoryAgent. | Implementar la consulta de herramientas MCP. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar InventoryAgent. | Validar el resultado y la procedencia de las evidencias. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar InventoryAgent. | Probar el agente con consultas conocidas y resultados esperados. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar ManufacturingAgent. | — | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar ManufacturingAgent. | Definir el objetivo y los límites funcionales de ManufacturingAgent. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar ManufacturingAgent. | Identificar las entidades de fabricación que debe consultar. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar ManufacturingAgent. | Seleccionar las herramientas MCP permitidas para el agente. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar ManufacturingAgent. | Definir el análisis de listas de materiales y necesidades de componentes. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar ManufacturingAgent. | Definir el análisis de órdenes de fabricación, estados y fechas. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar ManufacturingAgent. | Definir cómo relacionar faltantes de componentes con órdenes afectadas. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar ManufacturingAgent. | Definir el contrato de entrada y el esquema JSON de salida. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar ManufacturingAgent. | Implementar la invocación del modelo LLM. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar ManufacturingAgent. | Implementar la consulta de herramientas MCP. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar ManufacturingAgent. | Validar el resultado y probarlo con datos de referencia. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar SalesAgent. | — | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar SalesAgent. | Definir el objetivo y los límites funcionales de SalesAgent. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar SalesAgent. | Identificar las entidades de Ventas que debe consultar. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar SalesAgent. | Seleccionar las herramientas MCP permitidas para el agente. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar SalesAgent. | Definir el análisis de pedidos, líneas, cantidades y fechas comprometidas. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar SalesAgent. | Definir cómo relacionar las restricciones de suministro con los compromisos comerciales. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar SalesAgent. | Definir el contrato de entrada y el esquema JSON de salida. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar SalesAgent. | Implementar la invocación del modelo LLM. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar SalesAgent. | Implementar la consulta de herramientas MCP. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar e implementar SalesAgent. | Validar el resultado y probarlo con datos de referencia. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Concretar los modelos por agente, el versionado y las pruebas de prompts, los contratos JSON de salida y el tratamiento de contradicciones entre agentes o consultas. | — | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Concretar los modelos por agente, el versionado y las pruebas de prompts, los contratos JSON de salida y el tratamiento de contradicciones entre agentes o consultas. | Definir el objeto consolidado `IncidentAnalysis` como resultado de la investigación. | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Concretar los modelos por agente, el versionado y las pruebas de prompts, los contratos JSON de salida y el tratamiento de contradicciones entre agentes o consultas. | Definir los metadatos e identificadores de la investigación. | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Concretar los modelos por agente, el versionado y las pruebas de prompts, los contratos JSON de salida y el tratamiento de contradicciones entre agentes o consultas. | Definir el resumen de la incidencia y su clasificación. | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Concretar los modelos por agente, el versionado y las pruebas de prompts, los contratos JSON de salida y el tratamiento de contradicciones entre agentes o consultas. | Definir la estructura de resultados por agente y dominio funcional. | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Concretar los modelos por agente, el versionado y las pruebas de prompts, los contratos JSON de salida y el tratamiento de contradicciones entre agentes o consultas. | Definir la estructura común de evidencias y su procedencia. | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Concretar los modelos por agente, el versionado y las pruebas de prompts, los contratos JSON de salida y el tratamiento de contradicciones entre agentes o consultas. | Definir hechos verificados, inferencias y estimaciones como tipos diferenciados. | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Concretar los modelos por agente, el versionado y las pruebas de prompts, los contratos JSON de salida y el tratamiento de contradicciones entre agentes o consultas. | Definir conclusiones, impactos y propuestas de actuación. | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Concretar los modelos por agente, el versionado y las pruebas de prompts, los contratos JSON de salida y el tratamiento de contradicciones entre agentes o consultas. | Definir referencias a consultas, registros Odoo y trazas. | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Concretar los modelos por agente, el versionado y las pruebas de prompts, los contratos JSON de salida y el tratamiento de contradicciones entre agentes o consultas. | Definir estados, timestamps y versión del análisis. | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Concretar el esquema de `IncidentAnalysis`, sus bloques, relaciones y ciclo de vida. | — | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Concretar el esquema de `IncidentAnalysis`, sus bloques, relaciones y ciclo de vida. | Definir el Agent Harness para gestionar contexto, ciclo de vida de agentes, interacciones LLM/tools, permisos, límites y condiciones de parada. | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Implementar el Agent Harness. | — | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar el Agent Harness. | Definir guardrails para validar parámetros y resultados, limitar herramientas, gestionar errores y reintentos y prevenir prompt injection. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar y probar los guardrails y las validaciones deterministas. | — | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar y probar los guardrails y las validaciones deterministas. | Definir la gestión de errores, excepciones, límites de ejecución, iteraciones y reintentos. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Concretar el servicio definitivo de recepción del webhook, el papel de FastAPI y su despliegue. | — | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Definir la identidad y los permisos del usuario técnico de Odoo, la consulta en tiempo real frente al uso de caché y el tratamiento de cambios en los datos durante una investigación. | — | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Definir cómo se separarán los procesos y servicios de FastAPI, LangGraph y el servidor MCP, incluyendo sus interfaces de comunicación. | — | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Especificar el evento concreto de Odoo que iniciará la investigación y el contrato del webhook: payload, validaciones, autenticación e identificador del evento. | — | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Especificar el evento concreto de Odoo que iniciará la investigación y el contrato del webhook: payload, validaciones, autenticación e identificador del evento. | Seleccionar el modelo y evento de Odoo que actuará como disparador. | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Especificar el evento concreto de Odoo que iniciará la investigación y el contrato del webhook: payload, validaciones, autenticación e identificador del evento. | Definir las condiciones de la Automation Rule. | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Especificar el evento concreto de Odoo que iniciará la investigación y el contrato del webhook: payload, validaciones, autenticación e identificador del evento. | Definir los campos mínimos del payload. | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Especificar el evento concreto de Odoo que iniciará la investigación y el contrato del webhook: payload, validaciones, autenticación e identificador del evento. | Definir un identificador único del evento para deduplicación. | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Especificar el evento concreto de Odoo que iniciará la investigación y el contrato del webhook: payload, validaciones, autenticación e identificador del evento. | Definir autenticación y validación de origen del webhook. | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Especificar el evento concreto de Odoo que iniciará la investigación y el contrato del webhook: payload, validaciones, autenticación e identificador del evento. | Definir validación de tipos, campos obligatorios y valores permitidos. | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Especificar el evento concreto de Odoo que iniciará la investigación y el contrato del webhook: payload, validaciones, autenticación e identificador del evento. | Definir respuestas HTTP ante recepción válida o inválida. | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Especificar el evento concreto de Odoo que iniciará la investigación y el contrato del webhook: payload, validaciones, autenticación e identificador del evento. | Definir tratamiento de eventos repetidos o fuera de orden. | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Especificar el evento concreto de Odoo que iniciará la investigación y el contrato del webhook: payload, validaciones, autenticación e identificador del evento. | Definir la relación entre el identificador del evento de Odoo y el identificador de investigación generado por LangGraph. | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Definir los criterios de routing de LangGraph, la selección de agentes, las condiciones de paralelismo y secuenciación, los límites de iteración y las condiciones de cierre. | — | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Definir los criterios de routing de LangGraph, la selección de agentes, las condiciones de paralelismo y secuenciación, los límites de iteración y las condiciones de cierre. | Definir las señales del estado que determinan qué agentes deben activarse. | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Definir los criterios de routing de LangGraph, la selección de agentes, las condiciones de paralelismo y secuenciación, los límites de iteración y las condiciones de cierre. | Definir la correspondencia entre nivel de complejidad y agentes requeridos. | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Definir los criterios de routing de LangGraph, la selección de agentes, las condiciones de paralelismo y secuenciación, los límites de iteración y las condiciones de cierre. | Definir qué agentes pueden ejecutarse en paralelo. | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Definir los criterios de routing de LangGraph, la selección de agentes, las condiciones de paralelismo y secuenciación, los límites de iteración y las condiciones de cierre. | Definir dependencias que obligan a secuenciar agentes. | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Definir los criterios de routing de LangGraph, la selección de agentes, las condiciones de paralelismo y secuenciación, los límites de iteración y las condiciones de cierre. | Definir cómo se gestionan resultados parciales y fallos de un agente. | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Definir los criterios de routing de LangGraph, la selección de agentes, las condiciones de paralelismo y secuenciación, los límites de iteración y las condiciones de cierre. | Definir cuándo se repite una investigación o consulta. | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Definir los criterios de routing de LangGraph, la selección de agentes, las condiciones de paralelismo y secuenciación, los límites de iteración y las condiciones de cierre. | Definir un máximo de iteraciones y reintentos. | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Definir los criterios de routing de LangGraph, la selección de agentes, las condiciones de paralelismo y secuenciación, los límites de iteración y las condiciones de cierre. | Definir condiciones de cierre normal, error y resultado inconcluso. | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 31/01/2027 |
| Implementar la recepción real de eventos mediante Automation Rules y webhooks. | — | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar la recepción real de eventos mediante Automation Rules y webhooks. | Configurar la Automation Rule en Odoo. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar la recepción real de eventos mediante Automation Rules y webhooks. | Configurar la URL y el método HTTP del webhook. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar la recepción real de eventos mediante Automation Rules y webhooks. | Implementar el endpoint receptor. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar la recepción real de eventos mediante Automation Rules y webhooks. | Validar autenticación y estructura del payload. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar la recepción real de eventos mediante Automation Rules y webhooks. | Registrar el identificador de evento y evitar duplicados. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar la recepción real de eventos mediante Automation Rules y webhooks. | Responder al evento sin bloquear innecesariamente el proceso de Odoo. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar la recepción real de eventos mediante Automation Rules y webhooks. | Probar la recepción con un evento válido. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar la recepción real de eventos mediante Automation Rules y webhooks. | Probar payloads inválidos, repetidos y fallos de conectividad. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Integrar el flujo completo de evento, orquestador, agentes, herramientas y consolidación. | — | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |

### 7. Jev, razonamiento estructurado y gestión del estado

| Tarea | Subtarea | Diseñado | Ejecutada 1.ª versión | Ejecutada versión alternativa | Ejecutada VF | Inicio estimado | Fin estimado |
|:---|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| Definir Jev como mecanismo de evaluación/decisión estructurada, no como agente de investigación ni como evaluador de calidad final. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Definir Jev Choice para clasificar preliminarmente la incidencia en uno de los cinco niveles. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Definir que Choice no sustituye el routing ni la selección de agentes, que corresponden a LangGraph. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Definir Jev Score para estimaciones probabilísticas sobre consecuencias concretas una vez recopilada la información. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Definir cómo incorporar las respuestas estructuradas de Jev al estado y al análisis consolidado, distinguiéndolas de hechos verificados. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Seleccionar y configurar los modelos LLM y concretar proveedor, parámetros, formatos y costes. | — | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 15/02/2027 |
| Seleccionar y configurar los modelos LLM y concretar proveedor, parámetros, formatos y costes. | Elaborar la comparativa de plataformas para desplegar y consumir modelos LLM, diferenciando modelos, plataformas de inferencia, runtimes y gateways. | [x] | [x] | [ ] | [ ] | 27/12/2026 | 15/02/2027 |
| Seleccionar y configurar los modelos LLM y concretar proveedor, parámetros, formatos y costes. | Documentar y comparar las alternativas de hyperscalers (AWS, Azure y Google Cloud), Hugging Face, proveedores especializados, agregadores, APIs directas y serving autogestionado. | [x] | [x] | [ ] | [ ] | 27/12/2026 | 15/02/2027 |
| Seleccionar y configurar los modelos LLM y concretar proveedor, parámetros, formatos y costes. | Definir criterios de comparación que incluyan coste total, calidad de inferencia, privacidad, latencia, disponibilidad, cuotas, SLA y esfuerzo de operación. | [x] | [x] | [ ] | [ ] | 27/12/2026 | 15/02/2027 |
| Seleccionar y configurar los modelos LLM y concretar proveedor, parámetros, formatos y costes. | Elaborar una shortlist inicial de plataformas candidatas, manteniendo la selección definitiva pendiente de pruebas y validación. | [x] | [x] | [ ] | [ ] | 27/12/2026 | 15/02/2027 |
| Seleccionar las plataformas y modelos candidatos para una comparación experimental homogénea. | — | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 15/02/2027 |
| Seleccionar las plataformas y modelos candidatos para una comparación experimental homogénea. | Seleccionar modelos candidatos por capacidad y tamaño. | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 15/02/2027 |
| Seleccionar las plataformas y modelos candidatos para una comparación experimental homogénea. | Seleccionar plataformas de inferencia compatibles con los modelos. | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 15/02/2027 |
| Seleccionar las plataformas y modelos candidatos para una comparación experimental homogénea. | Identificar alternativas gestionadas y autogestionadas comparables. | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 15/02/2027 |
| Seleccionar las plataformas y modelos candidatos para una comparación experimental homogénea. | Comprobar disponibilidad de API, formatos estructurados y límites de contexto. | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 15/02/2027 |
| Seleccionar las plataformas y modelos candidatos para una comparación experimental homogénea. | Comprobar condiciones de acceso, cuotas y precios publicados. | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 15/02/2027 |
| Seleccionar las plataformas y modelos candidatos para una comparación experimental homogénea. | Fijar versiones y parámetros de cada modelo candidato. | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 15/02/2027 |
| Seleccionar las plataformas y modelos candidatos para una comparación experimental homogénea. | Documentar exclusiones y motivos de selección. | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 15/02/2027 |
| Diseñar y ejecutar un benchmark con las mismas incidencias, prompts, parámetros y condiciones de carga para las alternativas seleccionadas. | — | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 25/04/2027 |
| Diseñar y ejecutar un benchmark con las mismas incidencias, prompts, parámetros y condiciones de carga para las alternativas seleccionadas. | Preparar un conjunto fijo de casos de prueba representativos. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 25/04/2027 |
| Diseñar y ejecutar un benchmark con las mismas incidencias, prompts, parámetros y condiciones de carga para las alternativas seleccionadas. | Congelar las versiones de prompts y esquemas de salida. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 25/04/2027 |
| Diseñar y ejecutar un benchmark con las mismas incidencias, prompts, parámetros y condiciones de carga para las alternativas seleccionadas. | Fijar parámetros de inferencia comunes cuando sean comparables. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 25/04/2027 |
| Diseñar y ejecutar un benchmark con las mismas incidencias, prompts, parámetros y condiciones de carga para las alternativas seleccionadas. | Definir el número de repeticiones por caso y plataforma. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 25/04/2027 |
| Diseñar y ejecutar un benchmark con las mismas incidencias, prompts, parámetros y condiciones de carga para las alternativas seleccionadas. | Definir condiciones de concurrencia y carga. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 25/04/2027 |
| Diseñar y ejecutar un benchmark con las mismas incidencias, prompts, parámetros y condiciones de carga para las alternativas seleccionadas. | Registrar tokens de entrada y salida por llamada. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 25/04/2027 |
| Diseñar y ejecutar un benchmark con las mismas incidencias, prompts, parámetros y condiciones de carga para las alternativas seleccionadas. | Registrar latencia y errores por llamada. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 25/04/2027 |
| Diseñar y ejecutar un benchmark con las mismas incidencias, prompts, parámetros y condiciones de carga para las alternativas seleccionadas. | Evaluar validez estructural y calidad de las respuestas. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 25/04/2027 |
| Diseñar y ejecutar un benchmark con las mismas incidencias, prompts, parámetros y condiciones de carga para las alternativas seleccionadas. | Consolidar resultados por modelo, plataforma y escenario. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 25/04/2027 |
| Diseñar y ejecutar un benchmark con las mismas incidencias, prompts, parámetros y condiciones de carga para las alternativas seleccionadas. | Documentar limitaciones de comparabilidad entre proveedores. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 25/04/2027 |
| Calcular el coste total por investigación, incluyendo tokens, llamadas, reintentos, infraestructura y otros costes aplicables. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Calcular el coste total por investigación, incluyendo tokens, llamadas, reintentos, infraestructura y otros costes aplicables. | Definir el método de cálculo de coste de tokens de entrada. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Calcular el coste total por investigación, incluyendo tokens, llamadas, reintentos, infraestructura y otros costes aplicables. | Definir el método de cálculo de coste de tokens de salida. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Calcular el coste total por investigación, incluyendo tokens, llamadas, reintentos, infraestructura y otros costes aplicables. | Contabilizar llamadas por agente y por investigación. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Calcular el coste total por investigación, incluyendo tokens, llamadas, reintentos, infraestructura y otros costes aplicables. | Contabilizar reintentos y llamadas fallidas facturables. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Calcular el coste total por investigación, incluyendo tokens, llamadas, reintentos, infraestructura y otros costes aplicables. | Incluir costes de infraestructura o endpoints dedicados cuando proceda. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Calcular el coste total por investigación, incluyendo tokens, llamadas, reintentos, infraestructura y otros costes aplicables. | Calcular coste por llamada, por agente y por investigación completa. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Calcular el coste total por investigación, incluyendo tokens, llamadas, reintentos, infraestructura y otros costes aplicables. | Documentar componentes de coste no cuantificables o no publicados. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Comparar latencia, disponibilidad observada, límites de uso y comportamiento ante errores bajo condiciones equivalentes. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Comparar latencia, disponibilidad observada, límites de uso y comportamiento ante errores bajo condiciones equivalentes. | Medir latencia individual de cada llamada. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Comparar latencia, disponibilidad observada, límites de uso y comportamiento ante errores bajo condiciones equivalentes. | Calcular percentiles P50, P95 y P99. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Comparar latencia, disponibilidad observada, límites de uso y comportamiento ante errores bajo condiciones equivalentes. | Medir duración total de cada investigación. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Comparar latencia, disponibilidad observada, límites de uso y comportamiento ante errores bajo condiciones equivalentes. | Registrar errores HTTP, errores del proveedor y timeouts. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Comparar latencia, disponibilidad observada, límites de uso y comportamiento ante errores bajo condiciones equivalentes. | Registrar rate limits y respuestas de cuota excedida. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Comparar latencia, disponibilidad observada, límites de uso y comportamiento ante errores bajo condiciones equivalentes. | Medir disponibilidad observada durante la ventana de pruebas. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Comparar latencia, disponibilidad observada, límites de uso y comportamiento ante errores bajo condiciones equivalentes. | Comparar recuperación ante errores y reintentos. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Comparar latencia, disponibilidad observada, límites de uso y comportamiento ante errores bajo condiciones equivalentes. | Separar resultados observados de garantías SLA contractuales. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Evaluar documentalmente privacidad, residencia, retención, uso de datos, SLA y condiciones contractuales de cada alternativa. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Estimar el esfuerzo de operación y mantenimiento de las alternativas gestionadas y autogestionadas. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Validar técnicamente las integraciones y la semántica de Choice, Score y Noul en Laya y, si procede, su compatibilidad con el contrato de Jev. | — | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 25/04/2027 |
| Concretar los valores y descripciones de Choice, la revisión de la clasificación inicial y su versionado, así como las preguntas estándar de Score y la presentación de estimaciones inciertas. | — | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Concretar los valores y descripciones de Choice, la revisión de la clasificación inicial y su versionado, así como las preguntas estándar de Score y la presentación de estimaciones inciertas. | Definir las cinco categorías de Choice y sus descripciones. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Concretar los valores y descripciones de Choice, la revisión de la clasificación inicial y su versionado, así como las preguntas estándar de Score y la presentación de estimaciones inciertas. | Definir los criterios que distinguen niveles adyacentes. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Concretar los valores y descripciones de Choice, la revisión de la clasificación inicial y su versionado, así como las preguntas estándar de Score y la presentación de estimaciones inciertas. | Definir el formato estructurado de la clasificación. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Concretar los valores y descripciones de Choice, la revisión de la clasificación inicial y su versionado, así como las preguntas estándar de Score y la presentación de estimaciones inciertas. | Definir cómo se registra la confianza o incertidumbre de Choice. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Concretar los valores y descripciones de Choice, la revisión de la clasificación inicial y su versionado, así como las preguntas estándar de Score y la presentación de estimaciones inciertas. | Definir cuándo puede revisarse una clasificación inicial. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Concretar los valores y descripciones de Choice, la revisión de la clasificación inicial y su versionado, así como las preguntas estándar de Score y la presentación de estimaciones inciertas. | Definir el versionado de clasificaciones y sus motivos de cambio. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Concretar los valores y descripciones de Choice, la revisión de la clasificación inicial y su versionado, así como las preguntas estándar de Score y la presentación de estimaciones inciertas. | Definir las preguntas estándar de Score. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Concretar los valores y descripciones de Choice, la revisión de la clasificación inicial y su versionado, así como las preguntas estándar de Score y la presentación de estimaciones inciertas. | Definir escalas, unidades y horizontes temporales de las estimaciones. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Concretar los valores y descripciones de Choice, la revisión de la clasificación inicial y su versionado, así como las preguntas estándar de Score y la presentación de estimaciones inciertas. | Definir cómo se presentan probabilidades, supuestos e incertidumbre. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Concretar los valores y descripciones de Choice, la revisión de la clasificación inicial y su versionado, así como las preguntas estándar de Score y la presentación de estimaciones inciertas. | Separar explícitamente estimaciones de hechos verificados. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 19/12/2026 |
| Validar la compatibilidad de las versiones de Python, FastAPI, LangGraph y SDK MCP; fijar las versiones de las dependencias y generar el lockfile reproducible del proyecto. | — | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 15/02/2027 |
| Decidir si la inferencia se consumirá mediante APIs gestionadas o endpoints dedicados y si se necesita LiteLLM u otra capa de gateway desde la primera iteración. | — | [ ] | [ ] | [ ] | [ ] | 27/12/2026 | 15/02/2027 |
| Decidir si la inferencia se consumirá mediante APIs gestionadas o endpoints dedicados y si se necesita LiteLLM u otra capa de gateway desde la primera iteración. | Definir el estado compartido de la investigación y la información que contiene. | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 15/02/2027 |
| Decidir si la inferencia se consumirá mediante APIs gestionadas o endpoints dedicados y si se necesita LiteLLM u otra capa de gateway desde la primera iteración. | Enumerar los campos obligatorios del estado inicial. | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 15/02/2027 |
| Decidir si la inferencia se consumirá mediante APIs gestionadas o endpoints dedicados y si se necesita LiteLLM u otra capa de gateway desde la primera iteración. | Definir los campos de clasificación y contexto de la incidencia. | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 15/02/2027 |
| Decidir si la inferencia se consumirá mediante APIs gestionadas o endpoints dedicados y si se necesita LiteLLM u otra capa de gateway desde la primera iteración. | Definir los campos de resultados parciales de cada agente. | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 15/02/2027 |
| Decidir si la inferencia se consumirá mediante APIs gestionadas o endpoints dedicados y si se necesita LiteLLM u otra capa de gateway desde la primera iteración. | Definir los campos de errores, reintentos y estado de ejecución. | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 15/02/2027 |
| Decidir si la inferencia se consumirá mediante APIs gestionadas o endpoints dedicados y si se necesita LiteLLM u otra capa de gateway desde la primera iteración. | Definir cómo se agregan resultados sin comunicación directa entre agentes. | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 15/02/2027 |
| Decidir si la inferencia se consumirá mediante APIs gestionadas o endpoints dedicados y si se necesita LiteLLM u otra capa de gateway desde la primera iteración. | Definir qué datos deben persistirse para reanudar la ejecución. | [x] | [ ] | [ ] | [ ] | 27/12/2026 | 15/02/2027 |
| Concretar el esquema técnico del estado de LangGraph, sus campos, estructura, transiciones y datos necesarios para reanudar una investigación. | — | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Decidir el mecanismo de persistencia y recuperación del estado, incluidos los posibles checkpoints de LangGraph. | — | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 25/04/2027 |
| Decidir el mecanismo de persistencia y recuperación del estado, incluidos los posibles checkpoints de LangGraph. | Identificar qué información debe sobrevivir a la finalización de un proceso. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 25/04/2027 |
| Decidir el mecanismo de persistencia y recuperación del estado, incluidos los posibles checkpoints de LangGraph. | Comparar persistencia de checkpoints y persistencia del resultado de negocio. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 25/04/2027 |
| Decidir el mecanismo de persistencia y recuperación del estado, incluidos los posibles checkpoints de LangGraph. | Definir el identificador de thread de LangGraph por investigación. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 25/04/2027 |
| Decidir el mecanismo de persistencia y recuperación del estado, incluidos los posibles checkpoints de LangGraph. | Definir el punto de creación de checkpoints. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 25/04/2027 |
| Decidir el mecanismo de persistencia y recuperación del estado, incluidos los posibles checkpoints de LangGraph. | Definir cómo reanudar una ejecución interrumpida. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 25/04/2027 |
| Decidir el mecanismo de persistencia y recuperación del estado, incluidos los posibles checkpoints de LangGraph. | Definir cómo evitar repetir efectos o consultas al reanudar. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 25/04/2027 |
| Decidir el mecanismo de persistencia y recuperación del estado, incluidos los posibles checkpoints de LangGraph. | Definir política de retención y limpieza de checkpoints. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 25/04/2027 |
| Decidir el mecanismo de persistencia y recuperación del estado, incluidos los posibles checkpoints de LangGraph. | Probar recuperación desde un checkpoint. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 25/04/2027 |
| Diseñar la base independiente `agentic_db` para persistir `IncidentAnalysis`. | — | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar la base independiente `agentic_db` para persistir `IncidentAnalysis`. | Definir el motor y versión de base de datos. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar la base independiente `agentic_db` para persistir `IncidentAnalysis`. | Definir el esquema lógico de persistencia. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar la base independiente `agentic_db` para persistir `IncidentAnalysis`. | Definir tablas o colecciones para investigaciones y resultados. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar la base independiente `agentic_db` para persistir `IncidentAnalysis`. | Definir claves primarias, índices y relaciones. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar la base independiente `agentic_db` para persistir `IncidentAnalysis`. | Definir conexión segura desde los servicios de la POC. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar la base independiente `agentic_db` para persistir `IncidentAnalysis`. | Definir migraciones y versionado del esquema. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Diseñar la base independiente `agentic_db` para persistir `IncidentAnalysis`. | Definir copias de seguridad y recuperación para el entorno experimental. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Definir el esquema, ciclo de vida, retención y relación de `IncidentAnalysis` con Odoo y las trazas. | — | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 18/04/2027 |
| Implementar la persistencia y recuperación de investigaciones. | — | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 25/04/2027 |
| Implementar la persistencia y recuperación de investigaciones. | Definir qué información se conserva para trazabilidad: consultas, evidencias, resultados, inferencias, justificaciones y procedencia. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 25/04/2027 |
| Implementar la persistencia y recuperación de investigaciones. | Excluir el almacenamiento del razonamiento interno de los modelos (*Chain of Thought*). | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 25/04/2027 |

### 8. Observabilidad, interfaz y supervisión humana

| Tarea | Subtarea | Diseñado | Ejecutada 1.ª versión | Ejecutada versión alternativa | Ejecutada VF | Inicio estimado | Fin estimado |
|:---|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| Seleccionar OpenTelemetry como tecnología de observabilidad. | — | [x] | [ ] | [ ] | [ ] | 19/12/2026 | 17/01/2027 |
| Identificar los componentes que generarán telemetría. | — | [x] | [ ] | [ ] | [ ] | 19/12/2026 | 17/01/2027 |
| Definir una traza por investigación y la correlación entre servicios. | — | [x] | [ ] | [ ] | [ ] | 19/12/2026 | 17/01/2027 |
| Definir spans para webhook, orquestador, agentes, MCP y llamadas a Odoo. | — | [x] | [ ] | [ ] | [ ] | 19/12/2026 | 17/01/2027 |
| Definir spans o eventos para llamadas a modelos LLM. | — | [x] | [ ] | [ ] | [ ] | 19/12/2026 | 17/01/2027 |
| Definir métricas de duración, tokens, llamadas, errores y reintentos. | — | [x] | [ ] | [ ] | [ ] | 19/12/2026 | 17/01/2027 |
| Definir logs operativos correlacionados con el identificador de investigación. | — | [x] | [ ] | [ ] | [ ] | 19/12/2026 | 17/01/2027 |
| Definir el filtrado de secretos, prompts sensibles y datos personales. | — | [ ] | [ ] | [ ] | [ ] | 21/02/2027 | 21/03/2027 |
| Definir la instrumentación prevista del webhook, orquestador, agentes, MCP, API Odoo e interacciones LLM. | — | [x] | [ ] | [ ] | [ ] | 19/12/2026 | 17/01/2027 |
| Definir trazas, métricas, logs e identificador de correlación por investigación. | — | [x] | [ ] | [ ] | [ ] | 19/12/2026 | 17/01/2027 |
| Concretar atributos, eventos, propagación de contexto, retención y filtrado de información sensible. | — | [ ] | [ ] | [ ] | [ ] | 21/02/2027 | 21/03/2027 |
| Seleccionar y configurar el backend de OpenTelemetry para recibir, almacenar y consultar trazas, métricas y logs. | — | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Seleccionar y configurar el backend de OpenTelemetry para recibir, almacenar y consultar trazas, métricas y logs. | Ampliar el diseño de observabilidad para recoger métricas operativas de inferencia: consumo, coste estimado, latencia, disponibilidad, cuotas, errores y reintentos. | [x] | [x] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Seleccionar y configurar el backend de OpenTelemetry para recibir, almacenar y consultar trazas, métricas y logs. | Definir la comparación de latencia mediante percentiles P50, P95 y P99, además de medidas agregadas por llamada e investigación. | [x] | [x] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Seleccionar y configurar el backend de OpenTelemetry para recibir, almacenar y consultar trazas, métricas y logs. | Definir el contraste entre disponibilidad observada y SLA contractual, distinguiendo métricas de telemetría y compromisos del proveedor. | [x] | [x] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Seleccionar y configurar el backend de OpenTelemetry para recibir, almacenar y consultar trazas, métricas y logs. | Definir el registro de intervenciones manuales y tiempo dedicado como información complementaria para estimar el esfuerzo operativo. | [x] | [x] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Seleccionar y configurar el backend de OpenTelemetry para recibir, almacenar y consultar trazas, métricas y logs. | Definir la evaluación documental independiente de privacidad: retención, residencia, uso para entrenamiento, controles de acceso y garantías contractuales. | [x] | [x] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar la recogida y agregación de métricas operativas de inferencia y el cálculo de coste por llamada e investigación. | — | [x] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar la recogida y agregación de métricas operativas de inferencia y el cálculo de coste por llamada e investigación. | Instrumentar llamadas a modelos con identificador de proveedor y modelo. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar la recogida y agregación de métricas operativas de inferencia y el cálculo de coste por llamada e investigación. | Capturar tokens de entrada y salida cuando estén disponibles. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar la recogida y agregación de métricas operativas de inferencia y el cálculo de coste por llamada e investigación. | Capturar duración y resultado de cada llamada. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar la recogida y agregación de métricas operativas de inferencia y el cálculo de coste por llamada e investigación. | Capturar reintentos y errores. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar la recogida y agregación de métricas operativas de inferencia y el cálculo de coste por llamada e investigación. | Aplicar tarifas versionadas para estimar costes. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar la recogida y agregación de métricas operativas de inferencia y el cálculo de coste por llamada e investigación. | Agregar métricas por agente e investigación. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar la recogida y agregación de métricas operativas de inferencia y el cálculo de coste por llamada e investigación. | Verificar que los cálculos coinciden con registros de uso del proveedor cuando existan. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Incorporar métricas de cuotas, rate limits, disponibilidad observada y errores de proveedor, según la información expuesta por cada API. | — | [x] | [ ] | [ ] | [ ] | 19/12/2026 | 17/01/2027 |
| Definir un procedimiento homogéneo para contrastar métricas observadas con los SLA, cuotas y condiciones contractuales de cada proveedor. | — | [x] | [ ] | [ ] | [ ] | 19/12/2026 | 17/01/2027 |
| Definir y aplicar un procedimiento de evaluación de privacidad y tratamiento de datos para las plataformas candidatas. | — | [x] | [ ] | [ ] | [ ] | 21/02/2027 | 21/03/2027 |
| Concretar la instrumentación de Odoo, MCP y los clientes LLM, incluidos los atributos y eventos disponibles en cada integración y la propagación del contexto de correlación. | — | [ ] | [ ] | [ ] | [ ] | 19/12/2026 | 17/01/2027 |
| Implementar y validar la instrumentación OpenTelemetry. | — | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar la instrumentación OpenTelemetry. | Configurar el SDK OpenTelemetry en el servicio receptor. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar la instrumentación OpenTelemetry. | Configurar instrumentación del orquestador LangGraph. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar la instrumentación OpenTelemetry. | Instrumentar invocaciones de agentes. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar la instrumentación OpenTelemetry. | Instrumentar clientes MCP y llamadas a herramientas. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar la instrumentación OpenTelemetry. | Instrumentar peticiones a Odoo JSON-2. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar la instrumentación OpenTelemetry. | Instrumentar llamadas a proveedores LLM. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar la instrumentación OpenTelemetry. | Propagar el contexto de traza entre servicios. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar la instrumentación OpenTelemetry. | Exportar trazas y métricas al backend seleccionado. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar la instrumentación OpenTelemetry. | Verificar la correlación de una investigación de extremo a extremo. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar la instrumentación OpenTelemetry. | Comprobar que no se exportan secretos ni contenido sensible no necesario. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar la instrumentación OpenTelemetry. | Definir Streamlit como interfaz de la POC. | [x] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar la instrumentación OpenTelemetry. | Diseñar la presentación del estado de investigación, evidencias, consultas, conclusiones y propuestas. | [x] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar la instrumentación OpenTelemetry. | Definir la vista general de investigaciones. | [x] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar la instrumentación OpenTelemetry. | Definir la vista de detalle de una investigación. | [x] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar la instrumentación OpenTelemetry. | Definir la presentación del estado y progreso de ejecución. | [x] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar la instrumentación OpenTelemetry. | Definir la presentación de resultados por agente y dominio funcional. | [x] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar la instrumentación OpenTelemetry. | Definir el detalle de evidencias y su procedencia. | [x] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar la instrumentación OpenTelemetry. | Definir la presentación de conclusiones y propuestas. | [x] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar la instrumentación OpenTelemetry. | Definir la presentación diferenciada de resultados del juez y del optimizador. | [x] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar la instrumentación OpenTelemetry. | Definir estados vacíos, errores y resultados parciales. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar la instrumentación OpenTelemetry. | Diseñar la presentación diferenciada del análisis del orquestador, del LLM-as-a-Judge y del optimizador. | [x] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Concretar el alcance funcional de Streamlit: vistas, navegación, detalle de evidencias, estado de ejecución y presentación de resultados parciales y finales. | — | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Definir e implementar el registro de la decisión humana sobre las propuestas (aceptar, rechazar, modificar o aplazar), incluyendo responsable, fecha y justificación. | — | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar la interfaz Streamlit e integrarla con los resultados del sistema. | — | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar la interfaz Streamlit e integrarla con los resultados del sistema. | Crear la aplicación Streamlit y su punto de entrada. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar la interfaz Streamlit e integrarla con los resultados del sistema. | Implementar la consulta de investigaciones persistidas. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar la interfaz Streamlit e integrarla con los resultados del sistema. | Implementar la vista de listado y selección de investigación. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar la interfaz Streamlit e integrarla con los resultados del sistema. | Implementar la vista de detalle y estado de ejecución. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar la interfaz Streamlit e integrarla con los resultados del sistema. | Mostrar resultados por agente y dominio. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar la interfaz Streamlit e integrarla con los resultados del sistema. | Mostrar evidencias con referencias a su origen. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar la interfaz Streamlit e integrarla con los resultados del sistema. | Mostrar conclusiones y propuestas. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar la interfaz Streamlit e integrarla con los resultados del sistema. | Mostrar por separado resultados del juez y del optimizador. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar la interfaz Streamlit e integrarla con los resultados del sistema. | Mostrar errores, advertencias y resultados incompletos. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar la interfaz Streamlit e integrarla con los resultados del sistema. | Probar la interfaz con datos de ejemplo y con una investigación real. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar la interfaz Streamlit e integrarla con los resultados del sistema. | Definir la revisión humana de las conclusiones y propuestas antes de cualquier decisión con impacto. | [x] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar la interfaz Streamlit e integrarla con los resultados del sistema. | Mantener la POC en modo de consulta: los agentes no ejecutan modificaciones ni transacciones en Odoo. | [x] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar la interfaz Streamlit e integrarla con los resultados del sistema. | Definir la posible evolución de interfaz React + Node.js + AG-UI, fuera del alcance inicial. | [x] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |

### 9. Evaluación experimental

| Tarea | Subtarea | Diseñado | Ejecutada 1.ª versión | Ejecutada versión alternativa | Ejecutada VF | Inicio estimado | Fin estimado |
|:---|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| Definir un diseño experimental con un único tipo de incidencia y cinco niveles de complejidad creciente. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir condiciones iniciales, datos de referencia y resultados esperados por nivel. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir `ground truth` y `reference paths` para contrastar consultas, evidencias, relaciones y conclusiones. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir la evaluación técnica del comportamiento del sistema: selección de agentes, herramientas, consultas, errores, reintentos y coordinación. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir el análisis de latencia, duración, llamadas y recursos como información complementaria, sin recuperar los KPI descartados. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Diseñar el LLM-as-a-Judge como evaluador independiente del objeto `IncidentAnalysis`. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir el contrato de entrada del juez. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir la rúbrica y las instrucciones de evaluación. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir la escala de 0 a 2 para cada dimensión. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir los criterios de relevancia. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir los criterios de completitud semántica. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir los criterios de coherencia. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir los criterios de calidad de conclusiones. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir los criterios de fundamentación. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir el formato estructurado de salida y las justificaciones. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir cómo señalar omisiones, contradicciones y afirmaciones sin evidencia. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir las cinco dimensiones del juez: relevancia, completitud semántica, coherencia, calidad de conclusiones y fundamentación. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir la rúbrica inicial de 0 a 2 puntos por dimensión, máximo 10 y sin ponderaciones diferenciadas. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir la salida del juez con puntuaciones, justificaciones, omisiones, contradicciones y afirmaciones insuficientemente fundamentadas. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir el contraste de la rúbrica con revisión humana. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Determinar el número de ejecuciones por escenario y el procedimiento de revisión humana para analizar la estabilidad y el acuerdo con las evaluaciones del juez. | — | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Seleccionar y concretar la tecnología del LLM-as-a-Judge y del optimizador matemático, incluidos modelo, proveedor o solver/biblioteca, interfaces y formatos de intercambio. | — | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Seleccionar y concretar la tecnología del LLM-as-a-Judge y del optimizador matemático, incluidos modelo, proveedor o solver/biblioteca, interfaces y formatos de intercambio. | Diseñar el optimizador matemático como evaluador externo e independiente de las propuestas del orquestador. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Seleccionar y concretar la tecnología del LLM-as-a-Judge y del optimizador matemático, incluidos modelo, proveedor o solver/biblioteca, interfaces y formatos de intercambio. | Definir las variables de decisión. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Seleccionar y concretar la tecnología del LLM-as-a-Judge y del optimizador matemático, incluidos modelo, proveedor o solver/biblioteca, interfaces y formatos de intercambio. | Definir los parámetros de entrada procedentes de Odoo y del escenario. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Seleccionar y concretar la tecnología del LLM-as-a-Judge y del optimizador matemático, incluidos modelo, proveedor o solver/biblioteca, interfaces y formatos de intercambio. | Definir las restricciones de balance de inventario. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Seleccionar y concretar la tecnología del LLM-as-a-Judge y del optimizador matemático, incluidos modelo, proveedor o solver/biblioteca, interfaces y formatos de intercambio. | Definir las restricciones de recepción y disponibilidad temporal de salmón. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Seleccionar y concretar la tecnología del LLM-as-a-Judge y del optimizador matemático, incluidos modelo, proveedor o solver/biblioteca, interfaces y formatos de intercambio. | Definir las restricciones de consumo derivadas de las BoM. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Seleccionar y concretar la tecnología del LLM-as-a-Judge y del optimizador matemático, incluidos modelo, proveedor o solver/biblioteca, interfaces y formatos de intercambio. | Definir las restricciones de capacidad y calendario de fabricación. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Seleccionar y concretar la tecnología del LLM-as-a-Judge y del optimizador matemático, incluidos modelo, proveedor o solver/biblioteca, interfaces y formatos de intercambio. | Definir las restricciones de pedidos, cantidades y fechas comprometidas. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Seleccionar y concretar la tecnología del LLM-as-a-Judge y del optimizador matemático, incluidos modelo, proveedor o solver/biblioteca, interfaces y formatos de intercambio. | Definir el primer objetivo lexicográfico: minimizar incumplimientos/retrasos comerciales. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Seleccionar y concretar la tecnología del LLM-as-a-Judge y del optimizador matemático, incluidos modelo, proveedor o solver/biblioteca, interfaces y formatos de intercambio. | Definir el segundo objetivo lexicográfico: minimizar costes adicionales. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Seleccionar y concretar la tecnología del LLM-as-a-Judge y del optimizador matemático, incluidos modelo, proveedor o solver/biblioteca, interfaces y formatos de intercambio. | Definir el tercer objetivo lexicográfico: minimizar desviaciones de fabricación. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Seleccionar y concretar la tecnología del LLM-as-a-Judge y del optimizador matemático, incluidos modelo, proveedor o solver/biblioteca, interfaces y formatos de intercambio. | Definir el tratamiento de propuestas no formalizables como no evaluables. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Seleccionar y concretar la tecnología del LLM-as-a-Judge y del optimizador matemático, incluidos modelo, proveedor o solver/biblioteca, interfaces y formatos de intercambio. | Definir el formato de salida, estado de resolución y explicación de restricciones. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Seleccionar y concretar la tecnología del LLM-as-a-Judge y del optimizador matemático, incluidos modelo, proveedor o solver/biblioteca, interfaces y formatos de intercambio. | Definir el enfoque de optimización jerárquica/lexicográfica, sin reducir prioridades a una suma ponderada única. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Seleccionar y concretar la tecnología del LLM-as-a-Judge y del optimizador matemático, incluidos modelo, proveedor o solver/biblioteca, interfaces y formatos de intercambio. | Definir objetivos operativos iniciales: minimizar incumplimientos/retrasos comerciales, costes adicionales y desviaciones de fabricación, por orden de prioridad. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Seleccionar y concretar la tecnología del LLM-as-a-Judge y del optimizador matemático, incluidos modelo, proveedor o solver/biblioteca, interfaces y formatos de intercambio. | Identificar las restricciones previstas: balance de stock, recepciones, consumo de fabricación, BoM, capacidad, pedidos y fechas. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Seleccionar y concretar la tecnología del LLM-as-a-Judge y del optimizador matemático, incluidos modelo, proveedor o solver/biblioteca, interfaces y formatos de intercambio. | Definir que solo se evaluarán mediante optimización las propuestas formalizables; las demás se clasificarán como no evaluables, no como inviables. | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Seleccionar y concretar la tecnología del LLM-as-a-Judge y del optimizador matemático, incluidos modelo, proveedor o solver/biblioteca, interfaces y formatos de intercambio. | Concretar la formulación matemática: distinguir producción planificada y capacidad máxima, fijar cantidades y fechas de pedidos, plazos/costes/límites de proveedores, disponibilidad de salmón por periodo, horizonte temporal y medida de incumplimientos y retrasos. | [ ] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Implementar y validar el LLM-as-a-Judge. | — | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar el LLM-as-a-Judge. | Implementar el esquema de entrada del juez. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar el LLM-as-a-Judge. | Construir el prompt a partir de la rúbrica aprobada. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar el LLM-as-a-Judge. | Invocar el modelo seleccionado con salida estructurada. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar el LLM-as-a-Judge. | Validar el formato y los rangos de puntuación. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar el LLM-as-a-Judge. | Comprobar que cada dimensión incluye justificación. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar el LLM-as-a-Judge. | Comprobar detección de omisiones y contradicciones. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar el LLM-as-a-Judge. | Registrar modelo, versión de prompt y parámetros. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar el LLM-as-a-Judge. | Ejecutar casos de prueba con resultados conocidos. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar el LLM-as-a-Judge. | Comparar resultados del juez con la revisión humana. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar el modelo de optimización matemática. | — | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar el modelo de optimización matemática. | Seleccionar solver y biblioteca de modelado. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar el modelo de optimización matemática. | Implementar la carga y validación de parámetros. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar el modelo de optimización matemática. | Implementar variables de decisión. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar el modelo de optimización matemática. | Implementar restricciones de inventario y aprovisionamiento. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar el modelo de optimización matemática. | Implementar restricciones de fabricación y demanda. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar el modelo de optimización matemática. | Implementar objetivos en orden lexicográfico. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar el modelo de optimización matemática. | Implementar la resolución secuencial de prioridades. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar el modelo de optimización matemática. | Definir tratamiento de problemas inviables, no acotados y errores del solver. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar el modelo de optimización matemática. | Implementar validaciones independientes de la solución obtenida. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar el modelo de optimización matemática. | Probar casos factibles, inviables y no evaluables. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Implementar y validar el modelo de optimización matemática. | Comparar resultados con soluciones esperadas de casos pequeños. | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Concretar el flujo HITL de los evaluadores: invocaciones, contratos de entrada y salida entre `IncidentAnalysis`, juez, optimizador y Streamlit, y presentación diferenciada de resultados no evaluables. | — | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Definir cómo se persistirán y correlacionarán los resultados del juez y del optimizador con la investigación, la incidencia de origen y las trazas. | — | [ ] | [ ] | [ ] | [ ] | 05/04/2027 | 02/05/2027 |
| Ejecutar pruebas técnicas de extremo a extremo. | — | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar pruebas técnicas de extremo a extremo. | Preparar la estructura de pruebas unitarias y de integración y configurar su ejecución automatizada. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar pruebas técnicas de extremo a extremo. | Implementar pruebas unitarias de validación de esquemas y contratos JSON. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar pruebas técnicas de extremo a extremo. | Implementar pruebas unitarias de `OdooAPIClient`, incluyendo autenticación, serialización, timeouts y errores. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar pruebas técnicas de extremo a extremo. | Implementar pruebas unitarias de cada herramienta MCP, incluidos filtros, límites y autorización. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar pruebas técnicas de extremo a extremo. | Implementar pruebas de los nodos, transiciones, reducers y routing de LangGraph. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar pruebas técnicas de extremo a extremo. | Implementar pruebas de los contratos de entrada y salida de cada agente. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar pruebas técnicas de extremo a extremo. | Implementar pruebas de las validaciones del `IncidentAnalysis` y de su versionado. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar pruebas técnicas de extremo a extremo. | Implementar pruebas del LLM-as-a-Judge con respuestas de referencia y casos límite. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar pruebas técnicas de extremo a extremo. | Implementar pruebas del optimizador con soluciones conocidas y escenarios inviables. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar pruebas técnicas de extremo a extremo. | Implementar pruebas negativas de solo lectura y de rechazo de operaciones no autorizadas. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar pruebas técnicas de extremo a extremo. | Implementar pruebas frente a prompt injection y contenido no confiable recuperado de Odoo. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar pruebas técnicas de extremo a extremo. | Implementar pruebas de idempotencia, duplicación de eventos y reanudación tras interrupciones. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar pruebas técnicas de extremo a extremo. | Implementar pruebas de concurrencia, límites de llamadas, timeouts y cancelación. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar pruebas técnicas de extremo a extremo. | Ejecutar pruebas de regresión al modificar prompts, modelos, herramientas o contratos. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar pruebas técnicas de extremo a extremo. | Preparar un entorno de prueba reproducible. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar pruebas técnicas de extremo a extremo. | Probar recepción del evento desde Odoo. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar pruebas técnicas de extremo a extremo. | Probar inicialización del estado y creación de la investigación. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar pruebas técnicas de extremo a extremo. | Probar routing y ejecución de agentes. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar pruebas técnicas de extremo a extremo. | Probar descubrimiento y autorización de herramientas MCP. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar pruebas técnicas de extremo a extremo. | Probar consultas JSON-2 de solo lectura. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar pruebas técnicas de extremo a extremo. | Probar consolidación de resultados en `IncidentAnalysis`. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar pruebas técnicas de extremo a extremo. | Probar persistencia y recuperación. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar pruebas técnicas de extremo a extremo. | Probar ejecución del juez y optimizador. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar pruebas técnicas de extremo a extremo. | Probar visualización de resultados en Streamlit. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar pruebas técnicas de extremo a extremo. | Probar propagación de trazas y correlación. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar pruebas técnicas de extremo a extremo. | Probar fallos de servicios, timeouts y recuperación. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar pruebas técnicas de extremo a extremo. | Comprobar que no se realizan escrituras en Odoo. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar los cinco niveles experimentales y, cuando proceda, repeticiones controladas. | — | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar los cinco niveles experimentales y, cuando proceda, repeticiones controladas. | Restablecer el estado inicial del escenario antes de cada ejecución. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar los cinco niveles experimentales y, cuando proceda, repeticiones controladas. | Ejecutar el nivel 1 y conservar resultados y trazas. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar los cinco niveles experimentales y, cuando proceda, repeticiones controladas. | Ejecutar el nivel 2 y conservar resultados y trazas. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar los cinco niveles experimentales y, cuando proceda, repeticiones controladas. | Ejecutar el nivel 3 y conservar resultados y trazas. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar los cinco niveles experimentales y, cuando proceda, repeticiones controladas. | Ejecutar el nivel 4 y conservar resultados y trazas. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar los cinco niveles experimentales y, cuando proceda, repeticiones controladas. | Ejecutar el nivel 5 y conservar resultados y trazas. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar los cinco niveles experimentales y, cuando proceda, repeticiones controladas. | Repetir los escenarios según el número de ejecuciones establecido. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar los cinco niveles experimentales y, cuando proceda, repeticiones controladas. | Verificar que las ejecuciones parten de condiciones equivalentes. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Ejecutar los cinco niveles experimentales y, cuando proceda, repeticiones controladas. | Registrar versiones de código, prompts, modelos y datos por ejecución. | [ ] | [ ] | [ ] | [ ] | 19/04/2027 | 15/05/2027 |
| Analizar resultados técnicos, semánticos y operativos, así como errores, omisiones, discrepancias y limitaciones. | — | [x] | [ ] | [ ] | [ ] | 10/05/2027 | 30/05/2027 |
| Analizar resultados técnicos, semánticos y operativos, así como errores, omisiones, discrepancias y limitaciones. | Documentar resultados experimentales y conclusiones en la memoria del TFG. | [ ] | [ ] | [ ] | [ ] | 10/05/2027 | 30/05/2027 |
| Preparar los entregables finales exigidos por la guía de la asignatura y comprobar formato, extensión, nomenclatura y procedimiento de entrega. | — | [ ] | [ ] | [ ] | [ ] | 03/05/2027 | 30/05/2027 |
| Preparar los entregables finales exigidos por la guía de la asignatura y comprobar formato, extensión, nomenclatura y procedimiento de entrega. | Preparar la versión final de la memoria y sus anexos. | [ ] | [ ] | [ ] | [ ] | 03/05/2027 | 30/05/2027 |
| Preparar los entregables finales exigidos por la guía de la asignatura y comprobar formato, extensión, nomenclatura y procedimiento de entrega. | Preparar y verificar el repositorio y los artefactos necesarios para reproducir los experimentos, excluyendo secretos y datos sensibles. | [ ] | [ ] | [ ] | [ ] | 03/05/2027 | 30/05/2027 |
| Preparar los entregables finales exigidos por la guía de la asignatura y comprobar formato, extensión, nomenclatura y procedimiento de entrega. | Preparar el material de presentación y defensa o vídeo, si lo exige la modalidad de entrega. | [ ] | [ ] | [ ] | [ ] | 03/05/2027 | 30/05/2027 |
| Preparar los entregables finales exigidos por la guía de la asignatura y comprobar formato, extensión, nomenclatura y procedimiento de entrega. | Realizar una revisión final de enlaces, figuras, tablas, referencias y ficheros entregables. | [ ] | [ ] | [ ] | [ ] | 03/05/2027 | 30/05/2027 |
| Preparar los entregables finales exigidos por la guía de la asignatura y comprobar formato, extensión, nomenclatura y procedimiento de entrega. | Comprobar que los resultados y afirmaciones de la memoria corresponden a funcionalidades realmente implementadas y pruebas ejecutadas. | [ ] | [ ] | [ ] | [ ] | 03/05/2027 | 30/05/2027 |

### 10. Seguridad, aspectos éticos y marco normativo

| Tarea | Subtarea | Diseñado | Ejecutada 1.ª versión | Ejecutada versión alternativa | Ejecutada VF | Inicio estimado | Fin estimado |
|:---|:---|:---:|:---:|:---:|:---:|:---:|:---:|
| Identificar el RGPD como marco aplicable a la protección de datos personales, según los datos y tratamientos del sistema. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Identificar el Reglamento de IA de la UE (AI Act) y la necesidad de analizar su aplicabilidad según finalidad y contexto. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Incorporar supervisión humana, transparencia, trazabilidad y responsabilidad en el diseño. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Definir el principio de mínimo privilegio y el respeto a los permisos de Odoo. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Identificar riesgos de prompt injection, uso indebido de herramientas, exposición de información y propagación de errores. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Utilizar NIST AI RMF y OWASP como referencias de buenas prácticas, no como normativa obligatoria. | — | [x] | [ ] | [ ] | [ ] | 30/10/2026 | 17/01/2027 |
| Concretar controles de seguridad, privacidad, retención y tratamiento de información en la implementación. | — | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 15/05/2027 |
| Concretar controles de seguridad, privacidad, retención y tratamiento de información en la implementación. | Definir la identidad técnica utilizada para acceder a Odoo. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 15/05/2027 |
| Concretar controles de seguridad, privacidad, retención y tratamiento de información en la implementación. | Aplicar el principio de mínimo privilegio a los permisos del usuario técnico. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 15/05/2027 |
| Concretar controles de seguridad, privacidad, retención y tratamiento de información en la implementación. | Restringir las herramientas MCP a operaciones de lectura. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 15/05/2027 |
| Concretar controles de seguridad, privacidad, retención y tratamiento de información en la implementación. | Validar autorización por agente en el servidor MCP. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 15/05/2027 |
| Concretar controles de seguridad, privacidad, retención y tratamiento de información en la implementación. | Validar y limitar parámetros de las herramientas. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 15/05/2027 |
| Concretar controles de seguridad, privacidad, retención y tratamiento de información en la implementación. | Definir límites de tamaño y volumen de resultados. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 15/05/2027 |
| Concretar controles de seguridad, privacidad, retención y tratamiento de información en la implementación. | Definir timeouts, límites de iteración y reintentos. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 15/05/2027 |
| Concretar controles de seguridad, privacidad, retención y tratamiento de información en la implementación. | Definir controles frente a prompt injection en datos recuperados de Odoo. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 15/05/2027 |
| Concretar controles de seguridad, privacidad, retención y tratamiento de información en la implementación. | Evitar que instrucciones presentes en registros externos se interpreten como instrucciones del sistema. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 15/05/2027 |
| Concretar controles de seguridad, privacidad, retención y tratamiento de información en la implementación. | Excluir secretos, credenciales y datos innecesarios de logs y trazas. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 15/05/2027 |
| Concretar controles de seguridad, privacidad, retención y tratamiento de información en la implementación. | Definir política de retención y eliminación de datos de investigación. | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 15/05/2027 |
| Concretar controles de seguridad, privacidad, retención y tratamiento de información en la implementación. | Verificar que no se almacena Chain of Thought. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 15/05/2027 |
| Concretar controles de seguridad, privacidad, retención y tratamiento de información en la implementación. | Verificar que la POC no ejecuta escrituras ni transacciones en Odoo. | [x] | [ ] | [ ] | [ ] | 08/03/2027 | 15/05/2027 |
| Verificar la aplicación de los requisitos éticos, legales y de seguridad en el sistema implementado. | — | [ ] | [ ] | [ ] | [ ] | 08/03/2027 | 15/05/2027 |

### 11. Próximas prioridades de ejecución

| Prioridad | Actividad | Inicio estimado | Fin estimado |
|---:|---|---:|---:|
| 1 | Seleccionar plataformas y modelos candidatos y diseñar el benchmark homogéneo de inferencia. | 27/12/2026 | 15/02/2027 |
| 2 | Concretar la medición de coste total, latencia, disponibilidad, cuotas, SLA y esfuerzo operativo; completar la evaluación documental de privacidad. | 27/12/2026 | 15/02/2027 |
| 3 | Implementar la recogida y agregación de métricas de inferencia mediante OpenTelemetry y calcular el coste por investigación. | 01/03/2027 | 15/04/2027 |
| 4 | Cerrar la auditoría del inventario de esquema y revisar el Excel. | 27/12/2026 | 12/01/2027 |
| 5 | Completar el análisis de modelos, campos, relaciones y orden de creación de registros. | 23/11/2026 | 17/01/2027 |
| 6 | Concretar el manifiesto del escenario y el mecanismo reproducible del trigger. | 27/12/2026 | 17/01/2027 |
| 7 | Implementar la generación y carga de datos sintéticos mediante API JSON-2/ORM. | 18/01/2027 | 15/02/2027 |
| 8 | Validar en Odoo productos, variantes, BoM, lotes, caducidades, compras, inventario, fabricación y ventas. | 18/01/2027 | 15/02/2027 |
| 9 | Cerrar el catálogo y los contratos MCP, concretar la identificación y autorización de agentes, verificar la integración MCP–LangGraph e implementar el servidor, sus clientes, `OdooAPIClient` y las herramientas de consulta. | 27/12/2026 | 28/02/2027 |
| 10 | Implementar el webhook, el orquestador LangGraph y los cuatro agentes. | 01/02/2027 | 15/03/2027 |
| 11 | Concretar el estado y la persistencia de `IncidentAnalysis` y decidir el uso de `agentic_db` y checkpoints. | 27/12/2026 | 15/03/2027 |
| 12 | Implementar Agent Harness, guardrails y OpenTelemetry. | 15/02/2027 | 15/04/2027 |
| 13 | Implementar Jev Choice/Score, la interfaz Streamlit y los dos evaluadores independientes. | 08/03/2027 | 25/04/2027 |
| 14 | Ejecutar las pruebas técnicas y los cinco niveles experimentales; analizar los resultados. | 01/04/2027 | 30/05/2027 |
| 15 | Completar el cronograma, los hitos, la memoria académica y la documentación final; preparar y realizar las entregas de cierre. | 19/04/2027 | 11/06/2027 |

## Documentos de planificación

- [[Cronograma de ejecución (Gantt)]]
- [[Hitos y entregables]]
- [[Dependencias entre tareas]]

[^1]: Quitar "ya comprobada"
