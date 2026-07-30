# Módulo de Evaluación Financiera y Generación de Recomendaciones

## 3.1. Cálculo de Ratios e Indicadores Financieros

El sistema procesa las transacciones del usuario para calcular 5 indicadores principales:

### 1. Gasto Total
**¿Qué es?** Suma de TODOS los gastos del mes.

**Fórmula:**
```
GastoTotal = Suma de todas las transacciones (gastos) del período
```

**Ejemplo:** Si el usuario gastó $200 en transporte, $350 en supermercado, $150 en restaurante, $600 en alquiler, y $80 en entretenimiento. 

GastoTotal = $200 + $350 + $150 + $600 + $80 = $1,380

---

### 2. Gasto por Categoría
**¿Qué es?** Suma de gastos agrupados por categoría.

**Fórmula:**
```
GastoCategoria = Suma de todas las transacciones que pertenecen a esa categoría
```

**Las 9 categorías del sistema:**

| Categoría | ¿Qué incluye? | Ejemplos |
| :--- | :--- | :--- |
| **Hogar** | Vivienda y servicios básicos | Alquiler, luz, agua, gas, internet, reparaciones |
| **Alimentación** | Compra de alimentos | Supermercado, tiendas de abarrotes, mercado |
| **Transporte** | Movilidad diaria | Gasolina, Uber, taxi, pasajes de bus, mantenimiento auto |
| **Restaurante** | Comidas fuera de casa | Restaurantes, delivery, cafeterías, comida rápida |
| **Entretenimiento** | Ocio y diversión | Cine, conciertos, Netflix, Spotify, juegos, suscripciones |
| **Vestuario** | Ropa y accesorios | Ropa, zapatos, bolsos, accesorios de moda |
| **Electrónicos** | Tecnología | Celulares, computadoras, tablets, audífonos |
| **Salud** | Bienestar y cuidado personal | Médico, medicinas, seguro, gimnasio, psicólogo |
| **Otros** | Gastos varios no clasificados | Amazon, MercadoLibre, regalos, imprevistos |

**Ejemplo de cálculo para cada categoría:**
```
GastoHogar = $600 (alquiler) + $50 (internet) + $40 (luz) = $690
GastoAlimentación = $350 (supermercado)
GastoTransporte = $200 (gasolina + Uber)
GastoRestaurante = $150 (comidas fuera)
GastoEntretenimiento = $80 (Netflix + cine)
GastoVestuario = $100 (ropa)
GastoElectrónicos = $0
GastoSalud = $50 (medicinas)
GastoOtros = $120 (Amazon)
```

---

### 3. Porcentaje de Gasto por Categoría
**¿Qué es?** Indica qué porcentaje del ingreso se gasta en cada categoría.

**Fórmula:**
```
PorcentajeCategoria = (GastoCategoria / IngresoTotal) x 100
```

**Ejemplo con ingreso de $3,000:**

| Categoría | Gasto | Porcentaje del Ingreso |
| :--- | :---: | :---: |
| Hogar | $690 | 23% |
| Alimentación | $350 | 11.67% |
| Transporte | $200 | 6.67% |
| Restaurante | $150 | 5% |
| Entretenimiento | $80 | 2.67% |
| Vestuario | $100 | 3.33% |
| Electrónicos | $0 | 0% |
| Salud | $50 | 1.67% |
| Otros | $120 | 4% |
| **TOTAL** | **$1,740** | **58% del ingreso** |

---

### 4. Ratio de Gastos Fijos
**¿Qué es?** Mide qué proporción del ingreso se va en gastos fijos del hogar.

**Fórmula:**
```
RatioGastosFijos = GastoHogar / IngresoTotal
```

**Ejemplo:** Si el usuario gana $3,000 y tiene $690 en gastos de hogar:
```
RatioGastosFijos = $690 / $3,000 = 0.23 (23% del ingreso)
```

**Interpretación de resultados:**
- **Menos de 0.40** (< 40%): Excelente control de gastos fijos
- **Entre 0.40 y 0.50** (40% - 50%): Aceptable, con margen de mejora
- **Más de 0.50** (> 50%): Preocupante, requiere revisión urgente

---

### 5. Porcentaje de Gasto en Entretenimiento
**¿Qué es?** Mide cuánto del ingreso se gasta específicamente en entretenimiento (ocio).

**Fórmula:**
```
PorcentajeEntretenimiento = (GastoEntretenimiento / IngresoTotal) x 100
```

**Ejemplo:** Si el usuario gana $3,000 y gasta $80 en entretenimiento:
```
PorcentajeEntretenimiento = ($80 / $3,000) x 100 = 2.67%
```

