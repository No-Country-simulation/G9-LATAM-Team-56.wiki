# Guía de uso - Validaciones financieras

## 1. Objetivo

El backend de FinanceAI cuenta con un mecanismo centralizado de validación para evitar que datos inválidos continúen hacia las etapas de clasificación, análisis financiero, generación de recomendaciones o persistencia.

La solución está compuesta por tres niveles:

```text
Request HTTP
    │
    ▼
Bean Validation
    │
    ├── Datos inválidos
    │       ▼
    │   GlobalExceptionHandler
    │
    ▼
Servicio / lógica de negocio
    │
    ▼
FinancialValidationService
    │
    ├── Datos inválidos
    │       ▼
    │   ValidationException
    │
    ▼
Procesamiento
````

La intención es que las reglas de validación no sean duplicadas en cada servicio.

---

# 2. Componentes

La implementación se encuentra principalmente en:

```text
infra/
└── exception/
    ├── ErrorDetail.java
    ├── ErrorResponse.java
    ├── ValidationException.java
    ├── CsvValidationException.java
    └── GlobalExceptionHandler.java

service/
└── FinancialValidationService.java
```

También se utilizan anotaciones de Bean Validation directamente en los DTOs de entrada.

---

# 3. ¿Cuándo utilizar cada mecanismo?

## Bean Validation

Debe utilizarse para validar automáticamente los datos recibidos mediante endpoints HTTP.

Ejemplo:

```java
@NotNull(message = "El ingreso mensual es obligatorio.")
@DecimalMin(
        value = "0.0",
        inclusive = false,
        message = "El ingreso mensual debe ser mayor a 0."
)
private Double ingreso_mensual;
```

Spring ejecuta estas validaciones automáticamente cuando el endpoint recibe el request.

Es recomendable utilizar Bean Validation para:

* campos obligatorios;
* valores numéricos;
* rangos;
* listas;
* validaciones simples de estructura.

---

# 4. FinancialValidationService

`FinancialValidationService` contiene reglas de validación que necesitan ser reutilizadas desde diferentes partes del backend.

Se encuentra en:

```text
service/FinancialValidationService.java
```

La ventaja de utilizar este servicio es evitar que cada desarrollador implemente nuevamente las mismas reglas.

Por ejemplo, en lugar de hacer esto:

```java
if (valor == null || valor <= 0) {
    // validación duplicada
}
```

se debe utilizar el servicio centralizado.

---

# 5. Validación de datos financieros

Para validar los datos generales del análisis se utiliza:

```java
financialValidationService.validarDatosFinancieros(
        ingresoMensual,
        nivelEndeudamiento,
        frecuenciaAhorro
);
```

### Ejemplo

```java
financialValidationService.validarDatosFinancieros(
        5000.0,
        50.0,
        "alta"
);
```

Si los datos son válidos, el método finaliza normalmente.

Si existen errores, lanza:

```java
ValidationException
```

---

# 6. Reglas de datos financieros

Actualmente se consideran las siguientes reglas:

| Campo                 | Regla                             |
| --------------------- | --------------------------------- |
| `ingreso_mensual`     | Obligatorio y mayor que 0         |
| `nivel_endeudamiento` | Obligatorio y entre 0 y 100       |
| `frecuencia_ahorro`   | Obligatoria                       |
| `frecuencia_ahorro`   | Debe ser `alta`, `media` o `baja` |

La frecuencia de ahorro se normaliza antes de validar.

Por ejemplo:

```text
" Alta "
```

se considera equivalente a:

```text
"alta"
```

---

# 7. Validación de una transacción

Para validar una transacción individual:

```java
financialValidationService.validarTransaccion(
        transaccion
);
```

Ejemplo:

```java
TransaccionRequest transaccion =
        new TransaccionRequest();

transaccion.setDescripcion("Supermercado");
transaccion.setValor(150.0);

