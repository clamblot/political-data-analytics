# Análisis Electoral y de Opinión Pública

Este repositorio reúne dos análisis de datos complementarios: un estudio de predicción electoral a nivel de condado en Estados Unidos y un análisis de encuestas de opinión pública mediante consultas SQL.

## Contenido del proyecto

1. **Predicción electoral:** exploración de datos censales y resultados electorales por condado, preparación de variables y comparación de modelos de clasificación para anticipar el partido ganador.
2. **Análisis de opinión pública:** consultas SQL sobre una base relacional sintética de encuestas para calcular aprobación por región, intención de voto ponderada, variaciones y rankings entre distintas olas.

## Estructura del repositorio

```text
political-data-analytics/
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── raw/
│       └── README.md
├── notebooks/
│   ├── 01_electoral_prediction.ipynb
│   └── 02_public_opinion_sql.ipynb
└── sql/
    └── encuestas.sql
```

Los archivos CSV del dataset electoral no se incluyen en el repositorio. La base de encuestas utilizada en el segundo notebook sí está incluida en `sql/encuestas.sql` y contiene datos 100 % sintéticos.

## 1. Predicción electoral

**Fuente de datos:** *US Census and Election Results (2000–2020)*, disponible en Kaggle. El dataset contiene variables sociodemográficas y resultados electorales por condado y año.

### Metodología

- Exploración de la estructura, los años disponibles, los valores faltantes y la consistencia de la variable objetivo `winner`.
- Alineación temporal: para cada elección se utilizan las variables censales del año anterior.
- Exclusión documentada de un registro FIPS inconsistente y de observaciones sin datos censales del año previo.
- Entrenamiento de modelos sociodemográficos de regresión logística y Random Forest.
- Validación temporal: entrenamiento con 2008 y validación en 2012; luego entrenamiento con 2008 y 2012 y validación en 2016.
- Evaluación de una extensión que incorpora `prev_margin`, el margen de la elección anterior. Esta variable representa información electoral histórica y no una característica sociodemográfica.
- Evaluación final en 2020, reservado como conjunto de prueba.

### Resultados principales en 2020

| Modelo | Accuracy | Accuracy balanceada | F1 republicano | ROC-AUC |
|---|---:|---:|---:|---:|
| Baseline: clase mayoritaria | 0,514 | 0,500 | 0,000 | 0,500 |
| Baseline: ganador anterior | 0,933 | **0,934** | 0,935 | — |
| Regresión logística (sociodemográficas) | 0,849 | 0,850 | 0,849 | 0,931 |
| Random Forest (sociodemográficas) | 0,881 | 0,881 | 0,878 | 0,947 |
| Regresión logística (+ margen previo) | 0,884 | 0,886 | 0,890 | **0,979** |

El baseline que repite el ganador anterior obtiene la mayor accuracy balanceada en el conjunto de prueba. La extensión con margen previo alcanza un ROC-AUC de 0,979, aunque sus probabilidades no están bien calibradas y no supera al baseline en accuracy balanceada.

Random Forest identifica correctamente 18 de los 29 condados que cambiaron de partido respecto de 2016. Este resultado aporta información complementaria sobre los cambios, aunque el baseline histórico mantiene el mejor desempeño global.

## 2. Análisis de opinión pública con SQL

**Fuente de datos:** `sql/encuestas.sql`, una base de práctica 100 % sintética con tres olas (julio, agosto y septiembre de 2026), seis tablas y respuestas de aprobación e intención de voto.

### Consultas desarrolladas

1. Cantidad de encuestados completos y edad promedio por ola.
2. Aprobación, desaprobación y respuestas Ns/Nc por región en la última ola, sin ponderar.
3. Intención de voto ponderada por ola, incluyendo Ns/Nc y En blanco, junto con la cantidad de respuestas sin ponderar.
4. Variación en puntos porcentuales y ranking por espacio político, mostrando tanto el porcentaje sobre el total de la ola como el porcentaje sobre votos válidos.

La última ola cambia de modalidad (de IVR a Online) y presenta una edad promedio sensiblemente menor. Por este motivo, las diferencias entre olas no deben interpretarse automáticamente como cambios reales de opinión.

## Requisitos

- Python 3.10 o superior.
- PostgreSQL 13 o superior para el notebook de análisis SQL.
- Las librerías de Python incluidas en `requirements.txt`.

## Cómo ejecutar

### Notebook 1 — Predicción electoral

1. Descargar el dataset *US Census and Election Results (2000–2020)* desde Kaggle.
2. Colocar los archivos `county_census_and_election_result.csv` y `meta_data.csv` en `data/raw/`.
3. Instalar las dependencias:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Abrir Jupyter desde la raíz del proyecto y ejecutar `notebooks/01_electoral_prediction.ipynb` de principio a fin.

### Notebook 2 — Análisis de opinión pública con SQL

1. Crear una base PostgreSQL dedicada al proyecto.
2. Definir la variable de entorno `DATABASE_URL` con la URL de conexión a PostgreSQL. El formato esperado es:

   ```text
   postgresql+psycopg://USUARIO:CONTRASEÑA@HOST:5432/BASE?sslmode=require
   ```

3. Abrir `notebooks/02_public_opinion_sql.ipynb`.
4. Si la base está vacía, establecer `RECREAR_BASE = True` en la celda de carga y ejecutarla una sola vez. Luego, volver a establecer el valor en `False`.
5. Ejecutar las consultas en orden.

**Advertencia:** `sql/encuestas.sql` elimina y vuelve a crear las tablas del proyecto. La carga debe realizarse exclusivamente en una base dedicada y sin información que se necesite conservar.

## Herramientas

Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, PostgreSQL, SQLAlchemy y psycopg.
