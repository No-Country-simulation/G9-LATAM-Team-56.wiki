# Investigación preliminar del análisis financiero

Documento de referencia elaborado para comprender las posibles entradas, cálculos y dependencia del Motor de Recomendaciones respecto al modelo de perfil financiero.

Estado: Investigación preliminar.
No constituye la especificación definitiva del análisis financiero.

> **Estado:** En desarrollo — MVP  
> **Versión:** 1.1  
> **Última actualización:** 2026-07-31  
> **Componente:** Back-End  

---

## 1. Propósito

La Evaluación Financiera es el componente encargado de procesar la información financiera del usuario y obtener indicadores que permitan conocer su situación económica.

Su objetivo es transformar los datos de entrada en información financiera estructurada que pueda ser utilizada posteriormente para determinar el perfil financiero y generar recomendaciones personalizadas.

De forma simplificada:

```text
Datos financieros
       ↓
Cálculos
       ↓
Indicadores financieros
       ↓
Evaluación de condiciones
       ↓
Perfil financiero
```

> **Importante:** la evaluación financiera y el motor de recomendaciones son componentes diferentes. La evaluación determina información sobre la situación financiera; el motor utiliza esa información para decidir qué recomendaciones presentar.

---

## 2. Datos de entrada

Actualmente, el componente recibe la información mediante `FinancierAnalysisRequest`.

Los datos principales son:

| Campo                | Tipo                  | Descripción                             |
| :------------------- | :-------------------- | :-------------------------------------- |
| `ingresoMensual`     | `Double`              | Ingreso mensual del usuario             |
| `nivelEndeudamiento` | `Double`              | Porcentaje de endeudamiento del usuario |
| `frecuenciaAhorro`   | `String`              | Frecuencia declarada de ahorro          |
| `resumenGastos`      | `Map<String, Double>` | Gastos agrupados por categoría          |

### Ejemplo

```json
{
  "ingresoMensual": 5000.0,
  "nivelEndeudamiento": 35.0,
  "frecuenciaAhorro": "Media",
  "resumenGastos": {
    "vivienda": 1500.0,
    "servicios": 300.0,
    "alimentacion": 500.0,
    "transporte": 300.0,
    "restaurante": 150.0,
    "entretenimiento": 100.0,
    "vestuario": 80.0,
    "electronicos": 0.0,
    "salud": 200.0,
    "educacion": 100.0,
    "otros": 50.0
  }
}
```

---

## 3. Origen de los datos

La fuente definitiva de los datos dependerá de la integración con el equipo de Ciencia de Datos.

Actualmente se utilizan datos estáticos para desarrollar y validar la lógica del Back-End.

El flujo previsto es:

```text
Transacciones
      ↓
Modelo DS #1
      ↓
Categoría de cada transacción
      ↓
Agrupación por categoría
      ↓
resumenGastos
      ↓
Evaluación Financiera
```

Por lo tanto, `resumenGastos` representa información que, en el flujo definitivo, será construida a partir de las transacciones clasificadas por el modelo de Ciencia de Datos.

El Back-End no es responsable de clasificar individualmente las transacciones.

---

## 4. Categorías de gastos

Las categorías actualmente previstas para el sistema son:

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

Estas categorías corresponden a la clasificación actualmente proporcionada por el equipo de Ciencia de Datos y podrían sufrir modificaciones mientras se define el contrato definitivo de integración.

La evaluación financiera debe utilizar las categorías que finalmente sean acordadas entre Back-End y Ciencia de Datos.

---

## 5. Validación de los datos

Antes de realizar los cálculos, los datos de entrada deben cumplir las restricciones definidas en el DTO.

### Ingreso mensual

```text
No puede ser nulo.
Debe ser positivo.
```

### Nivel de endeudamiento

```text
No puede ser nulo.
Debe estar entre 0% y 100%.
```

### Frecuencia de ahorro

Valores permitidos actualmente:

```text
Alta
Media
Baja
```

### Resumen de gastos

El resumen de gastos es obligatorio y debe contener los valores utilizados por la evaluación.

Estas validaciones tienen como objetivo evitar que datos inválidos lleguen a la lógica de cálculo.

> Las validaciones de entrada y las reglas financieras no son lo mismo. La validación determina si el dato puede ser procesado; la regla financiera determina qué significa ese dato dentro de la evaluación.

---

