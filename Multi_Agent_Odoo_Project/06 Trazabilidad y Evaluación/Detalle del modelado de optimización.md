---
type: note
area: trazabilidad-evaluacion
project: TFG Odoo Agentic AI
status: draft
tags:
  - tfg/evaluacion
  - optimizacion/matematica
  - odoo/escenario-sushi
---

# Detalle del modelado de optimización

## 1. Objetivo del modelo

Se plantea desarrollar un modelo de optimización matemática que permita evaluar la calidad operativa de las propuestas generadas por el sistema multiagente ante una incidencia de suministro. El modelo actuaría como referencia cuantitativa independiente: recibiría la situación de la cadena de suministro y permitiría comprobar si las medidas propuestas son viables y qué consecuencias tendrían sobre el aprovisionamiento, la producción y el cumplimiento de los pedidos.

El modelo no evaluaría directamente la calidad lingüística de las conclusiones ni si su explicación está correctamente fundamentada. Esas dimensiones corresponden a otros mecanismos de evaluación, como la revisión semántica mediante LLM-as-a-Judge. La optimización se centraría en las decisiones operativas y sus consecuencias.

Para el escenario de evaluación se utilizaría como caso de partida una incidencia relacionada con la disponibilidad de salmón fresco, materia prima necesaria para fabricar las bandejas de sushi.

## 2. Datos del escenario

La empresa ficticia fabrica dos referencias de producto terminado:

- Bandeja de sushi de 10 piezas.
- Bandeja de sushi de 15 piezas.

La planificación de referencia contempla una producción diaria de 10.000 bandejas: 5.000 de cada referencia. Cada bandeja consume los siguientes ingredientes:

| Ingrediente | Consumo por bandeja |
|---|---:|
| Salmón fresco | 0,30 kg |
| Arroz para sushi | 0,25 kg |
| Alga nori | 2 unidades |
| Aguacate | 0,20 kg |
| Queso crema | 0,10 kg |

El escenario contempla dos proveedores de salmón. El segundo proveedor se consideraría únicamente como alternativa en el nivel 5 de complejidad. La empresa también tiene pedidos de cinco clientes, con cantidades y fechas de entrega comprometidas.

El stock inicial de materias primas es suficiente para cubrir dos días de producción. La incidencia se introduce mediante una reducción reproducible de la disponibilidad de salmón, no mediante un retraso del proveedor ni mediante un déficit de existencias inicial.

Como primera aproximación, se propone trabajar con un horizonte de planificación de cinco días. Este horizonte es una hipótesis inicial que deberá confirmarse al concretar los datos de pedidos, aprovisionamiento y producción.

## 3. Variables de decisión

El modelo necesitaría representar las principales decisiones de aprovisionamiento, producción e inventario, así como el cumplimiento de los pedidos de venta.

| Variable | Significado | Unidad |
|---|---|---|
| (x_{p,t}) | Cantidad del producto terminado (p) fabricada en el periodo (t) | Bandejas |
| (q_{s,t}) | Cantidad de salmón comprada al proveedor (s) en el periodo (t) | kg |
| (I_t) | Existencias de salmón al final del periodo (t) | kg |
| (F_{p,t}) | Existencias del producto terminado (p) al final del periodo (t) | Bandejas |
| (v_{j,p,t}) | Cantidad del producto (p) entregada al cliente (j) en el periodo (t) | Bandejas |
| (u_j) | Cantidad del pedido (j) que queda sin servir al finalizar el horizonte | Bandejas |

Las cantidades fabricadas, almacenadas como producto terminado y entregadas se modelarían como variables enteras, dado que representan unidades discretas de bandejas. Las cantidades de salmón se expresarían en kilogramos y podrían ser continuas.

La variable de compra deberá estar vinculada a la fecha efectiva de recepción: una cantidad adquirida no estará disponible para producción hasta que haya transcurrido el plazo de aprovisionamiento correspondiente.

