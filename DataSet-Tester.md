# Generador de Bases de Datos para Testing

## 1. Descripción

El **Generador de Bases de Datos** es una herramienta web desarrollada para formar parte del entorno de **Testing** del proyecto.

Su objetivo es generar automáticamente grandes volúmenes de datos financieros ficticios para utilizar en pruebas funcionales, de integración, rendimiento y validación del sistema.

En cada ejecución, el generador crea entre **4.000 y 10.000 registros**, distribuidos en un período aproximado de dos años y utilizando parámetros estadísticos obtenidos a partir del dataset de referencia.

Los datos generados son completamente sintéticos y no corresponden a operaciones financieras reales.

---

## 2. Tecnologías utilizadas

| Tecnología | Utilización |
|---|---|
| **HTML5** | Estructura de la aplicación y tabla de resultados |
| **CSS3** | Interfaz gráfica y estilos |
| **JavaScript** | Lógica de generación de datos |
| **Fetch API** | Comunicación con servicios externos |
| **RandomUser API** | Generación de perfiles de usuarios ficticios |
| **CSV** | Exportación de la base generada |

No requiere un backend propio. La generación de los datos se realiza directamente en el navegador mediante JavaScript.

---

## 3. Funcionamiento general

El flujo de generación es el siguiente:

1. El usuario presiona **"Generar Historial Financiero Aleatorio"**.
2. El sistema realiza una solicitud a `RandomUser API`.
3. Se obtiene un perfil de usuario ficticio.
4. Se muestran el nombre, correo electrónico y fotografía del usuario.
5. Se determina aleatoriamente la cantidad de registros a generar.
6. Se selecciona aleatoriamente una categoría.
7. Se selecciona una descripción asociada a dicha categoría.
8. Se genera el valor monetario utilizando los parámetros estadísticos correspondientes.
9. Se asigna una fecha dentro de un período aproximado de dos años.
10. Se incorpora el registro a la tabla.
11. Una vez finalizada la generación, se habilita la descarga del archivo CSV.

---

## 4. Generación del perfil de usuario

El perfil de usuario se obtiene mediante la API pública:

`https://randomuser.me/api/`

En cada ejecución se obtiene un usuario ficticio.

Los datos utilizados son:

- Nombre
- Apellido
- Nombre completo
- Correo electrónico
- Fotografía de perfil

El perfil obtenido se utiliza únicamente como información identificatoria del historial generado.

Los movimientos financieros son generados independientemente y de forma local mediante JavaScript.

> **Nota:** para obtener el perfil es necesaria una conexión a Internet.

---

## 5. Categorías

El generador utiliza actualmente **11 categorías**:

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


La categoría de cada registro se selecciona aleatoriamente.

---

## 6. Parámetros estadísticos

Cada categoría posee tres parámetros estadísticos:

- **Mínimo**
- **Máximo**
- **Desviación estándar**

| Categoría | Mínimo | Máximo | Desviación estándar |
|---|---:|---:|---:|
| Vivienda | $120,91 | $19.791,74 | $3.990,42 |
| Servicios | $201,57 | $5.969,56 | $1.729,85 |
| Alimentación | $205,84 | $4.987,51 | $1.376,36 |
| Transporte | $54,11 | $29.906,37 | $9.445,53 |
| Restaurante | $100,20 | $1.497,97 | $395,55 |
| Entretenimiento | $99,29 | $998,98 | $258,24 |
| Vestuario | $343,12 | $19.880,82 | $3.649,89 |
| Electrónicos | $3.229,05 | $149.925,20 | $42.540,37 |
| Salud | $138,93 | $19.998,58 | $5.777,03 |
| Educación | $133,81 | $13.854,01 | $2.647,24 |
| Otros | $135,21 | $19.851,25 | $5.663,06 |

Estos parámetros fueron obtenidos a partir del análisis del dataset de referencia.

---

## 7. Generación de valores

Los valores monetarios no se generan mediante una distribución uniforme simple.

El generador utiliza una **distribución normal** mediante el método **Box-Muller**.

