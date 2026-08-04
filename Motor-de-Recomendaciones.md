# Matriz de Recomendaciones Base

**Versión:** 0.1 — Propuesta inicial  
**Estado:** En validación  
**Módulo:** Motor de Recomendaciones Personalizadas  

---

## 1. Objetivo

Esta matriz define el comportamiento esperado del Motor de Recomendaciones para cada una de las 11 categorías de gasto.

Su objetivo es establecer **qué tipo de recomendación debe generar el negocio cuando se detecta una situación que requiere atención**, sin depender todavía de los umbrales numéricos definitivos.

Los umbrales determinarán posteriormente **cuándo se activa una recomendación**.

Esta matriz determina **qué recomendación corresponde una vez que se activa**.

---

## 2. Principio general

La recomendación deberá considerar dos elementos principales:

```text
Situación detectada
        +
Perfil financiero
        ↓
Tipo e intensidad de recomendación
```

Por lo tanto, una misma situación puede generar mensajes diferentes dependiendo del perfil financiero del usuario.

El motor deberá evitar tratar todos los gastos elevados de la misma manera.

---

## 3. Niveles de recomendación

### Preventiva

Se utiliza cuando la situación no representa una presión financiera significativa o cuando el perfil del usuario es favorable.

**Objetivo:** mantener buenos hábitos y prevenir un deterioro futuro.

---

### Correctiva

Se utiliza cuando existe una situación que requiere atención o cuando el perfil financiero indica que conviene modificar el comportamiento.

**Objetivo:** reducir o controlar una fuente de presión financiera.

---

### Prioritaria

Se utiliza cuando una situación relevante coincide con un perfil financiero desfavorable o representa una presión importante sobre la situación económica del usuario.

**Objetivo:** priorizar acciones que contribuyan a estabilizar la situación financiera.

---

# 4. Matriz general de recomendaciones

| Categoría           | Situación que se desea detectar                 | Recomendación base                                                                      | Enfoque                     |
| ------------------- | ----------------------------------------------- | --------------------------------------------------------------------------------------- | --------------------------- |
| **Vivienda**        | Carga elevada respecto al ingreso               | Revisar el costo de vivienda y buscar oportunidades de optimización                     | Planificación y estabilidad |
| **Servicios**       | Gasto elevado o recurrente                      | Revisar consumo, contratos y servicios que puedan optimizarse                           | Optimización                |
| **Alimentación**    | Gasto elevado respecto al ingreso               | Revisar planificación y distribución del presupuesto destinado a alimentación           | Planificación               |
| **Transporte**      | Gasto elevado o recurrente                      | Identificar oportunidades para optimizar los gastos de transporte                       | Optimización                |
| **Restaurante**     | Gasto discrecional elevado                      | Reducir la frecuencia o establecer un presupuesto específico para restaurantes          | Control del gasto           |
| **Entretenimiento** | Gasto discrecional elevado                      | Establecer límites para mantener el gasto bajo control                                  | Control del gasto           |
| **Vestuario**       | Gasto elevado o recurrente                      | Planificar las compras y diferenciar necesidades de gastos discrecionales               | Planificación               |
| **Electrónicos**    | Compra o gasto de alto impacto                  | Planificar las compras de alto valor y evaluar su impacto sobre el presupuesto          | Planificación               |
| **Salud**           | Presión financiera asociada a gastos de salud   | Planificar el impacto financiero de los gastos de salud sin reducir necesidades médicas | Protección y planificación  |
| **Educación**       | Presión financiera asociada a gastos educativos | Planificar los gastos educativos y evaluar alternativas de costo o financiación         | Planificación               |
| **Otros**           | Proporción elevada de gastos no identificados   | Revisar y desglosar los gastos clasificados como "Otros"                                | Identificación y control    |

---

# 5. Adaptación según el perfil financiero

La recomendación base deberá conservar su objetivo, pero cambiar su intensidad según el perfil.

## 5.1. Perfil favorable

El usuario presenta una situación financiera que no requiere una intervención fuerte.

El lenguaje deberá ser:

* preventivo;
* orientado a mantener hábitos;
* no alarmista;
* enfocado en oportunidades de mejora.

### Ejemplo

**Situación:** gasto elevado en restaurantes.

> Mantén bajo control tus gastos en restaurantes para conservar tu capacidad de ahorro.

---

## 5.2. Perfil intermedio

Existe una situación que requiere atención o una oportunidad clara de mejora.

El lenguaje deberá ser:

* correctivo;
* específico;
* orientado a la acción;
* moderadamente directo.

