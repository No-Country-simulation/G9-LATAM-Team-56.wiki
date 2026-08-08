# Motor de Recomendaciones Personalizadas

## 1. Propósito

El Motor de Recomendaciones Personalizadas tiene como objetivo generar consejos financieros adaptados a cada usuario a partir de:

* su **perfil financiero**;
* sus **categorías de mayor gasto**;
* las reglas de recomendación definidas para cada combinación de **categoría + perfil**.

El motor utiliza el perfil financiero como contexto para determinar el tipo de recomendación que corresponde a cada categoría de gasto.

La cantidad de categorías analizadas y la cantidad máxima de recomendaciones generadas deben ser configurables.

---

# 2. Alcance

El motor es responsable de:

* Recibir el perfil financiero del usuario.
* Recibir las categorías que forman parte del TOP N de gastos.
* Identificar la recomendación correspondiente a cada combinación de categoría y perfil.
* Asignar una prioridad a cada recomendación.
* Ordenar las recomendaciones.
* Aplicar el límite máximo de recomendaciones.
* Devolver las recomendaciones resultantes.

El motor **no es responsable de**:

* Calcular el perfil financiero.
* Clasificar transacciones.
* Determinar las categorías de las transacciones.
* Entrenar o ejecutar los modelos de Data Science.
* Determinar cómo Data Science obtiene el perfil.
* Presentar visualmente el perfil o las recomendaciones.

Estas responsabilidades pertenecen a otros componentes del sistema.

---

# 3. Principio fundamental del motor

El motor debe separar dos conceptos:

### Regla de recomendación

Determina:

> **¿Qué consejo corresponde para esta categoría y este perfil?**

Esta regla está definida por la combinación:

**Categoría + Perfil financiero**

### Regla de selección

Determina:

> **¿Qué categorías serán evaluadas y cuáles recomendaciones llegarán al resultado final?**

Esta regla depende de:

* `TOP_N`;
* prioridad;
* posición dentro del TOP N;
* `MAX_RECOMENDACIONES`.

Por lo tanto, modificar `TOP_N` o `MAX_RECOMENDACIONES` **no modifica la recomendación definida para una combinación de categoría + perfil**.

---

# 4. Información necesaria

## 4.1 Perfil financiero

El motor debe recibir uno de los perfiles:

* **Saludable**
* **En Observación**
* **Riesgo**

El motor utiliza el perfil como entrada y no necesita conocer el procedimiento utilizado para calcularlo.

---

## 4.2 Categorías de mayor gasto

Las categorías utilizadas por el motor corresponden a las categorías que se encuentran entre las de mayor gasto del usuario.

Actualmente se ha definido trabajar con un rango de:

**TOP 3 a TOP 5**

La cantidad concreta debe mantenerse configurable mediante:

`TOP_N`

Ejemplo:

```text
TOP_N = 3
```

significa que se analizan las tres categorías de mayor gasto.

```text
TOP_N = 5
```

significa que se analizan las cinco categorías de mayor gasto.

La posición de cada categoría debe conservarse porque se utilizará como criterio de ordenamiento cuando exista empate de prioridad.

---

## 4.3 Cantidad máxima de recomendaciones

La cantidad final de recomendaciones debe ser configurable mediante:

`MAX_RECOMENDACIONES`

El valor definitivo todavía debe ser establecido por el equipo.

Esto permite que el motor pueda generar, por ejemplo:

* 3 recomendaciones;
* 4 recomendaciones;
* 5 recomendaciones;

sin modificar las reglas de generación.

---

# 5. Categorías consideradas

Las categorías actualmente consideradas son:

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

Estas categorías corresponden a la definición actualmente proporcionada por el equipo de Data Science.

---

# 6. Matriz base de recomendaciones

Esta matriz constituye una de las principales reglas de negocio del motor.

Para cada combinación de categoría y perfil existe un comportamiento de recomendación previamente definido.

La recomendación correspondiente a una combinación **no cambia debido a la posición TOP N ni a la cantidad máxima de recomendaciones**.

