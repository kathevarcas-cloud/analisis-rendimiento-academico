# Análisis del rendimiento académico de los estudiantes mediante técnicas de ciencia de datos

## Descripción del proyecto

Este proyecto tiene como finalidad analizar los factores académicos, familiares y sociales asociados al rendimiento académico de los estudiantes mediante técnicas de ciencia de datos y aprendizaje automático.

Se utiliza el conjunto de datos público **Student Performance**, obtenido del repositorio UCI Machine Learning Repository, que contiene información de 649 estudiantes de educación secundaria de Portugal durante el ciclo lectivo 2005–2006.

El análisis se desarrolla utilizando Python y Jupyter Notebook, con el propósito de identificar patrones, estudiar relaciones entre variables y evaluar la capacidad predictiva de diferentes modelos de regresión.

## Objetivo general

Analizar los factores académicos, familiares y sociales asociados al rendimiento académico de los estudiantes mediante técnicas de ciencia de datos y herramientas de programación en Python, con el propósito de identificar patrones, relaciones y variables que permitan comprender y estimar su desempeño académico.

## Fuente de datos

- **Nombre:** Student Performance.
- **Repositorio:** UCI Machine Learning Repository.
- **Cantidad de registros:** 649.
- **Cantidad de variables originales:** 33.
- **Variable objetivo:** G3 (calificación final).

Fuente: https://archive.ics.uci.edu/dataset/320/student+performance

## Herramientas y tecnologías

- Python.
- Jupyter Notebook.
- Pandas y NumPy.
- Matplotlib y Seaborn.
- Scikit-learn.
- SciPy.
- ucimlrepo.

## Procesamiento y análisis

El proyecto contempla las siguientes etapas:

1. Recolección y exploración del conjunto de datos.
2. Limpieza y revisión de valores nulos y registros duplicados.
3. Detección y análisis de valores atípicos mediante el rango intercuartílico (IQR).
4. Codificación de variables categóricas mediante One-Hot Encoding.
5. Estandarización de variables numéricas.
6. Análisis estadístico descriptivo y visualización de datos.
7. Análisis de correlaciones y comprobación de hipótesis mediante Spearman.
8. Entrenamiento y evaluación de modelos de regresión.
9. Optimización del modelo Random Forest mediante búsqueda en cuadrícula y validación cruzada.
10. Comparación de resultados y elaboración de visualizaciones.

## Resultados principales

El modelo Random Forest optimizado obtuvo los siguientes resultados en el conjunto de prueba:

- MAE: 0,726.
- RMSE: 1,209.
- R²: 0,8501.

La prueba de Spearman identificó una relación positiva y estadísticamente significativa entre el tiempo dedicado al estudio y la calificación final (ρ = 0,2747; p < 0,001).

## Estructura del repositorio

- `Proyecto_Rendimiento_Academico.ipynb`: cuaderno Jupyter con el desarrollo del proyecto, procesamiento, análisis, modelado y resultados.

## Instrucciones para ejecutar el proyecto

1. Descargar el archivo Jupyter Notebook del repositorio.
2. Instalar Python y Jupyter Notebook.
3. Instalar las bibliotecas necesarias mediante el siguiente comando:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy ucimlrepo
```

4. Abrir el archivo `.ipynb` desde Jupyter Notebook.
5. Ejecutar las celdas en orden.

El conjunto de datos se obtiene desde UCI mediante la biblioteca `ucimlrepo`.

## Autora

Proyecto académico individual desarrollado como parte del curso TDA4004, utilizando herramientas de programación y técnicas de ciencia de datos.
