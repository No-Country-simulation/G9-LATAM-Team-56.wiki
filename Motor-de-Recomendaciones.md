# Especificación de Negocio — Motor de Recomendaciones Personalizadas

**Versión:** 0.3  
**Estado:** Propuesta actualizada — en validación  
**Módulo:** Motor de Recomendaciones Personalizadas  
**Dependencias:** Modelo de clasificación, modelo de perfil financiero y resumen de gastos  

---

## 1. Propósito

El Motor de Recomendaciones Personalizadas tiene como objetivo transformar la información financiera del usuario en recomendaciones comprensibles, relevantes y adaptadas a su situación.

El motor utilizará el resumen de gastos agrupados por categoría y el perfil financiero proporcionado por Data Science para generar recomendaciones orientadas a la acción.

El objetivo no es únicamente identificar las categorías con mayor gasto, sino utilizar esa información como punto de partida para determinar qué recomendaciones pueden ser relevantes para el usuario.

Conceptualmente:

```text
Resumen de gastos
        +
Perfil financiero
        ↓
Motor de Recomendaciones
        ↓
Recomendaciones personalizadas
```

---

# 2. Alcance

## 2.1. El motor contempla

El motor deberá:

* recibir o utilizar un resumen de gastos agrupados por categoría;
* identificar las categorías con mayor gasto;
* seleccionar entre las 3 y 5 categorías con mayor gasto, según la definición acordada por el equipo;
* aplicar reglas de negocio específicas para las categorías seleccionadas;
* utilizar el perfil financiero proporcionado por Data Science;
* adaptar la intensidad y el enfoque de las recomendaciones según el perfil;
* priorizar y ordenar las recomendaciones cuando existan varias situaciones relevantes;
* generar recomendaciones comprensibles y orientadas a la acción.

## 2.2. El motor no contempla

El motor de recomendaciones no será responsable de:

* clasificar las transacciones individuales;
* entrenar modelos de Machine Learning;
* determinar por sí mismo el perfil financiero;
* modificar las categorías proporcionadas por Data Science;
* reemplazar asesoramiento financiero profesional.

La clasificación de las transacciones corresponde al modelo de clasificación de Data Science.

La generación del perfil financiero corresponde al modelo de perfil de Data Science.

El motor de recomendaciones utilizará ambos resultados como información de entrada para generar recomendaciones.

---

# 3. Separación de responsabilidades

El funcionamiento conceptual del módulo es:

```text
Transacciones
      │
      ▼
Modelo de clasificación DS
      │
      ▼
Categoría de cada transacción
      │
      ▼
Resumen de gastos
      │
      ├──────────────────────┐
      │                      │
      ▼                      ▼
Información de gastos   Modelo de perfil DS
                              │
                              ▼
                       Perfil financiero
                              │
                              ▼
                 Motor de recomendaciones
                              │
                              ▼
                     Recomendaciones
```

El motor de recomendaciones no debe calcular nuevamente el perfil financiero.

La lógica que determina el perfil pertenece al modelo de Data Science.

La lógica que determina las recomendaciones pertenece al motor de negocio.

Esta separación permite modificar el modelo de perfil sin tener que modificar necesariamente las reglas de recomendación.

---

# 4. Categorías de gasto

Actualmente se consideran las siguientes 11 categorías, de acuerdo con la información proporcionada por Data Science:

1. Vivienda
2. Servicios
3. Alimentación
4. Transporte
5. Restaurante
6. Entretenimiento
7. Vestuario
8. Electrónicos
9. Salud
10. Educación
11. Otros

Estas categorías constituyen el universo actual de categorías utilizado por el proyecto.

Mientras no exista una confirmación formal de que son definitivas, la documentación deberá tratarlas como la versión actualmente acordada/propuesta por el equipo.

---

# 5. Selección de categorías relevantes

## 5.1. Criterio principal

La selección de categorías para el motor se realizará utilizando el monto total gastado en cada categoría.

Las categorías deberán ordenarse de mayor a menor según su monto de gasto.

El motor trabajará con las **3 a 5 categorías con mayor gasto**, de acuerdo con la definición acordada por el equipo.

Conceptualmente:

```text
Resumen de gastos
       ↓
Ordenar categorías por monto
       ↓
Seleccionar TOP 3 — TOP 5
       ↓
Aplicar reglas de recomendación
```

Ejemplo:

```text
Vivienda          1500
Alimentación       700
Restaurante        500
Transporte         300
Entretenimiento    100
Vestuario           80
```

Las categorías seleccionadas serían:

```text
1. Vivienda
2. Alimentación
3. Restaurante
4. Transporte
5. Entretenimiento
```

si el caso requiere analizar cinco categorías.

## 5.2. Diferencia respecto a los umbrales

La selección de categorías relevantes **no dependerá de umbrales financieros predefinidos**.

La posición de una categoría dentro del resumen de gastos determinará si forma parte del conjunto de categorías analizadas.

Por lo tanto, el motor no necesita establecer inicialmente una regla como:

```text
gasto_categoria / ingreso > X%
```

para decidir si una categoría entra al análisis.

El criterio principal será su posición dentro del ranking de gastos.

## 5.3. Situaciones que todavía requieren validación

Queda pendiente confirmar:

* si siempre se analizarán exactamente 5 categorías cuando existan al menos 5;
* cómo se comportará el motor cuando existan solamente 3 o 4 categorías;
* cómo se resolverán empates entre categorías;
* si todas las categorías seleccionadas deben producir necesariamente una recomendación;
* qué ocurre cuando una categoría está entre las TOP 3-5 pero no presenta una situación que requiera recomendación.

---

# 6. Perfil financiero proporcionado por Data Science

Data Science informó que el modelo de perfil fue entrenado utilizando perfiles generados a partir de movimientos transaccionales del dataset inicial.

Para la generación de dichos perfiles se utilizaron, entre otros, los siguientes elementos:

* ingresos;
* gastos;
* nivel de endeudamiento;
* frecuencia de ahorro.

La definición del perfil utilizada por Data Science se basa en un sistema de puntuación.

## 6.1. Sistema de puntuación

| Variable               | Condición     | Puntaje |
| ---------------------- | ------------- | ------: |
| Nivel de endeudamiento | < 30%         |      +2 |
| Nivel de endeudamiento | 30% – 59%     |      +1 |
| Nivel de endeudamiento | ≥ 60%         |       0 |
| Relación gasto/ingreso | ≤ 70%         |      +2 |
| Relación gasto/ingreso | > 70% y ≤ 90% |      +1 |
| Relación gasto/ingreso | > 90%         |       0 |
| Frecuencia de ahorro   | Alta          |      +1 |
| Frecuencia de ahorro   | Media         |       0 |
| Frecuencia de ahorro   | Baja          |      -1 |

La relación gasto/ingreso corresponde a:

```text
gasto_total / ingreso_mensual
```

## 6.2. Clasificación del perfil

| Puntaje total | Perfil financiero |
| ------------: | ----------------- |
|  4 o superior | Saludable         |
|         2 – 3 | En Observación    |
|         0 – 1 | Riesgo            |

Estos perfiles y rangos corresponden a la información actualmente proporcionada por Data Science.

---

# 7. Uso del perfil dentro del motor

El perfil financiero no determina por sí mismo qué categoría debe generar una recomendación.

El perfil se utilizará para adaptar el enfoque, intensidad y prioridad de las recomendaciones generadas a partir de las categorías seleccionadas.

Conceptualmente:

```text
TOP 3 — TOP 5 categorías
             +
      Perfil financiero
             ↓
    Reglas de recomendación
             ↓
     Recomendación adaptada
```

La propuesta actual es:

| Perfil         | Enfoque de recomendación |
| -------------- | ------------------------ |
| Saludable      | Preventivo               |
| En Observación | Correctivo               |
| Riesgo         | Prioritario              |

### Perfil Saludable

Las recomendaciones deben ser principalmente preventivas.

El objetivo es ayudar al usuario a conservar buenos hábitos y evitar un deterioro futuro.

### Perfil En Observación

Las recomendaciones deben ser principalmente correctivas.

El objetivo es señalar situaciones que requieren atención y proponer cambios antes de que generen una presión financiera mayor.

### Perfil Riesgo

Las recomendaciones deben ser prioritarias y más directas.

El objetivo es señalar las situaciones que pueden estar contribuyendo a la presión financiera y orientar al usuario hacia acciones de mayor prioridad.

La adaptación de la recomendación según estos tres perfiles constituye una regla propuesta del motor.

Data Science define los perfiles; la intensidad de las recomendaciones pertenece a la lógica de negocio del motor.

---

# 8. Principios de evaluación

Una categoría seleccionada entre las de mayor gasto no implica automáticamente que exista un comportamiento financiero negativo.

