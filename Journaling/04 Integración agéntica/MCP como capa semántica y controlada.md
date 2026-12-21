---
type: concepto
area: integracion
status: planned
project: TFG Odoo Agentic AI
tags:
  - integracion/mcp
  - integracion/permisos
  - arquitectura/human-in-the-loop
---

# MCP como capa semántica y controlada

## 1. Decisión de diseño

MCP actuará como una capa semántica y controlada entre los agentes y Odoo 19 Community Edition. Su finalidad es ofrecer herramientas de negocio específicas para investigar incidencias de Supply Chain, evitando que los LLM construyan consultas arbitrarias sobre los modelos o métodos de Odoo.

La integración se implementará mediante un servidor MCP propio en Python, utilizando el SDK oficial de MCP. No se desarrollará manualmente el protocolo ni se utilizará un servidor MCP genérico que exponga indiscriminadamente los modelos de Odoo.

La primera versión se limitará a operaciones de lectura. El servidor expondrá un catálogo acotado de herramientas, agrupadas por dominio funcional y diseñadas a partir de las necesidades de los cuatro agentes especializados.

## 2. Componentes y flujo de acceso

La arquitectura separará la definición de las herramientas MCP de los detalles de comunicación con Odoo:

```text
LangGraph Orchestrator
  ├── PurchaseAgent ─────┐
  ├── InventoryAgent ────┤
  ├── ManufacturingAgent ┤
  └── SalesAgent ────────┘
             │
       Clientes MCP
             │
     Streamable HTTP
             │
       Servidor MCP
             │
     Herramientas de negocio
             │
       OdooAPIClient
             │
       Odoo JSON-2 API
             │
          Odoo ORM
             │
        PostgreSQL
```

Responsabilidades:

- **Agentes:** identifican la información que necesitan y solicitan las herramientas correspondientes. No construyen directamente peticiones JSON-2 ni conocen los detalles internos de los modelos de Odoo.
- **LangGraph:** coordina los agentes y determina qué herramientas se ponen a disposición de cada uno.
- **Servidor MCP:** publica el catálogo de herramientas, valida sus argumentos y aplica los controles de autorización definidos.
- **OdooAPIClient:** encapsula la autenticación y las peticiones HTTP a la API JSON-2 de Odoo.
- **Odoo:** aplica su ORM, los permisos de acceso (ACL), las reglas de registro y los permisos de campo del usuario autenticado.

Los agentes no accederán directamente a PostgreSQL. Tampoco se expondrán métodos arbitrarios de Odoo ni se permitirán escrituras en el ERP desde esta integración.

## 3. SDK y tecnología del servidor

Se utilizará el SDK oficial de MCP para Python (`mcp`) para implementar el servidor y los clientes que sean necesarios. El SDK proporciona las abstracciones del protocolo, el registro de herramientas y la comunicación entre cliente y servidor.

No se implementará manualmente JSON-RPC ni el ciclo de comunicación MCP. Tampoco se incorporará inicialmente un framework adicional si el SDK oficial cubre las necesidades de la POC.

La versión concreta del SDK deberá fijarse después de comprobar su compatibilidad con Python, LangGraph, LangChain y las dependencias del proyecto. Se evitará depender de versiones no acotadas.

## 4. Transporte y despliegue

Se utilizará **Streamable HTTP** como transporte inicial.

- El servidor MCP se ejecutará como un proceso independiente del orquestador.
- Los agentes accederán a él mediante clientes MCP integrados en el flujo de LangGraph.
- El endpoint HTTP permitirá que varios clientes utilicen el mismo servidor.
- El despliegue podrá realizarse en un contenedor Docker independiente.

El transporte `stdio` es una alternativa válida para pruebas locales o para escenarios en los que el cliente inicia el servidor como subproceso, pero no será el transporte de referencia de la arquitectura desplegada.

No se utilizará HTTP+SSE como opción inicial para un desarrollo nuevo, al existir Streamable HTTP como transporte moderno de MCP.

## 5. Elementos MCP expuestos

MCP permite exponer herramientas (*Tools*), recursos (*Resources*) y plantillas de instrucciones (*Prompts*).

