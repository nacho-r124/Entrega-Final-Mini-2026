# Recursos y fuentes

Este documento reúne las fuentes bibliográficas, corpus, conjuntos de datos y herramientas utilizadas en los seis módulos del proyecto. Las entradas están organizadas por área temática y pueden consultarse junto con el material correspondiente de [Temas](../Temas/).

## Índice

- [Fundamentos de inteligencia artificial y PLN](#fundamentos-de-inteligencia-artificial-y-pln)
- [Preprocesamiento y morfología](#preprocesamiento-y-morfología)
- [Representación vectorial y similitud](#representación-vectorial-y-similitud)
- [Modelos probabilísticos y sentimiento](#modelos-probabilísticos-y-sentimiento)
- [SVD, PCA y LSA](#svd-pca-y-lsa)
- [Redes neuronales para PLN](#redes-neuronales-para-pln)
- [Corpora y conjuntos de datos](#corpora-y-conjuntos-de-datos)
- [Herramientas y documentación](#herramientas-y-documentación)

## Fundamentos de inteligencia artificial y PLN

- Hopcroft, J. E., Motwani, R. y Ullman, J. D. (2006). *Introduction to Automata Theory, Languages, and Computation*, 3.ª edición. Pearson.
- Turing, A. M. (1950). [Computing Machinery and Intelligence](https://doi.org/10.1093/mind/LIX.236.433). *Mind*, 59(236), 433-460.
- Searle, J. R. (1980). [Minds, Brains, and Programs](https://doi.org/10.1017/S0140525X00005756). *Behavioral and Brain Sciences*, 3(3), 417-424.
- Jurafsky, D. y Martin, J. H. (2024). [*Speech and Language Processing*](https://web.stanford.edu/~jurafsky/slp3/), capítulo 2: expresiones regulares.
- [Documentación del módulo `re` de Python](https://docs.python.org/3/library/re.html).
- [Módulo 01](../Temas/01_Fundamentos_IA_y_PLN/README.md).

## Preprocesamiento y morfología

- Kiss, T. y Strunk, J. (2006). [Unsupervised Multilingual Sentence Boundary Detection](https://doi.org/10.1162/coli.2006.32.4.485). *Computational Linguistics*, 32(4), 485-525.
- Porter, M. F. (1980). [An Algorithm for Suffix Stripping](https://doi.org/10.1108/eb046814). *Program*, 14(3), 130-137.
- [Algoritmo Snowball para español](https://snowballstem.org/algorithms/spanish/stemmer.html).
- [NLTK Book, capítulo 3](https://www.nltk.org/book/ch03.html).
- [spaCy: características lingüísticas](https://spacy.io/usage/linguistic-features).
- Bird, S., Klein, E. y Loper, E. (2009). *Natural Language Processing with Python*. O'Reilly Media.
- [Módulo 02](../Temas/02_Preprocesamiento_y_Morfologia/README.md).

## Representación vectorial y similitud

- Salton, G. y Buckley, C. (1988). [Term-Weighting Approaches in Automatic Text Retrieval](https://doi.org/10.1016/0306-4573(88)90021-0). *Information Processing & Management*, 24(5), 513-523.
- Mikolov, T., Chen, K., Corrado, G. y Dean, J. (2013). [Efficient Estimation of Word Representations in Vector Space](https://arxiv.org/abs/1301.3781). arXiv:1301.3781.
- Pennington, J., Socher, R. y Manning, C. D. (2014). [GloVe: Global Vectors for Word Representation](https://nlp.stanford.edu/projects/glove/).
- Lane, H., Howard, C. y Hapke, H. (2019). *Natural Language Processing in Action*, capítulos 2, 3 y 6. Manning.
- [Extracción de características de texto con scikit-learn](https://scikit-learn.org/stable/modules/feature_extraction.html#text-feature-extraction).
- [Módulo 03](../Temas/03_Representacion_Vectorial_y_Similitud/README.md).

## Modelos probabilísticos y sentimiento

- Manning, C. D., Raghavan, P. y Schütze, H. (2008). [*Introduction to Information Retrieval*](https://nlp.stanford.edu/IR-book/), capítulo 13.
- Hutto, C. J. y Gilbert, E. (2014). [VADER: A Parsimonious Rule-Based Model for Sentiment Analysis of Social Media Text](http://comp.social.gatech.edu/papers/icwsm14.vader.hutto.pdf). Proceedings of ICWSM.
- Pang, B. y Lee, L. (2004). [A Sentimental Education: Sentiment Analysis Using Subjectivity Summarization Based on Minimum Cuts](https://aclanthology.org/P04-1035/). ACL.
- Pang, B. y Lee, L. (2005). [Seeing Stars: Exploiting Class Relationships for Sentiment Categorization](https://aclanthology.org/P05-1011/). ACL.
- [Naive Bayes en scikit-learn](https://scikit-learn.org/stable/modules/naive_bayes.html).
- [Módulo 04](../Temas/04_Modelos_Probabilisticos_y_Sentimiento/README.md).

## SVD, PCA y LSA

- Deerwester, S., Dumais, S. T., Furnas, G. W., Landauer, T. K. y Harshman, R. (1990). [Indexing by Latent Semantic Analysis](https://doi.org/10.1002/(SICI)1097-4571(199009)41:6<391::AID-ASI1>3.0.CO;2-9). *Journal of the American Society for Information Science*, 41(6), 391-407.
- Eckart, C. y Young, G. (1936). [The Approximation of One Matrix by Another of Lower Rank](https://doi.org/10.1007/BF02288367). *Psychometrika*, 1(1), 211-218.
- Strang, G. (2016). *Introduction to Linear Algebra*, 5.ª edición, capítulo 7. Wellesley-Cambridge Press.
- [TruncatedSVD y LSA en scikit-learn](https://scikit-learn.org/stable/modules/decomposition.html#truncated-singular-value-decomposition-and-latent-semantic-analysis).
- [Módulo 05](../Temas/05_Reduccion_Dimensionalidad_SVD_y_LSA/README.md).

## Redes neuronales para PLN

- Rosenblatt, F. (1958). [The Perceptron](https://doi.org/10.1037/h0042519). *Psychological Review*, 65(6), 386-408.
- Kim, Y. (2014). [Convolutional Neural Networks for Sentence Classification](https://aclanthology.org/D14-1181/). EMNLP.
- Goodfellow, I., Bengio, Y. y Courville, A. (2016). [*Deep Learning*](https://www.deeplearningbook.org/), capítulos 6, 9 y 10. MIT Press.
- Maas, A. L. et al. (2011). [Learning Word Vectors for Sentiment Analysis](https://aclanthology.org/P11-1015/). ACL.
- Lane, H., Howard, C. y Hapke, H. (2019). *Natural Language Processing in Action*, capítulos 5 y 7. Manning.
- [Guía de modelos Sequential de Keras](https://keras.io/guides/sequential_model/).
- [Módulo 06](../Temas/06_Redes_Neuronales_para_PLN/README.md).

## Corpora y conjuntos de datos

- [NLTK Movie Reviews](https://www.nltk.org/nltk_data/), usado en el análisis de sentimiento con NLTK y Naive Bayes.
- [VADER Lexicon y Sentiment Analysis](https://github.com/cjhutto/vaderSentiment), léxico y paquete utilizados para análisis basado en reglas.
- [Recipe Reviews and User Feedback Dataset](https://archive.ics.uci.edu/dataset/911/recipe+reviews+and+user+feedback+dataset), UCI ML Repository, identificador 911.
- [SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection), UCI ML Repository, identificador 228.
- [Corpus SMS alternativo](https://raw.githubusercontent.com/justmarkham/pycon-2016-tutorial/master/data/sms.tsv), utilizado en la práctica de PCA y SVD.
- [Stanford IMDB Movie Reviews](https://ai.stanford.edu/~amaas/data/sentiment/), utilizado por las redes neuronales y TensorFlow/Keras.
- Los archivos `corpus_lsa_*.txt` utilizados en las prácticas de LSA se encuentran en [recursos](../recursos/).

## Herramientas y documentación

- [Python](https://www.python.org/).
- [Jupyter](https://jupyter.org/documentation).
- [NumPy](https://numpy.org/doc/).
- [pandas](https://pandas.pydata.org/docs/).
- [Matplotlib](https://matplotlib.org/stable/contents.html).
- [Seaborn](https://seaborn.pydata.org/).
- [SciPy](https://docs.scipy.org/doc/scipy/).
- [scikit-learn](https://scikit-learn.org/stable/documentation.html).
- [NLTK](https://www.nltk.org/).
- [spaCy](https://spacy.io/).
- [Gensim](https://radimrehurek.com/gensim/).
- [TensorFlow](https://www.tensorflow.org/).
- [Keras](https://keras.io/).
- [VADER Sentiment](https://github.com/cjhutto/vaderSentiment).
- [UCI ML Repository Python Package](https://github.com/uci-ml-repo/ucimlrepo).

