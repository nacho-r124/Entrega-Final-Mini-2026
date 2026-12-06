# Procesamiento de Lenguaje Natural

Portada del proyecto académico de Procesamiento de Lenguaje Natural (PLN). Este repositorio integra fundamentos teóricos, experimentos prácticos en Jupyter Notebook y recursos reproducibles organizados en seis módulos progresivos.

## Tabla de contenidos

- [Objetivos del curso](#objetivos-del-curso)
- [Índice de módulos](#índice-de-módulos)
- [Guía de instalación](#guía-de-instalación)
- [Uso del proyecto](#uso-del-proyecto)
- [Estructura del repositorio](#estructura-del-repositorio)
- [Recursos](#recursos)

## Objetivos del curso

- Comprender los fundamentos matemáticos e históricos de la inteligencia artificial y el procesamiento de lenguaje natural.
- Aplicar técnicas de preprocesamiento, normalización, segmentación y etiquetado morfosintáctico.
- Representar textos mediante bolsa de palabras, TF-IDF, SVD, LSA y embeddings densos.
- Implementar modelos probabilísticos y discriminantes para clasificación y análisis de sentimiento.
- Comprender y aplicar redes neuronales, incluida una CNN 1D para clasificación de texto.
- Evaluar modelos con métricas adecuadas y distinguir experimentos sobre entrenamiento de evaluaciones independientes.

## Índice de módulos

| Módulo | Contenido principal | Material | Infografía |
|---|---|---|---|
| [01. Fundamentos de IA y PLN](Temas/01_Fundamentos_IA_y_PLN/README.md) | Autómatas, lenguajes formales, expresiones regulares y test de Turing | [Cuaderno](Temas/01_Fundamentos_IA_y_PLN/01_automatas_y_lenguajes_formales.ipynb) | [Ver](Infografias/01_fundamentos_ia_pln.png) |
| [02. Preprocesamiento y morfología](Temas/02_Preprocesamiento_y_Morfologia/README.md) | Segmentación, stemming, lematización y etiquetas POS | [Cuadernos](Temas/02_Preprocesamiento_y_Morfologia/) | [Ver](Infografias/02_preprocesamiento_morfologia.png) |
| [03. Representación vectorial y similitud](Temas/03_Representacion_Vectorial_y_Similitud/README.md) | BoW, TF-IDF, n-gramas, métricas y GloVe | [Cuadernos](Temas/03_Representacion_Vectorial_y_Similitud/) | [Ver](Infografias/03_representacion_vectorial_similitud.png) |
| [04. Modelos probabilísticos y sentimiento](Temas/04_Modelos_Probabilisticos_y_Sentimiento/README.md) | VADER, Naive Bayes, evaluación y análisis discriminante | [Cuadernos](Temas/04_Modelos_Probabilisticos_y_Sentimiento/) | [Ver](Infografias/04_modelos_probabilisticos_sentimiento.png) |
| [05. Reducción de dimensionalidad, SVD y LSA](Temas/05_Reduccion_Dimensionalidad_SVD_y_LSA/README.md) | PCA, SVD, LSA, reconstrucción y clasificación de SMS | [Cuadernos](Temas/05_Reduccion_Dimensionalidad_SVD_y_LSA/) | [Ver](Infografias/05_reduccion_dimensionalidad_svd_lsa.png) |
| [06. Redes neuronales para PLN](Temas/06_Redes_Neuronales_para_PLN/README.md) | Perceptrón, red feedforward y CNN 1D | [Cuadernos](Temas/06_Redes_Neuronales_para_PLN/) | [Ver](Infografias/06_redes_neuronales_pln.png) |

## Guía de instalación

Se recomienda utilizar Python 3.11, 3.12 o 3.13.

### 1. Crear y activar un entorno virtual

```bash
python3 -m venv .venv
source .venv/bin/activate
```

En Windows:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 2. Instalar las dependencias

```bash
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### 3. Descargar los recursos adicionales de NLTK y spaCy

```bash
python -m nltk.downloader punkt_tab stopwords movie_reviews
python -m spacy download es_core_news_sm
python -m spacy download es_core_news_md
```

### 4. Iniciar Jupyter

```bash
python -m jupyter notebook
```

También pueden abrirse los cuadernos directamente desde Visual Studio Code seleccionando el kernel del entorno `.venv`.

## Uso del proyecto

1. Abrir el README de cada módulo desde el índice.
2. Ejecutar las celdas de arriba hacia abajo, ya que algunas variables dependen de celdas anteriores.
3. Reiniciar el kernel al instalar nuevos paquetes y volver a ejecutar las celdas de carga.
4. Consultar la carpeta `recursos/` para los corpus locales y las fuentes generales.

## Estructura del repositorio

```text
.
├── Temas/       # Material teórico y cuadernos por módulo
├── Cuadernos/   # Cuadernos consolidados o parciales
├── Infografias/ # Recursos visuales de los seis módulos
├── recursos/    # Corpus, archivos de apoyo y bibliografía
└── requirements.txt
```

## Recursos

La bibliografía y las fuentes utilizadas por el proyecto se recopilan en [recursos/README.md](recursos/README.md).