financialValidationService.validarTransaccion(
        transaccion
);
```

Las reglas actuales son:

| Campo         | Regla                                          |
| ------------- | ---------------------------------------------- |
| `descripcion` | Obligatoria                                    |
| `valor`       | Obligatorio y mayor que 0                      |
| `fecha`       | No se considera obligatoria en el flujo manual |

> **Importante:** actualmente `fecha` no es obligatoria para los datos enviados manualmente mediante `/analisis-financiero`. Su validación obligatoria corresponde al flujo CSV.

---

# 8. Validación de una lista de transacciones

Cuando se trabaja con varias transacciones se recomienda utilizar:

```java
financialValidationService.validarTransacciones(
        transacciones
);
```

Ejemplo:

```java
financialValidationService.validarTransacciones(
        request.getTransacciones()
);
```

Este método valida:

* que la lista no sea `null`;
* que contenga al menos una transacción;
* que cada transacción sea válida;
* que los errores puedan acumularse;
* que cada error identifique la posición de la transacción.

Por ejemplo:

```text
transacciones[0].descripcion
transacciones[1].valor
transacciones[3].fecha
```

---

# 9. Validación específica para CSV

El procesamiento de CSV utiliza el mismo servicio centralizado.

Para validar un registro CSV se utiliza:

```java
financialValidationService.validarRegistroCsv(
        ingresoMensual,
        nivelEndeudamiento,
        frecuenciaAhorro,
        descripcion,
        valor,
        fecha,
        row
);
```

Este método permite validar los valores provenientes directamente del archivo antes de convertirlos y procesarlos.

Además, permite asociar cada error con la fila correspondiente.

Ejemplo:

```json
{
    "field": "valor",
    "message": "El valor de la transacción debe ser mayor que 0.",
    "row": 4
}
```

---

# 10. Diferencia entre validación manual y CSV

No todas las reglas son iguales para ambos flujos.

### Entrada manual

```text
JSON
 ↓
Bean Validation
 ↓
FinancialValidationService
 ↓
Análisis
```

En este flujo `fecha` actualmente no es obligatoria.

### CSV

```text
CSV
 ↓
Validación de columnas
 ↓
FinancialValidationService
 ↓
Validación de registros
 ↓
Conversión de datos
 ↓
Análisis
```

En este flujo `fecha` es obligatoria porque forma parte de los datos requeridos por el archivo CSV.

---

# 11. Manejo de errores

Los errores de validación no deben convertirse en excepciones genéricas.

El sistema utiliza:

```java
ValidationException
```

para los errores de validación del servicio.

Esta excepción contiene una lista de:

```java
ErrorDetail
```

Cada detalle contiene:

```java
public record ErrorDetail(
        String field,
        String message,
        Integer row
) {
}
```

Los campos representan:

| Campo     | Descripción                     |
| --------- | ------------------------------- |
| `field`   | Campo donde ocurrió el error    |
| `message` | Descripción del problema        |
| `row`     | Fila del CSV cuando corresponde |

Para solicitudes manuales:

```text
row = null
```

Para CSV:

```text
row = número de fila
```

---

# 12. Ejemplo de error manual

Si una transacción tiene un valor inválido:

```json
{
    "status": 400,
    "error": "VALIDATION_ERROR",
    "message": "Se encontraron errores de validación.",
    "errors": [
        {
            "field": "transacciones[0].valor",
            "message": "El valor de la transacción debe ser mayor que 0.",
            "row": null
        }
    ]
}
```

---

# 13. Ejemplo de error CSV

Si un CSV contiene varios errores:

```json
{
    "status": 400,
    "error": "CSV_VALIDATION_ERROR",
    "message": "El archivo CSV contiene datos inválidos.",
    "errors": [
        {
            "field": "frecuencia_ahorro",
            "message": "La frecuencia de ahorro debe ser alta, media o baja.",
            "row": 2
        },
        {
            "field": "valor",
            "message": "El valor de la transacción debe ser mayor que 0.",
            "row": 2
        }
    ]
}
```

El backend puede devolver múltiples errores en una misma respuesta.

Esto permite que el frontend informe al usuario todos los problemas detectados en lugar de obligarlo a corregirlos uno por uno.

---

# 14. Bean Validation

Los DTOs utilizados directamente por los endpoints también incorporan Bean Validation.

Por ejemplo:

```java
public class TransaccionRequest {

    @NotBlank(
        message = "La descripción de la transacción es obligatoria."
    )
    private String descripcion;

    @NotNull(
        message = "El valor de la transacción es obligatorio."
    )
    @Positive(
        message = "El valor de la transacción debe ser mayor que 0."
    )
    private Double valor;

    private LocalDate fecha;
}
```

En el request principal:

```java
public class AnalisisFinancieroRequest {

    @NotNull(
        message = "El ingreso mensual es obligatorio."
    )
    @DecimalMin(
        value = "0.0",
        inclusive = false,
        message = "El ingreso mensual debe ser mayor a 0."
    )
    private Double ingreso_mensual;