## 6. Cálculo del gasto total

El primer cálculo utilizado por la evaluación es el gasto total.

Se obtiene sumando los gastos de todas las categorías recibidas.

### Fórmula

```text
Gasto Total =
    Vivienda
  + Servicios
  + Alimentación
  + Transporte
  + Restaurante
  + Entretenimiento
  + Vestuario
  + Electrónicos
  + Salud
  + Educación
  + Otros
```

De forma general:

```text
Gasto Total = Σ Gastos por categoría
```

### Ejemplo

Si el usuario tiene:

```text
Vivienda          Bs 1.500
Servicios         Bs   300
Alimentación      Bs   500
Transporte        Bs   300
Restaurante       Bs   150
Entretenimiento   Bs   100
Vestuario         Bs    80
Electrónicos      Bs     0
Salud             Bs   200
Educación         Bs   100
Otros             Bs    50
```

Entonces:

```text
Gasto Total = Bs 3.280
```

---

## 7. Porcentaje de gasto por categoría

Para conocer qué proporción del ingreso se destina a cada categoría, se calcula el porcentaje correspondiente.

### Fórmula

```text
Porcentaje de categoría = (Gasto de la categoría / Ingreso mensual) × 100
```

### Ejemplo

Si:

```text
Ingreso mensual = Bs 5.000
Vivienda = Bs 1.500
```

Entonces:

```text
(1.500 / 5.000) × 100 = 30%
```

El usuario destina el **30% de su ingreso mensual a vivienda**.

Este cálculo permite posteriormente evaluar si una determinada categoría representa una proporción elevada del ingreso.

---

## 8. Porcentaje de gasto total respecto al ingreso

También puede compararse el gasto total con el ingreso mensual.

### Fórmula

```text
Porcentaje de gasto total = (Gasto Total / Ingreso mensual) × 100
```

Este indicador permite conocer qué porcentaje del ingreso mensual está siendo utilizado por los gastos registrados.

### Interpretación general

```text
Gasto Total < Ingreso
        ↓
Existe margen entre ingresos y gastos

Gasto Total ≈ Ingreso
        ↓
Existe poco margen financiero

Gasto Total > Ingreso
        ↓
Los gastos superan los ingresos registrados
```

Este indicador debe interpretarse junto con los demás datos y no de forma aislada.

---

## 9. Condiciones financieras

Los indicadores calculados permiten identificar condiciones que pueden requerir atención.

Una condición financiera es una situación concreta detectada a partir de los datos.

Por ejemplo:

```text
Indicador:
Porcentaje de vivienda = 55%

        ↓

Condición:
Gasto de vivienda elevado
```

Otro ejemplo:

```text
Indicador:
Nivel de endeudamiento = 65%

        ↓

Condición:
Endeudamiento elevado
```

Estas condiciones son diferentes del perfil financiero.

> **Condición:** describe un problema o característica específica.
>
> **Perfil:** describe la situación financiera general del usuario.

Las condiciones detectadas posteriormente pueden ser utilizadas por el Motor de Recomendaciones.

---

## 10. Perfil financiero

El perfil financiero representa una evaluación general de la situación económica del usuario.

En la implementación actual, el perfil se obtiene mediante una lógica provisional desarrollada para permitir la validación del flujo del Back-End.

Esta lógica no debe considerarse todavía el mecanismo definitivo.

El flujo actual puede representarse como:

```text
Datos financieros
       ↓
Indicadores
       ↓
Reglas provisionales
       ↓
Perfil provisional
```

---

## 11. Integración futura con Ciencia de Datos

El equipo de Ciencia de Datos está desarrollando un modelo que será responsable de determinar el perfil financiero.

Por el momento, no está definido de forma definitiva:

* el formato exacto de entrada del modelo;
* el formato exacto de salida;
* las categorías o clases definitivas del perfil;
* si devolverá una probabilidad;
* si devolverá un nivel de confianza;
* cómo deberá interpretarse dicha probabilidad o confianza.

Por esta razón, la implementación actual mantiene una lógica provisional para el perfil.

Cuando el contrato de integración sea definido, esta sección deberá actualizarse.

### Flujo esperado

```text
Datos financieros
       ↓
Indicadores necesarios
       ↓
Modelo DS #2
       ↓
Perfil financiero
       ↓
Motor de recomendaciones
```

