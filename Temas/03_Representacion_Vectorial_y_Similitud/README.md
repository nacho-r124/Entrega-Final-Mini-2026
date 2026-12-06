# 03 · Representación vectorial y similitud

![Infografía del módulo](../../Infografias/03_representacion_vectorial_similitud.png)


## Desarrollo teórico

### 1. Espacio vectorial de documentos
Con vocabulario $V=\{t_1,\dots,t_m\}$, cada documento se representa como $\mathbf d\in\mathbb R^m$. La **matriz término-documento** $A\in\mathbb R^{m\times n}$ tiene $A_{ij}=w(t_i,d_j)$. Es extremadamente dispersa: en el corpus de spam (módulo 5) cada SMS usa unas pocas decenas de los 9 232 términos.

**N-gramas.** Un $n$-grama es una subsucesión contigua $w_{i:i+n-1}$. Con bigramas el modelo distingue "no bueno" de "bueno", a costa de que el vocabulario crezca rápidamente.

### 2. Ponderaciones
- Frecuencia bruta: $tf(t,d)=n_{t,d}$; normalizada: $n_{t,d}/|d|$.
- Frecuencia inversa de documento: $idf(t)=\log\frac{N}{df(t)}$ (scikit-learn usa la versión suavizada $\ln\frac{1+N}{1+df}+1$).
- $tfidf(t,d)=tf(t,d)\cdot idf(t)$. **Interpretación probabilística:** $idf$ es la autoinformación $-\log P(t\in d)$ de que un documento al azar contenga $t$; los términos raros son más informativos.

### 3. Métricas
| Métrica | Fórmula | Rango | Comentario |
|---|---|---|---|
| Producto punto | $\mathbf u\cdot\mathbf v=\sum u_iv_i$ | $[0,\infty)$ | Favorece documentos largos |
| Coseno | $\frac{\mathbf u\cdot\mathbf v}{\lVert\mathbf u\rVert\lVert\mathbf v\rVert}$ | $[0,1]$ con pesos $\ge0$ | Solo depende del ángulo |
| Euclidiana | $\lVert\mathbf u-\mathbf v\rVert_2$ | $[0,\infty)$ | Para vectores unitarios: $\lVert\mathbf u-\mathbf v\rVert^2=2-2\cos\theta$ |
| Jaccard | $\frac{\lvert A\cap B\rvert}{\lvert A\cup B\rvert}$ | $[0,1]$ | Sobre conjuntos; $1-J$ es métrica |
| Levenshtein | mín. de inserciones, borrados y sustituciones | $\mathbb N$ | Programación dinámica $O(\lvert s\rvert\lvert t\rvert)$ |

La identidad $\lVert\mathbf u-\mathbf v\rVert^2=\lVert\mathbf u\rVert^2+\lVert\mathbf v\rVert^2-2\,\mathbf u\cdot\mathbf v$ muestra que, tras normalizar, ordenar por distancia euclidiana o por coseno es equivalente (comprobado numéricamente en `03_03`).

La recurrencia de Levenshtein es
$$D_{i,j}=\min\{D_{i-1,j}+1,\ D_{i,j-1}+1,\ D_{i-1,j-1}+[s_i\ne t_j]\}.$$

### 4. Embeddings densos
Word2vec/GloVe aprenden $\mathbf w\in\mathbb R^{100}$ tal que el producto punto aproxima el logaritmo de la coocurrencia: GloVe minimiza $\sum_{ij} f(X_{ij})(\mathbf w_i^\top\tilde{\mathbf w}_j+b_i+\tilde b_j-\log X_{ij})^2$. Las relaciones semánticas aparecen como traslaciones: $\mathbf w_{king}-\mathbf w_{man}+\mathbf w_{woman}\approx\mathbf w_{queen}$.

**Limitaciones:** BoW ignora el orden y los sinónimos; los embeddings estáticos dan un solo vector por palabra (no distinguen "banco" de sentarse y "banco" de dinero) y heredan sesgos del corpus.

## Recursos y referencias

- Salton, G. y Buckley, C. (1988). Term-weighting approaches in automatic text retrieval. *Information Processing & Management*, 24(5).
- Pennington, Socher y Manning (2014). [GloVe: Global Vectors for Word Representation](https://nlp.stanford.edu/projects/glove/).
- Mikolov et al. (2013). Efficient Estimation of Word Representations in Vector Space. arXiv:1301.3781.
- [scikit-learn: Text feature extraction](https://scikit-learn.org/stable/modules/feature_extraction.html#text-feature-extraction)
- Lane, Howard y Hapke, *Natural Language Processing in Action*, Manning, caps. 2–3 y 6.