## 4. Función objetivo: optimización jerárquica

Se propone utilizar **optimización jerárquica (*lexicographic optimization*)** en lugar de combinar todos los objetivos desde el principio mediante una suma ponderada.

La optimización jerárquica establece un orden de prioridad entre objetivos. El modelo optimiza primero el objetivo de mayor prioridad y, entre las soluciones que alcanzan el mejor resultado posible en ese objetivo, optimiza el siguiente. De esta forma se evita tener que asignar inicialmente pesos arbitrarios para comparar, por ejemplo, el coste adicional de aprovisionamiento con el incumplimiento de pedidos.

Se propone el siguiente orden:

1. **Minimizar el incumplimiento de los pedidos.** Reducir al mínimo las cantidades no servidas y los retrasos respecto a las fechas comprometidas. El criterio concreto deberá precisar cómo se contabilizan las entregas tardías y las cantidades pendientes.
2. **Minimizar los costes adicionales.** Entre las soluciones que ofrecen el mismo nivel de servicio, minimizar los costes adicionales derivados del aprovisionamiento y de las medidas operativas adoptadas, como recurrir a un proveedor alternativo o utilizar modalidades de compra más costosas.
3. **Minimizar las desviaciones respecto a la planificación original.** Entre las soluciones equivalentes en servicio y coste, reducir los cambios sobre el programa de producción previsto.

Este orden refleja una prioridad operativa: atender los compromisos con los clientes, controlar el coste de las medidas necesarias y, finalmente, mantener la estabilidad de la planificación siempre que sea posible.

Como alternativa, podría utilizarse una función objetivo ponderada:

[
\min Z = \alpha C_{\text{incumplimiento}}
+ \beta C_{\text{aprovisionamiento}}
+ \gamma C_{\text{replanificación}}
]

En esta formulación, los coeficientes \(\alpha\), \(\beta\) y \(\gamma\) representarían la importancia relativa de cada criterio. Sin embargo, sería necesario justificar sus valores y comprobar que las diferencias de escala entre los componentes no distorsionan el resultado. Por este motivo, se prefiere inicialmente el enfoque jerárquico.

## 5. Restricciones del modelo

### 5.1. Balance de salmón

Las existencias de salmón al final de cada periodo deben corresponder al inventario inicial, más las recepciones disponibles, menos el consumo de producción:

[
I_t = I_{t-1} + R_t - 0{,}30\sum_p x_{p,t}
]

donde (R_t) representa las cantidades de salmón recibidas durante el periodo (t), procedentes de pedidos de compra cuyo plazo de aprovisionamiento ya ha transcurrido.

Además:

[
I_t \geq 0
]

Esta restricción impide planificar una producción que consuma más salmón del que está disponible.

### 5.2. Capacidad de fabricación

La producción de cada periodo deberá respetar la capacidad disponible:

[
\sum_p x_{p,t} \leq Capacidad_t
]

El valor de capacidad todavía debe concretarse. Es importante distinguir entre la producción habitual planificada —10.000 bandejas diarias en el escenario— y la capacidad máxima real de fabricación. No debe asumirse que ambas magnitudes coinciden: si la capacidad máxima es superior a la producción habitual, el optimizador podría plantear incrementos temporales de producción para recuperar pedidos pendientes.

### 5.3. Disponibilidad de otros ingredientes

En una primera versión, podría suponerse que el resto de ingredientes (arroz, nori, aguacate y queso crema) están disponibles en cantidades suficientes durante el horizonte de planificación. Esta simplificación permitiría centrar el modelo en la materia prima afectada por la incidencia: el salmón.

La hipótesis deberá quedar explícita en la definición del experimento. Si se quisiera ampliar el alcance, se podrían incorporar balances de inventario equivalentes para cada ingrediente, utilizando sus consumos por bandeja.

### 5.4. Cumplimiento de los pedidos de venta

