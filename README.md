# Detección de Fraude en Transacciones Financieras

## Descripción

Este proyecto busca desarrollar un modelo de **Machine Learning para detectar transacciones fraudulentas**. Debido al fuerte desbalance del dataset, el objetivo principal es detectar la mayor cantidad posible de fraudes, manteniendo un nivel razonable de falsas alarmas.

El dataset contiene información sobre transacciones con tarjeta de crédito y fue obtenido desde Kaggle.

---

## Dataset

Se utilizaron:

* `fraudTrain.csv`: entrenamiento.
* `fraudTest.csv`: evaluación.

El conjunto de entrenamiento contiene **1.296.675 registros y 23 variables**, mientras que el de prueba contiene **555.719 registros**.

La variable objetivo es `is_fraud`:

* `0`: transacción legítima.
* `1`: transacción fraudulenta.

Se encontró un fuerte desbalance: aproximadamente **99,42 %** de las transacciones son legítimas y **0,58 %** fraudulentas.

---

## Proceso realizado

### 1. Análisis exploratorio

Se revisaron:

* Dimensiones y tipos de datos.
* Valores nulos y duplicados.
* Valores únicos.
* Estadísticas descriptivas.
* Distribución de la variable objetivo.
* Características de las transacciones fraudulentas.

No se encontraron valores nulos ni duplicados. También se eliminó la columna `Unnamed: 0`, al ser un índice innecesario.

### 2. Ingeniería de características

A partir de los datos originales se crearon nuevas variables:

* `hour`: hora de la transacción.
* `day`: día de la semana.
* `month`: mes.
* `age`: edad del cliente.
* `distance_km`: distancia entre el cliente y el comercio, calculada mediante la fórmula de Haversine.

Las variables categóricas fueron transformadas utilizando **One-Hot Encoding** y **Target Encoding**.

### 3. Limpieza y escalamiento

Se eliminaron variables que no aportaban información relevante para el modelo.

También se trataron los valores extremos de `amt`, estableciendo un límite superior de 3000.

Para el escalamiento se utilizaron:

* `RobustScaler` para `amt`.
* `MinMaxScaler` para variables como `hour`, `age` y `distance_km`.

---

## Modelado

Se compararon tres algoritmos:

* **Regresión Logística**
* **Random Forest**
* **XGBoost**

Debido al desbalance de clases se utilizaron estrategias de ponderación como `class_weight='balanced'` y `scale_pos_weight`.

Se utilizó **GridSearchCV con StratifiedKFold de 5 particiones**, utilizando **Recall** como métrica principal, ya que interesa detectar la mayor cantidad posible de fraudes.

El proceso de búsqueda tomó aproximadamente **2 horas y 50 minutos**.

El mejor modelo fue **XGBoost**, con:

```text
learning_rate = 0.1
max_depth = 3
n_estimators = 500
```

---

## Evaluación

El modelo obtuvo un **AUC aproximado de 0,971**.

Se probaron diferentes umbrales de clasificación:

| Umbral | Precision | Recall |    F1 |
| -----: | --------: | -----: | ----: |
|   0.20 |     0.071 |  0.797 | 0.131 |
|   0.50 |     0.154 |  0.745 | 0.255 |
|   0.70 |     0.220 |  0.715 | 0.336 |
|   0.93 |     0.481 |  0.627 | 0.544 |

Esto demuestra que disminuir el umbral permite detectar más fraudes, pero aumenta los falsos positivos.

También se realizó un análisis económico para comparar los diferentes umbrales. Bajo los supuestos planteados, se seleccionó **0.70** como un balance adecuado entre detección de fraude y falsas alarmas.

---

## Interpretabilidad

Se utilizó **SHAP** para analizar las decisiones del modelo.

Las variables con mayor influencia fueron principalmente:

1. Monto de la transacción.
2. Hora de la transacción.
3. Tipo de trabajo (`job`).

Esto permite comprender mejor qué características influyen en las predicciones de XGBoost.

---

## Resultados principales

El modelo final fue **XGBoost**, con un AUC de aproximadamente **97,1 %**.

Con el umbral seleccionado de **0.70** se obtuvo:

* **Precision:** 22,0 %
* **Recall:** 71,5 %
* **F1-score:** 0,336

El proyecto muestra que, en problemas de fraude, no basta con elegir el mejor algoritmo: también es fundamental seleccionar correctamente el **umbral de decisión**, dependiendo de la importancia de detectar fraudes frente a generar falsas alarmas.

---

## Tecnologías

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* XGBoost
* Imbalanced-learn
* Category Encoders
* SHAP

## Flujo del proyecto

```text
Dataset
   ↓
Análisis exploratorio
   ↓
Limpieza de datos
   ↓
Ingeniería de características
   ↓
Codificación y escalamiento
   ↓
Comparación de modelos
   ↓
GridSearchCV + StratifiedKFold
   ↓
Selección de XGBoost
   ↓
Evaluación
   ↓
Análisis de umbrales
   ↓
Análisis económico
   ↓
Interpretabilidad con SHAP
```
