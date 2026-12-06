# 01 · Fundamentos de IA y PLN

[⬅ Volver al índice](../README.md)

![Infografía del módulo](../Infografias/01_fundamentos_ia_pln.png)

## Cuadernos

| Cuaderno | Contenido | Abrir en Colab |
|---|---|---|
| [`01_automatas_y_lenguajes_formales.ipynb`](01_automatas_y_lenguajes_formales.ipynb) | AFD que reconoce risas, equivalencia con expresiones regulares y chatbot de saludos por patrones (ejemplo propio). | [![Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/nacho-r124/Proyecto-Final-PLN/blob/main/01_Fundamentos_IA_y_PLN/01_automatas_y_lenguajes_formales.ipynb) |

## Desarrollo teórico

### 1. Lenguajes formales
Un **alfabeto** $\Sigma$ es un conjunto finito de símbolos; $\Sigma^*$ es el conjunto de todas las cadenas finitas sobre $\Sigma$ (monoide libre con la concatenación y la cadena vacía $\varepsilon$). Un **lenguaje** es cualquier subconjunto $L\subseteq\Sigma^*$.

La jerarquía de Chomsky ordena los lenguajes por el tipo de gramática que los genera: regulares ⊂ libres de contexto ⊂ sensibles al contexto ⊂ recursivamente enumerables. A cada nivel le corresponde una máquina: autómata finito, autómata de pila, autómata linealmente acotado y máquina de Turing.

### 2. Autómatas finitos y máquinas de estados
Un **autómata finito determinista** es una 5-tupla $M=(Q,\Sigma,\delta,q_0,F)$ con $\delta:Q\times\Sigma\to Q$. Se extiende a cadenas como $\delta^*(q,\varepsilon)=q$ y $\delta^*(q,wa)=\delta(\delta^*(q,w),a)$, y
$$L(M)=\{w\in\Sigma^*:\ \delta^*(q_0,w)\in F\}.$$
**Teorema de Kleene:** un lenguaje es reconocido por un AFD si y solo si se describe con una expresión regular. Por eso las *regex* de Python son, en esencia, autómatas.

**Limitación (lema de bombeo):** $\{a^nb^n: n\ge 0\}$ no es regular; un autómata finito no puede "contar" sin cota. El lenguaje natural tiene estructuras anidadas ("el ratón que el gato que el perro persiguió cazó…") que exceden a los lenguajes regulares.

### 3. Lenguaje formal vs. natural
| | Formal | Natural |
|---|---|---|
| Sintaxis | Definida por reglas exactas | Emergente, con excepciones |
| Ambigüedad | Ninguna (por diseño) | Léxica, sintáctica, pragmática |
| Evolución | Fija | Cambia con el uso |
| Ejemplo | Python, lógica proposicional | Español, náhuatl |

### 4. Test de Turing y la habitación china
- **Test de Turing (1950):** un juez conversa por texto con una persona y una máquina. Si su tasa de acierto al identificar a la máquina no supera significativamente $1/2$, se dice que la máquina "piensa" en sentido operacional.
- **Habitación china (Searle, 1980):** una persona que sigue un manual de reglas puede producir respuestas correctas en chino sin entender chino. Argumento: la manipulación sintáctica de símbolos no basta para la semántica. Es relevante hoy porque los modelos de lenguaje grandes pasan versiones del test de Turing.

### Ventajas, limitaciones y usos
Los sistemas basados en reglas son interpretables, rápidos ($O(n)$) y no requieren datos; pero son frágiles ante la variación. Se usan todavía para validación de formatos (correos, CURP, fechas), tokenizadores y extracción de patrones.

## Recursos y referencias

- Hopcroft, Motwani y Ullman, *Introduction to Automata Theory, Languages, and Computation*, 3.ª ed.
- Turing, A. M. (1950). Computing Machinery and Intelligence. *Mind*, 59(236).
- Searle, J. (1980). Minds, Brains, and Programs. *Behavioral and Brain Sciences*, 3(3).
- [Documentación del módulo `re` de Python](https://docs.python.org/3/library/re.html)
- Jurafsky y Martin, *Speech and Language Processing*, cap. 2 (Regular Expressions), [borrador en línea](https://web.stanford.edu/~jurafsky/slp3/)
