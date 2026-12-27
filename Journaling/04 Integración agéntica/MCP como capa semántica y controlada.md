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

El catálogo define las operaciones que los agentes pueden utilizar, pero no una secuencia fija de consultas ni una extracción predeterminada de campos para cada nivel de complejidad. Los agentes decidirán qué herramientas invocar, con qué parámetros y en qué orden, en función de la información disponible y de los resultados que obtengan. Esta autonomía estará limitada por los permisos y las validaciones del servidor MCP.

## 2. Componentes y flujo de acceso

La arquitectura separará la clasificación inicial del incidente, la coordinación de la investigación, la decisión de consulta de los agentes y los detalles de comunicación con Odoo:

```text
Trigger de Odoo
      │
      ▼
     Laya
 (clasificación inicial
  de complejidad)
      │
      ▼
LangGraph Orchestrator
      │
      ├── PurchaseAgent ─────┐
      ├── InventoryAgent ────┤
      ├── ManufacturingAgent ┤
      └── SalesAgent ────────┘
                 │
       Cliente MCP de LangGraph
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

- **Laya:** clasifica inicialmente el incidente según su nivel de complejidad y transmite esa clasificación a LangGraph. No selecciona los modelos, los campos, las herramientas ni los agentes que deben intervenir.
- **LangGraph:** recibe la clasificación de Laya, coordina la investigación y gestiona la ejecución de los agentes. El nivel de complejidad aporta contexto para la coordinación, pero no impone una lista cerrada de consultas o campos que deban extraerse.
- **Agentes:** identifican la información que necesitan y deciden qué herramientas MCP invocar, con qué parámetros y en qué orden. No construyen directamente peticiones JSON-2 ni conocen los detalles internos de los modelos de Odoo. Los agentes no se comunican directamente entre sí; la coordinación se realiza mediante LangGraph.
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
- LangGraph actuará como cliente MCP y se comunicará con el servidor mediante Streamable HTTP.
- LangGraph gestionará el acceso a las herramientas MCP y proporcionará a cada agente únicamente el subconjunto autorizado para su ámbito.
- Los agentes no establecerán conexiones MCP independientes: invocarán las herramientas que LangGraph les haya puesto a disposición, y LangGraph gestionará esas invocaciones a través de su integración cliente MCP.
- El servidor podrá atender a varios clientes y se desplegará en un contenedor Docker independiente.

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

El servidor MCP será único y agrupará las herramientas por dominio funcional. Cada agente tendrá acceso al subconjunto de herramientas autorizado para su responsabilidad. El catálogo será común a los cinco niveles de complejidad; lo que cambia entre niveles es el alcance esperado de la investigación y, por tanto, las herramientas que los agentes pueden considerar necesarias.

La siguiente matriz propone las herramientas que podrían utilizar los agentes en cada nivel. No representa una secuencia obligatoria ni significa que deban invocarse todas las herramientas enumeradas. La decisión de consulta corresponde al agente, que podrá realizar llamadas iterativas y solicitar información adicional cuando los resultados lo justifiquen.

### 6.1. Herramientas por agente y nivel de complejidad

| Nivel | Purchase Agent | Inventory Agent | Manufacturing Agent | Sales Agent |
|---|---|---|---|---|
| **N1. Incidencia localizada sin impacto operativo** | `read_purchase_orders`: consultar el pedido principal y su estado. <br> `read_purchase_order_lines`: recuperar producto, cantidades pedidas, recibidas y pendientes. <br> `read_suppliers`: identificar al proveedor y sus datos. | `read_stock_quants`: consultar existencias actuales de salmón. <br> `read_stock_moves`: comprobar movimientos de entrada y recepción. <br> `read_stock_move_lines`: recuperar cantidades efectivamente movidas. | No se prevé su intervención inicial en este nivel. | No se prevé su intervención inicial en este nivel. |
| **N2. Incidencia con impacto en la disponibilidad de inventario** | Herramientas de N1. | Herramientas de N1, ampliadas con: <br> `read_stock_pickings`: consultar recepciones y transferencias pendientes. <br> `read_stock_lots`: consultar lotes y caducidades. <br> Consultas de `read_stock_quants` por producto y ubicación, incluyendo cantidades físicas y reservadas. <br> Consultas de `read_stock_moves` y `read_stock_move_lines` para examinar movimientos pendientes, reservas y trazabilidad. | No se prevé su intervención inicial en este nivel. | No se prevé su intervención inicial en este nivel. |
| **N3. Incidencia con impacto en Fabricación** | Herramientas de N1. | Herramientas de N2. | `read_manufacturing_orders`: consultar órdenes de fabricación, cantidades, fechas y estados. <br> `read_bills_of_materials`: recuperar las listas de materiales. <br> `read_production_components`: identificar necesidades, consumos y componentes pendientes de las órdenes. | No se prevé su intervención inicial en este nivel. |
| **N4. Incidencia con impacto en los compromisos comerciales** | Herramientas de N1. | Herramientas de N2. | Herramientas de N3. | `read_sales_orders`: consultar pedidos de venta y fechas comprometidas. <br> `read_sales_order_lines`: recuperar productos, cantidades solicitadas y pendientes de entrega. <br> `read_customers`: identificar clientes afectados. |
| **N5. Incidencia transversal con alternativas y dependencias múltiples** | Herramientas de N1, ampliadas con consultas a `read_suppliers` para identificar el segundo proveedor y a `read_purchase_orders` y `read_purchase_order_lines` para recuperar y examinar la alternativa `TFG-PO-002`, sus cantidades y condiciones de suministro. | Herramientas de N2. Consultas adicionales para comprobar la disponibilidad global por ubicación y determinar cómo afectaría la alternativa a las existencias. | Herramientas de N3. Consultas para comprobar las consecuencias de la alternativa de aprovisionamiento sobre las órdenes y necesidades de fabricación. | Herramientas de N4. Consultas para determinar si la alternativa permitiría reducir los riesgos sobre los compromisos comerciales. |

La distribución refleja el alcance previsto en los escenarios de evaluación:

- **N1:** Compras e Inventario identifican la incidencia y comprueban que las existencias utilizables todavía permiten cubrir las necesidades.
- **N2:** Compras e Inventario profundizan en la disponibilidad efectiva, distinguiendo stock físico, reservas, movimientos pendientes, ubicaciones, lotes y caducidades.
- **N3:** se incorpora Fabricación para reconstruir las dependencias entre existencias, listas de materiales, componentes y órdenes de fabricación.
- **N4:** se incorpora Ventas para relacionar la producción afectada con los pedidos y compromisos de entrega a clientes.
- **N5:** los cuatro dominios investigan las dependencias transversales y la alternativa de aprovisionamiento del segundo proveedor.

Esta matriz describe el alcance de investigación esperado, no una regla rígida de activación. La clasificación inicial de Laya se transmite a LangGraph como contexto para coordinar la investigación. No determina por sí sola qué campos deben recuperarse ni obliga a los agentes a ejecutar un conjunto cerrado de herramientas. La participación efectiva de los agentes y las consultas concretas se gestionan durante la investigación, de acuerdo con la arquitectura de LangGraph y los permisos disponibles.

En los niveles 1 y 2 no se prevé inicialmente la intervención de Fabricación ni Ventas, y en el nivel 3 no se prevé inicialmente la intervención de Ventas. Si los resultados de la investigación revelan una dependencia que justifique ampliar el análisis, LangGraph podrá coordinar la intervención de otro agente conforme a las reglas de orquestación definidas. Esta posibilidad no elimina la necesidad de evaluar cada nivel frente a su alcance y ground truth de referencia.

### 6.2. Catálogo funcional propuesto

El catálogo inicial se organizará de la siguiente manera. Los nombres son propuestas funcionales, no herramientas ya implementadas ni nombres de métodos nativos de Odoo.

| Agente | Tool MCP | Modelo(s) Odoo principales | Finalidad |
|---|---|---|---|
| Purchase | `read_purchase_orders` | `purchase.order` | Consultar pedidos de compra y su información general. |
| Purchase | `read_purchase_order_lines` | `purchase.order.line` | Consultar productos, cantidades y fechas de las líneas de compra. |
| Purchase | `read_suppliers` | `res.partner` | Consultar información de proveedores. |
| Inventory | `read_stock_quants` | `stock.quant` | Consultar existencias por producto y ubicación, incluyendo cantidades físicas y reservadas. |
| Inventory | `read_stock_moves` | `stock.move` | Consultar movimientos de inventario, estados, cantidades y relaciones con documentos. |
| Inventory | `read_stock_move_lines` | `stock.move.line` | Consultar el detalle operativo de los movimientos, incluidas las cantidades y los lotes cuando corresponda. |
| Inventory | `read_stock_pickings` | `stock.picking` | Consultar recepciones, entregas y transferencias. |
| Inventory | `read_stock_lots` | `stock.lot` | Consultar lotes, productos y fechas de caducidad disponibles. |
| Manufacturing | `read_manufacturing_orders` | `mrp.production` | Consultar órdenes de fabricación, productos, cantidades, fechas y estados. |
| Manufacturing | `read_bills_of_materials` | `mrp.bom`, `mrp.bom.line` | Consultar listas de materiales y componentes requeridos. |
| Manufacturing | `read_production_components` | Movimientos de componentes asociados a fabricación; principalmente `stock.move` y `stock.move.line` | Consultar necesidades, consumos y cantidades pendientes de componentes de las órdenes. |
| Sales | `read_sales_orders` | `sale.order` | Consultar pedidos de venta y sus fechas y estados. |
| Sales | `read_sales_order_lines` | `sale.order.line` | Consultar productos, cantidades solicitadas y pendientes de entrega. |
| Sales | `read_customers` | `res.partner` | Consultar información de clientes. |

Una misma herramienta podrá admitir filtros y parámetros de consulta para recuperar distintos subconjuntos de información, siempre dentro de su contrato y de los permisos autorizados. Por ejemplo, `read_stock_quants` podrá consultar un producto concreto o acotar la búsqueda por ubicación; no es necesario crear una herramienta distinta para cada filtro o campo.

Algunas herramientas podrán consultar varios modelos relacionados para devolver una respuesta de negocio coherente. Por ejemplo, `read_production_components` podrá recuperar movimientos de componentes vinculados a una orden de fabricación. Las relaciones y los campos efectivos deberán verificarse en Odoo 19 antes de cerrar su implementación.

El catálogo se ha definido a partir de los cuatro dominios funcionales y de las necesidades identificadas en los cinco escenarios. Se deberá contrastar cada operación con los modelos, campos, relaciones y permisos reales de Odoo 19. La selección de campos documentada para los escenarios servirá como referencia para diseñar y validar las respuestas de las herramientas, pero no como una lista cerrada que deba extraerse íntegramente en cada ejecución.

Los nombres de herramientas inicialmente considerados —por ejemplo, `search_purchase_orders`, `get_purchase_order_details`, `get_product_stock`, `search_manufacturing_orders` o `get_sales_commitments`— deberán consolidarse con este catálogo para evitar duplicidades y herramientas excesivamente genéricas. La nomenclatura definitiva y los contratos de entrada y salida se fijarán durante la implementación.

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

LangGraph utilizará un cliente MCP para conectarse al servidor y descubrir o cargar las herramientas disponibles. Se aprovechará el soporte de integración MCP del ecosistema LangChain/LangGraph para adaptar esas herramientas al formato utilizado por los agentes.

La conexión MCP la gestiona LangGraph; no se establece una conexión independiente entre cada agente y el servidor. LangGraph controla qué herramientas se incorporan al conjunto disponible para cada agente y canaliza sus invocaciones a través de la integración cliente MCP. Por tanto, los agentes deciden qué herramienta utilizar y con qué parámetros, pero no gestionan directamente el transporte ni la conexión con el servidor MCP.

No se desarrollará inicialmente un adaptador propio entre MCP y LangGraph si la integración disponible cubre las necesidades del proyecto.

Laya transmitirá a LangGraph la clasificación inicial de complejidad. El orquestador utilizará ese dato como contexto para coordinar la investigación y gestionar la ejecución de los agentes, sin convertirlo en una configuración rígida de campos o llamadas MCP.

Cada agente recibirá únicamente el subconjunto de herramientas que corresponda a su ámbito funcional. Dentro de ese catálogo autorizado, el agente decidirá qué herramientas invocar, qué parámetros utilizar y si necesita realizar consultas adicionales a partir de los resultados obtenidos. La disponibilidad de una herramienta no implica que deba invocarse en todas las investigaciones.

El orquestador mantendrá la coordinación y los agentes no se comunicarán directamente entre sí. Si la investigación requiere la intervención de otro dominio funcional, la incorporación del agente correspondiente se gestionará a través de LangGraph.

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

La autonomía de los agentes se limita a la selección y utilización de herramientas dentro del catálogo autorizado. No implica capacidad para ampliar sus propios permisos, seleccionar modelos arbitrarios, ejecutar métodos no expuestos ni modificar registros de Odoo.

OpenTelemetry permitirá relacionar las llamadas MCP con la ejecución del agente, el orquestador y las peticiones a OdooAPIClient. La instrumentación no sustituye los controles de autorización ni el registro funcional de evidencias.

## 10. Organización en el proyecto

La implementación del cliente, servidor y herramientas MCP se organizará dentro de `integrations/mcp/`, junto con la integración con Odoo en `integrations/odoo/`. La estructura de carpetas y archivos de desarrollo se especifica en [[Estructura de Carpetas y Archivos de Desarrollo]].

El servidor MCP será un proceso desplegable independiente, aunque sus módulos Python y los del cliente puedan residir en el mismo repositorio. La separación lógica del código no obliga a convertir cada módulo en un servicio.

## 11. Decisiones por Tomar

### Catálogo y contratos

- Verificar las relaciones y los campos reales de Odoo 19 necesarios para implementar cada herramienta del catálogo propuesto.
- Establecer los esquemas de entrada y salida, validaciones, filtros permitidos y formatos de error.
- Determinar los límites de registros, paginación, timeouts y política de reintentos.
- Decidir qué herramientas serán compartidas entre agentes y cuáles serán exclusivas de un dominio.
- Comprobar si las herramientas propuestas pueden consolidarse o dividirse de otra manera sin perder claridad semántica ni granularidad de permisos.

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

### Orquestación e investigación dinámica

- Concretar cómo utilizará LangGraph la clasificación inicial de Laya para coordinar la investigación, sin convertir el nivel en una secuencia fija de consultas.
- Definir los criterios de activación e incorporación de agentes adicionales cuando los resultados de una investigación revelen dependencias fuera del alcance inicial.
- Establecer límites de iteraciones, llamadas a herramientas y volumen de información recuperada para controlar investigaciones extensas o consultas redundantes.
- Definir cómo se conservarán en el estado de LangGraph las consultas realizadas, las evidencias recuperadas y las justificaciones de las decisiones de investigación, sin almacenar cadenas de razonamiento internas (*Chain of Thought*).

## 12. Enlaces

- [[Decisiones arquitectónicas del sistema]]
- [[API JSON-2 de Odoo]]
- [[ORM de Odoo y PostgreSQL]]
- [[Agentes especializados]]
- [[Estructura de Carpetas y Archivos de Desarrollo]]
- [[Escenarios de evaluación - cinco niveles de complejidad]]
- [[Caso de Uso a Implementar]]
- [[Roadmap de integración]]
