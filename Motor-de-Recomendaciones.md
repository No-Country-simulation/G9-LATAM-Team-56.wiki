# Motor de Recomendaciones

## 1. Objetivo

El Motor de Recomendaciones es el componente encargado de generar recomendaciones financieras a partir de:

* el perfil financiero del usuario;
* las categorías que forman parte del TOP de gastos;
* las reglas definidas para cada combinación de categoría y perfil.

El motor **no calcula el perfil financiero** ni clasifica las transacciones. Estas responsabilidades pertenecen a otros componentes del sistema.

Su responsabilidad comienza cuando dispone del perfil financiero y de las categorías que deben ser evaluadas.

---

## 2. Alcance

El motor actualmente implementa:

* selección de reglas según categoría y perfil financiero;
* generación de candidatos de recomendación;
* asignación de prioridades;
* ordenamiento de recomendaciones;
* aplicación de un límite máximo de recomendaciones;
* validación de las entradas principales;
* exposición de un endpoint provisional para pruebas;
* pruebas unitarias e integración mediante HTTP.

La implementación actual funciona de forma independiente y **todavía no está integrada con el flujo completo de Análisis Financiero**.

El endpoint disponible actualmente permite probar el motor mediante herramientas como Postman o Swagger.

---

## 3. Estado actual

### Implementado

* Catálogo de reglas.
* 11 categorías de gasto.
* 3 perfiles financieros.
* 33 combinaciones categoría + perfil.
* Prioridades `ALTA`, `MEDIA` y `BAJA`.
* Ordenamiento por prioridad.
* Desempate mediante posición dentro del TOP.
* Configuración de `MAX_RECOMENDACIONES`.
* DTOs de entrada y salida.
* Modelos de dominio.
* Servicio principal.
* Endpoint HTTP provisional.
* Tests unitarios.
* Test de integración.

### Pendiente

La integración con `AnalisisFinancieroService` todavía debe completarse.

Actualmente el motor recibe directamente las categorías TOP mediante su endpoint provisional. En el flujo definitivo, estas categorías deberán provenir del proceso de análisis financiero.

También queda pendiente confirmar el contrato definitivo entre el servicio de análisis financiero y el motor de recomendaciones, particularmente respecto a:

* formato de las categorías TOP;
* componente responsable de calcular el TOP;
* cantidad de categorías que se enviarán;
* momento en que se ejecutará el motor dentro del flujo de análisis.

> **Importante:** el endpoint provisional no representa necesariamente el contrato definitivo de integración.

---

# 4. Responsabilidades

## 4.1 Responsabilidades del Motor

El motor es responsable de:

1. recibir el perfil financiero;
2. recibir las categorías TOP;
3. buscar la regla correspondiente a cada combinación;
4. convertir las reglas en candidatos;
5. ordenar los candidatos;
6. aplicar `MAX_RECOMENDACIONES`;
7. devolver las recomendaciones finales.

## 4.2 Responsabilidades que no pertenecen al Motor

El motor no es responsable de:

* clasificar transacciones;
* ejecutar el modelo de clasificación de transacciones;
* calcular el perfil financiero;
* ejecutar el modelo de perfil financiero;
* calcular el gasto total;
* generar el resumen de gastos;
* determinar por sí mismo el valor monetario de cada categoría.

Estas responsabilidades pertenecen al flujo de Análisis Financiero y a los servicios correspondientes.

---

# 5. Flujo de procesamiento

El flujo interno del motor es:

```text
RecommendationRequest
        |
        v
RecommendationService
        |
        v
Recorrer categorías TOP
        |
        v
Construir RecommendationKey
(categoría + perfil)
        |
        v
RecommendationRuleCatalog
        |
        v
Obtener RecommendationRule
        |
        v
Crear RecommendationCandidate
        |
        v
Ordenar candidatos
por prioridad y posición
        |
        v
Aplicar MAX_RECOMENDACIONES
        |
        v
RecommendationResponse
```

El flujo de integración esperado con el análisis financiero será conceptualmente:

```text
AnalisisFinancieroService
        |
        +--> Clasificador de transacciones
        |
        +--> Cálculo de resumen de gastos
        |
        +--> Obtención del perfil financiero
        |
        +--> Selección / cálculo del TOP de categorías
        |
        v
Motor de Recomendaciones
        |
        v
Lista de recomendaciones
        |
        v
AnalisisFinancieroResponse
```

La posición exacta del cálculo del TOP y el contrato definitivo de integración todavía deben confirmarse.

---

# 6. Entrada del motor

