# 06 · Redes neuronales para PLN

![Infografía del módulo](../../infografias/06_redes_neuronales_pln.png)

## Desarrollo teórico

### 1. El perceptrón
$\hat y=\mathbb 1[\mathbf w\cdot\mathbf x+b\ge 0]$ define un hiperplano en $\mathbb R^n$. La regla de actualización $\mathbf w\leftarrow\mathbf w+\eta(y-\hat y)\mathbf x$ converge en un número finito de pasos si los datos son linealmente separables (**teorema de Novikoff**: a lo más $(R/\gamma)^2$ errores, con $R$ el radio de los datos y $\gamma$ el margen). XOR no es separable: no existe $(w_1,w_2,b)$ con $b<0$, $w_1+b\ge0$, $w_2+b\ge0$ y $w_1+w_2+b<0$.

### 2. Perceptrón multicapa (feedforward)
$\hat y=\sigma\big(W_2\,\phi(W_1\mathbf x+\mathbf b_1)+b_2\big)$ con $\phi=\tanh$ o ReLU y $\sigma(z)=1/(1+e^{-z})$. Por el **teorema de aproximación universal**, una capa oculta suficientemente ancha aproxima cualquier función continua en un compacto. Se entrena minimizando la entropía cruzada
$$\mathcal L=-\frac1n\sum_i\big[y_i\log\hat y_i+(1-y_i)\log(1-\hat y_i)\big]$$
por descenso de gradiente; *backpropagation* es la regla de la cadena aplicada capa por capa. Para la salida sigmoide, $\partial\mathcal L/\partial z=\hat y-y$.

### 3. Relaciones espaciales: convolución 1D
El texto se convierte en una matriz $X\in\mathbb R^{L\times d}$ (L tokens, embeddings de dimensión d). Un filtro $W\in\mathbb R^{k\times d}$ produce
$$h_t=\mathrm{ReLU}\Big(\sum_{j=0}^{k-1}\langle W_j,\mathbf x_{t+j}\rangle+b\Big),$$
es decir, un detector de $k$-gramas que comparte pesos en todas las posiciones (equivarianza a traslaciones). *Global max pooling* toma $\max_t h_t$: la presencia del patrón, sin importar dónde. Número de parámetros de la capa: $f(kd+1)$ para $f$ filtros.

### 4. Relaciones temporales: redes recurrentes
Una RNN mantiene un estado $\mathbf h_t=\tanh(W\mathbf x_t+U\mathbf h_{t-1}+\mathbf b)$ que resume todo el prefijo. El gradiente incluye productos $\prod_t U^\top\operatorname{diag}(\phi')$, que se desvanecen o explotan; LSTM y GRU agregan compuertas para conservar memoria a largo plazo.

### 5. Regularización
**Dropout** multiplica cada activación por una Bernoulli$(1-p)$ en entrenamiento y reescala por $1/(1-p)$; equivale a promediar un ensamble exponencial de subredes.

**Resultado propio:** la CNN llega a ~84 % de precisión de validación en IMDB desde la primera época y luego sobreajusta (98 % en entrenamiento, pérdida de validación creciente). Falla con "not bad at all": un filtro de 3 tokens ve "bad" pero no modela bien la negación, lo que motiva las RNN y los transformers.

## Recursos y referencias

- Rosenblatt, F. (1958). The Perceptron. *Psychological Review*, 65(6).
- Kim, Y. (2014). Convolutional Neural Networks for Sentence Classification. *EMNLP*.
- Goodfellow, Bengio y Courville, *Deep Learning*, MIT Press, caps. 6, 9 y 10. [En línea](https://www.deeplearningbook.org/)
- Maas, A. et al. (2011). Learning Word Vectors for Sentiment Analysis (conjunto IMDB). *ACL*.
- [Keras: guía del modelo Sequential](https://keras.io/guides/sequential_model/)
- Lane, Howard y Hapke, *Natural Language Processing in Action*, caps. 5 y 7.