Lo que cambia es si esa combinación llega o no a ser evaluada y posteriormente incluida en el resultado.

## Matriz de las 33 combinaciones

| Categoría           | 🟢 Saludable                                                                                     | 🟡 En Observación                                                                                      | 🔴 Riesgo                                                                                                                             |
| ------------------- | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------- |
| **Vivienda**        | Mantener una planificación estable del gasto de vivienda y evitar que aumente sin justificación. | Revisar el peso del gasto de vivienda dentro del presupuesto y buscar oportunidades de optimización.   | Priorizar la revisión del gasto de vivienda y evaluar alternativas para reducir la presión financiera cuando sea viable.              |
| **Servicios**       | Mantener controlados los servicios mediante hábitos de consumo eficientes.                       | Revisar servicios recurrentes y reducir consumos o costos que puedan optimizarse.                      | Priorizar la reducción de servicios no esenciales y revisar contratos o consumos para disminuir gastos.                               |
| **Alimentación**    | Mantener una planificación de compras que permita conservar el gasto bajo control.               | Revisar hábitos de compra y planificar mejor las compras para evitar gastos innecesarios.              | Priorizar la planificación de compras y reducir gastos evitables en alimentación sin comprometer necesidades básicas.                 |
| **Transporte**      | Mantener una planificación eficiente de los gastos de transporte.                                | Revisar alternativas de transporte y gastos recurrentes que puedan optimizarse.                        | Priorizar alternativas de menor costo y reducir gastos de transporte evitables cuando sea posible.                                    |
| **Restaurante**     | Mantener el gasto dentro de un presupuesto destinado a consumo fuera del hogar.                  | Reducir la frecuencia de comidas fuera del hogar y establecer un límite de gasto.                      | Priorizar la reducción de gastos en restaurantes y limitar el consumo fuera del hogar mientras se estabiliza la situación financiera. |
| **Entretenimiento** | Mantener un presupuesto definido para entretenimiento.                                           | Revisar gastos de entretenimiento y establecer límites para evitar afectar la capacidad de ahorro.     | Priorizar la reducción de gastos de entretenimiento y concentrarse temporalmente en gastos esenciales.                                |
| **Vestuario**       | Planificar las compras de vestuario y evitar compras innecesarias.                               | Revisar la frecuencia de compras y priorizar necesidades sobre compras no planificadas.                | Reducir temporalmente las compras de vestuario no esenciales y priorizar únicamente necesidades.                                      |
| **Electrónicos**    | Planificar las compras de electrónicos y priorizar necesidades reales.                           | Evitar compras impulsivas y evaluar si las adquisiciones pueden postergarse.                           | Postergar compras de electrónicos no esenciales y priorizar la recuperación de la estabilidad financiera.                             |
| **Salud**           | Mantener una planificación preventiva para afrontar gastos de salud.                             | Revisar la planificación de gastos médicos y procurar contar con una reserva para necesidades futuras. | Priorizar la planificación de gastos de salud y evitar recomendaciones que impliquen postergar necesidades médicas.                   |
| **Educación**       | Mantener una planificación adecuada de los gastos educativos.                                    | Revisar el impacto de los gastos educativos en el presupuesto y planificar pagos futuros.              | Priorizar la sostenibilidad del gasto educativo y revisar alternativas de financiamiento o planificación cuando corresponda.          |
| **Otros**           | Revisar periódicamente los gastos clasificados como "Otros" para mantenerlos identificados.      | Analizar y desglosar los gastos "Otros" para identificar oportunidades de control.                     | Priorizar la identificación y revisión de los gastos "Otros", especialmente cuando estén contribuyendo a la presión financiera.       |

---

# 7. Naturaleza de las recomendaciones

La matriz anterior también establece una diferencia importante entre tipos de gasto.

## 7.1 Categorías susceptibles de optimización

* Restaurante
* Entretenimiento
* Vestuario
* Electrónicos

Estas categorías permiten recomendaciones más directas relacionadas con:

* reducción;
* límites de gasto;
* postergación;
* control de compras;
* priorización de necesidades.