La entrada de dominio está representada por `RecommendationRequest`.

Contiene:

| Campo           | Tipo                | Obligatorio | Descripción                                   |
| --------------- | ------------------- | ----------: | --------------------------------------------- |
| `profile`       | `FinancialProfile`  |          Sí | Perfil financiero del usuario                 |
| `topCategories` | `List<TopCategory>` |          Sí | Categorías que forman parte del TOP de gastos |

Cada elemento `TopCategory` contiene:

| Campo      | Tipo              | Descripción                             |
| ---------- | ----------------- | --------------------------------------- |
| `category` | `ExpenseCategory` | Categoría de gasto                      |
| `position` | `int`             | Posición de la categoría dentro del TOP |

La posición se utiliza como criterio de desempate cuando dos recomendaciones tienen la misma prioridad.

### Ejemplo

```json
{
  "profile": "RIESGO",
  "topCategories": [
    {
      "category": "RESTAURANTE",
      "position": 1
    },
    {
      "category": "TRANSPORTE",
      "position": 2
    },
    {
      "category": "VIVIENDA",
      "position": 3
    }
  ]
}
```

---

# 7. Categorías de gasto

Actualmente existen 11 categorías:

* `VIVIENDA`
* `SERVICIOS`
* `ALIMENTACION`
* `TRANSPORTE`
* `RESTAURANTE`
* `ENTRETENIMIENTO`
* `VESTUARIO`
* `ELECTRONICOS`
* `SALUD`
* `EDUCACION`
* `OTROS`

Estas categorías están representadas mediante el enum `ExpenseCategory`.

La matriz de reglas depende directamente de este conjunto de categorías.

Por lo tanto, agregar o eliminar una categoría requiere revisar también el catálogo de reglas y las pruebas que verifican la cobertura de todas las combinaciones.

---

# 8. Perfiles financieros

El motor utiliza tres perfiles:

* `SALUDABLE`
* `EN_OBSERVACION`
* `RIESGO`

El perfil es recibido como entrada del motor.

El motor **no determina el perfil**.

El perfil es generado por el componente correspondiente al análisis financiero, que actualmente utiliza el servicio del modelo de perfil financiero.

---

# 9. Reglas de recomendación

Las reglas están centralizadas en `RecommendationRuleCatalog`.

Cada regla se identifica mediante:

```text
categoría + perfil financiero
```

Esta combinación está representada por `RecommendationKey`.

La regla contiene:

* texto de la recomendación;
* prioridad.

Conceptualmente:

```text
RecommendationKey
    ├── category
    └── profile

RecommendationRule
    ├── recommendation
    └── priority
```

El catálogo utiliza un `Map<RecommendationKey, RecommendationRule>` para localizar la regla correspondiente.

---

# 10. Matriz de reglas

El catálogo contiene actualmente **33 reglas**.

La cobertura corresponde a:

```text
11 categorías × 3 perfiles = 33 combinaciones
```

### Matriz de prioridades

| Categoría       | Saludable | En Observación | Riesgo |
| --------------- | --------: | -------------: | -----: |
| Vivienda        |      BAJA |          MEDIA |   ALTA |
| Servicios       |      BAJA |          MEDIA |   ALTA |
| Alimentación    |      BAJA |          MEDIA |   ALTA |
| Transporte      |      BAJA |          MEDIA |   ALTA |
| Restaurante     |      BAJA |          MEDIA |   ALTA |
| Entretenimiento |      BAJA |          MEDIA |   ALTA |
| Vestuario       |      BAJA |          MEDIA |   ALTA |
| Electrónicos    |      BAJA |          MEDIA |   ALTA |
| Salud           |      BAJA |          MEDIA |  MEDIA |
| Educación       |      BAJA |          MEDIA |  MEDIA |
| Otros           |      BAJA |          MEDIA |   ALTA |

### Excepciones

Existen dos excepciones respecto al patrón general:

* `SALUD + RIESGO` → `MEDIA`
* `EDUCACION + RIESGO` → `MEDIA`

La razón es evitar que un perfil de riesgo genere automáticamente recomendaciones de alta prioridad sobre gastos que pueden corresponder a necesidades importantes.

Estas excepciones están representadas explícitamente en el catálogo.

---

# 11. Prioridades

Las recomendaciones utilizan tres niveles:

```text
ALTA
MEDIA
BAJA
```

La prioridad forma parte de cada `RecommendationRule`.

Actualmente la prioridad se utiliza principalmente para determinar el orden de presentación de las recomendaciones.