Las cantidades entregadas no pueden superar las cantidades solicitadas por cada cliente y referencia:

[
\sum_t v_{j,p,t} \leq D_{j,p}
]

donde (D_{j,p}) representa la demanda del cliente (j) para el producto (p).

También será necesario representar el inventario de producto terminado y su evolución entre periodos, de modo que las entregas no superen las existencias disponibles. Las fechas comprometidas deberán incorporarse para distinguir entre entregas realizadas a tiempo y entregas tardías. El incumplimiento y los retrasos se reflejarán en el primer objetivo de la optimización.

### 5.5. Condiciones de aprovisionamiento

Las compras deberán respetar las condiciones de cada proveedor, especialmente:

- Plazo de aprovisionamiento (*lead time*).
- Cantidad máxima suministrable, si existe.
- Fecha a partir de la cual la materia prima está disponible.
- Coste de compra y posibles costes adicionales.

Por tanto, el modelo no podrá considerar disponible una compra antes de su fecha efectiva de recepción. En el nivel 5 se habilitaría la posibilidad de comprar al segundo proveedor, siempre que se respeten sus condiciones de suministro.

## 6. Uso del optimizador para evaluar las propuestas de los agentes

El optimizador se plantea inicialmente como un **evaluador independiente**, no como un componente que genere directamente las recomendaciones del sistema.

El flujo sería el siguiente:

1. Los agentes investigan la incidencia y recuperan de Odoo la información relevante sobre existencias, compras, producción y pedidos de venta.
2. El orquestador consolida las evidencias, formula el diagnóstico y genera una o varias propuestas operativas.
3. Las propuestas se traducen a decisiones que puedan representarse en el modelo: cantidades de compra, proveedor seleccionado, cantidades de producción por periodo y asignación de entregas, entre otras.
4. El optimizador comprueba si esas decisiones respetan las restricciones y calcula sus consecuencias operativas.
5. Los resultados se utilizan para evaluar las propuestas, comparándolas con una solución de referencia obtenida bajo los mismos datos, horizonte, restricciones y criterios.

Por ejemplo, ante una reducción de la disponibilidad de salmón, el sistema podría proponer recurrir al proveedor alternativo, priorizar determinadas órdenes de fabricación o reprogramar la producción y las entregas. El optimizador permitiría comprobar si las cantidades y fechas propuestas son factibles y qué nivel de servicio y coste implican.

La comparación requiere que la propuesta de los agentes y la solución del optimizador se evalúen con los mismos datos de partida, horizonte temporal, restricciones y criterios de optimización. También será necesario definir cómo se traducen las recomendaciones expresadas en lenguaje natural a las variables del modelo, evitando introducir supuestos que favorezcan artificialmente una de las soluciones.

## 7. Métricas de evaluación

A partir de la comparación se podrían obtener, entre otras, las siguientes métricas:

- **Viabilidad:** cumplimiento de las restricciones del modelo por parte de la propuesta.
- **Pedidos incumplidos:** cantidad de bandejas que no se entregan.
- **Retraso de entregas:** desviación respecto a las fechas comprometidas.
- **Producción satisfecha:** cantidad de producción planificada que puede realizarse.
- **Demanda satisfecha:** proporción de la demanda de los clientes que se atiende.
- **Coste adicional:** incremento de coste derivado de las medidas propuestas.
- **Optimality gap:** diferencia entre el resultado de una propuesta y el valor de la solución óptima o de una cota de referencia, siempre que ambas puedan expresarse de forma comparable.
- **Robustez:** comportamiento de la propuesta ante variaciones de los datos o de los parámetros del escenario, si se incorpora ese análisis.

El *optimality gap* no sería aplicable directamente a una recomendación cualitativa que no pueda traducirse a decisiones cuantificables. En ese caso, primero habría que formalizar la propuesta y determinar qué parte puede compararse con la solución del modelo.