El nivel de exigencia de la recomendación aumenta cuando el perfil es más desfavorable.

---

## 7.2 Categorías esenciales

* Vivienda
* Servicios
* Alimentación
* Transporte

En estas categorías no se debe asumir que un gasto elevado implica que deba eliminarse o reducirse indiscriminadamente.

Las recomendaciones deben orientarse principalmente a:

* planificación;
* optimización;
* revisión;
* búsqueda de alternativas;
* reducción de gastos evitables.

---

## 7.3 Categorías sensibles

* Salud
* Educación

Estas categorías requieren especial cuidado.

Incluso cuando el perfil sea **Riesgo**, las recomendaciones no deben sugerir automáticamente postergar o eliminar necesidades médicas o educativas.

La recomendación debe orientarse a:

* planificación;
* sostenibilidad;
* organización;
* búsqueda de alternativas;
* previsión financiera.

---

## 7.4 Categoría Otros

La categoría `Otros` puede contener gastos de diferente naturaleza.

Por ello, el motor debe priorizar:

* identificación;
* revisión;
* desglose;
* control.

No debe asumir automáticamente que estos gastos son innecesarios.

---

# 8. Prioridad de las recomendaciones

Además del texto de recomendación, cada combinación debe tener una prioridad:

* **Alta**
* **Media**
* **Baja**

La prioridad representa la importancia de atender la recomendación dentro del conjunto generado.

La prioridad es independiente de la posición TOP N.

Por ejemplo:

```text
Restaurante + Riesgo
→ Prioridad Alta
```

La recomendación seguirá siendo de prioridad Alta aunque Restaurante sea TOP 1, TOP 3 o TOP 5.

---

# 9. Matriz propuesta de prioridades

La asignación actual propuesta es:

| Categoría       | 🟢 Saludable | 🟡 En Observación | 🔴 Riesgo |
| --------------- | :----------: | :---------------: | :-------: |
| Vivienda        |     Baja     |       Media       |    Alta   |
| Servicios       |     Baja     |       Media       |    Alta   |
| Alimentación    |     Baja     |       Media       |    Alta   |
| Transporte      |     Baja     |       Media       |    Alta   |
| Restaurante     |     Baja     |       Media       |    Alta   |
| Entretenimiento |     Baja     |       Media       |    Alta   |
| Vestuario       |     Baja     |       Media       |    Alta   |
| Electrónicos    |     Baja     |       Media       |    Alta   |
| Salud           |     Baja     |       Media       |   Media   |
| Educación       |     Baja     |       Media       |   Media   |
| Otros           |     Baja     |       Media       |    Alta   |

### Consideración

La prioridad de **Salud** y **Educación** en un perfil de Riesgo se mantiene en Media para evitar que el motor interprete automáticamente una situación financiera desfavorable como una necesidad de reducir o postergar gastos fundamentales.

Esta matriz debe considerarse una **propuesta de negocio hasta su validación definitiva por el equipo**.

---

# 10. Flujo general del motor

El funcionamiento puede representarse de la siguiente manera:

```text
Perfil financiero
        +
Categorías TOP_N
        +
TOP_N
        +
MAX_RECOMENDACIONES
        │
        ▼
Seleccionar categorías
        │
        ▼
Categoría + Perfil
        │
        ▼
Consultar matriz de recomendaciones
        │
        ▼
Asignar prioridad
        │
        ▼
Ordenar recomendaciones
        │
        ▼
Aplicar MAX_RECOMENDACIONES
        │
        ▼
Resultado final
```

---

# 11. Paso 1 — Selección mediante TOP_N

El motor recibe las categorías ordenadas según gasto y selecciona las primeras `TOP_N`.

Ejemplo:

```text
TOP_N = 3
```

Entrada:

| Posición | Categoría       |
| -------: | --------------- |
|        1 | Restaurante     |
|        2 | Vivienda        |
|        3 | Transporte      |
|        4 | Entretenimiento |
|        5 | Electrónicos    |

El motor solamente evalúa:

1. Restaurante
2. Vivienda
3. Transporte

