A Continuacion se deja expuesto el notebook mediante el cual se obtuvieron los primeros 1000 Perfiles para el entrenamiento del modelo perfilador:
[Generacion_del_Perfil_Financiero.ipynb](https://github.com/user-attachments/files/30685213/Generacion_del_Perfil_Financiero.ipynb)

Los Perfiles se obtuvieron combinando movimientos transaccionales del dataset inicial al azar conformando los movimientos de los perfiles.
Sobre los datos generados artificialmente, fueron;
Ingresos, Se considero que los ingresos de un perfil eran equivalentes a los gastos totales por un factor(entre 1.0 y 2.0)
Endeudamiento, Se considero que segun la capacidad de ahorro de cada perfil se le asignaria un nivel de endeudamiento basado en 40 +- el nivel de endeudamiento +- ruido generado aleatoriamente.
Frecuencia de Ahorro, Dado, que este es un comportamiento humano, y que en un principio no disponemos de las fechas para considerar la frecuencia con la que "ahorra"(o existe sobrante de los gastos - ingreso mensual), sumado a que desconocemos ahorros previos o cuentas de ahorro no identificables por los datos , se determino de forma aleatoria, pero tratando de ser equiparable en la muestra de datos, en los siguientes porcentajes de Mayor a Menor(35% -35% - 30%), siendo estos Alto, Medio, Baja.
El procedimiento se basa en el DataSet Inicial, el cual contiene movimientos finanacieros realistas.
Los Criterios para Determinar el Perfil de un Modelo se basa en un sistema de puntaje como se expone el siguiente:

**Sistema de puntuación**

| Variable                                                     | Condición       | Puntaje |
| ------------------------------------------------------------ | --------------- | :-----: |
| **Nivel de endeudamiento**                                   | `< 30%`         |    +2   |
|                                                              | `30% - 59%`     |    +1   |
|                                                              | `≥ 60%`         |    0    |
| **Relación gasto/ingreso** (`gasto_total / ingreso_mensual`) | `≤ 70%`         |    +2   |
|                                                              | `> 70% y ≤ 90%` |    +1   |
|                                                              | `> 90%`         |    0    |
| **Frecuencia de ahorro**                                     | Alta            |    +1   |
|                                                              | Media           |    +0   |
|                                                              | Baja            |    -1    |

**Clasificación del perfil financiero**
| Puntaje total | Perfil financiero  |
| :-----------: | ------------------ |
|   **4 - ∞**   | **Saludable**      |
|   **2 – 3**   | **En Observación** |
|   **0 – 1**   | **Riesgo**         |

Finalmente usando como parametro general para todos los notebooks una SEED = 56, se obtuvo el sigiente csv con los mil perfiles:
[dataset_perfiles.csv](https://github.com/user-attachments/files/30685277/dataset_perfiles.csv)