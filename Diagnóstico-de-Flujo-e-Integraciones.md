# Diagnóstico de Flujo e Integraciones - FinanceAI

## Objetivo

Este documento presenta una visión consolidada del flujo funcional y de las integraciones identificadas en el estado actual de **FinanceAI**.

Su propósito es describir cómo interactúan actualmente los componentes del sistema, cómo circulan los datos entre frontend, backend, modelos de análisis y persistencia, y cuál es el flujo principal de procesamiento financiero implementado.

Este documento representa una fotografía técnica del proyecto en su estado actual y sirve como referencia para comprender la arquitectura funcional antes de abordar actividades de planificación, refinamiento o construcción de backlog.

---
# Alcance del documento

Este documento describe el flujo funcional y las integraciones actualmente identificadas en FinanceAI a partir del análisis realizado sobre el frontend, backend, modelos de análisis y persistencia.

Su finalidad es proporcionar una visión común del funcionamiento actual del sistema y de la circulación de datos entre sus componentes.

No constituye una especificación funcional definitiva, una propuesta de arquitectura futura ni un backlog de desarrollo.

Las brechas detectadas, dependencias técnicas, riesgos de integración y propuestas de trabajo se documentan por separado en el [diagnóstico técnico](Diagnóstico-de-Integraciones) correspondiente.

---

# Visión General del Sistema

La arquitectura actual puede representarse de forma simplificada mediante el siguiente flujo:

```text
                 ┌─────────────────────┐
                 │      FRONTEND       │
                 │       React         │
                 └──────────┬──────────┘
                            │
                            │ HTTP / JSON
                            ▼
                 ┌─────────────────────┐
                 │       BACKEND       │
                 │    Spring Boot      │
                 └──────────┬──────────┘
                            │
             ┌──────────────┼───────────────┐
             │              │               │
             ▼              ▼               ▼
       Autenticación   Análisis         Persistencia
                         financiero          │
             │              │               │
             │       ┌──────┴──────┐        ▼
             │       │             │      MySQL
             │       ▼             ▼
             │  Clasificador   Perfil
             │  transacciones  financiero
             │       │             │
             │       └──────┬──────┘
             │              ▼
             │      Motor de recomendaciones
             │              │
             └──────────────┼───────────────┐
                            ▼               │
                       Resultado            │
                            │               │
                            ▼               │
                        FRONTEND ◄──────────┘
```

> **Nota**
>
> El siguiente diagrama representa la integración funcional identificada entre los componentes actuales del sistema.
>
> Algunas vistas del frontend todavía utilizan datos simulados o integraciones parciales; sin embargo, el flujo refleja la arquitectura funcional sobre la cual se está construyendo la integración completa de la solución.

---

# Flujo Principal de Análisis Financiero

El flujo principal actualmente identificado es:

```text
Datos financieros
      ↓
Transacciones
      ↓
Clasificación
      ↓
Resumen de gastos
      ↓
Perfil financiero
      ↓
TOP de categorías
      ↓
Motor de recomendaciones
      ↓
Resultado del análisis
      ↓
Persistencia / visualización
```

Este flujo se encuentra alineado con los objetivos principales definidos para el proyecto:

* Clasificación automática de gastos.
* Análisis del comportamiento financiero.
* Determinación de perfil financiero.
* Generación de recomendaciones.
* Exposición de resultados mediante API REST.

---

# Clasificación de Transacciones

El análisis financiero comienza con la recepción de información financiera del usuario.

La solicitud incluye:

```json
{
  "ingreso_mensual": 4500,
  "nivel_endeudamiento": 25,
  "frecuencia_ahorro": "Media",
  "transacciones": [...]
}
```

Cada transacción contiene actualmente:

```text
descripcion
valor
fecha
```

Las transacciones son enviadas al componente encargado de clasificación:

```text
ClasificadorTransaccionesOnnxService
```

El resultado es una colección de transacciones categorizadas.

