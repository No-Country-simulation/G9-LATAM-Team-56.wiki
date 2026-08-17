# Diagnóstico de Integraciones y Áreas de Trabajo Full Stack

## 1. Objetivo

Este documento tiene como objetivo consolidar el análisis realizado sobre el estado actual de las integraciones de **FinanceAI**, identificando los componentes implementados, las áreas parcialmente integradas, las dependencias existentes entre módulos y las áreas de trabajo que requerirán coordinación entre los desarrolladores Full Stack.

No constituye un backlog definitivo ni una asignación de tareas. Su propósito es proporcionar una visión compartida del estado actual del proyecto antes de iniciar la fase de integración entre frontend, backend, persistencia, modelos de análisis y servicios complementarios.

Este documento complementa al documento [Diagnóstico de Flujo e Integraciones - FinanceAI](Diagnóstico-de-Flujo-e-Integraciones), el cual describe el funcionamiento actual del sistema y la circulación de datos entre sus componentes.

---

# 2. Estado General Encontrado

Para facilitar el análisis se utilizarán los siguientes estados:

| Estado                | Significado                                                                         |
| --------------------- | ----------------------------------------------------------------------------------- |
| 🟢 Implementado       | Existe código funcional y puede probarse                                            |
| 🟡 Parcial            | Existe implementación pero falta integración, validación o completar comportamiento |
| 🔵 Mock / Provisional | Existe para demostrar el flujo, pero no representa todavía la solución definitiva   |
| 🔴 Pendiente          | Requiere desarrollo o una decisión previa                                           |

Este criterio permite diferenciar entre funcionalidades completamente operativas y funcionalidades que únicamente disponen de una implementación parcial o demostrativa.

---

# 3. Mapa de Funcionalidades Identificadas

| Funcionalidad                  | Frontend                     | Backend                        | Persistencia             | Modelo / Lógica        | Estado |
| ------------------------------ | ---------------------------- | ------------------------------ | ------------------------ | ---------------------- | ------ |
| Login                          | Implementado                 | Implementado                   | Implementada             | —                      | 🟡     |
| Carga CSV                      | Implementada                 | Implementada                   | Implementada             | Clasificación + Perfil | 🟡     |
| Clasificación de transacciones | —                            | Implementada provisionalmente  | Categoría persistida     | ONNX provisional       | 🟡     |
| Análisis financiero            | Mock / integración pendiente | Implementado                   | Parcial                  | ONNX perfil            | 🟡     |
| Perfil financiero              | Visualización mock           | Endpoint disponible            | Datos almacenados        | Modelo de perfil       | 🟡     |
| Resumen de gastos              | Mock                         | Generado por backend           | Derivable                | Lógica backend         | 🟡     |
| TOP categorías                 | —                            | Implementado                   | —                        | Lógica backend         | 🟢     |
| Recomendaciones                | Mock                         | Motor implementado             | No requerido actualmente | Reglas                 | 🟡     |
| Dashboard                      | Implementado visualmente     | Sin consumo real               | —                        | —                      | 🔵     |
| Transacciones recientes        | Mock                         | Datos parcialmente disponibles | Fecha incompleta         | —                      | 🟡     |
| Perfil de usuario              | Implementado                 | Endpoint disponible            | Implementada             | —                      | 🟡     |
| Estadísticas                   | Página existente             | Integración pendiente          | Sin definición           | Sin definición         | 🔴     |
| Historial / evolución          | No definido                  | No definido                    | No definido              | No definido            | 🔴     |
| Logout                         | Implementado                 | —                              | —                        | —                      | 🟢     |

---

# 4. Datos Identificados y Disponibilidad

La siguiente tabla resume la información actualmente utilizada por el sistema y permite detectar posibles brechas de integración.

| Dato                | Origen Actual | Uso Principal               | Estado |
| ------------------- | ------------- | --------------------------- | ------ |
| email               | Usuario       | Identificación              | 🟢     |
| nombre              | Usuario       | Perfil                      | 🟢     |
| password            | Usuario       | Autenticación               | 🟡     |
| ingreso_mensual     | CSV           | Perfil financiero           | 🟢     |
| nivel_endeudamiento | CSV           | Perfil financiero           | 🟢     |
| frecuencia_ahorro   | CSV           | Perfil financiero           | 🟢     |
| descripcion         | CSV           | Clasificación               | 🟢     |
| valor               | CSV           | Clasificación y análisis    | 🟢     |
| categoria           | Modelo        | Recomendaciones y dashboard | 🟡     |
| fecha               | CSV           | Estadísticas y evolución    | 🟡     |
| perfil_financiero   | Modelo        | Dashboard                   | 🟢     |
| probabilidad        | Modelo        | Dashboard                   | 🟢     |
| resumen_gastos      | Backend       | Dashboard                   | 🟢     |
| recomendaciones     | Motor         | Dashboard                   | 🟡     |

