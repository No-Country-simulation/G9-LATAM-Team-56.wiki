# Propuesta de Especificación de Negocio del Motor de Recomendaciones

**Versión:** 0.1 — Propuesta inicial  
**Estado:** En definición y validación  
**Módulo:** Motor de Recomendaciones Personalizadas  
**Dependencias:** Evaluación financiera y modelo de perfil de Data Science  

---

## 1. Propósito

El Motor de Recomendaciones Personalizadas tiene como objetivo generar recomendaciones financieras adaptadas a la situación particular de cada usuario.

El motor debe identificar situaciones relevantes dentro de los gastos del usuario, evaluar su nivel de atención y generar recomendaciones cuya intensidad y prioridad sean coherentes con el perfil financiero obtenido.

El propósito no es únicamente detectar que un gasto es elevado, sino **transformar esa detección en una recomendación útil y contextualizada para el usuario**.

---

## 2. Alcance

### 2.1. El motor contempla

El motor deberá:

* analizar los gastos agrupados en las categorías financieras definidas por el proyecto;
* identificar situaciones que puedan requerir atención;
* utilizar indicadores financieros y de comportamiento para evaluar dichas situaciones;
* considerar el perfil financiero obtenido mediante el modelo correspondiente de Data Science;
* adaptar la intensidad de las recomendaciones al perfil financiero;
* priorizar las situaciones más relevantes;
* generar recomendaciones comprensibles y orientadas a la acción.

### 2.2. El motor no contempla

El motor de recomendaciones no será responsable de:

* clasificar las transacciones individuales;
* entrenar modelos de Machine Learning;
* determinar por sí mismo el perfil financiero del usuario;
* reemplazar asesoramiento financiero profesional;
* modificar las categorías proporcionadas por Data Science;
* asumir que un gasto elevado representa necesariamente una mala decisión financiera.

La clasificación de transacciones corresponde al modelo de clasificación de Data Science, mientras que la determinación del perfil corresponde al modelo de perfil definido por dicho equipo.

---

## 3. Principio de separación de responsabilidades

El sistema deberá mantener separadas las siguientes responsabilidades:

```text
Transacciones
      ↓
Modelo de clasificación DS
      ↓
Categoría de cada transacción
      ↓
Resumen de gastos
      ↓
Evaluación / información financiera
      ↓
Modelo de perfil DS
      ↓
Perfil financiero
      ↓
Motor de recomendaciones
      ↓
Recomendaciones personalizadas
```

El Motor de Recomendaciones **no debe calcular nuevamente el perfil financiero**.

El perfil obtenido de Data Science constituye una entrada para adaptar las recomendaciones, pero las reglas de recomendación deben permanecer conceptualmente independientes del mecanismo utilizado para obtener dicho perfil.

Esto permite que una modificación futura del modelo de Data Science no implique necesariamente modificar las reglas de negocio del motor.

---

## 4. Categorías consideradas

La propuesta utiliza las 11 categorías actualmente proporcionadas por el equipo de Data Science:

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

Estas categorías se consideran **provisionales hasta su confirmación definitiva por Data Science**.

### 4.1. Naturaleza preliminar de las categorías

| Categoría       | Naturaleza preliminar                        |
| --------------- | -------------------------------------------- |
| Vivienda        | Necesidad básica                             |
| Servicios       | Necesidad básica                             |
| Alimentación    | Necesidad básica                             |
| Transporte      | Necesidad básica / variable                  |
| Restaurante     | Gasto discrecional                           |
| Entretenimiento | Gasto discrecional                           |
| Vestuario       | Necesidad o gasto discrecional               |
| Electrónicos    | Gasto variable / potencialmente discrecional |
| Salud           | Gasto sensible                               |
| Educación       | Gasto sensible / inversión                   |
| Otros           | No determinado                               |

Esta clasificación no pretende determinar si un gasto es bueno o malo. Su finalidad es ayudar a definir el tipo de recomendación apropiado para cada categoría.

---

## 5. Principios de evaluación

El motor deberá evitar interpretar una categoría de forma aislada.

Un gasto deberá analizarse considerando, cuando la información esté disponible:

* relación con el ingreso;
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

Por ejemplo, un gasto elevado en Salud puede deberse a una situación extraordinaria y no representar un comportamiento financiero que deba ser reducido.