```text
Transacción
      ↓
Clasificador
      ↓
Transacción categorizada
```

Las categorías utilizadas actualmente incluyen:

```text
VIVIENDA
SERVICIOS
ALIMENTACION
TRANSPORTE
RESTAURANTE
ENTRETENIMIENTO
VESTUARIO
ELECTRONICOS
SALUD
EDUCACION
OTROS
```

Estas categorías constituyen la base para la construcción de indicadores financieros posteriores.

---

# Construcción del Resumen de Gastos

Una vez clasificadas las transacciones, el sistema genera un resumen consolidado de gastos.

El proceso consiste en:

```text
Transacciones categorizadas
            ↓
Agrupación por categoría
            ↓
Suma de importes
            ↓
Resumen de gastos
```

Ejemplo conceptual:

```json
{
  "VIVIENDA": 450,
  "SERVICIOS": 85.50,
  "ALIMENTACION": 110.40,
  "TRANSPORTE": 30
}
```

Adicionalmente se calcula:

```text
gastoTotal = Σ valor de las transacciones
```

Este valor será utilizado posteriormente durante la evaluación del perfil financiero.

---

# Análisis de Perfil Financiero

El perfil financiero se genera a partir de la combinación de indicadores financieros y del gasto total calculado.

La información utilizada es:

```text
ingreso_mensual
nivel_endeudamiento
frecuencia_ahorro
gasto_total
```

Estos datos conforman un:

```text
PerfilFinancieroRequest
```

que posteriormente es procesado por:

```text
PerfilFinancieroOnnxService
```

El resultado contiene:

```text
perfil_financiero
probabilidad
```

Los perfiles actualmente utilizados son:

```text
SALUDABLE
EN_OBSERVACION
RIESGO
```

El resultado del perfil constituye una de las entradas principales para la generación de recomendaciones financieras.

---

# Motor de Recomendaciones

Las recomendaciones se generan combinando el perfil financiero con las categorías de gasto más relevantes.

El flujo actual es:

```text
Resumen de gastos
       ↓
Ordenar categorías por gasto
       ↓
TOP categorías
       ↓
Perfil financiero
       ↓
RecommendationService
       ↓
Recomendaciones
```

Conceptualmente el motor utiliza:

```text
Perfil financiero
        +
TOP categorías
        ↓
Recomendación
```

La salida consiste en una colección de recomendaciones financieras orientadas a mejorar los hábitos de consumo y ahorro del usuario.

---

# Resultado Final del Análisis

El resultado generado por el análisis financiero sigue la siguiente estructura:

```json
{
  "perfil_financiero": "...",
  "probabilidad": 0.82,
  "resumen_gastos": {
    "...": 0
  },
  "recomendaciones": [
    "..."
  ]
}
```

La respuesta consolida la información obtenida durante todas las etapas del procesamiento y constituye la principal fuente de datos consumida posteriormente por la interfaz de usuario.

---

# Flujo de Carga CSV

Además del análisis directo mediante API, el sistema dispone actualmente de un flujo de carga mediante archivos CSV.

El flujo identificado es:

```text
Usuario
  ↓
Selecciona CSV
  ↓
Frontend
  ↓
POST /api/csv/upload
  ↓
CsvController
  ↓
CsvService
  ↓
Lectura del CSV
  ↓
Construcción de transacciones
  ↓
Clasificación
  ↓
Perfil financiero
  ↓
Persistencia
  ↓
Respuesta al frontend
```

El archivo contiene información financiera general y transacciones individuales.

Entre los datos procesados se encuentran:

```text
ingreso_mensual
nivel_endeudamiento
frecuencia_ahorro
descripcion
valor
fecha
```

Este flujo permite ejecutar el proceso completo de análisis financiero a partir de datos importados.

---

# Persistencia

La persistencia actual se organiza alrededor de tres entidades principales:

```text
UsuarioEntity
       │
       ▼
AnalisisFinancieroEntity
       │
       ▼
TransaccionEntity
```