El orden aplicado por el servicio es:

1. prioridad;
2. posición original dentro del TOP.

Por ejemplo, si se reciben:

```text
SALUD       → posición 1 → MEDIA
RESTAURANTE → posición 2 → ALTA
```

el resultado será:

```text
RESTAURANTE
SALUD
```

La prioridad tiene precedencia sobre la posición.

---

# 12. Ordenamiento

Los candidatos se ordenan mediante dos criterios:

```text
1. RecommendationPriority
2. TopCategory.position
```

La prioridad se representa mediante el enum:

```text
ALTA
MEDIA
BAJA
```

El orden natural del enum permite obtener:

```text
ALTA → MEDIA → BAJA
```

Cuando dos recomendaciones tienen la misma prioridad, se conserva el orden definido por la posición del TOP.

Por ejemplo:

```text
VIVIENDA       → posición 1 → ALTA
RESTAURANTE    → posición 2 → ALTA
TRANSPORTE     → posición 3 → ALTA
```

produce:

```text
1. VIVIENDA
2. RESTAURANTE
3. TRANSPORTE
```

---

# 13. TOP de categorías

El motor actualmente **recibe el TOP como entrada**.

No calcula el TOP a partir de los valores monetarios del resumen de gastos.

Esto permite mantener separado el mecanismo de selección de categorías de la lógica de generación de recomendaciones.

La implementación utiliza `TopCategory`, que contiene:

```text
category
position
```

La posición representa el ranking recibido por el motor.

### Estado de integración

En el flujo actual de `AnalisisFinancieroService` se genera un `resumen_gastos`, pero todavía no se construye un `TopCategory` ni se invoca el motor de recomendaciones.

Por lo tanto, queda pendiente definir el componente o responsabilidad que transformará el resumen de gastos en las categorías TOP que necesita el motor.

Esta decisión debe coordinarse con el contrato definitivo entre Backend y Data Science.

---

# 14. Límite de recomendaciones

El máximo de recomendaciones está controlado mediante:

```text
MAX_RECOMENDACIONES
```

La configuración se encuentra en `RecommendationProperties`.

Valor actual por defecto:

```text
3
```

El servicio valida que el valor sea mayor que cero.

Si existen más candidatos que el máximo configurado, se devuelven únicamente los primeros candidatos después del ordenamiento.

Por ejemplo:

```text
5 candidatos
MAX_RECOMENDACIONES = 3
```

Resultado:

```text
3 recomendaciones
```

Si existen menos candidatos que el máximo:

```text
2 candidatos
MAX_RECOMENDACIONES = 5
```

Resultado:

```text
2 recomendaciones
```

La cantidad máxima es configurable y no está fijada directamente en la lógica del servicio.

---

# 15. Arquitectura y componentes

La implementación del motor se organiza principalmente en las siguientes capas:

```text
controller
    |
    v
dto
    |
    v
model
    |
    v
service
```

## Controller

`RecommendationController`

Responsable de exponer el endpoint HTTP provisional y realizar la conversión entre DTOs y modelos de dominio.

## DTO

Los DTO representan el contrato HTTP provisional:

* `RecommendationRequestDto`
* `RecommendationResponseDto`
* `TopCategoryDto`

## Model

Los modelos representan los datos utilizados internamente por el motor:

* `RecommendationRequest`
* `RecommendationResponse`
* `TopCategory`
* `RecommendationCandidate`
* `RecommendationRule`
* `RecommendationKey`
* `ExpenseCategory`
* `FinancialProfile`
* `RecommendationPriority`

## Service

`RecommendationService`

Contiene el flujo principal de generación de recomendaciones.

`RecommendationRuleCatalog`

Contiene las reglas de negocio asociadas a las combinaciones categoría + perfil.

## Config

`RecommendationProperties`

Contiene la configuración del límite máximo de recomendaciones.

---

# 16. Separación entre DTO y dominio

El endpoint utiliza DTOs independientes de los modelos internos.

El controlador realiza la conversión:

```text
RecommendationRequestDto
        ↓
RecommendationRequest
```

y:

```text
RecommendationResponse
        ↓
RecommendationResponseDto
```

Esto permite mantener separado el contrato HTTP de las estructuras utilizadas internamente por el motor.

La existencia de estos DTOs está relacionada con el endpoint provisional y puede revisarse cuando se defina el contrato definitivo de integración.

---

# 17. Endpoint provisional

Actualmente existe:

```http
POST /api/recomendaciones
```

Su objetivo principal es permitir probar el motor independientemente del flujo completo de análisis financiero.