### Observación relevante

La fecha forma parte del flujo de entrada, del modelo de transacción y de los DTOs de respuesta identificados. Sin embargo, su persistencia dentro del flujo completo requiere validación adicional para confirmar que la información temporal se conserva de forma consistente durante todo el proceso.

---

# 5. Flujo de Datos Identificado

El análisis realizado sobre los componentes actuales permite identificar el siguiente flujo funcional:

```text
Usuario
   │
   ▼
Frontend
   │
CSV / Datos financieros
   │
   ▼
CsvController
   │
   ▼
CsvService
   │
   ├── Clasificación de transacciones
   │
   └── Datos financieros
           │
           ▼
AnalisisFinancieroService
           │
    ┌──────┴──────┐
    ▼             ▼
Perfil       Resumen gastos
    │             │
    └──────┬──────┘
           ▼
    TOP categorías
           │
           ▼
Motor recomendaciones
           │
           ▼
Resultado análisis
           │
    ┌──────┴──────┐
    ▼             ▼
Persistencia   Frontend
```

Este flujo coincide con el descrito en el documento de diagnóstico de flujo y permite identificar los puntos donde actualmente existen dependencias de integración.

---

# 6. Áreas de Trabajo Identificadas

A partir del análisis realizado se identifican las siguientes áreas que probablemente requerirán trabajo de integración, validación o definición adicional.

| Área             | Trabajo identificado                                   |
| ---------------- | ------------------------------------------------------ |
| Integración      | Conectar el flujo completo de análisis con el frontend |
| Integración      | Sustituir datos mock por respuestas reales de la API   |
| Persistencia     | Verificar almacenamiento completo de transacciones     |
| Persistencia     | Validar persistencia de información temporal (fecha)   |
| API              | Revisar contratos de respuesta y DTOs                  |
| API              | Revisar validaciones de entrada                        |
| Ciencia de Datos | Confirmar modelos definitivos de clasificación         |
| Ciencia de Datos | Confirmar modelo definitivo de perfil financiero       |
| Frontend         | Integrar Dashboard con datos reales                    |
| Frontend         | Integrar recomendaciones reales                        |
| Frontend         | Integrar perfil financiero                             |
| Frontend         | Integrar transacciones recientes                       |
| Seguridad        | Revisar estrategia actual de autenticación             |
| Calidad          | Realizar pruebas integradas Frontend ↔ Backend         |
| Documentación    | Consolidar documentación de endpoints                  |

Estas áreas representan hallazgos derivados del análisis y no implican una priorización definitiva ni una asignación de responsables.

---

# 7. Dependencias Principales Identificadas

| Trabajo                      | Depende de                       | Motivo                                                      |
| ---------------------------- | -------------------------------- | ----------------------------------------------------------- |
| Dashboard con datos reales   | Contrato API estable             | El frontend necesita una estructura definitiva de respuesta |
| Recomendaciones reales       | Perfil + TOP categorías          | El motor utiliza ambos resultados                           |
| Clasificación definitiva     | Modelo final de Ciencia de Datos | Actualmente existe una implementación provisional           |
| Perfil financiero definitivo | Modelo final de Ciencia de Datos | La lógica puede evolucionar                                 |
| Estadísticas                 | Definición funcional             | No existe todavía una especificación consolidada            |
| Evolución financiera         | Persistencia temporal            | Requiere fechas confiables                                  |
| Transacciones recientes      | Persistencia de fecha            | Depende de información temporal consistente                 |
| Validaciones definitivas     | Reglas de negocio                | Deben definirse los límites válidos                         |
| Seguridad                    | Estrategia de autenticación      | Requiere decisión arquitectónica                            |
| Pruebas E2E                  | Frontend y Backend integrados    | Necesitan contratos estables                                |

Esta sección busca identificar los elementos que podrían bloquear o condicionar futuras integraciones.

---

# 8. Preguntas Abiertas Identificadas

Durante el análisis surgieron varias preguntas que podrían requerir consenso del equipo antes de avanzar con determinadas integraciones.

1. ¿La fecha será utilizada para estadísticas y evolución financiera?
2. ¿El Dashboard consumirá directamente el endpoint principal de análisis financiero o requerirá endpoints específicos?
3. ¿Las recomendaciones permanecerán integradas dentro del análisis financiero o tendrán endpoints independientes?
4. ¿Qué información deberá persistirse y cuál deberá calcularse bajo demanda?
5. ¿Qué métricas o visualizaciones formarán parte de la sección de estadísticas?

---

# 9. Conclusiones

Este documento no pretende definir un backlog definitivo, sino proporcionar una visión compartida del estado actual del proyecto y servir como punto de partida para futuras decisiones de planificación, integración y organización del trabajo del equipo.
