# Árvores de decisão em Python · TechComH

A Lara vai de bicicleta ou de ônibus? Use o diário de 12 manhãs para descobrir qual pergunta ajuda mais a prever o transporte dela. Calcule a entropia e o ganho de informação, programe a árvore em Python e compare as previsões com as do scikit-learn. Nos dois últimos vídeos, use a base Iris para escolher o modelo e investigar os erros de classificação.

[Canal TechComH no YouTube](https://www.youtube.com/channel/UCxpD1rr_JdZBseRVDCNJvrw)

| Vídeo | Tema | GitHub | Google Colab |
| --- | --- | --- | --- |
| 1 | O que é uma árvore de decisão? O diário da Lara | [Ver notebook](01-o-que-e-uma-arvore-de-decisao.ipynb) | [Abrir no Colab](https://colab.research.google.com/github/techcomh/arvores-de-decisao-em-python/blob/main/01-o-que-e-uma-arvore-de-decisao.ipynb) |
| 2 | Entropia de Shannon, probabilidades e logaritmos | [Ver notebook](02-entropia-de-shannon.ipynb) | [Abrir no Colab](https://colab.research.google.com/github/techcomh/arvores-de-decisao-em-python/blob/main/02-entropia-de-shannon.ipynb) |
| 3 | Ganho de informação e escolha da primeira pergunta | [Ver notebook](03-ganho-de-informacao.ipynb) | [Abrir no Colab](https://colab.research.google.com/github/techcomh/arvores-de-decisao-em-python/blob/main/03-ganho-de-informacao.ipynb) |
| 4 | Profundidade, sobreajuste e poda | [Ver notebook](04-profundidade-e-poda.ipynb) | [Abrir no Colab](https://colab.research.google.com/github/techcomh/arvores-de-decisao-em-python/blob/main/04-profundidade-e-poda.ipynb) |
| 5 | Árvore de decisão do zero em Python | [Ver notebook](05-arvore-do-zero-em-python.ipynb) | [Abrir no Colab](https://colab.research.google.com/github/techcomh/arvores-de-decisao-em-python/blob/main/05-arvore-do-zero-em-python.ipynb) |
| 6 | Treino e previsões com o scikit-learn | [Ver notebook](06-arvore-com-scikit-learn.ipynb) | [Abrir no Colab](https://colab.research.google.com/github/techcomh/arvores-de-decisao-em-python/blob/main/06-arvore-com-scikit-learn.ipynb) |
| 7 | Validação cruzada e GridSearchCV com a base Iris | [Ver notebook](07-iris-validacao-cruzada-e-gridsearchcv.ipynb) | [Abrir no Colab](https://colab.research.google.com/github/techcomh/arvores-de-decisao-em-python/blob/main/07-iris-validacao-cruzada-e-gridsearchcv.ipynb) |
| 8 | Matriz de confusão, precisão, recall e F1 | [Ver notebook](08-matriz-de-confusao-e-metricas.ipynb) | [Abrir no Colab](https://colab.research.google.com/github/techcomh/arvores-de-decisao-em-python/blob/main/08-matriz-de-confusao-e-metricas.ipynb) |

## Executar no Google Colab

Escolha **Abrir no Colab** na linha do vídeo e use **Ambiente de execução → Executar tudo**. Para editar e guardar os resultados, selecione **Arquivo → Salvar uma cópia no Drive**.

## Executar no computador

Baixe o repositório e abra o terminal na pasta extraída. Com Python 3.11, instale as versões das bibliotecas usadas nos vídeos e abra o JupyterLab.

```sh
python -m pip install -r requirements.txt jupyterlab
python -m jupyterlab
```

Abra o arquivo `.ipynb` e execute as células em ordem. Cada notebook inclui os dados e o código necessários para começar por aquele vídeo. Os cinco primeiros usam a biblioteca padrão do Python. O scikit-learn traz a base Iris usada nos vídeos 7 e 8.

## Para experimentar

No vídeo 3, mude a escolha da Lara no quinto dia e recalcule os ganhos. A pergunta que mais reduz a incerteza continua a mesma? No vídeo 8, compare os erros da árvore com os do [KNN](https://github.com/techcomh/knn-em-python) e veja qual modelo encontra mais flores da espécie *versicolor*.