Puede utilizarse mediante herramientas como:

* Postman;
* Swagger, cuando la aplicación se ejecuta con la configuración correspondiente.

### Request

```json
{
  "profile": "RIESGO",
  "topCategories": [
    {
      "category": "RESTAURANTE",
      "position": 1
    },
    {
      "category": "TRANSPORTE",
      "position": 2
    },
    {
      "category": "VIVIENDA",
      "position": 3
    }
  ]
}
```

### Response

```json
{
  "recomendaciones": [
    "Priorizar la reducción de gastos en restaurantes y limitar el consumo fuera del hogar mientras se estabiliza la situación financiera.",
    "Priorizar alternativas de menor costo y reducir gastos de transporte evitables cuando sea posible.",
    "Priorizar la revisión del gasto de vivienda y evaluar alternativas para reducir la presión financiera cuando sea viable."
  ]
}
```

> Este endpoint debe considerarse una interfaz de prueba mientras no se defina el contrato definitivo con `AnalisisFinancieroService`.

---

# 18. Validaciones

Las estructuras principales del dominio validan sus datos durante su creación.

### RecommendationRequest

Valida:

* perfil obligatorio;
* lista de categorías TOP obligatoria;
* lista de categorías TOP no vacía.

### TopCategory

Valida:

* categoría obligatoria;
* posición mayor o igual a `1`.

### RecommendationKey

Valida:

* categoría obligatoria;
* perfil obligatorio.

### RecommendationRule

Valida:

* texto de recomendación obligatorio;
* prioridad obligatoria.

### RecommendationCandidate

Valida:

* categoría obligatoria;
* posición válida;
* recomendación no vacía;
* prioridad obligatoria.

### RecommendationService

Valida:

* solicitud no nula;
* catálogo de reglas no nulo;
* configuración no nula;
* `MAX_RECOMENDACIONES > 0`.

---

# 19. Comportamiento ante reglas inexistentes

Para cada categoría y perfil recibido, el servicio busca una regla en `RecommendationRuleCatalog`.

Si no existe una regla para la combinación solicitada, el motor lanza una `IllegalStateException`.

Esto permite detectar inconsistencias entre:

* las categorías disponibles;
* los perfiles disponibles;
* y el catálogo de reglas.

El catálogo actualmente está diseñado para contener todas las combinaciones posibles.

---

# 20. Pruebas

La implementación cuenta con pruebas para diferentes niveles.

## Catálogo de reglas

`RecommendationRuleCatalogTest`

Comprueba:

* existencia de exactamente 33 reglas;
* existencia de una regla para cada combinación;
* prioridades específicas;
* prioridades del perfil `SALUDABLE`;
* prioridades del perfil `EN_OBSERVACION`.

## Servicio

`RecommendationServiceTest`

Comprueba:

* generación de recomendaciones;
* priorización;
* desempate mediante posición;
* aplicación de `MAX_RECOMENDACIONES`;
* comportamiento cuando existen menos candidatos que el máximo;
* excepciones de prioridad para Salud;
* rechazo de una solicitud nula.

## Cobertura completa

`RecommendationServiceAllRulesTest`

Comprueba que todas las combinaciones categoría + perfil pueden generar una recomendación válida.

## Integración HTTP

`RecommendationIntegrationTest`

Comprueba:

* funcionamiento del endpoint;
* cobertura de las 33 combinaciones;
* ordenamiento por prioridad;
* desempate mediante posición;
* aplicación del límite máximo mediante HTTP.

---

# 21. Decisiones de diseño

## 21.1 Reglas centralizadas

Las reglas están concentradas en `RecommendationRuleCatalog` en lugar de distribuirse dentro del servicio principal.

Esto permite mantener separadas:

```text
Reglas de negocio
        ↓
RecommendationRuleCatalog
```

de:

```text
Flujo de ejecución
        ↓
RecommendationService
```

## 21.2 Motor independiente del análisis financiero

El motor recibe únicamente la información que necesita:

```text
perfil + categorías TOP
```

No depende directamente del modelo ONNX ni del clasificador de transacciones.

Esto permite probar y desarrollar el motor independientemente del estado de los modelos de Data Science.

## 21.3 TOP recibido como entrada

El motor no depende de una implementación específica para calcular el TOP.

La selección del TOP puede realizarse fuera del motor y posteriormente entregarse como entrada.

Esto mantiene separadas:

```text
Selección de categorías
```

y:

```text
Generación de recomendaciones
```

## 21.4 Número máximo configurable

