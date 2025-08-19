Proyecto: Análisis de Evasión de Clientes - Telecom X
-Descripción

Este proyecto analiza los factores que influyen en la evasión de clientes (Churn) de Telecom X.
Se recopilaron, limpiaron y analizaron datos de clientes para identificar patrones de cancelación y proponer estrategias de retención.

-Estructura del proyecto

El proyecto se divide en cuatro fases:

-Extracción

Cargar los datos desde la API de Telecom X en formato JSON.

Convertir los datos a un DataFrame de Pandas.

Mostrar las primeras filas y la información general del dataset.

-Transformación

Expandir las columnas anidadas (customer, phone, internet, account) en columnas planas.

Limpiar duplicados y revisar valores nulos para asegurar la calidad de los datos.

-Carga y Análisis Exploratorio de Datos (EDA)

Visualizar la distribución de Churn.

Analizar la evasión según tipo de contrato.

Explorar la relación entre tenure y Churn.

-Informe Final

Resumen de los pasos realizados, insights obtenidos y recomendaciones estratégicas para reducir la evasión de clientes.

Insights principales

Los clientes con contratos Month-to-month presentan mayor probabilidad de cancelación.

Los clientes con menor tiempo de permanencia (tenure) tienden a cancelar más rápido.

Algunos perfiles de clientes muestran mayor riesgo de evasión, lo que permite acciones de retención dirigidas.

Recomendaciones

Implementar planes de fidelización para clientes con contratos cortos.

Analizar perfiles de clientes con alta probabilidad de churn y ofrecer incentivos personalizados.

Mejorar servicios adicionales que incrementen la permanencia de los clientes.

-Cómo ejecutar el proyecto

Abrir el notebook TelecomX_Churn_Analysis.ipynb en Colab.

Ejecutar las celdas por orden: Extracción → Transformación → Análisis → Informe final.

Revisar los gráficos y el informe dentro del notebook.

-Dependencias

Python 3.x

Pandas

Requests

Matplotlib

Seaborn