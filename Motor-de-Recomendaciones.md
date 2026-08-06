# Especificación de Negocio — Motor de Recomendaciones Personalizadas

**Versión:** 0.2  
**Estado:** Propuesta actualizada — en validación  
**Módulo:** Motor de Recomendaciones Personalizadas  
**Dependencias:** Modelo de clasificación, modelo de perfil financiero y resumen de gastos  

---

## 1. Propósito

El Motor de Recomendaciones Personalizadas tiene como objetivo transformar la información financiera del usuario en recomendaciones comprensibles, relevantes y adaptadas a su situación.

El motor debe identificar situaciones que puedan requerir atención dentro de los gastos del usuario y generar recomendaciones cuya intensidad y prioridad sean coherentes con su perfil financiero.

El objetivo no es únicamente detectar que un gasto es elevado, sino responder:

> **¿Qué debería considerar o hacer el usuario ante esta situación y qué tan prioritaria debería ser esa acción?**

---

## 2. Alcance

### 2.1. El motor contempla

El motor deberá:

* analizar los gastos agrupados en las categorías definidas por el proyecto;
* identificar situaciones que puedan requerir atención;
* utilizar indicadores financieros y de comportamiento para evaluar dichas situaciones;
* utilizar el perfil financiero obtenido mediante el modelo de Data Science;
* adaptar la intensidad de las recomendaciones al perfil;
* priorizar las situaciones más relevantes;
* generar recomendaciones comprensibles y orientadas a la acción.

### 2.2. El motor no contempla

El motor de recomendaciones no será responsable de:

* clasificar las transacciones individuales;
* entrenar modelos de Machine Learning;
* determinar por sí mismo el perfil financiero;
* reemplazar asesoramiento financiero profesional;
* modificar las categorías proporcionadas por Data Science.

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
Información financiera   Modelo de perfil DS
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

El motor de recomendaciones **no debe calcular nuevamente el perfil financiero**.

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

Estas categorías constituyen la base actual para la definición de las recomendaciones.

Mientras no exista una confirmación formal de que son definitivas, la documentación deberá tratarlas como la versión actualmente acordada/propuesta por el equipo.

---

# 5. Perfil financiero proporcionado por Data Science

Data Science informó que el modelo de perfil fue entrenado utilizando perfiles generados a partir de movimientos transaccionales del dataset inicial.

Para la generación de dichos perfiles se utilizaron, entre otros, los siguientes elementos:

* ingresos;
* gastos;
* nivel de endeudamiento;
* frecuencia de ahorro.

La definición del perfil utilizada por Data Science se basa en un sistema de puntuación.

## 5.1. Sistema de puntuación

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

## 5.2. Clasificación del perfil

| Puntaje total | Perfil financiero |
| ------------: | ----------------- |
|  4 o superior | Saludable         |
|         2 – 3 | En Observación    |
|         0 – 1 | Riesgo            |

Estos perfiles son los valores actualmente informados por Data Science.

---

# 6. Uso del perfil dentro del motor

El perfil financiero **no determina por sí mismo que una categoría tenga un gasto problemático**.

Su función dentro del motor de recomendaciones será determinar la intensidad y prioridad con la que debe comunicarse una situación detectada.

Conceptualmente:

```text
Situación detectada
        +
Perfil financiero
        ↓
Intensidad de recomendación
        ↓
Recomendación final
```

La propuesta actual es:

| Perfil             | Enfoque de recomendación |
| ------------------ | ------------------------ |
| **Saludable**      | Preventivo               |
| **En Observación** | Correctivo               |
| **Riesgo**         | Prioritario              |

### Perfil Saludable

Las recomendaciones deben ser principalmente preventivas.

El objetivo es ayudar al usuario a conservar buenos hábitos y evitar un deterioro futuro.

### Perfil En Observación

Las recomendaciones deben ser correctivas.

El objetivo es señalar situaciones que requieren atención y proponer cambios antes de que generen una presión financiera mayor.

### Perfil Riesgo

Las recomendaciones deben ser prioritarias y más directas.

El objetivo es señalar las situaciones que pueden estar contribuyendo a la presión financiera y orientar al usuario hacia acciones de mayor prioridad.

