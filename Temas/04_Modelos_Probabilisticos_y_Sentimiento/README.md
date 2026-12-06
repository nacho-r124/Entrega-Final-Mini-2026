# 04 · Modelos probabilísticos y sentimiento

[⬅ Volver al índice](../README.md)

![Infografía del módulo](../../Infografias/04_modelos_probabilisticos_sentimiento.png)

## Desarrollo teórico

### 1. Clasificador bayesiano
Para un documento $d$ y clases $c\in C$, el **teorema de Bayes** da
$$P(c\mid d)=\frac{P(d\mid c)\,P(c)}{P(d)},\qquad \hat c=\arg\max_{c} P(c)\,P(d\mid c),$$
pues $P(d)$ no depende de $c$. Este es el clasificador que minimiza la probabilidad de error (regla MAP).

### 2. Independencia condicional
El supuesto "ingenuo" es que, dada la clase, las palabras son independientes:
$$P(w_1,\dots,w_n\mid c)=\prod_{i=1}^n P(w_i\mid c).$$
En el modelo multinomial, con $n_{w,c}$ apariciones de $w$ en la clase $c$, el estimador de máxima verosimilitud es $\hat P(w\mid c)=n_{w,c}/n_c$. Se trabaja con logaritmos: $\hat c=\arg\max_c\big[\log P(c)+\sum_w n_{w,d}\log P(w\mid c)\big]$, que es una **función lineal** de la bolsa de palabras. Naive Bayes es, por tanto, un clasificador lineal.

### 3. Suavizado de Laplace (aditivo)
Si una palabra nunca aparece en $c$, $\hat P(w\mid c)=0$ y todo el producto se anula. Se corrige con
$$P(w\mid c)=\frac{n_{w,c}+\alpha}{n_c+\alpha|V|},$$
que es la media a posteriori con una distribución a priori Dirichlet$(\alpha+1,\dots)$ sobre las probabilidades de palabras.

**Experimento propio (`04_01`):** con 25 % de prueba en `movie_reviews`, la precisión pasa de 99.5 % en entrenamiento a 78 % en prueba con $\alpha=0.01$, y llega a 81.8 % con $\alpha=1$. La precisión de 96.5 % reportada en clase estaba medida sobre los mismos datos de entrenamiento.

### 4. Sentimiento basado en léxico (VADER)
Cada palabra tiene una valencia $v\in[-4,4]$ asignada por anotadores; se ajusta con reglas (negación, intensificadores, mayúsculas, "!") y se normaliza: $\text{compound}=\frac{s}{\sqrt{s^2+15}}\in(-1,1)$. No requiere entrenamiento pero solo funciona en inglés y en el dominio del léxico.

### 5. Análisis Discriminante Lineal (Fisher)
Busca la dirección $\mathbf w$ que maximiza el cociente de Rayleigh $J(\mathbf w)=\frac{\mathbf w^\top S_B\mathbf w}{\mathbf w^\top S_W\mathbf w}$; la solución es $\mathbf w\propto S_W^{-1}(\boldsymbol\mu_1-\boldsymbol\mu_0)$. Con $K$ clases produce a lo más $K-1$ dimensiones.

### Limitaciones
Las palabras no son independientes ("Nueva York"), así que las probabilidades de NB están mal calibradas (muy cercanas a 0 o 1), aunque el $\arg\max$ suele ser correcto. Con pocos datos y muchas dimensiones (LDA con 6 SMS) hay sobreajuste.

## Recursos y referencias

- Manning, Raghavan y Schütze, *Introduction to Information Retrieval*, cap. 13. [En línea](https://nlp.stanford.edu/IR-book/)
- Hutto, C. y Gilbert, E. (2014). VADER: A Parsimonious Rule-based Model for Sentiment Analysis of Social Media Text. *ICWSM*.
- Pang, B. y Lee, L. (2004). Polarity dataset v2.0 (`movie_reviews` en NLTK).
- Recipe Reviews and User Feedback Dataset, [UCI ML Repository, id 911](https://archive.ics.uci.edu/dataset/911/recipe+reviews+and+user+feedback+dataset).
- [scikit-learn: Naive Bayes](https://scikit-learn.org/stable/modules/naive_bayes.html)