La estructura conceptual puede representarse de la siguiente forma:

```text
Usuario
   │
   ▼
Análisis Financiero
   │
   ├── ingresoMensual
   ├── nivelEndeudamiento
   ├── frecuenciaAhorro
   ├── perfilFinanciero
   ├── probabilidad
   │
   ▼
Transacciones
   ├── descripcion
   ├── valor
   ├── categoria
   └── fecha
```

Las transacciones forman parte del ciclo de vida del análisis financiero y se almacenan asociadas al mismo.

---

# Integración Frontend y Backend

Actualmente el frontend se encuentra organizado alrededor de las siguientes vistas principales:

```text
Login
 │
 ▼
Perfil
 │
 ├── Dashboard
 ├── Estadísticas
 └── Recomendaciones
```

La interacción general con el backend puede representarse mediante el siguiente flujo:

```text
Frontend
     │
     ├── Login
     │
     ├── Consulta de perfil
     │
     ├── Carga CSV
     │
     └── Visualización de resultados
                 │
                 ▼
              Backend
```

La interfaz está diseñada para presentar:

* Perfil financiero.
* Resumen de gastos.
* Transacciones.
* Indicadores financieros.
* Recomendaciones.

---

# Flujo Integral Actual

La siguiente representación resume el flujo completo identificado en el proyecto:

```text
                         USUARIO
                            │
                            ▼
                       FRONTEND
                            │
              ┌─────────────┴──────────────┐
              │                            │
              ▼                            ▼
           LOGIN                      CARGA CSV
              │                            │
              ▼                            ▼
        /api/auth/login             /api/csv/upload
              │                            │
              ▼                            ▼
        UsuarioRepository             CsvService
                                           │
                                           ▼
                                    Transacciones
                                           │
                                           ▼
                                  Clasificador ONNX
                                           │
                                           ▼
                              Transacciones categorizadas
                                           │
                         ┌─────────────────┴─────────────────┐
                         │                                   │
                         ▼                                   ▼
                   Gasto total                         Resumen gastos
                         │                                   │
                         ▼                                   ▼
                  Perfil financiero                  TOP categorías
                         │                                   │
                         └─────────────────┬─────────────────┘
                                           ▼
                                Motor recomendaciones
                                           │
                                           ▼
                                  Resultado del análisis
                                           │
                              ┌────────────┴────────────┐
                              │                         │
                              ▼                         ▼
                         Persistencia              Frontend
                              │                         │
                              ▼                         ▼
                            MySQL                 Dashboard
                                                       │
                                      ┌────────────────┼──────────────┐
                                      │                │              │
                                      ▼                ▼              ▼
                                   Perfil         Estadísticas   Recomendaciones
```

---

# Relación con el Diagnóstico Técnico

Este documento se centra exclusivamente en describir el flujo actual del sistema y las interacciones entre sus componentes.

A partir de este análisis se elaboró un documento complementario orientado al [diagnóstico técnico de integraciones](Diagnóstico-de-Integraciones), identificación de dependencias y organización inicial del trabajo del equipo Full Stack.

Ambos documentos deben considerarse complementarios:

- Este documento responde a la pregunta: **¿cómo funciona actualmente el sistema?**
- El diagnóstico técnico responde a la pregunta: **¿qué áreas requieren integración, definición o trabajo adicional?**

---

# Conclusión

El análisis realizado permite identificar un flujo funcional claramente definido para el procesamiento financiero dentro de FinanceAI.

La arquitectura actual se encuentra organizada alrededor de un pipeline principal compuesto por clasificación de transacciones, construcción de indicadores financieros, evaluación de perfil y generación de recomendaciones.

Asimismo, se observa una integración entre frontend, backend, persistencia y modelos de análisis que permite recorrer de extremo a extremo el proceso financiero planteado por el proyecto.

Este documento establece una base común para comprender el funcionamiento actual del sistema y servirá como referencia para futuras actividades de integración, refinamiento técnico y planificación del desarrollo.
