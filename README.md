# Análisis Exploratorio de Datos (EDA) y Predicción de Precios Inmobiliarios

Proyecto académico de **Data Science** (Licenciatura en Informática — **Universidad de Palermo**) enfocado en la limpieza, validación y análisis estadístico de un dataset de **29.451 publicaciones de venta de viviendas** con el objetivo de modelar y predecir su precio de mercado (`PRICE_IN_LACS`).

## Contenido del Análisis (`EDA_Prediccion_Inmobiliaria.ipynb`)

1. **Exploración y Estadística Descriptiva:** Análisis de media, mediana, asimetría y distribución de precios, superficie en pies cuadrados (`SQUARE_FT`), cantidad de ambientes (`BHK_NO.`) y tipo de propiedad (`BHK` vs. `RK`).
2. **Limpieza y Calidad de Datos (*Data Cleaning*):** Evaluación de valores faltantes, consistencia entre variables binarias (`UNDER_CONSTRUCTION`, `READY_TO_MOVE`, `RERA`, `RESALE`) y normalización de ubicaciones.
3. **Detección de Valores Atípicos (*Outliers*):**
   - Identificación visual y estadística de outliers extremos de precio y superficie mediante *boxplots* y *scatter plots*.
   - **Validación geoespacial:** Filtrado por coordenadas (`LATITUDE` / `LONGITUDE`), detectando **258 registros fuera de los límites geográficos válidos** frente a 29.193 observaciones consistentes.
4. **Análisis Bivariado y Correlaciones:** Estudio de la relación entre las variables explicativas (*features*) y la variable objetivo para preparar el entrenamiento de modelos predictivos.

## Tecnologías Utilizadas

- **Python 3**
- **Jupyter Notebook**
- **Pandas & NumPy** (manipulación y limpieza de datos)
- **Matplotlib & Seaborn** (visualización estadística y geoespacial)