---

## 6. Indicadores de negocio

### 6.1. Indicador principal

Como propuesta inicial, el indicador principal para muchas categorías será la relación entre el gasto de la categoría y el ingreso mensual.

Este indicador permite analizar el peso relativo que tiene una categoría dentro de la capacidad económica del usuario.

### 6.2. Indicadores complementarios

Dependiendo de la categoría, podrán utilizarse adicionalmente:

* frecuencia de transacciones;
* monto individual;
* recurrencia;
* proporción del gasto total;
* concentración del gasto;
* comportamiento excepcional.

No todas las categorías requieren necesariamente todos los indicadores.

Por ejemplo, una compra de Electrónicos de gran magnitud puede requerir una interpretación diferente a una serie de pequeños gastos en Restaurante.

---

## 7. Evaluación mediante niveles de atención

La evaluación de una categoría deberá permitir distinguir, como mínimo, tres situaciones:

### Nivel normal

El comportamiento observado no requiere una intervención específica.

Puede generarse una recomendación preventiva cuando resulte útil.

### Nivel de atención

El comportamiento merece seguimiento o una posible modificación.

La recomendación deberá orientarse a corregir o mejorar el comportamiento antes de que produzca una presión financiera mayor.

### Nivel alto

El comportamiento representa una situación que merece atención prioritaria, especialmente cuando coincide con un perfil financiero desfavorable.

La recomendación deberá ser más directa y orientada a la estabilización financiera.

---

## 8. Relación entre situación y perfil financiero

El perfil financiero no determina si una categoría supera o no un umbral.

En cambio, debe utilizarse para determinar **la intensidad y prioridad de la recomendación**.

Conceptualmente:

```text
Situación detectada
        +
Perfil financiero
        ↓
Nivel de intervención
        ↓
Recomendación
```

Por ejemplo, una misma condición de gasto puede producir diferentes recomendaciones:

| Situación     | Perfil favorable | Perfil intermedio | Perfil de riesgo |
| ------------- | ---------------- | ----------------- | ---------------- |
| Gasto elevado | Preventiva       | Correctiva        | Prioritaria      |

### 8.1. Recomendación preventiva

Orientada a mantener buenos hábitos y evitar que una situación se deteriore.

### 8.2. Recomendación correctiva

Orientada a modificar un comportamiento que actualmente ejerce presión sobre el presupuesto.

### 8.3. Recomendación prioritaria

Orientada a estabilizar la situación financiera cuando existe una condición relevante y el perfil indica una mayor vulnerabilidad.

Los nombres definitivos de los perfiles deberán coincidir con los valores finalmente definidos por Data Science.

---

## 9. Reglas preliminares por categoría

### 9.1. Vivienda

**Objetivo:** detectar una carga elevada del gasto de vivienda respecto al ingreso.

**Indicador principal:** proporción del ingreso destinada a vivienda.

**Tipo de recomendación:** planificación y optimización.

Debido a que se trata de una necesidad básica, el motor no deberá recomendar simplemente "eliminar" o "reducir" el gasto sin considerar el contexto.

---

### 9.2. Servicios

**Objetivo:** detectar una presión elevada o recurrente derivada de servicios.

**Indicadores:** proporción del ingreso y, cuando sea posible, recurrencia.

**Tipo de recomendación:** optimización.

Las recomendaciones pueden orientarse a revisar consumos, contratos o servicios prescindibles.

---

### 9.3. Alimentación

**Objetivo:** detectar un gasto elevado en alimentación respecto a la capacidad económica del usuario.

**Indicadores:** proporción del ingreso y, cuando esté disponible, frecuencia.

Debido a que se trata de una necesidad básica, las recomendaciones deberán centrarse en planificación, organización y optimización, evitando recomendar reducciones indiscriminadas.

---

### 9.4. Transporte

**Objetivo:** detectar una presión relevante del transporte sobre el presupuesto.

**Indicadores:** proporción del ingreso y frecuencia.

La recomendación deberá considerar que el transporte puede ser necesario para trabajar, estudiar u otras actividades esenciales.

---

### 9.5. Restaurante

**Objetivo:** detectar un nivel elevado de gasto discrecional en restaurantes.

**Indicador principal:** proporción del ingreso.

**Indicadores complementarios:** frecuencia de consumo.

