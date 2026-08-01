# Módulo de Evaluación Financiera y Generación de Recomendaciones

> **Estado:** En desarrollo — MVP  
> **Versión:** 1.1  
> **Última actualización:** 2026-07-31  
> **Responsables:** Back-End / Ciencia de Datos  

---

## 1. Propósito

El módulo de Evaluación Financiera y Generación de Recomendaciones tiene como objetivo procesar información financiera de un usuario, evaluar su situación económica y generar recomendaciones personalizadas de acuerdo con los resultados obtenidos.

El módulo forma parte del flujo principal de análisis financiero de la aplicación y se encuentra diseñado para trabajar inicialmente con datos estáticos mientras se desarrolla la integración con los modelos de Ciencia de Datos.

De forma general, el módulo realiza las siguientes actividades:

1. Recibe información financiera previamente estructurada.
2. Calcula indicadores financieros.
3. Evalúa diferentes condiciones relacionadas con los hábitos financieros del usuario.
4. Obtiene un perfil financiero.
5. Genera recomendaciones según las condiciones detectadas y el perfil obtenido.
6. Prioriza las recomendaciones más relevantes para el usuario.

---

## 2. Alcance

La lógica documentada en este módulo corresponde a la parte del sistema encargada de la **evaluación financiera y generación de recomendaciones**.

No forma parte de este módulo la clasificación individual de las transacciones.

La clasificación de transacciones será realizada por el modelo correspondiente del equipo de Ciencia de Datos y posteriormente sus resultados serán utilizados por el Back-End como información de entrada para el análisis financiero.

De igual manera, la determinación definitiva del perfil financiero será realizada mediante el modelo de Ciencia de Datos correspondiente una vez que este sea integrado.

Por el momento, el Back-End utiliza una lógica provisional para permitir el desarrollo y validación del flujo completo.

---

## 3. Componentes del módulo

El módulo se divide conceptualmente en dos componentes principales:

### 3.1. Evaluación Financiera

La evaluación financiera procesa los datos recibidos y calcula los indicadores necesarios para conocer la situación económica del usuario.

Entre sus responsabilidades se encuentran:

* calcular el gasto total;
* calcular porcentajes de gasto por categoría;
* calcular indicadores financieros;
* evaluar condiciones financieras;
* calcular el puntaje financiero provisional;
* determinar el perfil financiero provisional mientras el modelo de Ciencia de Datos no esté integrado.

La documentación detallada de esta parte se encuentra en:

**→ [Evaluación Financiera](Evaluación-Financiera)**

---

### 3.2. Motor de Recomendaciones

El motor de recomendaciones utiliza los resultados de la evaluación financiera para determinar qué recomendaciones deben mostrarse al usuario.

Sus responsabilidades principales son:

* identificar las condiciones que requieren atención;
* asociar cada condición con una recomendación;
* considerar el perfil financiero del usuario;
* determinar la prioridad de cada recomendación;
* adaptar la severidad del mensaje según el perfil;
* ordenar las recomendaciones;
* limitar la cantidad de recomendaciones mostradas.

La documentación detallada de esta parte se encuentra en:

**→ [Motor de Recomendaciones](Motor-de-Recomendaciones)**

---

## 4. Relación entre los componentes

Aunque la evaluación financiera y el motor de recomendaciones forman parte del mismo módulo funcional, tienen responsabilidades diferentes.

La evaluación financiera responde principalmente:

> **¿Cómo está financieramente el usuario?**

Mientras que el motor de recomendaciones responde:

> **¿Qué debería hacer el usuario?**

El flujo general es:

```text
                    Datos financieros
                           │
                           ▼
                ┌────────────────────┐
                │ Evaluación         │
                │ financiera         │
                └─────────┬──────────┘
                          │
                          │ Indicadores
                          │ + Perfil
                          ▼
                ┌────────────────────┐
                │ Motor de           │
                │ recomendaciones    │
                └─────────┬──────────┘
                          │
                          ▼
                  Recomendaciones
```

La evaluación financiera **produce información que utiliza el motor de recomendaciones**, pero el motor no vuelve a realizar los cálculos financieros.

---

## 5. Conceptos principales

Para evitar confusiones entre los diferentes elementos del análisis, se utilizan los siguientes conceptos:

| Concepto                 | ¿Qué representa?                                | Ejemplo                    |
| :----------------------- | :---------------------------------------------- | :------------------------- |
| **Dato financiero**      | Información proporcionada al sistema            | Ingreso mensual = Bs 5.000 |
| **Indicador financiero** | Valor calculado a partir de los datos           | Ratio de vivienda = 45%    |
| **Condición financiera** | Situación detectada a partir de los indicadores | Endeudamiento > 50%        |
| **Perfil financiero**    | Evaluación general de la situación del usuario  | En riesgo                  |
| **Prioridad**            | Importancia que debe recibir una recomendación  | Alta                       |
| **Recomendación**        | Acción sugerida al usuario                      | Reducir endeudamiento      |

Estos conceptos tienen responsabilidades diferentes y no deben considerarse equivalentes.

Por ejemplo:

```text
Ingreso mensual
      │
      ▼
Indicador financiero
      │
      ▼
Condición detectada
      │
      +
      │
      ▼
Perfil financiero
      │
      ▼
Prioridad
      │
      ▼
Recomendación
```

---

## 6. Flujo general del análisis

El flujo actual puede resumirse de la siguiente manera:

```text
┌──────────────────────┐
│ Datos financieros    │
│ previamente          │
│ estructurados        │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Validación de datos  │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Cálculo de           │
│ indicadores          │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Evaluación de        │
│ condiciones          │
│ financieras          │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Perfil financiero    │
│ provisional          │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Motor de             │
│ recomendaciones      │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Priorización y       │
│ selección             │
└──────────┬───────────┘
           │
           ▼
┌──────────────────────┐
│ Resultado del        │
│ análisis              │
└──────────────────────┘
```

