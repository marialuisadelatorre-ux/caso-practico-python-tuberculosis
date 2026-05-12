# Caso Práctico Python: Análisis de Tuberculosis

## Descripción del proyecto

Este repositorio contiene el desarrollo de un caso práctico realizado en **Python mediante Google Colab**, enfocado en la limpieza, transformación y análisis exploratorio de datos relacionados con casos de tuberculosis.

El proyecto simula el trabajo de un analista de información para la **Organización Mundial de la Salud (OMS)**, con el propósito de preparar datos recientes de tuberculosis y presentar información relevante para apoyar la toma de decisiones. El análisis considera tendencias por año, país, género, grupo de edad, método de diagnóstico e incidencia por población.

## Objetivo

Preparar, ordenar y analizar datos de tuberculosis para identificar patrones relevantes sobre la situación de la enfermedad, sus tendencias y posibles áreas de atención prioritaria.

Los objetivos específicos del proyecto son:

- Limpiar y transformar los datos originales.
- Convertir la base de datos a una estructura ordenada.
- Combinar información de casos de tuberculosis con datos de población.
- Calcular la tasa de incidencia por cada 100,000 habitantes.
- Realizar análisis exploratorio por género, método de diagnóstico, grupo de edad, país y año.
- Generar visualizaciones que faciliten la interpretación de los resultados.
- Proponer recomendaciones generales con base en los hallazgos.

## Contexto del caso

El caso práctico plantea la revisión de datos recientes de tuberculosis para apoyar una reunión directiva de la OMS.  
El análisis busca comprender la situación actual de la tuberculosis, revisar tendencias por región e identificar países con mejores resultados o con necesidad de mayor apoyo.

También se consideran metas internacionales relacionadas con la reducción de la incidencia y mortalidad por tuberculosis.

## Herramientas utilizadas

- Google Colab
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Plotly Express

## Fuentes de datos

El análisis utiliza dos conjuntos de datos principales:

| Archivo | Descripción |
|---|---|
| `who.csv` | Base con registros de casos de tuberculosis por país, año, género, grupo de edad y método de diagnóstico. |
| `population.csv` | Base con información de población por país y año. |

La documentación de referencia de los datos se encuentra en:

- https://tidyr.tidyverse.org/reference/who.html
- https://cran.r-project.org/web/packages/tidyr/vignettes/tidy-data.html

## Estructura sugerida del repositorio

```text
caso-practico-python-tuberculosis/
│
├── Caso_practico_Python.ipynb
├── README.md
├── data/
│   ├── who.csv
│   └── population.csv
├── output/
│   ├── tuberculosis.csv
│   └── grafica_incidencia.png
└── docs/
    └── Instrucciones_Caso_Practico_Python.pdf
```

> Nota: la estructura puede ajustarse dependiendo de cómo se organicen los archivos dentro del repositorio.

## Proceso realizado

### 1. Carga de datos

Se cargaron las bases `who.csv` y `population.csv` desde Google Drive utilizando Google Colab.

```python
from google.colab import drive
drive.mount('/content/drive')
```

Posteriormente, se importaron las librerías necesarias para la manipulación y análisis de datos:

```python
import pandas as pd
import numpy as np
```

### 2. Revisión de valores faltantes

Se exploraron los valores nulos en ambas bases de datos.  
En el caso de la base `who`, se identificó que el código `iso2` de Namibia aparecía como valor faltante, ya que su código corresponde a `"NA"` y Pandas lo interpretó como nulo.

```python
who.loc[who.country == "Namibia", "iso2"] = "NA"
```

Los valores faltantes restantes fueron reemplazados por cero, considerando que muchas columnas representan conteos de casos.

```python
who.fillna(0, inplace=True)
```

### 3. Transformación a datos ordenados

La base `who` se encontraba en formato ancho, con múltiples columnas para diferentes combinaciones de género, edad y método de diagnóstico.  
Para transformarla a formato ordenado, se utilizó la función `melt()` de Pandas.

```python
who2 = who.melt(id_vars=["country", "iso2", "iso3", "year"])
```

Con esta transformación se creó una estructura más adecuada para el análisis, donde cada fila representa una observación.

### 4. Creación de nuevas variables

A partir de la columna `variable`, se crearon nuevas columnas para facilitar el análisis:

- `genero`
- `metodo`
- `grupoedad`

Estas variables permiten analizar los casos de tuberculosis por características demográficas y clínicas.