## 8. Alcance e integración progresiva

Se contemplan tres niveles posibles de integración del optimizador en la arquitectura:

1. **Evaluador independiente.** Recibe las propuestas del orquestador y las contrasta con el modelo matemático. No interviene en la generación ni modifica las recomendaciones.
2. **Generador de alternativas.** Además de evaluar las propuestas, calcula alternativas operativas que podrían mejorar sus resultados.
3. **Integración en la generación de propuestas.** El orquestador consulta el optimizador durante la elaboración de las recomendaciones y utiliza sus resultados para construir o ajustar las medidas propuestas.

**Decisión para la POC: adoptar el primer nivel, como evaluador independiente.** El optimizador será invocado después de que el orquestador haya consolidado IncidentAnalysis, y su resultado se presentará en Streamlit junto a las recomendaciones originales y al veredicto del LLM-as-a-Judge. No generará alternativas ni intervendrá en la elaboración de las propuestas en esta primera versión. Los niveles segundo y tercero quedan como posibles ampliaciones futuras.

## 9. Limitaciones y consideraciones

La solución óptima obtenida será óptima únicamente respecto a la función objetivo, las restricciones y los datos incluidos en el modelo. No implica que sea la mejor decisión posible en todos los aspectos reales de la empresa.

Entre las principales limitaciones se encuentran:

- El modelo solo puede evaluar factores que hayan sido formalizados. Las circunstancias no representadas en sus variables o restricciones quedan fuera del análisis.
- La calidad de los resultados depende de la precisión de los datos y de los supuestos introducidos.
- Las recomendaciones cualitativas no siempre pueden traducirse de forma inequívoca a variables matemáticas.
- La comparación entre una propuesta y una solución óptima exige que ambas utilicen los mismos criterios y condiciones.
- La optimización no demuestra que el diagnóstico de los agentes esté correctamente fundamentado. Una propuesta puede ser matemáticamente viable y, aun así, partir de una interpretación incorrecta de la incidencia.
- El uso de una función objetivo ponderada introduce sensibilidad a los pesos seleccionados. La optimización jerárquica reduce esta necesidad, aunque requiere justificar el orden de prioridades.

Por tanto, este mecanismo debe entenderse como complemento de la evaluación semántica y de la revisión de evidencias, no como sustituto de estas.

## 10. Decisiones pendientes para concretar el modelo

Antes de implementar el modelo matemático será necesario cerrar algunos datos del escenario:

- Confirmar si las 10.000 bandejas diarias representan la producción habitual planificada o la capacidad máxima de fabricación.
- Concretar las cantidades y fechas de entrega de los pedidos de los cinco clientes.
- Definir los plazos, costes y límites de suministro de los proveedores de salmón.
- Determinar cómo se representa temporalmente la reducción de disponibilidad de salmón y qué cantidades quedan realmente disponibles en cada periodo.
- Confirmar el horizonte de planificación de cinco días o establecer otro que se ajuste a las fechas de los pedidos y de aprovisionamiento.
- Definir con precisión cómo se mide el incumplimiento de pedidos y el retraso en el primer nivel de la función objetivo.

Estas decisiones permitirán transformar la formulación conceptual en un modelo implementable, previsiblemente mediante programación lineal entera mixta (MILP). No se considera necesario implementar el modelo hasta que los datos y las hipótesis anteriores estén definidos.

## 11. Relación con otros mecanismos de evaluación

La optimización matemática y la validación factual mediante *ground truth* tienen objetivos distintos:

- La **validación factual** comprueba si la investigación de los agentes es correcta: por ejemplo, si han identificado los pedidos relevantes, el déficit de salmón, las órdenes de fabricación afectadas y las cantidades y fechas asociadas.
- La **optimización matemática** evalúa la calidad operativa de las propuestas: por ejemplo, si comprar a un proveedor alternativo, reprogramar la producción o priorizar determinados pedidos constituye una solución viable y qué consecuencias tiene.

