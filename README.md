Predicción de la Calidad del Sueño usando Machine Learning

Autor: Fraimel Tm – Portafolio de Ciencia de Datos

Descripción del Proyecto

Este proyecto tiene como objetivo analizar los factores que afectan la calidad del sueño y construir un modelo de Machine Learning capaz de predecir qué tan bien dormirá una persona basándose en características de salud y estilo de vida.

Se utiliza el dataset Sleep Health and Lifestyle, compuesto por 374 registros con información sobre hábitos de sueño, actividad física, estrés, pasos diarios, edad, ritmo cardíaco y más.

Objetivos

Identificar los factores que más influyen en la calidad del sueño.

Realizar un análisis exploratorio (EDA) completo.

Limpiar, transformar y preparar los datos.

Entrenar modelos de clasificación.

Seleccionar el mejor modelo y evaluar su rendimiento.

Generar un modelo final para predicciones reales.

Tecnologías y Herramientas

Python

Pandas, NumPy

Matplotlib, Seaborn

Scikit-learn

Jupyter Notebooks

Random Forest, Logistic Regression

Joblib (para guardar el modelo)

📁 Estructura del Proyecto
└── sleep_quality_project/
    ├── data_understanding.ipynb
    ├── cleaning_data.ipynb
    ├── eda_data.ipynb
    ├── feature_data.ipynb
    ├── data_modeling.ipynb
    ├── text_model.ipynb
    ├── cleaned_sleep_health_and_lifestyle_dataset.csv
    ├── feature_engineered_sleep_health_and_lifestyle_dataset.csv
    ├── quality_sleep_model.pkl
    └── README.md

Metodología (CRISP-DM)
1. Data Understanding

Exploración de variables.

Identificación de patrones.

Distribuciones, correlaciones y análisis inicial.

2. Data Cleaning

Corrección de tipos de datos.

Limpieza de valores inconsistentes.

Normalización y estandarización.

3. Feature Engineering

One-Hot Encoding

Selección de variables más relevantes:

Sleep Duration

Physical Activity Level

Stress Level

Heart Rate

Daily Steps

Age

4. EDA (Análisis Exploratorio)

Visualización de distribuciones.

Heatmaps de correlación.

Identificación de relaciones clave.

5. Modelado

Modelos probados:

Modelo	Accuracy
Random Forest	0.9867
Logistic Regression	0.96

➡️ Modelo ganador: Random Forest

🎯 Resultados Principales
⭐ Factores más importantes para predecir el sueño:

Stress Level

Physical Activity Level

Sleep Duration

Daily Steps

Heart Rate

Age

⭐ Precisión alcanzada:

✔️ 98.6% (Random Forest)

📈 Interpretación de Resultados

El estrés es el factor más determinante.

La actividad física mejora la calidad del sueño.

Las personas con más pasos diarios y ritmo cardíaco más estable tienden a dormir mejor.

El modelo distingue bien entre las categorías 6, 7, 8 y 9.

📦 Modelo Guardado

El modelo final para predicción está disponible en:

➡️ quality_sleep_model.pkl

Ejemplo para usarlo:

import joblib
import pandas as pd

model = joblib.load("quality_sleep_model.pkl")

new_data = pd.DataFrame({
    "Sleep Duration": [7],
    "Physical Activity Level": [60],
    "Stress Level": [3],
    "Heart Rate": [70],
    "Daily Steps": [8000],
    "Age": [28]
})

print("Predicción:", model.predict(new_data))

📝 Conclusión

Este proyecto demuestra cómo características simples de estilo de vida pueden predecir con alta precisión la calidad del sueño.
El modelo puede ampliarse para aplicaciones reales como apps de salud, dashboards o recomendaciones personalizadas.

📬 Contacto

Fraimel – Analista y Científico de Datos
📧 Disponible para proyectos, colaboraciones y oportunidades.(Gratis)