> La adaptación de la recomendación según estos tres perfiles constituye una **regla propuesta del motor de recomendaciones**. Data Science define los perfiles; la intensidad de las recomendaciones pertenece a la lógica de negocio del motor.

---

# 7. Principios de evaluación

El motor no deberá interpretar una categoría de forma completamente aislada.

Cuando la información esté disponible, deberá considerar:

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

> **Un gasto elevado no implica automáticamente una situación financiera negativa.**

La interpretación dependerá de la naturaleza de la categoría y del contexto financiero general del usuario.

---

# 8. Niveles de atención de una situación

Como propuesta de negocio, una categoría podrá encontrarse conceptualmente en uno de los siguientes estados:

### Normal

No se identifica una situación que requiera una intervención específica.

Puede existir una recomendación preventiva cuando aporte valor.

### Atención

El comportamiento merece seguimiento o una posible modificación.

La recomendación deberá orientarse a corregir o mejorar el comportamiento.

### Alto

La situación representa una presión relevante y requiere atención prioritaria.

La recomendación deberá ser más directa, especialmente cuando coincida con un perfil de Riesgo.

Los valores numéricos que determinen estos niveles todavía deben ser validados.

---

# 9. Indicadores de negocio

## 9.1. Indicador principal propuesto

Para muchas categorías se propone utilizar la relación entre el gasto de la categoría y el ingreso mensual:

```text
gasto_categoria / ingreso_mensual
```

Este indicador permite estimar qué proporción de la capacidad económica del usuario está siendo destinada a una determinada categoría.

## 9.2. Indicadores complementarios

Dependiendo de la categoría, también podrán considerarse:

* frecuencia;
* recurrencia;
* monto individual;
* proporción respecto al gasto total;
* concentración del gasto.

No todas las categorías requieren necesariamente todos los indicadores.

---

# 10. Recomendaciones por categoría

La siguiente tabla establece el comportamiento de negocio propuesto independientemente de los umbrales definitivos.

| Categoría           | Situación a detectar                            | Recomendación base                                                            |
| ------------------- | ----------------------------------------------- | ----------------------------------------------------------------------------- |
| **Vivienda**        | Carga elevada respecto al ingreso               | Revisar el costo de vivienda y buscar oportunidades de optimización           |
| **Servicios**       | Gasto elevado o recurrente                      | Revisar consumo, contratos y servicios que puedan optimizarse                 |
| **Alimentación**    | Gasto elevado respecto al ingreso               | Revisar planificación y distribución del presupuesto destinado a alimentación |
| **Transporte**      | Gasto elevado o recurrente                      | Identificar oportunidades para optimizar los gastos de transporte             |
| **Restaurante**     | Gasto discrecional elevado                      | Reducir frecuencia o establecer un presupuesto específico                     |
| **Entretenimiento** | Gasto discrecional elevado                      | Establecer límites para mantener el gasto bajo control                        |
| **Vestuario**       | Gasto elevado o recurrente                      | Planificar compras y diferenciar necesidades de gastos discrecionales         |
| **Electrónicos**    | Compra o gasto de alto impacto                  | Planificar compras de alto valor y evaluar su impacto presupuestario          |
| **Salud**           | Presión financiera asociada a gastos de salud   | Planificar el impacto financiero sin recomendar reducir necesidades médicas   |
| **Educación**       | Presión financiera asociada a gastos educativos | Planificar gastos educativos y evaluar alternativas                           |
| **Otros**           | Proporción elevada de gastos no identificados   | Revisar y desglosar los gastos clasificados como "Otros"                      |

---

# 11. Adaptación de recomendaciones por perfil

La recomendación base deberá conservar su objetivo, pero cambiar su intensidad de acuerdo con el perfil financiero.