Actualmente, el centro de la distribución se calcula mediante:

`Centro = (Mínimo + Máximo) / 2`

Posteriormente se aplica la desviación estándar:

`Valor = Centro + Z × DesviaciónEstándar`

donde `Z` es el valor aleatorio obtenido mediante el método Box-Muller.

Una vez generado el valor, el sistema verifica que se encuentre dentro del rango definido:

`Mínimo <= Valor <= Máximo`

Si el valor se encuentra fuera del rango, se genera nuevamente hasta obtener un valor válido.

Este método permite generar valores con una distribución más realista que una selección aleatoria uniforme entre el mínimo y máximo.

---

## 8. Catálogo de descripciones

### Vivienda

- Alquiler
- Expensas
- Reparaciones del hogar

### Servicios

- Factura de electricidad
- Factura de gas
- Servicio de agua
- Internet
- Telefonía móvil

### Alimentación

- Compra en supermercado
- Verdulería
- Carnicería
- Panadería

### Transporte

- Carga de combustible
- Peajes
- Uber / Cabify
- Transporte público

### Restaurante

- Cena en restaurante
- Almuerzo
- Cafetería
- Delivery

### Entretenimiento

- Entradas al cine
- Streaming
- Videojuegos
- Salida recreativa

### Vestuario

- Compra de zapatillas
- Ropa
- Accesorios

### Electrónicos

- Celular
- Auriculares
- Notebook
- Electrodoméstico
- Accesorios electrónicos

### Salud

- Consulta médica
- Medicamentos
- Prepaga
- Análisis clínicos

### Educación

- Cuota escolar
- Curso online
- Compra de libros
- Material de estudio

### Otros

- Regalo
- Kiosco
- Gasto imprevisto
- Compras varias

La descripción se selecciona aleatoriamente entre las opciones disponibles para la categoría seleccionada.

---

## 9. Cantidad de registros

La cantidad de registros generados en cada ejecución es aleatoria:

| Parámetro | Valor |
|---|---:|
| Mínimo | 4.000 registros |
| Máximo | 10.000 registros |

Esto permite generar datasets de diferentes tamaños para realizar pruebas con distintos volúmenes de información.

---

## 10. Generación de fechas

Cada dataset generado contiene registros correspondientes a un período aproximado de **dos años**.

El sistema establece:

- Fecha inicial: fecha actual menos dos años.
- Fecha final: fecha actual.
- Distribución progresiva de los registros durante el período.
- Pequeña variación aleatoria en las fechas.

La fecha se presenta en formato:

**DD-MM-YYYY**

Ejemplo: **21-08-2026**

---

## 11. Estructura de los registros

Cada registro generado contiene cinco campos:

| Campo | Descripción |
|---|---|
| `ID` | Identificador secuencial del registro |
| `Fecha` | Fecha de la operación |
| `Categoría` | Categoría correspondiente al movimiento |
| `Descripción` | Descripción de la operación |
| `Valor` | Valor monetario generado |

### Ejemplo

| ID | Fecha | Categoría | Descripción | Valor |
|---:|---|---|---|---:|
| 1 | 21-08-2024 | Transporte | Carga de combustible | 52341 |
| 2 | 21-08-2024 | Alimentación | Compra en supermercado | 8421 |
| 3 | 22-08-2024 | Restaurante | Cena en restaurante | 734 |

---

## 12. Exportación CSV

Una vez finalizada la generación, se habilita el botón **"Descargar CSV"**.

El archivo generado se denomina:

**`historial_gastos.csv`**

| Característica | Valor |
|---|---|
| Formato | CSV |
| Separador | `;` |
| Codificación | UTF-8 + BOM |
| Nombre | `historial_gastos.csv` |

La estructura del archivo es:

**`ID;Fecha;Categoría;Descripción;Valor`**

---

## 13. Uso dentro del Tester

El generador está diseñado para formar parte del entorno de **Testing** del proyecto.