El hecho de que una categoría tenga un monto elevado solamente determina que será considerada por el motor.

La recomendación deberá depender de la naturaleza de la categoría, el contexto disponible y el perfil financiero.

Cuando la información esté disponible, el motor podrá considerar:

* relación del gasto con el ingreso;
* proporción respecto al gasto total;
* frecuencia;
* recurrencia;
* monto individual;
* contexto de la categoría;
* nivel de endeudamiento;
* frecuencia de ahorro;
* perfil financiero.

Por lo tanto:

> **Ser una de las categorías con mayor gasto no significa automáticamente que el usuario deba reducir ese gasto.**

Por ejemplo, una categoría como Salud puede ocupar una posición alta debido a una necesidad médica legítima.

---

# 9. Reglas generales de recomendación

La categoría seleccionada determinará el contexto de la recomendación.

La recomendación deberá responder principalmente:

> ¿Qué debería considerar o hacer el usuario respecto a esta categoría?

Las reglas deberán evitar recomendaciones genéricas que no tengan relación con la naturaleza del gasto.

---

# 10. Recomendaciones por categoría

La siguiente tabla establece el comportamiento de negocio propuesto.

| Categoría       | Situación a considerar                          | Recomendación base                                                            |
| --------------- | ----------------------------------------------- | ----------------------------------------------------------------------------- |
| Vivienda        | Gasto elevado dentro del presupuesto            | Revisar el costo de vivienda y buscar oportunidades de optimización           |
| Servicios       | Gasto elevado o recurrente                      | Revisar consumo, contratos y servicios que puedan optimizarse                 |
| Alimentación    | Gasto elevado dentro del presupuesto            | Revisar planificación y distribución del presupuesto destinado a alimentación |
| Transporte      | Gasto elevado o recurrente                      | Identificar oportunidades para optimizar los gastos de transporte             |
| Restaurante     | Gasto discrecional elevado                      | Reducir frecuencia o establecer un presupuesto específico                     |
| Entretenimiento | Gasto discrecional elevado                      | Establecer límites para mantener el gasto bajo control                        |
| Vestuario       | Gasto elevado o recurrente                      | Planificar compras y diferenciar necesidades de gastos discrecionales         |
| Electrónicos    | Compra o gasto de alto impacto                  | Planificar compras de alto valor y evaluar su impacto presupuestario          |
| Salud           | Presión financiera asociada a gastos de salud   | Planificar el impacto financiero sin recomendar reducir necesidades médicas   |
| Educación       | Presión financiera asociada a gastos educativos | Planificar gastos educativos y evaluar alternativas                           |
| Otros           | Proporción elevada de gastos no identificados   | Revisar y desglosar los gastos clasificados como "Otros"                      |

Estas reglas constituyen una propuesta inicial y deberán validarse con el equipo antes de la implementación.

---

# 11. Adaptación de recomendaciones por perfil

La recomendación base deberá conservar su objetivo, pero cambiar su intensidad de acuerdo con el perfil financiero.

| Categoría       | Saludable                                                                  | En Observación                                                                            | Riesgo                                                                                               |
| --------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| Vivienda        | Mantener una proporción sostenible y revisar oportunidades de optimización | Revisar el costo de vivienda y buscar alternativas que reduzcan la presión presupuestaria | Priorizar la revisión del gasto de vivienda y buscar alternativas para reducir la presión financiera |
| Servicios       | Mantener controlado el consumo                                             | Identificar servicios o consumos que puedan optimizarse                                   | Priorizar la reducción de gastos no esenciales o susceptibles de optimización                        |
| Alimentación    | Mantener una planificación adecuada                                        | Revisar la distribución del gasto                                                         | Priorizar la optimización sin comprometer necesidades básicas                                        |
| Transporte      | Mantener controlados los gastos                                            | Revisar frecuencia, alternativas y costos                                                 | Priorizar alternativas que reduzcan la presión financiera                                            |
| Restaurante     | Mantener bajo control la frecuencia                                        | Reducir frecuencia o establecer un límite                                                 | Priorizar la reducción del gasto discrecional                                                        |
| Entretenimiento | Mantener un presupuesto definido                                           | Reducir o controlar el gasto                                                              | Priorizar la reducción del gasto mientras se estabiliza la situación                                 |
| Vestuario       | Planificar compras                                                         | Revisar frecuencia y necesidad                                                            | Priorizar la reducción de compras discrecionales                                                     |
| Electrónicos    | Planificar compras de alto valor                                           | Evaluar impacto de nuevas compras                                                         | Priorizar la postergación o revisión de compras no esenciales de alto valor                          |
| Salud           | Mantener planificación para gastos médicos                                 | Revisar impacto presupuestario y planificar                                               | Priorizar la planificación financiera sin recomendar reducir atención médica necesaria               |
| Educación       | Mantener planificación                                                     | Revisar impacto y alternativas                                                            | Priorizar planificación y alternativas sin asumir que debe eliminarse                                |
| Otros           | Revisar periódicamente la composición                                      | Identificar y clasificar gastos                                                           | Priorizar la revisión y desagregación antes de recomendar reducciones                                |