**Uso de este indicador:** Este porcentaje se usa en la sección de penalizaciones para evaluar si el usuario gasta demasiado en ocio.

---

## 3.2. Puntaje de Salud Financiera (Score: 0 - 100)

El sistema asigna un puntaje de 0 a 100 usando un sistema de penalización. Se parte de 100 puntos y se restan según 4 factores de riesgo.

**Fórmula general:**
```
Puntaje = 100 - (PenalizaciónEndeudamiento + PenalizaciónAhorro + PenalizaciónEntretenimiento + PenalizaciónGastosFijos)
```

### Tablas de Penalizaciones

#### 1. Penalización por Endeudamiento
**¿Qué mide?** Cuánto del ingreso se destina a pagar deudas.

**Fórmula:**
```
PorcentajeEndeudamiento = (DeudaTotal / IngresoTotal) x 100
```

**Tabla de penalización:**

| Endeudamiento | Puntos a restar |
| :--- | :---: |
| Más del 50% del ingreso | 30 puntos |
| Entre 30% y 50% del ingreso | 20 puntos |
| Entre 15% y 30% del ingreso | 10 puntos |
| Menos del 15% del ingreso | 0 puntos |

**Ejemplo:** Si el usuario gana $3,000 y paga $1,000 en deudas → 33.33% → se restan 20 puntos

---

#### 2. Penalización por Frecuencia de Ahorro
**¿Qué mide?** Qué tan frecuentemente ahorra el usuario (según lo que declara).

**Tabla de penalización:**

| Frecuencia declarada | Puntos a restar |
| :--- | :---: |
| "Baja" | 20 puntos |
| "Media" | 10 puntos |
| "Alta" | 0 puntos |

**Ejemplo:** Si el usuario declara "Media" → se restan 10 puntos

---

#### 3. Penalización por Gastos en Entretenimiento
**¿Qué mide?** Cuánto del ingreso se gasta en ocio/entretenimiento.

**Fórmula:**
```
PorcentajeEntretenimiento = (GastoEntretenimiento / IngresoTotal) x 100
```

**Tabla de penalización:**

| Porcentaje del ingreso en entretenimiento | Puntos a restar |
| :--- | :---: |
| Más del 30% | 15 puntos |
| Entre 20% y 30% | 8 puntos |
| Menos del 20% | 0 puntos |

**Ejemplo:** Si el usuario gana $3,000 y gasta $700 en entretenimiento → 23.33% → se restan 8 puntos

---

#### 4. Penalización por Gastos Fijos
**¿Qué mide?** La proporción del ingreso que se va en gastos del hogar.

**Fórmula:**
```
RatioGastosFijos = GastoHogar / IngresoTotal
```

**Tabla de penalización:**

| Ratio de gastos fijos | Puntos a restar |
| :--- | :---: |
| Mayor a 0.50 (> 50% del ingreso) | 10 puntos |
| Entre 0.40 y 0.50 (40% - 50% del ingreso) | 5 puntos |
| Menor a 0.40 (< 40% del ingreso) | 0 puntos |

**Ejemplo:** Si el usuario gana $3,000 y paga $1,350 en hogar → 0.45 → se restan 5 puntos

---

### Ejemplo completo de cálculo

**Datos del usuario:**
- Ingreso: $3,000
- Deuda total: $900 (30% del ingreso)
- Frecuencia de ahorro: "Media"
- Gasto en entretenimiento: $700 (23.33%)
- Gasto en hogar: $1,350 (45%)

**Cálculo:**
```
Puntaje = 100 - (20 + 10 + 8 + 5) = 57 puntos
```

### Ajuste Final
El puntaje siempre se ajusta para que esté entre 0 y 100:
```
Si Puntaje > 100 → Puntaje = 100
Si Puntaje < 0 → Puntaje = 0
```

---

## 3.3. Asignación de Perfil Financiero

### Perfiles según puntaje

| Puntaje | Perfil | Características |
| :---: | :--- | :--- |
| **80 - 100** | **Saludable** | Excelentes hábitos de ahorro y control financiero |
| **50 - 79** | **En observación** | Hábitos estables con vulnerabilidades identificadas |
| **0 - 49** | **En riesgo** | Compromiso financiero severo; requiere intervención urgente |

**Ejemplo:** El usuario con 57 puntos está en **"En observación"**

### Probabilidad de Clasificación

**¿Qué es?** Un porcentaje (entre 50% y 95%) que indica qué tan seguro está el sistema de la clasificación.