### Ejemplo

**Situación:** gasto elevado en restaurantes.

> Tus gastos en restaurantes están ejerciendo presión sobre tu presupuesto. Considera reducir su frecuencia para recuperar capacidad de ahorro.

---

## 5.3. Perfil de riesgo

La situación financiera requiere mayor atención y las condiciones detectadas pueden contribuir a mantener o aumentar la presión financiera.

El lenguaje deberá ser:

* directo;
* prioritario;
* orientado a acciones concretas;
* más crítico cuando corresponda.

### Ejemplo

**Situación:** gasto elevado en restaurantes.

> Tus gastos en restaurantes están contribuyendo a la presión sobre tu situación financiera. Prioriza reducir este gasto mientras estabilizas tus finanzas.

---

# 6. Matriz por categoría y perfil

La siguiente matriz representa la dirección que deberá tomar la recomendación. Los textos definitivos podrán ajustarse posteriormente.

| Categoría           | Perfil favorable                                                                  | Perfil intermedio                                                                         | Perfil de riesgo                                                                                                                                 |
| ------------------- | --------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Vivienda**        | Mantener una proporción sostenible y revisar oportunidades de optimización        | Revisar el costo de vivienda y buscar alternativas que reduzcan la presión presupuestaria | Priorizar la revisión de los gastos de vivienda y buscar alternativas para reducir la presión financiera                                         |
| **Servicios**       | Mantener controlado el consumo y revisar periódicamente los servicios contratados | Identificar servicios o consumos que puedan optimizarse                                   | Priorizar la reducción de gastos de servicios que no sean esenciales o puedan optimizarse                                                        |
| **Alimentación**    | Mantener una planificación adecuada del presupuesto alimentario                   | Revisar la distribución del gasto y buscar oportunidades de ahorro                        | Priorizar la optimización del presupuesto alimentario sin comprometer necesidades básicas                                                        |
| **Transporte**      | Mantener controlados los gastos de transporte                                     | Revisar frecuencia, alternativas y costos asociados al transporte                         | Priorizar la búsqueda de alternativas que reduzcan la presión del transporte sobre el presupuesto                                                |
| **Restaurante**     | Mantener bajo control la frecuencia de consumo                                    | Reducir la frecuencia o establecer un límite de gasto                                     | Priorizar la reducción de este gasto discrecional                                                                                                |
| **Entretenimiento** | Mantener un presupuesto definido para entretenimiento                             | Reducir o controlar los gastos de entretenimiento                                         | Priorizar la reducción de gastos de entretenimiento mientras se estabiliza la situación financiera                                               |
| **Vestuario**       | Planificar las compras y mantenerlas dentro del presupuesto                       | Revisar la frecuencia y necesidad de las compras                                          | Priorizar la reducción de compras discrecionales de vestuario                                                                                    |
| **Electrónicos**    | Planificar las compras de alto valor                                              | Evaluar el impacto de nuevas compras sobre el presupuesto                                 | Priorizar la postergación o revisión de compras no esenciales de alto valor                                                                      |
| **Salud**           | Mantener una planificación para posibles gastos médicos                           | Revisar cómo los gastos de salud afectan el presupuesto y planificar su impacto           | Priorizar la planificación financiera asociada a los gastos de salud sin recomendar reducir atención médica necesaria                            |
| **Educación**       | Mantener una planificación de los gastos educativos                               | Revisar el impacto de los gastos educativos y alternativas disponibles                    | Priorizar la planificación de estos gastos y evaluar alternativas que reduzcan su presión financiera sin asumir que la educación debe eliminarse |
| **Otros**           | Revisar periódicamente la composición de esta categoría                           | Identificar y clasificar los gastos para conocer dónde se concentra el presupuesto        | Priorizar la revisión y desagregación de estos gastos antes de recomendar reducciones                                                            |

---

# 7. Reglas especiales por categoría

La matriz anterior debe complementarse con reglas que eviten recomendaciones inadecuadas.

### Vivienda

No recomendar automáticamente abandonar o reducir una necesidad básica.

La recomendación debe centrarse inicialmente en:

* optimización;
* planificación;
* alternativas;
* sostenibilidad del gasto.

---

### Alimentación

No recomendar reducir indiscriminadamente el consumo de alimentos.

El objetivo debe ser optimizar:

* planificación;
* compras;
* distribución del presupuesto;
* desperdicio;
* alternativas de menor costo.

---

### Transporte

No asumir que todo gasto de transporte es prescindible.

Debe considerarse que puede ser necesario para:

* trabajo;
* educación;
* obligaciones familiares;
* actividades esenciales.

---

### Salud

Un gasto elevado en salud no debe interpretarse automáticamente como un comportamiento financiero negativo.

El motor debe evitar recomendaciones como:

> "Reduce tus gastos médicos."

En su lugar, debe enfocarse en el impacto financiero y la planificación.

---

### Educación

Un gasto elevado puede representar una inversión y no necesariamente una situación que deba reducirse.

La recomendación debe considerar planificación y alternativas antes que reducción automática.

---

### Electrónicos

Una compra puntual de alto valor no debe interpretarse automáticamente como un patrón de mala administración.

Cuando sea posible, deberá diferenciarse:

```text
Compra puntual
        ≠
Gasto recurrente
```

---

### Otros

Un valor elevado en esta categoría no permite conocer la naturaleza real del gasto.

Por ello, la primera acción recomendada debe ser **identificar y desglosar el gasto**.

---

# 8. Priorización

Cuando existan varias situaciones que podrían generar recomendaciones, el motor deberá priorizarlas.

Como principio inicial:

### Prioridad 1 — Estabilidad financiera

Situaciones que puedan afectar significativamente la capacidad del usuario para cubrir sus necesidades u obligaciones.

### Prioridad 2 — Capacidad de ahorro

Situaciones que reduzcan significativamente el margen disponible para ahorro u objetivos financieros.

### Prioridad 3 — Gastos discrecionales

Situaciones relacionadas con:

* restaurante;
* entretenimiento;
* vestuario;
* electrónicos.

### Prioridad 4 — Recomendaciones preventivas

Situaciones que no requieren una intervención inmediata pero pueden ayudar a mantener buenos hábitos.

La prioridad definitiva deberá validarse con el equipo antes de la implementación.

---

# 9. Ejemplo de funcionamiento

Supongamos que el sistema detecta:

* gasto elevado en Restaurante;
* gasto elevado en Entretenimiento;
* perfil financiero de riesgo.

El motor no debería generar simplemente:

> "Tus gastos son elevados."

Debería identificar las situaciones y priorizarlas.

Resultado conceptual:

### Recomendación prioritaria

> Tus gastos en restaurantes están contribuyendo a la presión sobre tu situación financiera. Prioriza reducir este gasto.

### Recomendación complementaria

> Tus gastos de entretenimiento también están ejerciendo presión sobre tu presupuesto. Considera reducirlos mientras estabilizas tu situación financiera.

El objetivo es que las recomendaciones sean **accionables, contextualizadas y priorizadas**, en lugar de ser una lista genérica de advertencias.

---

# 10. Relación con los umbrales

Esta matriz no define todavía los valores numéricos que activarán cada recomendación.

La relación será:

```text
                  ¿Supera el umbral?
                         │
                    ┌────┴────┐
                   NO        SÍ
                   │          │
              Sin alerta   Situación
                           detectada
                               │
                               ▼
                       Perfil financiero
                               │
                               ▼
                     Nivel de intervención
                               │
                               ▼
                     Recomendación base
                               │
                               ▼
                    Recomendación final
```

Por lo tanto:

**Los umbrales determinan cuándo actuar.**

**La matriz determina qué acción/recomendación corresponde.**

**El perfil determina la intensidad y prioridad de esa recomendación.**

---

# 11. Estado actual

| Elemento                           | Estado                                       |
| ---------------------------------- | -------------------------------------------- |
| 11 categorías                      | Propuesta basada en información actual de DS |
| Objetivo de cada recomendación     | Definido preliminarmente                     |
| Tratamiento especial de categorías | Definido preliminarmente                     |
| Niveles de intervención            | Propuestos                                   |
| Adaptación al perfil               | Definida conceptualmente                     |
| Priorización                       | Propuesta                                    |
| Umbrales                           | Pendientes de validación                     |
| Valores definitivos del perfil     | Pendientes de DS                             |
| Textos finales de recomendaciones  | Pendientes de revisión                       |
| Implementación                     | Pendiente                                    |

---

## 12. Nota de validación

Esta matriz representa una **propuesta de comportamiento de negocio**, no una implementación ni una versión definitiva del motor.

Las recomendaciones deberán revisarse nuevamente cuando:

1. Data Science confirme los valores y estructura del perfil financiero.
2. Se definan los umbrales definitivos.
3. Se conozcan las variables adicionales disponibles.
4. El equipo valide la prioridad de las situaciones.
5. Se realicen pruebas con datos representativos.