La primera implementación expondrá exclusivamente **Tools**:

- Las herramientas ejecutarán operaciones de consulta concretas sobre Odoo.
- Sus argumentos y resultados tendrán esquemas definidos y validados.
- Cada herramienta tendrá una finalidad de negocio explícita.
- Las herramientas utilizarán OdooAPIClient para acceder a Odoo mediante JSON-2.

No se expondrán inicialmente Resources ni Prompts. Los agentes y sus instrucciones se gestionarán desde la arquitectura de LangGraph. En una evolución posterior podrían incorporarse Resources para proporcionar documentación contextual de modelos, campos y relaciones de Odoo, si existe una necesidad concreta.

## 6. Catálogo de herramientas

El servidor será único y agrupará las herramientas por dominio funcional. Los cuatro agentes consumirán subconjuntos del catálogo según sus responsabilidades.

Como ejemplos iniciales de operaciones:

| Dominio | Herramientas previstas |
|---|---|
| Compras | `search_purchase_orders`, `get_purchase_order_details`, `get_supplier_information` |
| Inventario | `get_product_stock`, `get_stock_moves`, `get_lot_information` |
| Fabricación | `search_manufacturing_orders`, `get_manufacturing_order_details`, `get_bom_information` |
| Ventas | `search_sales_orders`, `get_sales_order_details`, `get_customer_information` |

Los nombres son ilustrativos y no constituyen todavía el catálogo definitivo. Las herramientas existentes en el diseño inicial —por ejemplo, `get_purchase_order()`, `get_stock()` o `get_sales_commitments()`— deberán revisarse y consolidarse con este catálogo para evitar duplicidades o herramientas excesivamente genéricas.

El catálogo definitivo se elaborará contrastando cada operación con los modelos, campos, relaciones y permisos reales de Odoo 19, así como con las consultas necesarias en los cinco escenarios de evaluación.

## 7. Integración con Odoo

El servidor MCP utilizará `OdooAPIClient` como única vía de acceso a Odoo.

OdooAPIClient encapsulará:

- Endpoint y autenticación mediante API Key.
- Construcción de peticiones a la API JSON-2.
- Tratamiento de respuestas y errores HTTP.
- Timeouts y reintentos controlados.
- Operaciones de consulta reutilizables sobre los modelos seleccionados.

Las herramientas MCP no implementarán directamente sus propias llamadas HTTP ni accederán a PostgreSQL. Odoo aplicará los permisos del usuario técnico utilizado por la integración, incluidas las ACL, las reglas de registro y las restricciones sobre campos.

El usuario técnico deberá disponer únicamente de los permisos de lectura necesarios para la investigación. La restricción de solo lectura se aplicará también en la propia capa de integración, sin confiar exclusivamente en las instrucciones de los agentes.

## 8. Integración con LangGraph

Los agentes utilizarán clientes MCP para descubrir y consumir las herramientas del servidor. Se aprovechará el soporte de integración MCP disponible en el ecosistema LangChain/LangGraph para adaptar las herramientas MCP al formato de herramientas utilizado por los agentes.

No se desarrollará inicialmente un adaptador propio entre MCP y LangGraph si la integración disponible cubre las necesidades del proyecto.

Cada agente recibirá únicamente el subconjunto de herramientas que corresponda a su ámbito funcional. El orquestador mantendrá la coordinación y los agentes no se comunicarán directamente entre sí.

La versión y modalidad concreta de integración deberán verificarse frente a las versiones seleccionadas del SDK MCP, LangChain y LangGraph antes de cerrar las dependencias.

## 9. Seguridad, validación y trazabilidad

El servidor MCP será una frontera de control entre los agentes y el ERP. Se aplicarán, como mínimo, los siguientes criterios:

- **Solo lectura:** no se expondrán herramientas de creación, modificación o eliminación de registros.
- **Catálogo cerrado:** no se permitirá invocar modelos o métodos arbitrarios de Odoo.
- **Validación de parámetros:** cada herramienta tendrá esquemas de entrada y salida definidos, con validación de tipos, formatos y valores permitidos.
- **Límites de consulta:** se establecerán límites de registros, paginación, timeouts y reintentos.
- **Permisos mínimos:** el usuario técnico de Odoo tendrá únicamente los permisos necesarios para consultar la información requerida.
- **Autorización por agente:** se comprobará que cada agente solo pueda invocar las herramientas de su ámbito.
- **Trazabilidad:** se registrarán las invocaciones, los argumentos relevantes, el resultado o error y los identificadores de correlación de la investigación, evitando almacenar secretos o datos sensibles innecesarios.