La recomendación puede orientarse a reducir frecuencia, establecer límites o planificar este tipo de gasto.

---

### 9.6. Entretenimiento

**Objetivo:** identificar un nivel elevado de gasto discrecional.

**Indicadores:** proporción del ingreso y frecuencia.

La recomendación deberá enfocarse en controlar o planificar el gasto, especialmente cuando exista una situación financiera vulnerable.

---

### 9.7. Vestuario

**Objetivo:** identificar gastos de vestuario elevados o recurrentes.

**Indicadores:** proporción del ingreso, frecuencia y, cuando sea relevante, monto individual.

Debido a que el vestuario puede representar tanto una necesidad como un gasto discrecional, las recomendaciones deberán evitar asumir que todo gasto de esta categoría es innecesario.

---

### 9.8. Electrónicos

**Objetivo:** identificar compras que puedan representar un impacto importante sobre el presupuesto.

**Indicadores propuestos:**

* proporción respecto al ingreso;
* monto individual;
* frecuencia;
* recurrencia.

No se establecerá inicialmente que una compra elevada de electrónicos represente por sí misma una mala situación financiera.

Una compra puntual y planificada debe poder diferenciarse conceptualmente de un patrón recurrente de gastos elevados.

---

### 9.9. Salud

**Objetivo:** identificar cuándo los gastos de salud representan una presión significativa sobre la situación financiera.

**Indicador:** proporción del ingreso.

Esta categoría requiere un tratamiento especial.

El motor **no deberá recomendar automáticamente reducir gastos médicos** debido a que un gasto elevado puede corresponder a una necesidad legítima o extraordinaria.

Las recomendaciones deberán orientarse, cuando corresponda, a planificación financiera, previsión y manejo del impacto económico.

---

### 9.10. Educación

**Objetivo:** identificar cuándo los gastos educativos generan una presión relevante sobre el presupuesto.

**Indicador:** proporción del ingreso.

La recomendación deberá considerar que educación puede representar tanto un gasto necesario como una inversión de largo plazo.

No deberá asumirse automáticamente que un gasto elevado en educación debe reducirse.

---

### 9.11. Otros

**Objetivo:** identificar una proporción significativa de gastos cuya naturaleza no está determinada.

**Indicadores:**

* proporción respecto al ingreso;
* proporción respecto al gasto total.

Un nivel elevado de esta categoría deberá generar principalmente una recomendación de revisión y comprensión del gasto.

No se deberá recomendar automáticamente reducir "Otros", debido a que la categoría puede contener gastos de naturalezas muy diferentes.

---

## 10. Umbrales

Los umbrales se encuentran actualmente en estado de propuesta y validación.

La siguiente matriz representa el estado actual de la investigación:

| Categoría       | Indicador principal         | Umbral propuesto                        | Estado             |
| --------------- | --------------------------- | --------------------------------------- | ------------------ |
| Vivienda        | % del ingreso               | ≤30% normal; 31–40% atención; >40% alto | Referencia inicial |
| Servicios       | % del ingreso               | ≤10% / 10–15% / >15%                    | Propuesta          |
| Alimentación    | % del ingreso               | ≤15% / 15–20% / >20%                    | Propuesta          |
| Transporte      | % del ingreso               | ≤15% / 15–20% / >20%                    | Propuesta          |
| Restaurante     | % del ingreso               | ≤5% / 5–10% / >10%                      | Propuesta          |
| Entretenimiento | % del ingreso               | ≤5% / 5–10% / >10%                      | Propuesta          |
| Vestuario       | % del ingreso               | ≤5% / 5–8% / >8%                        | Propuesta          |
| Electrónicos    | % ingreso + comportamiento  | Pendiente                               | Por definir        |
| Salud           | % del ingreso               | Pendiente                               | Por definir        |
| Educación       | % del ingreso               | Pendiente                               | Por definir        |
| Otros           | % del ingreso / gasto total | ≤5% / 5–10% / >10%                      | Propuesta          |

Estos valores **no deben considerarse todavía como reglas definitivas de producción**.

Los umbrales deberán ser validados posteriormente por el equipo y ajustados según la información disponible y las características reales de los usuarios del proyecto.

---

## 11. Priorización de recomendaciones

El motor no debería generar una recomendación independiente con la misma importancia para cada condición detectada.