Su objetivo principal es proporcionar datasets sintéticos de diferentes tamaños para validar el comportamiento del sistema bajo prueba.

### Casos de uso

- Pruebas funcionales.
- Pruebas de integración.
- Pruebas de importación de CSV.
- Pruebas de procesamiento de datos.
- Pruebas de filtros.
- Pruebas de búsqueda.
- Pruebas de clasificación por categoría.
- Pruebas estadísticas.
- Pruebas de rendimiento.
- Pruebas con grandes volúmenes de información.
- Validación de algoritmos de procesamiento.
- Generación de diferentes datasets para pruebas repetitivas.

---

## 14. Consideraciones técnicas

### 14.1 Datos sintéticos

Todos los movimientos financieros generados son ficticios y no representan operaciones financieras reales.

### 14.2 Dependencia externa

La obtención del perfil de usuario depende de `RandomUser API`.

Si el servicio no está disponible o no existe conexión a Internet, la generación del perfil no podrá realizarse.

### 14.3 Generación local

Las siguientes variables se generan localmente en el navegador:

- Categoría
- Descripción
- Fecha
- Valor

### 14.4 Persistencia

El generador no posee una base de datos propia ni almacena los registros en un servidor.

Los registros generados permanecen en memoria durante la ejecución y pueden ser exportados mediante el archivo CSV.

---

## 15. Consideración estadística

Los valores de **mínimo, máximo y desviación estándar** fueron obtenidos del dataset de referencia.

Sin embargo, la implementación actual **no utiliza la media real del dataset**.

Para definir el centro de la distribución se utiliza:

**Centro = (Mínimo + Máximo) / 2**

Por lo tanto, aunque el generador:

- Utiliza la desviación estándar obtenida del dataset.
- Respeta el mínimo observado.
- Respeta el máximo observado.
- Utiliza una distribución normal.

la distribución generada **no necesariamente reproduce exactamente la distribución estadística original**.

---

## 16. Estructura final del dataset

El dataset generado posee la siguiente estructura:

- `ID`
- `Fecha`
- `Categoría`
- `Descripción`
- `Valor`

Ejemplo:

| ID | Fecha | Categoría | Descripción | Valor |
|---:|---|---|---|---:|
| 1 | 21-08-2024 | Transporte | Carga de combustible | 52341 |
| 2 | 21-08-2024 | Alimentación | Compra en supermercado | 8421 |
| 3 | 22-08-2024 | Restaurante | Cena en restaurante | 734 |
| 4 | 23-08-2024 | Electrónicos | Auriculares | 15432 |
| 5 | 24-08-2024 | Vivienda | Expensas | 6281 |

Este dataset puede utilizarse directamente como **dataset de entrada para las pruebas del sistema**.


## 17. Descarga:

Version 1.0: [Generador_data_base_test.html](https://github.com/user-attachments/files/31306616/Generador_data_base_test.html)

Version 2:0: [Generador_data_base_test_2.html](https://github.com/user-attachments/files/31341688/Generador_data_base_test_2.html)

### **Modificaciones de la version:**

1. Agregar `ingreso_mensual`.
2. Eliminar `ID`.
3. Agregar `nivel_endeudamiento`.
4. Generar `nivel_endeudamiento` entre 10 y 150.
5. Mostrar `nivel_endeudamiento` como entero, sin `%`.
6. Agregar `frecuencia_ahorro`.
7. Clasificar ahorro: baja / media / alta.
8. Agregar `divisa`.
9. Mantener la misma divisa en todas las filas.
10. Mover `fecha` a la última columna.
11. Formato de fecha: `dd/mm/aaaa`.
12. Quitar `$` de `ingreso_mensual`.
13. Quitar `$` de `valor`.
14. Mostrar `valor` como entero.
15. Renombrar columnas.
16. Eliminar `categoria` del CSV.
17. CSV separado por `,`.
18. CSV sin comillas.
19. Orden final del CSV: `ingreso_mensual, nivel_endeudamiento, frecuencia_ahorro, divisa, descripcion, valor, fecha`.

