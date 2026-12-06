# 02 · Preprocesamiento y morfología

[⬅ Volver al índice](../README.md)

![Infografía del módulo](../infografias/02_preprocesamiento_morfologia.png)

## Cuadernos

| Cuaderno | Contenido | Abrir en Colab |
|---|---|---|
| [`02_01_segmentacion_oraciones_nltk_vs_spacy.ipynb`](02_01_segmentacion_oraciones_nltk_vs_spacy.ipynb) | Segmentación de oraciones con Punkt (NLTK) y spaCy, comparación de tiempos (Parcial 1.1). | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nacho-r124/Proyecto-Final-PLN/blob/main/02_Preprocesamiento_y_Morfologia/02_01_segmentacion_oraciones_nltk_vs_spacy.ipynb) |
| [`02_02_stemming_lematizacion_pos.ipynb`](02_02_stemming_lematizacion_pos.ipynb) | Stemming Snowball vs. lematización spaCy, clases de equivalencia y POS (ejemplo propio). | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nacho-r124/Proyecto-Final-PLN/blob/main/02_Preprocesamiento_y_Morfologia/02_02_stemming_lematizacion_pos.ipynb) |

## Desarrollo teórico

### 1. Tokenización como función
Sea $\Sigma^*$ el conjunto de cadenas y $V$ un vocabulario. Un tokenizador es una función $\tau:\Sigma^*\to V^*$ que asigna a cada texto una sucesión finita de tokens. Distintos tokenizadores (por espacios, Treebank, Punkt, spaCy, BPE) inducen vocabularios distintos y, por lo tanto, espacios vectoriales distintos en los módulos siguientes.

La **segmentación de oraciones** es un problema de clasificación binaria sobre cada signo de puntuación: ¿es frontera de oración o no? Punkt (Kiss y Strunk, 2006) aprende sin supervisión qué tokens son abreviaturas usando estadísticas de colocación.

### 2. Stopwords y teoría de conjuntos
Si $d$ es el conjunto de tokens de un documento y $S$ una lista de palabras vacías, el filtrado es la diferencia $d\setminus S$. Por la ley de Zipf, la frecuencia de la palabra de rango $r$ es aproximadamente $f(r)\propto r^{-s}$ con $s\approx 1$, así que unas pocas palabras (artículos, preposiciones) acumulan gran parte de los tokens sin aportar contenido.

**Cuidado:** en análisis de sentimiento quitar "no" invierte el significado.

### 3. Normalización como relación de equivalencia
Toda función de normalización $f:V\to V'$ (minúsculas, stem, lema) induce la relación
$$w_1\sim w_2 \iff f(w_1)=f(w_2),$$
que es reflexiva, simétrica y transitiva. Sus clases de equivalencia $[w]=\{v\in V: f(v)=f(w)\}$ forman una partición de $V$ y el vocabulario efectivo es el conjunto cociente $V/\!\sim$, con $|V/\!\sim|\le|V|$.
- **Stemming** (Porter, Snowball): $f$ quita sufijos con reglas. Rápido, pero puede unir palabras distintas (sobre-reducción: "el"/"él") o separar formas de la misma palabra (sub-reducción: "tengo"/"tener").
- **Lematización**: $f(w)$ es la forma de diccionario según el contexto y la categoría gramatical.

### 4. Etiquetado gramatical (POS)
Dado $w_{1:n}$ se busca $\hat t_{1:n}=\arg\max_{t_{1:n}} P(t_{1:n}\mid w_{1:n})$. En un HMM, $P(t,w)=\prod_i P(t_i\mid t_{i-1})P(w_i\mid t_i)$ y la maximización se resuelve con el algoritmo de Viterbi en $O(n|T|^2)$. spaCy usa una red neuronal, pero el problema es el mismo.

### Resultado propio
En el texto de clase, la lematización redujo el vocabulario de 65 a 58 clases y el stemmer solo a 63: en textos cortos con verbos irregulares el lema agrupa mejor.

## Recursos y referencias

- Kiss, T. y Strunk, J. (2006). Unsupervised Multilingual Sentence Boundary Detection. *Computational Linguistics*, 32(4).
- Porter, M. (1980). An algorithm for suffix stripping. *Program*, 14(3). [Snowball en español](https://snowballstem.org/algorithms/spanish/stemmer.html)
- [NLTK Book, cap. 3](https://www.nltk.org/book/ch03.html)
- [spaCy: Linguistic Features](https://spacy.io/usage/linguistic-features)
- Bird, Klein y Loper, *Natural Language Processing with Python*, O’Reilly.