Las situaciones deberán priorizarse considerando su impacto potencial.

### Prioridad alta

Principalmente:

* situaciones que comprometan necesidades básicas;
* situaciones que puedan afectar la capacidad de ahorro;
* situaciones relevantes combinadas con un perfil financiero desfavorable.

### Prioridad media

Situaciones que requieran corrección u optimización, pero que no representen una amenaza inmediata para la estabilidad financiera.

### Prioridad baja

Situaciones menores o recomendaciones preventivas.

La lógica definitiva de priorización deberá validarse antes de la implementación.

---

## 12. Reglas especiales

### Salud

Un gasto elevado no implica que deba reducirse la atención médica.

### Educación

Un gasto elevado puede corresponder a una inversión de largo plazo.

### Vivienda

Una recomendación debe considerar que se trata de una necesidad básica.

### Alimentación

La recomendación deberá orientarse a optimización y planificación, no a reducir necesidades básicas de forma indiscriminada.

### Transporte

Debe considerarse que puede ser necesario para actividades laborales o educativas.

### Electrónicos

Debe diferenciarse entre compras puntuales y patrones recurrentes.

### Otros

Un gasto elevado debe motivar una revisión antes de recomendar una reducción.

---

## 13. Principio de adaptación del mensaje

La recomendación no debe ser únicamente una descripción de la condición detectada.

Debe responder:

1. ¿Qué está ocurriendo?
2. ¿Por qué merece atención?
3. ¿Qué debería considerar el usuario?
4. ¿Qué tan prioritaria es la acción?

La intensidad del mensaje deberá aumentar cuando exista una combinación de:

* condición financiera desfavorable;
* gasto relevante;
* baja capacidad de ahorro;
* elevado endeudamiento;
* perfil financiero desfavorable.

---

## 14. Ejemplo conceptual

Supongamos que el sistema detecta:

> Gasto elevado en Restaurante.

La condición detectada es la misma, pero el mensaje puede variar según el perfil:

**Perfil favorable — recomendación preventiva**

> Mantén bajo control tus gastos en restaurantes para conservar tu capacidad de ahorro.

**Perfil intermedio — recomendación correctiva**

> Tus gastos en restaurantes están ejerciendo presión sobre tu presupuesto. Considera reducir su frecuencia para recuperar capacidad de ahorro.

**Perfil de riesgo — recomendación prioritaria**

> Tus gastos en restaurantes están contribuyendo a la presión sobre tu situación financiera. Prioriza reducir este gasto mientras estabilizas tus finanzas.

El ejemplo demuestra que **la regla de negocio de la categoría permanece independiente del perfil**, mientras que la forma y prioridad de la recomendación se adapta al contexto financiero.

---

## 15. Estado de la propuesta

Esta especificación debe considerarse un documento de trabajo.

### Definido

* propósito del motor;
* separación respecto al modelo de perfil;
* 11 categorías consideradas;
* principios generales de evaluación;
* necesidad de adaptar la intensidad de las recomendaciones;
* necesidad de priorización;
* tratamiento especial de determinadas categorías.

### Propuesto

* clasificación preliminar de categorías;
* indicadores complementarios;
* niveles normal / atención / alto;
* umbrales iniciales;
* estrategia de priorización.

### Pendiente de validación

* nombre y valores definitivos de los perfiles de Data Science;
* salida exacta del modelo #2;
* existencia de probabilidad/confianza del modelo;
* variables/features utilizadas por el modelo #2;
* umbrales definitivos;
* reglas definitivas de priorización;
* cantidad máxima de recomendaciones a mostrar;
* contrato definitivo entre Backend y Data Science.

---

## 16. Próximos pasos

1. Validar esta propuesta con el equipo.
2. Obtener de Data Science la definición definitiva del modelo de perfil.
3. Confirmar las categorías definitivas.
4. Validar los indicadores necesarios.
5. Revisar y aprobar los umbrales.
6. Definir la matriz definitiva de recomendaciones.
7. Definir los casos especiales.
8. Convertir la especificación de negocio en diseño técnico.
9. Implementar el motor.
10. Crear pruebas para las reglas de negocio.

**La implementación técnica deberá comenzar después de completar la validación de las reglas de negocio y de contar con la información necesaria del modelo de perfil.**