---

# 12. Paso 2 — Aplicación de la matriz de recomendaciones

Para cada categoría seleccionada se consulta el perfil financiero.

Ejemplo:

```text
Perfil = Riesgo
Categoría = Restaurante
```

El motor obtiene de la matriz:

> Priorizar la reducción de gastos en restaurantes y limitar el consumo fuera del hogar mientras se estabiliza la situación financiera.

Si la categoría fuera Salud:

```text
Perfil = Riesgo
Categoría = Salud
```

el motor obtiene:

> Priorizar la planificación de gastos de salud y evitar recomendaciones que impliquen postergar necesidades médicas.

Por lo tanto, la matriz permite mantener un comportamiento coherente y predefinido.

---

# 13. Paso 3 — Asignación de prioridad

A cada recomendación se le asigna la prioridad definida para su combinación.

Ejemplo:

| Categoría   | Perfil | Prioridad |
| ----------- | ------ | --------- |
| Restaurante | Riesgo | Alta      |
| Vivienda    | Riesgo | Alta      |
| Salud       | Riesgo | Media     |

---

# 14. Paso 4 — Ordenamiento

El primer criterio de ordenamiento es:

**Prioridad**

```text
Alta
↓
Media
↓
Baja
```

El segundo criterio es:

**Posición dentro del TOP N**

Cuando dos recomendaciones tienen la misma prioridad, se muestra primero aquella cuya categoría tenga una posición superior en el TOP N.

Ejemplo:

| Categoría   | TOP | Prioridad |
| ----------- | --: | --------- |
| Restaurante |   1 | Alta      |
| Transporte  |   3 | Alta      |
| Vivienda    |   5 | Alta      |

Resultado:

1. Restaurante
2. Transporte
3. Vivienda

Por lo tanto:

> **La prioridad determina la importancia de la recomendación y la posición TOP N funciona como criterio de desempate.**

---

# 15. Paso 5 — Aplicación de MAX_RECOMENDACIONES

Una vez ordenadas las recomendaciones, se devuelve como máximo la cantidad establecida en:

`MAX_RECOMENDACIONES`

Ejemplo:

```text
MAX_RECOMENDACIONES = 3
```

Si existen:

1. Restaurante — Alta
2. Vivienda — Alta
3. Transporte — Alta
4. Salud — Media
5. Educación — Media

el resultado será:

1. Restaurante
2. Vivienda
3. Transporte

El cambio de `MAX_RECOMENDACIONES` no modifica ninguna de las reglas de la matriz.

---

# 16. Relación entre las reglas

Es importante diferenciar las funciones de cada elemento:

| Elemento                      | Función                                                                  |
| ----------------------------- | ------------------------------------------------------------------------ |
| **Perfil**                    | Determina el contexto financiero del usuario.                            |
| **Categoría**                 | Determina sobre qué gasto se realizará la recomendación.                 |
| **Matriz de recomendaciones** | Determina qué consejo corresponde a cada combinación categoría + perfil. |
| **Prioridad**                 | Determina qué tan importante es atender la recomendación.                |
| **TOP_N**                     | Determina qué categorías serán evaluadas.                                |
| **Posición TOP_N**            | Resuelve empates de prioridad.                                           |
| **MAX_RECOMENDACIONES**       | Determina cuántas recomendaciones se devuelven.                          |

Esto evita mezclar las reglas de **generación** con las reglas de **selección y ordenamiento**.

---

# 17. Ejemplo completo

Supongamos:

```text
Perfil = Riesgo
TOP_N = 5
MAX_RECOMENDACIONES = 3
```

Categorías:

| TOP | Categoría       |
| --: | --------------- |
|   1 | Salud           |
|   2 | Restaurante     |
|   3 | Entretenimiento |
|   4 | Vivienda        |
|   5 | Educación       |

Aplicando la matriz:

| TOP | Categoría       | Prioridad |
| --: | --------------- | --------- |
|   1 | Salud           | Media     |
|   2 | Restaurante     | Alta      |
|   3 | Entretenimiento | Alta      |
|   4 | Vivienda        | Alta      |
|   5 | Educación       | Media     |