La matriz anterior representa una propuesta de negocio y deberá ser validada antes de la implementación.

---

# 12. Reglas especiales por categoría

## 12.1. Salud

Un gasto elevado en Salud no debe interpretarse automáticamente como un comportamiento financiero negativo.

El motor no deberá recomendar simplemente:

> "Reduce tus gastos médicos."

Debe centrarse en la planificación y el impacto económico de la situación.

---

## 12.2. Educación

Un gasto elevado puede representar una inversión de largo plazo.

La recomendación deberá considerar planificación y alternativas antes de sugerir una reducción.

---

## 12.3. Vivienda

Al tratarse de una necesidad básica, no deberá recomendarse automáticamente eliminar o reducir el gasto.

La orientación deberá centrarse en sostenibilidad y optimización.

---

## 12.4. Alimentación

La recomendación deberá orientarse a planificación y optimización.

No deberá recomendarse reducir indiscriminadamente las necesidades alimentarias.

---

## 12.5. Transporte

No deberá asumirse que todo gasto de transporte es prescindible.

Puede estar relacionado con trabajo, educación u otras actividades esenciales.

---

## 12.6. Electrónicos

Una compra puntual de alto valor no necesariamente representa un patrón de mala administración.

Cuando sea posible, deberá diferenciarse:

```text
Compra puntual ≠ gasto recurrente
```

---

## 12.7. Otros

Un valor elevado no permite conocer la naturaleza real del gasto.

La primera recomendación deberá orientarse a identificar y desglosar esos gastos.

---

# 13. Priorización de recomendaciones

Cuando varias de las categorías seleccionadas puedan generar recomendaciones, el motor deberá evitar presentar una lista indiscriminada de mensajes.

La prioridad se utilizará principalmente para determinar:

* qué recomendaciones son más relevantes;
* qué recomendaciones deben aparecer primero;
* cuáles pueden descartarse si existe un límite de recomendaciones.

Como propuesta inicial:

### Prioridad alta

Situaciones que puedan afectar significativamente la estabilidad financiera.

### Prioridad media

Situaciones que puedan reducir la capacidad de ahorro o requieran corrección.

### Prioridad baja

Situaciones preventivas o de menor impacto.

Los gastos discrecionales podrán adquirir mayor prioridad cuando coincidan con un perfil de Riesgo y exista una presión financiera significativa.

La lógica definitiva de priorización deberá validarse antes de la implementación.

---

# 14. Cantidad de recomendaciones

El formato actual de respuesta contempla una lista de recomendaciones:

```json
"recomendaciones": [
  "Recomendación 1",
  "Recomendación 2"
]
```

La cantidad máxima definitiva de recomendaciones deberá confirmarse con el equipo.

La tarjeta de trabajo contempla actualmente un máximo de 5 recomendaciones, mientras que la definición funcional actual establece trabajar con las 3 a 5 categorías con mayor gasto.

Estas dos reglas deben distinguirse:

```text
3 — 5 categorías analizadas
              ≠
cantidad de recomendaciones generadas
```

No todas las categorías analizadas necesariamente deben producir una recomendación.

La cantidad definitiva de recomendaciones deberá validarse antes de la implementación.

---

# 15. Relación entre categoría, perfil y recomendación

La lógica propuesta puede representarse de la siguiente manera:

```text
Resumen de gastos
        │
        ▼
Ordenar por monto
        │
        ▼
Seleccionar TOP 3 — TOP 5
        │
        ▼
Evaluar categorías seleccionadas
        │
        ▼
Aplicar regla de categoría
        │
        ▼
       Perfil
        │
   ┌────┼────┐
   ▼    ▼    ▼
 Saludable  Observ.  Riesgo
   │    │    │
   ▼    ▼    ▼
Preventiva Correctiva Prioritaria
        │
        ▼
Generar recomendaciones
        │
        ▼
Priorizar y ordenar
        │
        ▼
recomendaciones[]
```