En consecuencia, la primera evalúa la corrección del diagnóstico y la segunda la calidad de la solución operativa. Son mecanismos complementarios. Una propuesta puede ser viable desde el punto de vista matemático y estar mal fundamentada, del mismo modo que un diagnóstico correcto puede conducir a una solución operativa deficiente.

## Enlaces relacionados

- [[MOC - Trazabilidad y Evaluación]]
- [[Evaluación]]
- [[Relación entre Evaluación y HNDL]]
- [[Estrategia de datos de prueba]]
- [[Escenarios de evaluación - cinco niveles de complejidad]]


## 12. Tipo de problema de optimización y tratamiento de la incertidumbre

El problema se encuadra en la **planificación de la cadena de suministro (*Supply Chain Planning*)**, ya que integra decisiones de aprovisionamiento, producción, inventario y cumplimiento de pedidos a lo largo de varios periodos.

En concreto, la formulación inicial sería un modelo de **programación lineal entera mixta (MILP) multiperiodo**:

- **Programación lineal**, porque las relaciones entre consumos, inventarios, compras, producción y entregas pueden expresarse mediante ecuaciones y restricciones lineales.
- **Entera mixta**, porque algunas decisiones representan unidades discretas —por ejemplo, bandejas fabricadas o entregadas—, mientras que otras cantidades, como los kilogramos de salmón, pueden modelarse como variables continuas.
- **Multiperiodo**, porque las decisiones se toman para varios periodos consecutivos y están relacionadas mediante balances de inventario y plazos de aprovisionamiento.

Aunque el modelo contempla la distribución de producto terminado a los cinco clientes, no se trata inicialmente de un problema de optimización de rutas de transporte (*Vehicle Routing Problem*, VRP). No se están decidiendo recorridos de vehículos, secuencias de visitas ni asignaciones de flota. La dimensión de distribución se limita a determinar qué cantidades se entregan a cada cliente y en qué periodo, respetando las cantidades solicitadas y las fechas comprometidas.

### 12.1. Modelo determinista como primera aproximación

En la primera versión se propone un **MILP determinista**. Esto significa que los parámetros de entrada —demanda, existencias, plazos de entrega, capacidad de producción y costes— se consideran conocidos y fijados para cada ejecución del modelo.

Por ejemplo, si se conocen las existencias disponibles de salmón, la cantidad que puede suministrar cada proveedor, sus plazos de aprovisionamiento y los pedidos de los clientes, el optimizador calcula la combinación de compras, producción e entregas que mejor satisface los objetivos establecidos.

En este enfoque no se presupone que las variables sigan una distribución estadística de probabilidad. El modelo no estima probabilidades: optimiza decisiones bajo un conjunto definido de datos y condiciones.

### 12.2. Posible ampliación para representar incertidumbre

En una evolución posterior se podría estudiar la incorporación de incertidumbre en parámetros como los plazos reales de suministro, la disponibilidad de materias primas o la demanda de los clientes.

En ese caso podrían considerarse enfoques como:

- **Optimización estocástica:** representa la incertidumbre mediante escenarios y probabilidades asociadas, y permite evaluar decisiones teniendo en cuenta distintos resultados posibles.
- **Optimización robusta:** busca soluciones que mantengan su viabilidad o un nivel de rendimiento aceptable dentro de un conjunto definido de variaciones posibles, sin necesitar necesariamente asignar probabilidades a cada escenario.

Estas extensiones aumentarían la complejidad del modelo y requerirían datos o hipótesis adicionales para caracterizar la incertidumbre. Por ello, no se consideran necesarias para la primera versión de la prueba de concepto.

La recomendación inicial es mantener un **MILP determinista multiperiodo**, suficiente para contrastar la viabilidad y las consecuencias operativas de las propuestas de los agentes en un escenario controlado y reproducible.