| Categoría           | Saludable                                                                  | En Observación                                                                            | Riesgo                                                                                               |
| ------------------- | -------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| **Vivienda**        | Mantener una proporción sostenible y revisar oportunidades de optimización | Revisar el costo de vivienda y buscar alternativas que reduzcan la presión presupuestaria | Priorizar la revisión del gasto de vivienda y buscar alternativas para reducir la presión financiera |
| **Servicios**       | Mantener controlado el consumo                                             | Identificar servicios o consumos que puedan optimizarse                                   | Priorizar la reducción de gastos no esenciales o susceptibles de optimización                        |
| **Alimentación**    | Mantener una planificación adecuada                                        | Revisar la distribución del gasto                                                         | Priorizar la optimización sin comprometer necesidades básicas                                        |
| **Transporte**      | Mantener controlados los gastos                                            | Revisar frecuencia, alternativas y costos                                                 | Priorizar alternativas que reduzcan la presión financiera                                            |
| **Restaurante**     | Mantener bajo control la frecuencia                                        | Reducir frecuencia o establecer un límite                                                 | Priorizar la reducción del gasto discrecional                                                        |
| **Entretenimiento** | Mantener un presupuesto definido                                           | Reducir o controlar el gasto                                                              | Priorizar la reducción del gasto mientras se estabiliza la situación                                 |
| **Vestuario**       | Planificar compras                                                         | Revisar frecuencia y necesidad                                                            | Priorizar la reducción de compras discrecionales                                                     |
| **Electrónicos**    | Planificar compras de alto valor                                           | Evaluar impacto de nuevas compras                                                         | Priorizar la postergación o revisión de compras no esenciales de alto valor                          |
| **Salud**           | Mantener planificación para gastos médicos                                 | Revisar impacto presupuestario y planificar                                               | Priorizar la planificación financiera sin recomendar reducir atención médica necesaria               |
| **Educación**       | Mantener planificación                                                     | Revisar impacto y alternativas                                                            | Priorizar planificación y alternativas sin asumir que debe eliminarse                                |
| **Otros**           | Revisar periódicamente la composición                                      | Identificar y clasificar gastos                                                           | Priorizar la revisión y desagregación antes de recomendar reducciones                                |

---

# 12. Reglas especiales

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

# 13. Priorización

Cuando existan varias situaciones que podrían generar recomendaciones, el motor deberá evitar presentar una lista indiscriminada de alertas.

Como propuesta inicial, la prioridad deberá considerar:

### Prioridad alta

Situaciones que puedan afectar significativamente la estabilidad financiera.

### Prioridad media

Situaciones que puedan reducir la capacidad de ahorro o requieran corrección.

### Prioridad baja

Situaciones preventivas o de menor impacto.

Los gastos discrecionales podrán adquirir mayor prioridad cuando coincidan con un perfil de Riesgo y exista una presión financiera significativa.

La lógica definitiva de priorización deberá validarse antes de la implementación.

---

# 14. Relación entre umbrales, perfil y recomendación

La lógica completa puede representarse de la siguiente manera:

```text
Gastos por categoría
        │
        ▼
¿La categoría supera el nivel de atención?
        │
   ┌────┴────┐
   │         │
  NO        SÍ
   │         │
   ▼         ▼
Sin      Situación
alerta   detectada
             │
             ▼
      Perfil financiero
             │
      ┌──────┼──────┐
      ▼      ▼      ▼
  Saludable Observ. Riesgo
      │      │      │
      ▼      ▼      ▼
 Preventiva Correctiva Prioritaria
             │
             ▼
       Recomendación
```

Esta separación permite distinguir tres conceptos:

> **El umbral determina cuándo actuar.**

> **La regla de categoría determina qué recomendar.**

> **El perfil determina la intensidad y prioridad de la recomendación.**

---

# 15. Diferencia entre reglas del modelo y reglas del motor

Es importante no confundir la lógica utilizada por Data Science para generar el perfil con las reglas utilizadas por el Motor de Recomendaciones.

### Modelo de perfil

Data Science utiliza:

* nivel de endeudamiento;
* relación gasto/ingreso;
* frecuencia de ahorro;

para obtener un perfil:

```text
Saludable
En Observación
Riesgo
```

### Motor de recomendaciones

El motor utiliza:

* gastos por categoría;
* situación detectada;
* perfil financiero;

para determinar:

```text
Recomendación preventiva
Recomendación correctiva
Recomendación prioritaria
```

Por lo tanto:

```text
Modelo DS
Variables financieras
      ↓
Perfil

Motor de recomendaciones
Gastos por categoría + Perfil
      ↓
Recomendación
```

---

# 16. Consideraciones sobre los datos del modelo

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

Esta información corresponde al proceso de generación de los datos de entrenamiento del modelo y **no constituye una regla del Motor de Recomendaciones**.

Por ello, la especificación del motor deberá mantener separadas las reglas de negocio de las características particulares utilizadas para construir el dataset de entrenamiento.

---

# 17. Información confirmada y pendiente

## Confirmado por Data Science

* Actualmente se consideran 11 categorías.
* El perfil contempla los conceptos de endeudamiento, gasto/ingreso y frecuencia de ahorro.
* El sistema de puntuación utilizado para generar los perfiles.
* Los perfiles: **Saludable, En Observación y Riesgo**.
* Los rangos de puntuación correspondientes a cada perfil.

## Propuesto por el Motor de Recomendaciones

* Utilizar el perfil para adaptar la intensidad de las recomendaciones.
* Asociar Saludable con recomendaciones preventivas.
* Asociar En Observación con recomendaciones correctivas.
* Asociar Riesgo con recomendaciones prioritarias.
* Aplicar reglas especiales a Salud, Educación, Vivienda, Alimentación, Transporte, Electrónicos y Otros.
* Priorizar recomendaciones cuando existan múltiples situaciones.

## Pendiente de confirmar

* Contrato definitivo de entrada del modelo #2.
* Contrato definitivo de salida del modelo #2.
* Si el modelo devuelve únicamente el perfil o también una probabilidad/confianza.
* Features definitivas que consumirá el modelo en producción.
* Confirmación definitiva de las 11 categorías.
* Umbrales definitivos para cada categoría.
* Reglas definitivas de priorización.
* Cantidad máxima de recomendaciones que deberá recibir un usuario.
* Formato definitivo de las recomendaciones.

---

# 18. Estado de la especificación

| Elemento                          | Estado                                |
| --------------------------------- | ------------------------------------- |
| Propósito del motor               | Definido                              |
| Separación Backend / DS           | Definida conceptualmente              |
| 11 categorías                     | Propuesta actual                      |
| Perfiles financieros              | Confirmados por DS                    |
| Sistema de puntuación del perfil  | Informado por DS                      |
| Intensidad según perfil           | Propuesta de negocio                  |
| Reglas generales de recomendación | Propuestas                            |
| Reglas especiales                 | Propuestas                            |
| Umbrales por categoría            | Pendientes                            |
| Priorización definitiva           | Pendiente                             |
| Contrato Backend ↔ DS             | Pendiente                             |
| Implementación                    | Pendiente de cierre de especificación |

---

# 19. Próximos pasos

1. Confirmar con Data Science el contrato definitivo del modelo #2.
2. Confirmar si existe una probabilidad/confianza asociada al perfil.
3. Confirmar las features definitivas utilizadas por el modelo.
4. Confirmar las 11 categorías.
5. Investigar y validar los umbrales de las categorías.
6. Revisar la matriz de recomendaciones con el equipo.
7. Definir la estrategia definitiva de priorización.
8. Validar casos especiales mediante ejemplos reales o representativos.
9. Convertir la especificación de negocio en diseño técnico.
10. Implementar y probar el motor.

---

## 20. Resumen ejecutivo

> **El Motor de Recomendaciones transforma las situaciones detectadas en los gastos del usuario en recomendaciones personalizadas.**
>
> El modelo de Data Science determina el **perfil financiero** del usuario: Saludable, En Observación o Riesgo.
>
> El Motor de Recomendaciones utiliza ese perfil para determinar la **intensidad y prioridad** de las recomendaciones.
>
> Las reglas de recomendación permanecen separadas de la lógica utilizada para calcular el perfil, permitiendo que ambos componentes evolucionen de forma independiente.
>
> Actualmente están definidas las categorías, los perfiles proporcionados por Data Science y la estructura general de las recomendaciones. Los umbrales por categoría, la priorización definitiva y el contrato técnico con Data Science permanecen en validación.