El modelo de Ciencia de Datos será la fuente definitiva del perfil una vez completada la integración.

---

## 12. Separación entre evaluación y recomendaciones

La evaluación financiera no debe generar directamente los mensajes que verá el usuario.

Su responsabilidad termina en proporcionar información financiera estructurada.

```text
Evaluación Financiera
        │
        ├── Indicadores
        ├── Condiciones
        └── Perfil
               │
               ▼
      Motor de Recomendaciones
               │
               ▼
        Mensajes al usuario
```

Esta separación permite que las reglas de cálculo puedan modificarse sin tener que modificar necesariamente la lógica utilizada para redactar o priorizar las recomendaciones.

---

## 13. Ejemplo de evaluación

Supongamos:

```text
Ingreso mensual:       Bs 5.000
Endeudamiento:         60%
Ahorro:                Bajo

Gastos:
Vivienda:              Bs 2.500
Servicios:             Bs   300
Alimentación:          Bs   600
Transporte:            Bs   300
Restaurante:           Bs   250
Entretenimiento:       Bs   150
Vestuario:             Bs   100
Electrónicos:          Bs     0
Salud:                 Bs   200
Educación:             Bs     0
Otros:                 Bs   100
```

### Paso 1 — Gasto total

```text
Gasto Total = Bs 4.500
```

### Paso 2 — Porcentaje de vivienda

```text
(2.500 / 5.000) × 100 = 50%
```

### Paso 3 — Porcentaje de gasto total

```text
(4.500 / 5.000) × 100 = 90%
```

### Paso 4 — Condiciones detectadas

Por ejemplo:

```text
• Endeudamiento elevado
• Frecuencia de ahorro baja
• Alta proporción del ingreso destinada a vivienda
• Alta proporción del ingreso destinada a gastos
```

### Paso 5 — Perfil

El perfil provisional se determina mediante la lógica actualmente implementada.

### Paso 6 — Recomendaciones

Las condiciones detectadas y el perfil son entregados al Motor de Recomendaciones.

La evaluación financiera **no decide por sí misma qué recomendaciones mostrar**.

---

## 14. Responsabilidades del componente

La Evaluación Financiera es responsable de:

* recibir los datos financieros;
* trabajar con el resumen de gastos por categoría;
* calcular los indicadores financieros;
* detectar condiciones financieras;
* proporcionar los resultados necesarios para determinar el perfil;
* proporcionar la información necesaria al Motor de Recomendaciones.

No es responsable de:

* clasificar transacciones individuales;
* entrenar modelos de Ciencia de Datos;
* determinar definitivamente el perfil cuando el modelo de DS esté integrado;
* redactar recomendaciones;
* determinar la prioridad final de las recomendaciones.

---

## 15. Estado de implementación

| Funcionalidad                        | Estado                  |
| :----------------------------------- | :---------------------- |
| Recepción de ingreso mensual         | Pendiente               |
| Recepción de nivel de endeudamiento  | Pendiente               |
| Recepción de frecuencia de ahorro    | Pendiente               |
| Recepción de resumen de gastos       | Pendiente               |
| Validaciones del DTO                 | Pendiente               |
| Cálculo de gasto total               | Pendiente               |
| Cálculo de porcentajes por categoría | Pendiente               |
| Cálculo de proporción de gasto total | Pendiente               |
| Detección de condiciones             | Pendiente               |
| Perfil provisional                   | Pendiente               |
| Perfil mediante modelo DS            | Pendiente               |
| Contrato definitivo con DS           | Pendiente               |
| Probabilidad/confianza del perfil    | Pendiente de definición |
| Clasificación de transacciones       | Responsabilidad de DS   |

---

## 16. Consideraciones y evolución

La lógica actual debe considerarse una implementación de desarrollo mientras se completa la integración con Ciencia de Datos.

Los elementos que podrían cambiar incluyen:

* categorías definitivas;
* indicadores utilizados;
* umbrales de las condiciones;
* fórmula o metodología del perfil;
* clases del perfil;
* formato de entrada y salida del modelo de DS;
* probabilidad o confianza asociada al perfil.

Cuando estos elementos sean definidos por el equipo, deberán actualizarse tanto la implementación como esta documentación.

La separación entre **evaluación financiera**, **perfil financiero** y **motor de recomendaciones** debe mantenerse para facilitar la evolución independiente de cada componente.