---

## 7. Integración con Ciencia de Datos

La implementación actual utiliza datos estáticos para permitir el desarrollo del Back-End.

El flujo definitivo contempla la participación de dos modelos de Ciencia de Datos.

### Modelo 1 — Clasificación de transacciones

Su responsabilidad será clasificar cada transacción dentro de una categoría determinada.

Las categorías actualmente consideradas son:

* Vivienda
* Servicios
* Alimentación
* Transporte
* Restaurante
* Entretenimiento
* Vestuario
* Electrónicos
* Salud
* Educación
* Otros

El resultado de este modelo permitirá construir el resumen de gastos utilizado por el Back-End.

---

### Modelo 2 — Perfil financiero

El segundo modelo será responsable de determinar el perfil financiero del usuario.

El formato definitivo de salida y la disponibilidad de una probabilidad o nivel de confianza todavía deben ser confirmados con el equipo de Ciencia de Datos.

Por esta razón, la implementación actual utiliza un perfil provisional basado en reglas heurísticas.

---

## 8. Flujo previsto de integración

Una vez integrados los modelos de Ciencia de Datos, el flujo esperado será:

```text
                     Transacciones
                           │
                           ▼
                ┌────────────────────┐
                │ Modelo DS #1       │
                │ Clasificación      │
                │ de transacciones   │
                └─────────┬──────────┘
                          │
                          ▼
                  Categorías de
                   transacciones
                          │
                          ▼
                ┌────────────────────┐
                │ Resumen de gastos  │
                │ por categoría      │
                └─────────┬──────────┘
                          │
                          ▼
                ┌────────────────────┐
                │ Evaluación         │
                │ financiera         │
                └─────────┬──────────┘
                          │
                          ▼
                ┌────────────────────┐
                │ Modelo DS #2       │
                │ Perfil financiero  │
                └─────────┬──────────┘
                          │
                          ▼
                ┌────────────────────┐
                │ Motor de           │
                │ recomendaciones    │
                └─────────┬──────────┘
                          │
                          ▼
                   Recomendaciones
```

Este flujo representa la arquitectura funcional prevista y puede modificarse cuando el equipo de Ciencia de Datos defina los contratos definitivos de integración.

---

## 9. Separación de responsabilidades

La separación entre los componentes busca evitar que una misma parte del sistema tenga responsabilidades que corresponden a otro componente.

| Componente                     | Responsabilidad                           |
| :----------------------------- | :---------------------------------------- |
| **Modelo DS #1**               | Clasificar las transacciones              |
| **Back-End — Evaluación**      | Procesar datos y calcular indicadores     |
| **Modelo DS #2**               | Determinar el perfil financiero           |
| **Back-End — Recomendaciones** | Generar y priorizar recomendaciones       |
| **API**                        | Recibir solicitudes y entregar resultados |

Esta separación permite reemplazar o modificar un componente sin tener que rediseñar necesariamente los demás.

Por ejemplo, cuando el modelo de perfil de Ciencia de Datos reemplace la clasificación provisional del Back-End, el motor de recomendaciones puede continuar utilizando el perfil como entrada.

---

## 10. Documentación relacionada

La lógica del módulo se encuentra dividida en documentos especializados para facilitar su mantenimiento.

### Evaluación Financiera

Describe:

* datos utilizados;
* indicadores financieros;
* fórmulas;
* reglas de cálculo;
* puntaje financiero;
* clasificación provisional del perfil.

**→ [Ir a Evaluación Financiera](Evaluación-Financiera)**

### Motor de Recomendaciones

Describe:

* condiciones que generan recomendaciones;
* niveles de prioridad;
* adaptación según el perfil;
* reglas de recomendación;
* ejemplos de resultados.

**→ [Ir a Motor de Recomendaciones](Motor-de-Recomendaciones)**

### DTO y Validaciones

Describe:

* estructura de la solicitud;
* campos de entrada;
* tipos de datos;
* restricciones;
* validaciones aplicadas.

**→ [Ir a DTO y Validaciones](DTO-y-Validaciones)**

### Flujo de la Aplicación

Describe el flujo general de información desde la entrada de datos hasta la respuesta final de la aplicación.

**→ [Ir a Flujo de la Aplicación](Flujo-de-la-Aplicación)**

---

## 11. Estado actual

| Elemento                                   | Estado                         |
| :----------------------------------------- | :----------------------------- |
| Datos estáticos para desarrollo            | Implementado                   |
| DTO de entrada                             | Implementado                   |
| Validaciones                               | Implementadas                  |
| Cálculos financieros                       | Implementados                  |
| Categorías actualizadas                    | En proceso de actualización    |
| Perfil provisional                         | Implementado                   |
| Motor de recomendaciones                   | Implementado                   |
| Adaptación de recomendaciones según perfil | En revisión                    |
| Modelo DS de clasificación                 | En desarrollo                  |
| Modelo DS de perfil                        | En desarrollo                  |
| Integración Back-End ↔ DS                  | Pendiente                      |
| Probabilidad/confianza del perfil          | Pendiente de definición con DS |

---

## 12. Consideraciones sobre la versión actual

La lógica documentada actualmente debe considerarse **provisional** hasta completar la integración con Ciencia de Datos.

En particular, pueden cambiar:

* las categorías definitivas;
* las variables utilizadas para la evaluación;
* las reglas de cálculo;
* los rangos del perfil;
* el formato de salida del modelo de perfil;
* la existencia y significado de la probabilidad/confianza;
* las reglas de recomendación.

Los cambios deberán reflejarse tanto en la implementación como en la documentación correspondiente.