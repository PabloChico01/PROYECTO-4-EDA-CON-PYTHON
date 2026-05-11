# PROYECTO-4-EDA-CON-PYTHON

## Análisis exploratorio de datos de una campaña de marketing bancario

Este proyecto desarrolla un análisis exploratorio de datos, conocido como EDA (*Exploratory Data Analysis*), sobre una campaña de marketing bancario. El objetivo principal es limpiar, transformar, combinar y analizar distintos conjuntos de datos para identificar patrones relevantes asociados a la aceptación o rechazo de una campaña comercial.

El trabajo principal está desarrollado en el notebook `PROYECTO 4 EDA CON PYTHON.ipynb`, donde se realiza todo el proceso de carga de datos, limpieza, unión de ficheros, análisis descriptivo, visualización, segmentación de clientes, correlaciones y detección de valores atípicos.

La variable principal del análisis es `y`, que indica si el cliente aceptó o no la campaña. A partir de ella se crea la variable binaria `acepta`, donde:

- `1` indica que el cliente aceptó la campaña.
- `0` indica que el cliente no aceptó la campaña.

---

## Tabla de contenidos

1. [Descripción del proyecto](#1-descripción-del-proyecto)
2. [Objetivos del análisis](#2-objetivos-del-análisis)
3. [Archivos utilizados](#3-archivos-utilizados)
4. [Estructura actual del proyecto](#4-estructura-actual-del-proyecto)
5. [Stack y compatibilidad](#5-stack-y-compatibilidad)
6. [Guía de ejecución](#6-guía-de-ejecución)
7. [Proceso de limpieza y transformación](#7-proceso-de-limpieza-y-transformación)
8. [Análisis exploratorio realizado](#8-análisis-exploratorio-realizado)
9. [Resultados y principales hallazgos](#9-resultados-y-principales-hallazgos)
10. [Buenas prácticas aplicadas](#10-buenas-prácticas-aplicadas)
11. [Limitaciones del análisis](#11-limitaciones-del-análisis)
12. [Roadmap / Próximos pasos](#12-roadmap--próximos-pasos)
13. [Autor](#13-autor)

---

## 1. Descripción del proyecto

Este proyecto tiene como finalidad realizar un análisis exploratorio completo a partir de dos fuentes de datos:

- un archivo CSV con información de una campaña bancaria;
- un archivo Excel con información adicional de clientes distribuida en varias hojas.

El archivo CSV contenía problemas de formato en su lectura inicial, por lo que fue necesario aplicar un proceso personalizado de carga utilizando la librería `csv`. Esta solución permitió leer correctamente las filas, respetar los campos entrecomillados y evitar errores en variables que contenían coma decimal.

Posteriormente, el archivo Excel se cargó leyendo todas sus hojas y concatenándolas en un único DataFrame. Ambos conjuntos de datos se unieron mediante la variable común `id_`, que funciona como identificador único del cliente.

El resultado final es un DataFrame de 43.000 registros que integra información de campaña bancaria con información adicional del cliente, permitiendo realizar un análisis más completo.

---

## 2. Objetivos del análisis

Los objetivos principales del proyecto son:

- cargar correctamente datos procedentes de diferentes fuentes;
- resolver problemas de formato en archivos CSV;
- unir varios DataFrames mediante una clave común;
- transformar variables y corregir tipos de datos;
- analizar valores nulos;
- estudiar la distribución de las principales variables;
- calcular tasas de aceptación de la campaña;
- analizar diferencias entre clientes que aceptan y clientes que no aceptan;
- crear nuevas variables mediante funciones y `apply()`;
- realizar visualizaciones con `matplotlib` y `seaborn`;
- detectar valores atípicos mediante el método IQR;
- extraer conclusiones de negocio basadas en datos.

---

## 3. Archivos utilizados

El proyecto utiliza los siguientes archivos:

- `bank-additional.csv`: archivo principal con los datos de la campaña bancaria.
- `customer-details.xlsx`: archivo Excel con información adicional de clientes distribuida en varias hojas.
- `PROYECTO 4 EDA CON PYTHON.ipynb`: notebook principal del proyecto.
- `marketing_final_limpio.csv`: archivo generado tras la limpieza, transformación y unión de los datos.
- `README.md`: archivo descriptivo del proyecto.

---

## 4. Estructura actual del proyecto

La estructura del proyecto es la siguiente:

```text
Proyecto_4_EDA_Con_Python/
├─ PROYECTO 4 EDA CON PYTHON.ipynb
├─ bank-additional.csv
├─ customer-details.xlsx
├─ marketing_final_limpio.csv
└─ README.md
```

El notebook contiene todo el flujo de trabajo, desde la carga inicial de los datos hasta las conclusiones finales del análisis.

---

## 5. Stack y compatibilidad

### Lenguaje principal

- Python 3

### Entorno recomendado

- Jupyter Notebook
- JupyterLab
- Visual Studio Code
- Google Colab

### Librerías utilizadas

- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `csv`

### Funcionalidad principal de cada librería

- `pandas`: carga, limpieza, transformación, unión y análisis de datos.
- `numpy`: tratamiento de valores nulos y operaciones numéricas.
- `matplotlib`: creación de gráficos básicos.
- `seaborn`: visualizaciones estadísticas.
- `csv`: lectura personalizada del archivo CSV con problemas de formato.

---

## 6. Guía de ejecución

### Opción principal: ejecutar el notebook

La forma recomendada de utilizar este proyecto es abrir el archivo:

```text
PROYECTO 4 EDA CON PYTHON.ipynb
```

en Jupyter Notebook, JupyterLab, VS Code o Google Colab y ejecutar las celdas en orden.

### Recomendación de uso

Para evitar errores derivados de variables no cargadas, se recomienda ejecutar el notebook de arriba abajo:

1. importar las librerías;
2. cargar el archivo Excel;
3. concatenar las hojas del Excel;
4. cargar correctamente el archivo CSV;
5. limpiar los identificadores;
6. comprobar coincidencias entre ambos ficheros;
7. realizar el merge;
8. convertir tipos de datos;
9. guardar el dataset limpio;
10. ejecutar el análisis exploratorio;
11. revisar las conclusiones finales.

Antes de entregar o reutilizar el proyecto, es recomendable ejecutar:

```text
Kernel → Restart & Run All
```

para comprobar que el notebook funciona correctamente desde cero.

---

## 7. Proceso de limpieza y transformación

### 7.1. Carga del Excel

El archivo `customer-details.xlsx` contiene varias hojas. Para evitar cargar únicamente la primera, se utiliza:

```python
hojas = pd.read_excel(ruta_excel, sheet_name=None)
```

Después, todas las hojas se concatenan en un único DataFrame:

```python
marketing_excel = pd.concat(
    [
        df.assign(anio_hoja=nombre_hoja)
        for nombre_hoja, df in hojas.items()
    ],
    ignore_index=True
)
```

Además, se crea la columna `anio_hoja` para conservar el origen de cada registro.

### 7.2. Carga corregida del CSV

El archivo `bank-additional.csv` presentaba problemas de lectura, ya que algunas filas podían quedar mal separadas. Para solucionarlo, se realizó una lectura personalizada usando `csv.reader`.

Este proceso permitió reconstruir correctamente las columnas del DataFrame y evitar que variables como fecha, latitud, longitud o identificador quedaran mezcladas en una misma columna.

### 7.3. Unión de los datos

Los dos DataFrames se unen mediante la variable `id_`.

Antes del merge, se comprueba que los identificadores coinciden entre ambos archivos:

```python
ids_csv = set(marketing_csv["id_"].dropna())
ids_excel = set(marketing_excel["id_"].dropna())

print("IDs coincidentes:", len(ids_csv.intersection(ids_excel)))
```

El resultado obtenido fue de 43.000 identificadores coincidentes, lo que confirma que todos los registros del archivo principal pudieron cruzarse con los datos adicionales del Excel.

### 7.4. Conversión de tipos

Algunas variables numéricas venían almacenadas como texto y con coma decimal. Por ello, se reemplazó la coma por punto y se aplicó `pd.to_numeric()`.

Ejemplo:

```python
df_final[columna] = (
    df_final[columna]
    .astype(str)
    .str.replace(",", ".", regex=False)
)

df_final[columna] = pd.to_numeric(df_final[columna], errors="coerce")
```

---

## 8. Análisis exploratorio realizado

### 8.1. Análisis de valores nulos

Se revisan los valores faltantes por columna, tanto en términos absolutos como porcentuales. Los valores nulos se mantienen como `NaN`, evitando imputaciones artificiales que pudieran alterar la distribución original del dataset.

### 8.2. Análisis descriptivo general

Se calculan medidas estadísticas básicas de las variables numéricas:

- media;
- mediana;
- desviación estándar;
- mínimo;
- máximo;
- percentiles.

Este análisis permite obtener una primera visión de la estructura del conjunto de datos.

### 8.3. Análisis de la variable objetivo

La variable `y` se transforma en la variable binaria `acepta`.

```python
df_final["acepta"] = df_final["y"].map({"yes": 1, "no": 0})
```

Esto permite calcular tasas de aceptación de forma sencilla.

### 8.4. Análisis del perfil del cliente

Se analizan variables como:

- `job`;
- `education`;
- `marital`;
- `age`;
- `Income`;
- `Kidhome`;
- `Teenhome`;
- `NumWebVisitsMonth`.

El objetivo es identificar si determinados perfiles presentan mayor o menor propensión a aceptar la campaña.

### 8.5. Análisis de variables de campaña

Se analizan variables directamente relacionadas con la campaña comercial:

- `duration`;
- `campaign`;
- `previous`;
- `poutcome`;
- `contact`.

Estas variables permiten estudiar la relación entre la interacción comercial y la aceptación final.

### 8.6. Análisis de correlaciones

Se calcula una matriz de correlación entre variables numéricas para identificar relaciones lineales.

También se analiza la correlación de las variables numéricas con la variable `acepta`.

Es importante señalar que la correlación no implica causalidad. Solo indica asociación estadística entre variables.

### 8.7. Detección de outliers

Se analizan valores atípicos en variables como:

- `Income`;
- `duration`.

Para ello se utiliza el método IQR, basado en el rango intercuartílico:

```text
IQR = Q3 - Q1
Límite inferior = Q1 - 1,5 × IQR
Límite superior = Q3 + 1,5 × IQR
```

Este análisis permite detectar valores extremos que podrían afectar a medias, desviaciones estándar o gráficos.

### 8.8. Creación de nuevas variables

Se crean nuevas columnas para facilitar el análisis por segmentos:

- `tramo_renta`;
- `tramo_duracion`;
- `tramo_campaign`;
- `duration_outlier`.

Estas variables permiten transformar variables numéricas continuas en grupos más interpretables.

---

## 9. Resultados y principales hallazgos

### 9.1. Unión correcta de los datos

La unión entre el CSV y el Excel fue satisfactoria. Los 43.000 registros del archivo principal encontraron correspondencia en el archivo de clientes.

Esto permitió obtener un dataset final enriquecido con variables de campaña y variables adicionales del perfil del cliente.

### 9.2. Tasa de aceptación reducida

La campaña presenta una tasa de aceptación baja, aproximadamente en torno al 11%. Esto indica que la mayoría de clientes no aceptaron la oferta.

Por ello, el análisis se centra en identificar qué características diferencian al grupo minoritario de clientes que sí aceptaron.

### 9.3. Relevancia de la duración de la llamada

La variable `duration` es una de las más relevantes del análisis. Las llamadas de mayor duración tienden a asociarse con una mayor tasa de aceptación.

No obstante, esta relación debe interpretarse con cautela, ya que una llamada larga puede ser consecuencia del interés del cliente y no necesariamente la causa de la aceptación.

### 9.4. Importancia del resultado de campañas anteriores

La variable `poutcome` muestra diferencias relevantes. Los clientes con resultados positivos en campañas anteriores presentan una mayor tasa de aceptación.

Esto sugiere que el historial comercial previo puede aportar información útil para futuras campañas.

### 9.5. Canal de contacto

El canal de contacto también muestra diferencias en la tasa de aceptación. El análisis permite comparar si el contacto por `cellular` o por `telephone` presenta mejores resultados.

### 9.6. Perfil sociodemográfico

Variables como `job`, `education` y `marital` permiten identificar segmentos con distinta propensión a aceptar la campaña.

El análisis por segmentos combinados, especialmente cruzando `education` y `job`, permite obtener una visión más detallada del perfil de cliente.

### 9.7. Renta y variables familiares

La variable `Income` aporta información sobre el perfil económico del cliente, aunque no parece ser por sí sola el principal factor explicativo.

Las variables familiares `Kidhome` y `Teenhome` permiten analizar la composición del hogar, aunque su capacidad explicativa parece menor que la de variables directamente relacionadas con la campaña.

### 9.8. Outliers

En `Income` no se detectan valores atípicos relevantes mediante el método IQR.

En cambio, en `duration` sí aparecen valores atípicos, correspondientes a llamadas especialmente largas. Estos valores no se eliminan, ya que pueden tener sentido de negocio y reflejar conversaciones comerciales más profundas.

---

## 10. Buenas prácticas aplicadas

Durante el proyecto se han aplicado distintas buenas prácticas de análisis de datos con Python:

- uso de nombres de variables descriptivos;
- separación del proceso en bloques claros;
- comprobación de dimensiones con `.shape`;
- revisión de tipos con `.info()`;
- análisis de nulos antes de tomar decisiones;
- conversión controlada de tipos de datos;
- uso de `errors="coerce"` para evitar errores en conversiones;
- comprobación de identificadores antes del merge;
- eliminación de columnas técnicas como `_merge`;
- uso de funciones propias para crear variables nuevas;
- aplicación de `apply()` para clasificar observaciones;
- uso de `groupby()` para agregaciones;
- visualización de patrones con gráficos;
- interpretación de resultados mediante celdas Markdown;
- advertencia de que correlación no implica causalidad.

---

## 11. Limitaciones del análisis

Aunque el proyecto permite identificar patrones relevantes, presenta algunas limitaciones:

- se trata de un análisis exploratorio, no de un análisis causal;
- las relaciones observadas no prueban que una variable cause la aceptación;
- la variable `duration` puede estar muy relacionada con la aceptación, pero solo se conoce después de realizar la llamada;
- algunos valores nulos se mantienen como `NaN`, por lo que ciertos cálculos excluyen automáticamente esas observaciones;
- el análisis no incorpora modelos predictivos de machine learning;
- las conclusiones dependen de la calidad y estructura de los datos disponibles.

---

## 12. Roadmap / Próximos pasos

Las siguientes mejoras podrían incorporarse en futuras versiones del proyecto:

1. profundizar en el análisis temporal de la campaña;
2. convertir y explotar la variable `date` como fecha real;
3. analizar la antigüedad del cliente a partir de `Dt_Customer`;
4. crear más segmentos combinados de clientes;
5. estudiar interacciones entre renta, edad y canal de contacto;
6. aplicar técnicas de imputación para valores nulos si fuera necesario;
7. desarrollar un modelo predictivo de clasificación binaria;
8. comparar modelos como regresión logística, árboles de decisión o Random Forest;
9. evaluar modelos mediante precision, recall, F1-score y ROC-AUC;
10. crear un dashboard visual con los principales indicadores de la campaña.

---

## 13. Autor

Pablo Chico Merino