    @NotNull(
        message = "El nivel de endeudamiento es obligatorio."
    )
    @DecimalMin(
        value = "0.0",
        message = "El nivel de endeudamiento debe estar entre 0 y 100."
    )
    @DecimalMax(
        value = "100.0",
        message = "El nivel de endeudamiento debe estar entre 0 y 100."
    )
    private Double nivel_endeudamiento;

    @NotNull(
        message = "La frecuencia de ahorro es obligatoria."
    )
    private String frecuencia_ahorro;

    @NotEmpty(
        message = "Debe existir al menos una transacción."
    )
    @Valid
    private List<TransaccionRequest> transacciones;
}
```

---

# 15. ¿Por qué existen ambos sistemas?

Bean Validation y `FinancialValidationService` no tienen exactamente la misma responsabilidad.

### Bean Validation

Se encarga principalmente de:

```text
Validación automática
        ↓
Request HTTP
        ↓
DTO
```

### FinancialValidationService

Se encarga de:

```text
Validación reutilizable
        ↓
Servicios del backend
        ↓
Reglas de negocio
```

Por lo tanto, **no se debe reemplazar uno por el otro**.

Ambos mecanismos se complementan.

---

# 16. Manejo global de excepciones

Todas las excepciones relacionadas con las validaciones son procesadas por:

```java
GlobalExceptionHandler
```

Este componente transforma las excepciones internas en respuestas HTTP consistentes.

Actualmente se manejan, entre otras:

```text
ValidationException
CsvValidationException
MethodArgumentNotValidException
HttpMessageNotReadableException
IllegalArgumentException
```

Esto permite mantener un contrato uniforme entre backend y frontend.

---

# 17. ¿Cómo utilizar el servicio desde otro componente?

Si otro desarrollador necesita utilizar las validaciones, debe inyectar:

```java
FinancialValidationService
```

mediante el constructor.

Ejemplo:

```java
@Service
public class MiServicio {

    private final FinancialValidationService validationService;

    public MiServicio(
            FinancialValidationService validationService
    ) {
        this.validationService = validationService;
    }
}
```

Después puede utilizar directamente los métodos disponibles.

Por ejemplo:

```java
validationService.validarDatosFinancieros(
        ingresoMensual,
        nivelEndeudamiento,
        frecuenciaAhorro
);
```

o:

```java
validationService.validarTransacciones(
        transacciones
);
```

No es necesario implementar nuevamente estas reglas.

---

# 18. Recomendación de uso

Antes de procesar información que pueda afectar el análisis financiero, se recomienda validar primero los datos.

Ejemplo conceptual:

```text
Recibir datos
     ↓
Validar
     ↓
¿Hay errores?
  ┌──┴──┐
  │     │
 Sí     No
  │     │
  ▼     ▼
400   Procesar
```

No se recomienda:

```text
Recibir datos
     ↓
Clasificar
     ↓
Calcular perfil
     ↓
Detectar que los datos eran inválidos
```

La validación debe ocurrir antes de las operaciones que dependan de esos datos.

---

# 19. Reglas importantes

### No duplicar validaciones

Si una regla ya existe en `FinancialValidationService`, debe reutilizarse.

### No lanzar `IllegalArgumentException` para errores de validación comunes

Los errores de validación deben utilizar el mecanismo definido para ello.

### Mantener el contrato de errores

No modificar arbitrariamente:

```text
field
message
row
```

porque estos campos son consumidos por el frontend.

### CSV

Los errores del CSV deben utilizar:

```text
CSV_VALIDATION_ERROR
```

y proporcionar la fila cuando sea posible.

### Datos manuales

Los errores de validación de requests deben utilizar:

```text
VALIDATION_ERROR
```

---

# 20. Resumen

La arquitectura de validaciones queda:

```text
                         REQUEST
                            │
                ┌───────────┴───────────┐
                │                       │
             JSON                     CSV
                │                       │
                ▼                       ▼
        Bean Validation        Validación CSV
                │                       │
                │                       ▼
                │            FinancialValidationService
                │                       │
                └───────────┬───────────┘
                            │
                            ▼
                    Reglas de validación
                            │
                   ┌────────┴────────┐
                   │                 │
                Válido            Inválido
                   │                 │
                   ▼                 ▼
               Procesar          Excepción
                                     │
                                     ▼
                          GlobalExceptionHandler
                                     │
                                     ▼
                              HTTP 400
                                     │
                                     ▼
                              ErrorResponse
```

El objetivo principal es que **todos los desarrolladores utilicen las mismas reglas y el mismo contrato de errores**, evitando implementaciones diferentes para una misma validación.