El límite de recomendaciones se mantiene como configuración mediante `RecommendationProperties`.

Esto evita que la cantidad máxima quede acoplada a una constante dentro del servicio.

---

# 22. Integración con Análisis Financiero

Actualmente `AnalisisFinancieroService` realiza aproximadamente el siguiente flujo:

```text
Request
  ↓
Clasificación de transacciones
  ↓
Resumen de gastos
  ↓
Modelo de perfil financiero
  ↓
Response
```

Actualmente las recomendaciones se establecen temporalmente como una lista vacía.

El punto de integración esperado será:

```text
Clasificación
      ↓
Resumen de gastos
      ↓
TOP de categorías
      ↓
Perfil financiero
      ↓
RecommendationService
      ↓
Recomendaciones
```

El contrato definitivo todavía debe establecer:

1. qué componente calcula el TOP;
2. qué cantidad de categorías se entrega;
3. cómo se representa el TOP;
4. qué perfil se envía al motor;
5. cómo se incorporan las recomendaciones al `AnalisisFinancieroResponse`.

---

# 23. Relación con Data Science

El motor depende conceptualmente del resultado del modelo de perfil financiero, pero no ejecuta dicho modelo.

El flujo actual del análisis financiero utiliza:

```text
Clasificador de transacciones
        ↓
Transacciones categorizadas
        ↓
Resumen de gastos
        ↓
Modelo de perfil financiero
        ↓
Perfil financiero
```

El Motor de Recomendaciones utiliza posteriormente el perfil obtenido.

Por lo tanto, el motor no necesita conocer:

* el modelo ONNX;
* las entradas internas del modelo;
* el proceso de entrenamiento;
* la implementación del clasificador;
* la implementación del predictor del perfil.

Su dependencia funcional es únicamente el resultado que necesita para aplicar sus reglas.

---

# 24. Pendientes

Los siguientes puntos deben considerarse pendientes hasta que se confirme la integración:

### TOP de categorías

Definir qué componente calcula las categorías TOP a partir del resumen de gastos.

### Contrato de integración

Definir el contrato definitivo entre `AnalisisFinancieroService` y `RecommendationService`.

### Cantidad del TOP

Confirmar la cantidad de categorías que se enviarán al motor.

### MAX_RECOMENDACIONES

El valor actualmente configurado es `3`, pero debe confirmarse si este será el valor definitivo para el producto.

### Endpoint provisional

Determinar si `/api/recomendaciones` permanecerá como endpoint público o si será utilizado únicamente para pruebas/desarrollo.

### DTOs definitivos

Revisar si los DTOs actuales serán reutilizados en la integración o si el contrato final requerirá otras estructuras.

---

# 25. Archivos principales

## Configuración

```text
config/
└── RecommendationProperties.java
```

## Controller

```text
controller/
└── RecommendationController.java
```

## DTO

```text
dto/recommendation/
├── RecommendationRequestDto.java
├── RecommendationResponseDto.java
└── TopCategoryDto.java
```

## Model

```text
model/recommendation/
├── ExpenseCategory.java
├── FinancialProfile.java
├── RecommendationCandidate.java
├── RecommendationKey.java
├── RecommendationPriority.java
├── RecommendationRequest.java
├── RecommendationResponse.java
├── RecommendationRule.java
└── TopCategory.java
```

## Service

```text
service/recommendation/
├── RecommendationRuleCatalog.java
└── RecommendationService.java
```

## Tests

```text
test/
├── config/
├── controller/
├── dto/recommendation/
├── integration/
├── model/recommendation/
└── service/recommendation/
```

---

# 26. Resumen

El Motor de Recomendaciones funciona actualmente como un componente independiente que recibe un perfil financiero y un conjunto de categorías TOP.

Para cada combinación categoría + perfil, obtiene una regla del catálogo de 33 combinaciones posibles.

Posteriormente:

```text
Regla
  ↓
Candidato
  ↓
Orden por prioridad
  ↓
Desempate por posición TOP
  ↓
MAX_RECOMENDACIONES
  ↓
Recomendaciones finales
```

La implementación actual está preparada para integrarse al flujo de Análisis Financiero, pero dicha integración todavía no está finalizada.

La principal decisión pendiente es establecer cómo el flujo de Análisis Financiero obtiene y proporciona al motor las categorías que forman parte del TOP de gastos.

Hasta que este contrato sea confirmado, el endpoint `/api/recomendaciones` debe considerarse una interfaz provisional utilizada para validar el comportamiento independiente del motor.