**Regla general:**
- Mientras más cerca esté el puntaje del centro de su perfil, mayor es la probabilidad
- Siempre se entrega entre 50% y 95% (nunca 100% para dejar margen de error)

**Cálculo simplificado por perfil:**

Perfil | Fórmula de Probabilidad | Cómo se calcula la probabilidad
-- | -- | --
Saludable (80-100) | P = 0.5 + (Puntaje - 80) / 40 | Mientras más cerca de 100, mayor probabilidad
En observación (50-79) | P = 0.5 + (80 - Puntaje) / 60 | Mientras más cerca de 65, mayor probabilidad
En riesgo (0-49) | P = 0.5 + (50 - Puntaje) / 100 | Mientras más cerca de 0, mayor probabilidad


**Ejemplo:** El usuario con 57 puntos en "En observación" tiene 72% de probabilidad de pertenecer a ese perfil.

**Ajuste final:** La probabilidad siempre se trunca entre 50% y 95%.

---

## 3.4. Motor de Recomendaciones Personalizadas

El sistema evalúa todas las condiciones y genera hasta 5 recomendaciones, priorizando las de nivel **Alta**, luego **Media**.

### Reglas y Recomendaciones

| Prioridad | Condición que se evalúa | Recomendación |
| :---: | :--- | :--- |
| **Alta** | GastoTotal > Ingreso | "Alerta crítica: Tus gastos superan tus ingresos este mes. Revisa inmediatamente tus consumos opcionales." |
| **Alta** | Endeudamiento > 50% | "Atención: Más de la mitad de tu sueldo se va en deudas. Prioriza consolidar o reestructurar tus créditos." |
| **Alta** | Endeudamiento > 30% | "Nivel de deuda elevado. Evita asumir nuevos compromisos crediticios hasta reducir saldos pendientes." |
| **Alta** | FrecuenciaAhorro = "Baja" | "Crea un hábito: Configura una transferencia automática del 10% de tu sueldo a una cuenta de ahorro al cobrar." |
| **Alta** | PorcentajeEntretenimiento > 30% | "Tus gastos en salidas, restaurantes y entretenimiento superan el 30% de tu ingreso. Reduce salidas para liberar presupuesto." |
| **Media** | RatioGastosFijos > 0.50 | "Tus gastos de Hogar (alquiler/servicios) consumen más del 50% de tu ingreso. Revisa eficientar consumos básicos." |
| **Media** | FrecuenciaAhorro = "Media" | "Vas por buen camino. Intenta elevar tu frecuencia de ahorro a 'Alta' para consolidar tu fondo de emergencias." |
| **Media** | PorcentajeRestaurante > 15% | "Detectamos un gasto elevado en comer fuera. Cocinar en casa te generará un ahorro significativo." |
| **Media** | PorcentajeAlimentación > 30% | "Gastos altos en supermercado: Planifica tus compras con lista cerrada para evitar compras impulsivas." |
| **Media** | PorcentajeVestuario > 15% | "Atención a compras en Vestuario: Prioriza compras planificadas vs. compras por impulso." |
| **Media** | PorcentajeElectrónicos > 15% | "Compras relevantes en Electrónicos. Procura diferir a cuotas sin interés o ahorrar previamente." |
| **Media** | PorcentajeTransporte > 15% | "Optimiza tu Transporte: Evalúa alternativas de transporte público o viajes compartidos." |
| **Media** | PorcentajeOtros > 20% | "Tienes un porcentaje alto en compras variadas. Revisa tus estados de cuenta para identificar gastos hormiga." |
| **Baja** | Sin alertas críticas | "¡Excelente salud financiera! Continúa manteniendo tus buenos hábitos de gasto y ahorro." |

### Ejemplo de generación de recomendaciones

**Datos del usuario:**
- GastoTotal: $1,650 (menor al ingreso de $3,000)
- Endeudamiento: 30% (no supera el 50%)
- FrecuenciaAhorro: "Media" (no es "Baja")
- PorcentajeEntretenimiento: 2.67% (menor a 30%)
- RatioGastosFijos: 0.23 (menor a 0.50)
- PorcentajeRestaurante: 5% (menor a 15%)
- PorcentajeAlimentación: 11.67% (menor a 30%)

**Recomendación resultante:**
*"¡Excelente salud financiera! Continúa manteniendo tus buenos hábitos de gasto y ahorro."*

**Nota:** Si se activaran varias condiciones, el sistema priorizaría las de nivel Alta, luego Media, y entregaría máximo 5 recomendaciones.