OpenTelemetry permitirá relacionar las llamadas MCP con la ejecución del agente, el orquestador y las peticiones a OdooAPIClient. La instrumentación no sustituye los controles de autorización ni el registro funcional de evidencias.

## 10. Organización en el proyecto

La implementación del cliente, servidor y herramientas MCP se organizará dentro de `integrations/mcp/`, junto con la integración con Odoo en `integrations/odoo/`. La estructura de carpetas y archivos de desarrollo se especifica en [[Estructura de Carpetas y Archivos de Desarrollo]].

El servidor MCP será un proceso desplegable independiente, aunque sus módulos Python y los del cliente puedan residir en el mismo repositorio. La separación lógica del código no obliga a convertir cada módulo en un servicio.

## 11. Decisiones por Tomar

### Catálogo y contratos

- Definir el catálogo definitivo de herramientas por dominio y agente, contrastándolo con los modelos, campos y relaciones reales de Odoo 19.
- Establecer los esquemas de entrada y salida, validaciones, filtros permitidos y formatos de error.
- Determinar los límites de registros, paginación, timeouts y política de reintentos.
- Decidir qué herramientas serán compartidas entre agentes y cuáles serán exclusivas de un dominio.

### Permisos específicos de cada agente

Debe concretarse cómo se aplicarán y verificarán los permisos de acceso a herramientas para cada agente. Por ejemplo, PurchaseAgent debería poder consultar compras y proveedores, pero no necesariamente acceder a todas las herramientas de ventas.

Se contemplan tres alternativas:

1. **Filtrado en LangGraph:** cada agente recibe únicamente las herramientas correspondientes a su ámbito.
2. **Autorización en el servidor MCP:** el servidor identifica al agente que realiza la petición y valida que tenga permiso para invocar la herramienta solicitada.
3. **Combinación de ambos mecanismos:** LangGraph limita las herramientas disponibles para cada agente y el servidor MCP vuelve a comprobar la autorización antes de ejecutar la operación.

La tercera alternativa es la preferida como criterio de diseño, porque aplica el principio de defensa en profundidad. Los permisos del usuario técnico de Odoo constituirán una barrera adicional: aunque una herramienta o una autorización de la aplicación presente un fallo, Odoo seguirá aplicando sus propios controles de acceso.

Queda pendiente concretar cómo se identificará de forma fiable al agente en cada petición MCP y cómo se evitará que esa identidad pueda ser falsificada por el propio agente o por los argumentos de la herramienta.

### Tecnología y despliegue

- Fijar la versión del SDK oficial MCP para Python y comprobar su compatibilidad con las versiones seleccionadas de Python, LangChain y LangGraph.
- Verificar la integración de clientes MCP con LangGraph y decidir si se utilizará directamente la integración disponible o si será necesario un adaptador.
- Concretar el endpoint, la configuración de Streamable HTTP, la autenticación entre clientes y servidor y el despliegue en Docker.
- Determinar la gestión de sesiones, concurrencia y ciclo de vida del servidor.

### Seguridad y observabilidad

- Definir el usuario técnico de Odoo y sus permisos mínimos efectivos.
- Concretar cómo se aplicará la política de solo lectura en todas las herramientas y operaciones del cliente.
- Definir qué argumentos, resultados, errores e identificadores se registrarán y cómo se propagarán los identificadores de correlación.
- Determinar cómo se tratarán datos sensibles o información que no deba aparecer en logs y trazas.

## 12. Enlaces

- [[Decisiones arquitectónicas del sistema]]
- [[API JSON-2 de Odoo]]
- [[ORM de Odoo y PostgreSQL]]
- [[Agentes especializados]]
- [[Estructura de Carpetas y Archivos de Desarrollo]]
- [[Roadmap de integración]]