Ordenadas por prioridad y posteriormente por TOP:

1. Restaurante — Alta — TOP 2
2. Entretenimiento — Alta — TOP 3
3. Vivienda — Alta — TOP 4
4. Salud — Media — TOP 1
5. Educación — Media — TOP 5

Aplicando:

```text
MAX_RECOMENDACIONES = 3
```

Resultado:

1. Restaurante
2. Entretenimiento
3. Vivienda

La recomendación de Salud no aparece en este resultado porque su prioridad es Media y existe un límite de tres recomendaciones.

Este comportamiento deberá revisarse si posteriormente el equipo determina que alguna categoría debe tener una inclusión garantizada.

---

# 18. Datos necesarios para la implementación

## Entradas

El motor necesita conceptualmente:

```text
perfilFinanciero
categoriasTop
TOP_N
MAX_RECOMENDACIONES
```

Cada elemento de `categoriasTop` debe permitir conocer como mínimo:

```text
categoria
posicion
```

El monto del gasto puede mantenerse como dato adicional si posteriormente se determina que alguna regla del motor lo necesita.

---

## Reglas internas

La implementación deberá disponer de:

1. Catálogo de categorías.
2. Matriz de recomendaciones categoría + perfil.
3. Matriz de prioridades categoría + perfil.
4. Regla de ordenamiento.
5. Parámetro `TOP_N`.
6. Parámetro `MAX_RECOMENDACIONES`.

---

# 19. Información pendiente de validación

Antes de considerar la implementación como definitiva, deben confirmarse:

* Formato definitivo del perfil recibido desde Data Science.
* Valores exactos que puede asumir el perfil.
* Formato definitivo de las categorías.
* Si las categorías llegarán ordenadas por gasto.
* Si el Backend recibirá el monto asociado a cada categoría.
* Valor inicial de `TOP_N`.
* Valor inicial de `MAX_RECOMENDACIONES`.
* Confirmación definitiva de las 11 categorías.
* Validación de la matriz de recomendaciones.
* Validación de la matriz de prioridades.
* Validación de los textos definitivos.

---

# 20. Decisiones actuales

| Decisión                                             | Estado                   |
| ---------------------------------------------------- | ------------------------ |
| Utilizar las categorías de mayor gasto               | Definido                 |
| Trabajar con TOP 3 a TOP 5                           | Definido conceptualmente |
| Mantener `TOP_N` configurable                        | Definido                 |
| Mantener `MAX_RECOMENDACIONES` configurable          | Definido                 |
| Utilizar el perfil para personalizar recomendaciones | Definido                 |
| Matriz de 33 combinaciones categoría + perfil        | Propuesta definida       |
| Prioridades Alta / Media / Baja                      | Propuesta definida       |
| Prioridad antes que posición TOP                     | Definido                 |
| TOP como criterio de desempate                       | Definido                 |
| Regla de protección obligatoria para categorías      | No definida              |
| Valor definitivo de `MAX_RECOMENDACIONES`            | Pendiente                |
| Contrato definitivo Backend ↔ Data Science           | Pendiente                |
| Validación final de las matrices                     | Pendiente                |

---

# 21. Resumen del comportamiento

El motor funciona bajo el siguiente principio:

> **Las categorías de mayor gasto determinan qué gastos serán analizados; el perfil financiero determina el contexto de la recomendación; la matriz de categoría + perfil determina qué consejo corresponde; la prioridad determina su importancia; la posición dentro del TOP N resuelve empates; y `MAX_RECOMENDACIONES` determina cuántos consejos se entregan finalmente.**

La matriz de recomendaciones constituye la **regla de negocio base del motor** y permanece independiente de la cantidad de categorías seleccionadas y de la cantidad máxima de recomendaciones.

Los cambios en `TOP_N` o `MAX_RECOMENDACIONES` afectan la selección y el resultado final, pero **no alteran el contenido de las recomendaciones definidas para cada combinación de categoría y perfil**.