Esta separación permite distinguir tres conceptos:

1. **Ranking de gasto:** determina qué categorías serán analizadas.
2. **Regla de categoría:** determina qué tipo de recomendación corresponde.
3. **Perfil financiero:** determina la intensidad y prioridad de la recomendación.

---

# 16. Formato de salida

De acuerdo con el formato actualmente definido para el proyecto, la respuesta contempla:

```json
{
  "perfil_financiero": "En observacion",
  "probabilidad": 0.82,
  "resumen_gastos": {
    "alimentacion": 420,
    "transporte": 300,
    "entretenimiento": 40
  },
  "recomendaciones": [
    "Monitorear gastos recurrentes de entretenimiento",
    "Aumentar reserva financiera mensual"
  ]
}
```

El motor de recomendaciones deberá producir o contribuir a la generación del campo:

```text
recomendaciones
```

Las recomendaciones se representan actualmente como textos.

No se agregará información adicional al contrato de salida sin validación previa del equipo.

En particular, no se asumirá que el backend debe devolver:

* color;
* prioridad;
* nivel de atención;
* categoría asociada a cada recomendación;

salvo que estos elementos sean incorporados formalmente al contrato.

---

# 17. Representación visual del perfil

El frontend cuenta actualmente con una representación visual del perfil financiero mediante tres colores, decisión presentada y aceptada por el equipo:

```text
Saludable       → Verde
En Observación  → Amarillo
Riesgo          → Rojo
```

Esta representación corresponde al **perfil financiero**, no necesariamente a la prioridad de una recomendación.

Por lo tanto:

```text
Perfil financiero
        ↓
Color de la tarjeta
```

es conceptualmente diferente de:

```text
Prioridad de recomendación
        ↓
Orden de recomendaciones
```

La implementación definitiva deberá mantener esta separación.

---

# 18. Diferencia entre reglas del modelo y reglas del motor

Es importante no confundir la lógica utilizada por Data Science para generar el perfil con las reglas utilizadas por el Motor de Recomendaciones.

## Modelo de perfil — Data Science

Utiliza variables financieras como:

* nivel de endeudamiento;
* relación gasto/ingreso;
* frecuencia de ahorro.

Para obtener:

```text
Saludable
En Observación
Riesgo
```

## Motor de recomendaciones

Utiliza:

* resumen de gastos;
* categorías con mayor gasto;
* reglas específicas de categoría;
* perfil financiero.

Para determinar:

```text
Recomendaciones preventivas
Recomendaciones correctivas
Recomendaciones prioritarias
```

Por lo tanto:

```text
Modelo DS
Variables financieras
      ↓
Perfil

Motor de recomendaciones
TOP 3 — TOP 5 categorías + Perfil
      ↓
Recomendaciones
```

---

# 19. Consideraciones sobre los datos del modelo

Data Science informó que los primeros perfiles utilizados para el entrenamiento fueron generados artificialmente a partir de movimientos del dataset inicial.

Entre las variables generadas artificialmente se encuentran:

* ingresos;
* endeudamiento;
* frecuencia de ahorro.

En particular, la frecuencia de ahorro fue generada de forma aleatoria debido a la ausencia de información temporal suficiente para determinarla directamente a partir del dataset inicial.

La distribución utilizada fue aproximadamente:

* Alta: 35%;
* Media: 35%;
* Baja: 30%.

Esta información corresponde al proceso de generación de los datos de entrenamiento del modelo y no constituye una regla del Motor de Recomendaciones.

Por ello, la especificación del motor deberá mantener separadas las reglas de negocio de las características particulares utilizadas para construir el dataset de entrenamiento.

---

# 20. Información confirmada y pendiente

## Confirmado por Data Science / equipo

* Actualmente se consideran 11 categorías.
* El perfil contempla los conceptos de endeudamiento, gasto/ingreso y frecuencia de ahorro.
* Existe un sistema de puntuación para generar los perfiles.
* Los perfiles son Saludable, En Observación y Riesgo.
* Existen rangos de puntuación correspondientes a cada perfil.
* Las recomendaciones trabajarán sobre las 3 a 5 categorías con mayor gasto.
* El frontend utilizará verde, amarillo y rojo para representar los perfiles, según la decisión tomada por el equipo.
* El formato actual contempla `perfil_financiero`, `probabilidad`, `resumen_gastos` y `recomendaciones`.

