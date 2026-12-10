
# Actividad 8 - Estadistica Aplicada

## Analisis comparativo de metodos de clustering para la segmentacion de clientes mayoristas

### Informacion academica

- Programa: Maestria en Inteligencia Artificial
- Universidad: Universidad Politecnica Metropolitana de Hidalgo
- Asignatura: Estadistica Aplicada
- Periodo: Septiembre-Diciembre 2026
- Actividad: 8

## 1. Descripcion del proyecto

Este proyecto presenta un analisis comparativo de cuatro
algoritmos de aprendizaje no supervisado aplicados al
dataset Wholesale Customers.

El objetivo consiste en identificar segmentos de clientes
de una empresa distribuidora mayorista a partir de sus
patrones de gasto anual en diferentes categorias de
productos.

## 2. Dataset

Nombre: Wholesale Customers Dataset

Fuente:
https://www.kaggle.com/binovi/wholesale-customers-data-set

Fuente original:
https://archive.ics.uci.edu/dataset/292/wholesale+customers

Caracteristicas:

- 440 observaciones.
- 8 variables.
- 6 variables cuantitativas de gasto.
- 2 variables categoricas.
- 0 valores faltantes.
- 0 registros duplicados.

Las variables utilizadas para el agrupamiento son:

- Fresh
- Milk
- Grocery
- Frozen
- Detergents_Paper
- Delicassen

Las variables Channel y Region se reservan para la
interpretacion posterior de los resultados.

## 3. Metodologia

El desarrollo experimental comprende:

1. Exploracion inicial del dataset.
2. Analisis estadistico descriptivo.
3. Deteccion de valores atipicos mediante IQR.
4. Correlacion de Pearson y Spearman.
5. Transformacion logaritmica mediante log1p.
6. Estandarizacion mediante StandardScaler.
7. Aplicacion de cuatro algoritmos de clustering.
8. Evaluacion y comparacion de resultados.
9. Seleccion de un modelo para segmentacion comercial.

## 4. Algoritmos implementados

- K-Means.
- Clustering jerarquico aglomerativo.
- DBSCAN.
- Gaussian Mixture Model (GMM).

## 5. Metricas de evaluacion

- Coeficiente de silueta.
- Indice Davies-Bouldin.
- Indice Calinski-Harabasz.
- Indice Rand ajustado.
- Cobertura del agrupamiento.
- Distribucion de observaciones por cluster.
- AIC y BIC para GMM.

## 6. Estructura del proyecto

```text
Actividad_08_Estadistica_Aplicada/
    data/
        wholesale_customers.csv
    src/
        01_exploracion_dataset.py
        02_analisis_exploratorio.py
        03_preprocesamiento.py
        04_kmeans.py
        05_clustering_jerarquico.py
        06_dbscan.py
        07_gaussian_mixture.py
        08_comparacion_modelos.py
    salidas/
    graficas/
    capturas/
    informe/
    requirements.txt
    environment.yml
    README.md
    .gitignore
```

## 7. Requisitos

- Python 3.11.17
- NumPy
- Pandas
- SciPy
- Scikit-learn
- Matplotlib
- Seaborn
- Joblib

Las versiones utilizadas se encuentran documentadas
en requirements.txt y environment.yml.

## 8. Configuracion del ambiente

Crear el ambiente Conda:

```bash
conda env create -f environment.yml
```

Activar el ambiente:

```bash
conda activate estadistica-ia
```

Verificar las dependencias:

```bash
python -m pip check
```

Como alternativa, puede utilizarse un ambiente Python
compatible e instalar las dependencias mediante:

```bash
python -m pip install -r requirements.txt
```

## 9. Ejecucion del proyecto

Ejecutar los scripts en el siguiente orden desde la
carpeta principal del proyecto:

```bash
python src/01_exploracion_dataset.py
python src/02_analisis_exploratorio.py
python src/03_preprocesamiento.py
python src/04_kmeans.py
python src/05_clustering_jerarquico.py
python src/06_dbscan.py
python src/07_gaussian_mixture.py
python src/08_comparacion_modelos.py
```

Los resultados numericos se almacenan en salidas y
las visualizaciones en graficas.

## 10. Resultados experimentales

| Metodo | Clusters | Silueta | Davies-Bouldin | Calinski-Harabasz | Cobertura |
|---|---:|---:|---:|---:|---:|
| K-Means | 2 | 0.290328 | 1.351502 | 189.049797 | 100% |
| Jerarquico | 2 | 0.322005 | 1.554272 | 61.991734 | 100% |
| DBSCAN | 2 | 0.196734 | 0.947917 | 7.395016 | 86.59% |
| GMM | 3 | 0.239338 | 2.496650 | 92.533001 | 100% |

Las metricas internas de DBSCAN excluyen las
observaciones identificadas como ruido.

## 11. Modelo recomendado

K-Means fue seleccionado como el modelo mas conveniente
para el objetivo de segmentacion comercial establecido.

Resultados:

- Numero de clusters: 2.
- Clientes agrupados: 440.
- Cluster 0: 252 clientes.
- Cluster 1: 188 clientes.
- Cobertura: 100%.
- Silueta: 0.290328.
- ARI respecto al canal comercial: 0.513543.

La seleccion se realizo considerando el cumplimiento
de los criterios comerciales y la concordancia con el
canal comercial.

La evaluacion tiene un alcance exploratorio y no
constituye una validacion predictiva independiente.

## 12. Conclusiones

Los algoritmos de clustering permitieron identificar
diferentes patrones de comportamiento comercial.

K-Means presento una segmentacion equilibrada y una
mayor concordancia con el canal comercial. GMM permitio
obtener una segmentacion mas detallada y probabilidades
de pertenencia. El metodo jerarquico proporciono una
representacion de las relaciones entre grupos y DBSCAN
permitio identificar clientes con patrones atipicos.

## 13. Finalidad academica

Proyecto desarrollado con fines educativos para la
asignatura de Estadistica Aplicada de la Maestria
en Inteligencia Artificial.
