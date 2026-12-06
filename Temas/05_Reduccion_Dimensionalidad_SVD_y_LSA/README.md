# 05 · Reducción de dimensionalidad: SVD y LSA


![Infografía del módulo](../../Infografias/05_reduccion_dimensionalidad_svd_lsa.png)

## Desarrollo teórico

### 1. Descomposición en valores singulares
Toda matriz $X\in\mathbb R^{n\times m}$ (documentos × términos) se factoriza como
$$X=U\Sigma V^\top=\sum_{i=1}^{r}\sigma_i\,\mathbf u_i\mathbf v_i^\top,$$
con $U^\top U=I$, $V^\top V=I$ y $\sigma_1\ge\dots\ge\sigma_r>0$, donde $r=\operatorname{rango}(X)$. Los $\mathbf v_i$ son vectores propios de $X^\top X$ (covarianza de términos) y $\sigma_i^2$ sus valores propios.

**Interpretación geométrica:** $X$ rota ($V^\top$), escala ($\Sigma$) y vuelve a rotar ($U$). La esfera unitaria se transforma en un elipsoide de semiejes $\sigma_i$.

### 2. Teorema de Eckart-Young-Mirsky
Sea $X_k=\sum_{i\le k}\sigma_i\mathbf u_i\mathbf v_i^\top$. Para toda $B$ de rango $\le k$,
$$\lVert X-X_k\rVert_F\le\lVert X-B\rVert_F,\qquad \lVert X-X_k\rVert_F^2=\sum_{i>k}\sigma_i^2,$$
donde $\lVert A\rVert_F=\sqrt{\sum_{ij}a_{ij}^2}=\sqrt{\operatorname{tr}(A^\top A)}$. El error relativo es $\varepsilon_k=\sqrt{\sum_{i>k}\sigma_i^2/\sum_i\sigma_i^2}$; en `05_04` se comprueba que el error de scikit-learn coincide con esta fórmula.

### 3. Análisis Semántico Latente (LSA)
Se aplica SVD truncada a la matriz TF-IDF: cada documento $\mathbf d$ se representa por $\hat{\mathbf d}=V_k^\top\mathbf d\in\mathbb R^k$ (vector de temas). Una consulta nueva $\mathbf q$ se proyecta igual y se compara con coseno.
- **Sinonimia:** "doctor" y "médico" nunca coinciden, pero si aparecen junto a las mismas palabras (documentos puente) terminan en la misma dirección.
- El primer tema de una matriz no negativa tiene todas sus entradas del mismo signo (Perron-Frobenius aplicado a $X^\top X$): mide el "tamaño" o tema global; los siguientes contrastan grupos de palabras.

### 4. PCA
PCA es la SVD de los datos **centrados** $\tilde X=X-\mathbf 1\boldsymbol\mu^\top$: las componentes maximizan $\mathbf v^\top C\mathbf v$ sujeto a $\lVert\mathbf v\rVert=1$, con $C=\frac1{n-1}\tilde X^\top\tilde X$. Por eso, en `05_05`, la SVD truncada sobre TF-IDF centrado da los mismos temas que PCA salvo el signo.

### Ventajas y limitaciones
LSA es determinista, rápido y explicable (cada tema es una combinación de palabras), pero supone relaciones lineales, los temas pueden tener pesos negativos difíciles de interpretar y elegir $k$ es empírico. Alternativas: NMF (factores no negativos) y LDA de Blei (modelo probabilístico de temas).

**Experimento propio:** con solo 16 temas de 9 232 dimensiones, LDA (Fisher) clasifica spam con 95.9 % de precisión en validación cruzada, frente a 98.4 % de Naive Bayes con todo el vocabulario.

## Recursos y referencias

- Deerwester, S. et al. (1990). Indexing by Latent Semantic Analysis. *JASIS*, 41(6).
- Eckart, C. y Young, G. (1936). The approximation of one matrix by another of lower rank. *Psychometrika*, 1(3).
- Strang, G., *Introduction to Linear Algebra*, 5.ª ed., cap. 7 (SVD).
- Almeida, T. y Hidalgo, J. (2011). SMS Spam Collection, [UCI](https://archive.ics.uci.edu/dataset/228/sms+spam+collection).
- [scikit-learn: TruncatedSVD y LSA](https://scikit-learn.org/stable/modules/decomposition.html#truncated-singular-value-decomposition-and-latent-semantic-analysis)