## Propuesto por el Motor de Recomendaciones

* Utilizar el perfil para adaptar la intensidad de las recomendaciones.
* Asociar Saludable con recomendaciones preventivas.
* Asociar En Observación con recomendaciones correctivas.
* Asociar Riesgo con recomendaciones prioritarias.
* Aplicar reglas especiales a Salud, Educación, Vivienda, Alimentación, Transporte, Electrónicos y Otros.
* Priorizar recomendaciones cuando existan múltiples situaciones.
* Ordenar las recomendaciones según su relevancia.

## Pendiente de confirmar

* Si el conjunto será siempre de 5 categorías cuando existan al menos 5.
* Comportamiento cuando existan menos de 5 categorías.
* Tratamiento de empates en el ranking de gasto.
* Si todas las categorías TOP 3–5 deben producir una recomendación.
* Cantidad máxima definitiva de recomendaciones.
* Reglas definitivas de priorización.
* Reglas definitivas por categoría.
* Contrato definitivo de entrada del modelo #2.
* Contrato definitivo de salida del modelo #2.
* Si el modelo devuelve únicamente el perfil o también una probabilidad/confianza.
* Features definitivas que consumirá el modelo en producción.
* Confirmación definitiva de las 11 categorías.
* Formato definitivo de las recomendaciones.

---

# 21. Estado de la especificación

| Elemento                              | Estado                                       |
| ------------------------------------- | -------------------------------------------- |
| Propósito del motor                   | Definido                                     |
| Separación Backend / DS               | Definida conceptualmente                     |
| 11 categorías                         | Propuesta actual                             |
| Selección TOP 3–5                     | **Acordada por el equipo**                   |
| Perfiles financieros                  | Confirmados por DS                           |
| Sistema de puntuación del perfil      | Informado por DS                             |
| Intensidad según perfil               | Propuesta de negocio                         |
| Reglas generales de recomendación     | Propuestas                                   |
| Reglas especiales                     | Propuestas                                   |
| Selección mediante umbrales           | **No utilizada para seleccionar categorías** |
| Priorización definitiva               | Pendiente                                    |
| Cantidad máxima de recomendaciones    | Pendiente                                    |
| Contrato Backend ↔ DS                 | Pendiente                                    |
| Formato definitivo de recomendaciones | Pendiente                                    |
| Implementación                        | Pendiente de cierre de especificación        |

---

# 22. Próximos pasos

1. Confirmar la interpretación exacta de TOP 3–5.
2. Definir el comportamiento cuando existan menos de 5 categorías.
3. Definir cómo se resolverán empates.
4. Revisar con el equipo la matriz de recomendaciones por categoría.
5. Validar la adaptación de las recomendaciones según perfil.
6. Definir la estrategia definitiva de priorización.
7. Confirmar la cantidad máxima de recomendaciones.
8. Confirmar el contrato definitivo Backend ↔ Data Science.
9. Confirmar si existe una probabilidad/confianza asociada al perfil.
10. Validar casos especiales mediante ejemplos reales o representativos.
11. Convertir la especificación de negocio en diseño técnico.
12. Crear una tarea independiente para implementar y probar el motor.

---

# 23. Resumen ejecutivo

El Motor de Recomendaciones Personalizadas transforma el resumen de gastos y el perfil financiero del usuario en recomendaciones comprensibles y orientadas a la acción.

El modelo de Data Science determina el perfil financiero del usuario:

```text
Saludable
En Observación
Riesgo
```

El Motor de Recomendaciones no vuelve a calcular dicho perfil.

En su lugar, utiliza el resumen de gastos para identificar las **3 a 5 categorías con mayor gasto** y aplica sobre ellas las reglas de negocio correspondientes.

El perfil financiero se utiliza para adaptar la intensidad y prioridad de las recomendaciones:

```text
Saludable       → Preventiva
En Observación  → Correctiva
Riesgo          → Prioritaria
```

La selección de las categorías se basa actualmente en el ranking de gasto y no en umbrales financieros.

Las reglas específicas por categoría, la priorización definitiva, la cantidad máxima de recomendaciones y algunos detalles del contrato técnico permanecen en validación.

La implementación deberá realizarse una vez que la especificación de negocio sea validada por el equipo.