### 5. Integración con datos de población

Después de limpiar y transformar la base de casos, se combinó con la tabla de población usando las columnas `country` y `year`.

```python
df = pd.merge(who2, pop, on=["country", "year"], how="inner")
```

El resultado fue una base integrada que permite analizar tanto el número de casos como su relación con la población.

### 6. Cálculo de tasa de incidencia

Se calculó la tasa de incidencia por cada 100,000 habitantes mediante la siguiente fórmula:

```text
Tasa de incidencia = 100,000 × casos / población
```

En Python:

```python
country_year["tasa_incidencia"] = 100_000 * country_year["cases"] / country_year["population"]
```

## Análisis exploratorio

El análisis exploratorio permitió obtener información sobre:

- Total de países analizados.
- Años disponibles en la base de datos.
- Distribución de casos por género.
- Distribución de casos por método de diagnóstico.
- Distribución de casos por grupo de edad.
- Evolución de la tasa de incidencia por año.

Entre los resultados obtenidos en el notebook se identificó:

- **217 países** incluidos en el análisis.
- Periodo analizado: **1995 a 2013**.
- Mayor concentración de casos en población masculina.
- El método con mayor proporción de casos fue `positive pulmonary smear`.
- El grupo de edad con mayor concentración de casos fue el de adultos jóvenes y adultos en edad productiva.

## Visualizaciones

El proyecto incluye visualizaciones para apoyar la interpretación de los datos:

- Gráfico de barras de tasa de incidencia por año.
- Visualización interactiva con Plotly para analizar la evolución de la incidencia.
- Resúmenes tabulares por género, método y grupo de edad.

Ejemplo de visualización generada:

```python
import matplotlib.pyplot as plt
import seaborn as sns

plt.figure(figsize=(10, 6))
sns.barplot(x="year", y="tasa_incidencia", data=by_year)
plt.title("Tasa de incidencia por año")
plt.xlabel("Año")
plt.ylabel("Tasa de incidencia")
plt.savefig("/content/drive/MyDrive/data/grafica_incidencia.png")
```

## Principales hallazgos

A partir del análisis realizado se pueden destacar los siguientes puntos:

1. La tuberculosis presenta una distribución desigual entre países y años.
2. La incidencia debe analizarse considerando la población, no únicamente el número absoluto de casos.
3. La población masculina concentró una proporción mayor de casos registrados.
4. Los grupos de edad de adultos jóvenes y adultos presentaron una participación importante en el total de casos.
5. El análisis por método de diagnóstico permite identificar cómo se clasifican los casos y qué tipos de tuberculosis se reportan con mayor frecuencia.

## Recomendaciones generales

Con base en el análisis, se sugieren las siguientes recomendaciones:

- Fortalecer el monitoreo de países con mayor tasa de incidencia.
- Analizar los países con reducción sostenida de casos para identificar posibles buenas prácticas.
- Priorizar acciones de prevención y diagnóstico en grupos de edad con mayor concentración de casos.
- Reforzar estrategias de detección temprana en regiones con alta carga de tuberculosis.
- Complementar el análisis con datos de mortalidad para evaluar el avance frente a metas internacionales.
- Mantener actualizados los datos y repetir el análisis con años más recientes para obtener conclusiones más precisas.

## Cómo ejecutar el notebook

Para ejecutar el proyecto:

1. Abrir el archivo `Caso_practico_Python.ipynb` en Google Colab.
2. Subir los archivos `who.csv` y `population.csv` o ajustar las rutas de Google Drive.
3. Ejecutar las celdas en orden.
4. Revisar las tablas y visualizaciones generadas.
5. Exportar los resultados si es necesario.

En caso de ejecutar el proyecto de forma local, se recomienda instalar las librerías necesarias:

```bash
pip install pandas numpy matplotlib seaborn plotly
```

## Archivos generados

Durante el desarrollo del análisis se generaron archivos de salida como:

| Archivo | Descripción |
|---|---|
| `tuberculosis.csv` | Base limpia e integrada con casos y población. |
| `grafica_incidencia.png` | Visualización de la tasa de incidencia por año. |

## Estado del proyecto

Proyecto finalizado como caso práctico de análisis de datos en Python.  
Puede mejorarse incorporando datos más recientes, análisis por región geográfica y visualizaciones ejecutivas adicionales.

## Autor

Elaborado por: **[Tu nombre]**

## Fecha

**[Coloca aquí la fecha de elaboración]**
