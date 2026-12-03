# Classificação de espécies no Palmer Penguins

**Integrantes:** [preencher com os nomes completos]

## 1. Dataset e problema

O Palmer Penguins contém 344 observações e 8 colunas. Os dados foram coletados por Kristen Gorman e pelo programa Palmer Station LTER entre 2007 e 2009, no arquipélago Palmer, na Antártida. As colunas registram espécie, ilha, comprimento e profundidade do bico, comprimento da nadadeira, massa corporal, sexo e ano.

A espécie, com três classes (Adelie, Chinstrap e Gentoo), é a variável alvo. A pergunta investigada é qual espécie é mais provável quando conhecemos duas medidas do bico. A base foi escolhida por reunir medições reais, variáveis categóricas e numéricas e ausências que exigem uma decisão de tratamento.

- [Palmer Penguins](https://allisonhorst.github.io/palmerpenguins/)
- [Fontes primárias no Environmental Data Initiative](https://allisonhorst.github.io/palmerpenguins/articles/download.html)

## 2. Tratamentos

- Removemos duas linhas que não tinham comprimento nem profundidade do bico. Isso preservou 342 registros e evitou atribuir faixas a partir de medidas imputadas. O sexo tinha 11 valores ausentes na base original. Como ele não entra nos modelos, essas ausências não motivaram exclusão adicional.

  ```python
  dados = bruto.dropna(subset=["species", "bill_length_mm", "bill_depth_mm"]).copy()
  ```

- A auditoria não encontrou duplicatas exatas nem medidas não positivas. O critério de 1,5 intervalo interquartil por espécie sinalizou valores para inspeção. Os valores foram mantidos porque a regra acusa raridade estatística, sem estabelecer que houve erro de medição.
- As duas medidas do bico foram convertidas em quatro faixas cada. Os cortes são 40, 45 e 50 mm para comprimento e 15, 17 e 19 mm para profundidade. Por exemplo, 45 mm entra na faixa de 45 a menos de 50 mm. A discretização viabiliza a contagem da combinação das faixas para Bayes e reduz a resolução dos atributos. Os dois atributos ficam com índices de 0 a 3, a mesma escala usada no KNN.

## 3. Análise exploratória

- **Contagem por espécie.** A amostra limpa ficou com 151 Adelie, 123 Gentoo e 68 Chinstrap. Como as classes têm tamanhos diferentes, incluímos métricas macro para dar peso igual a cada espécie na avaliação.
- **Dispersão das medidas do bico.** Gentoo e Chinstrap têm medianas de comprimento próximas (47,3 e 49,55 mm). A profundidade acrescenta informação, pois as medianas são 15,0 e 18,45 mm, respectivamente. Adelie tem a menor mediana de comprimento (38,8 mm). Há sobreposição entre as classes.
- **Mapa de correlações.** Massa corporal e comprimento da nadadeira apresentam correlação de Pearson de aproximadamente 0,87 ao reunir as espécies. A associação pode refletir também diferenças entre espécies e não permite estabelecer causalidade.

## 4. Bayes

Estimamos a probabilidade inicial de cada espécie pela sua frequência nos 256 registros de treino. Para cada espécie, contamos quantas vezes aparece a combinação de faixas do bico. Para obter a verossimilhança, somamos 1 à contagem observada e 16 ao total da espécie no treino, já que há 16 combinações possíveis. Multiplicamos a verossimilhança pela probabilidade inicial e dividimos cada produto pela soma dos três produtos.

**Exemplo com comprimento de 46 mm e profundidade de 15,5 mm**

| Espécie | Contagem no treino | A priori | Verossimilhança | Peso | A posteriori |
| --- | --- | --- | --- | --- | --- |
| Adelie | 0 | 44,14% | 0,78% | 0,34% | 3,60% |
| Chinstrap | 3 | 19,92% | 5,97% | 1,19% | 12,50% |
| Gentoo | 23 | 35,94% | 22,22% | 7,99% | 83,91% |

Para um bico de 46 mm de comprimento e 15,5 mm de profundidade, Bayes aponta Gentoo com 83,9% de probabilidade. É uma estimativa condicionada às faixas escolhidas e à distribuição da amostra.

## 5. Classificação

Comparamos Bayes, Árvore de Decisão (profundidade máxima 4) e KNN (7 vizinhos) com as mesmas duas entradas e os mesmos 86 registros de teste. A divisão foi estratificada por espécie e as frequências de Bayes foram calculadas só no treino. O notebook contém as três matrizes de confusão.

| Método | Acurácia | Precisão macro | Recall macro | F1 macro |
| --- | --- | --- | --- | --- |
| Bayes | 0,930 | 0,913 | 0,918 | 0,915 |
| Árvore | 0,930 | 0,913 | 0,918 | 0,915 |
| KNN | 0,930 | 0,918 | 0,909 | 0,913 |

Os três métodos acertaram 80 das 86 observações de teste. Bayes e a árvore tiveram a mesma matriz de confusão. Em relação aos dois, o KNN classificou corretamente um Gentoo a mais e um Chinstrap a menos, o que explica a pequena diferença no F1 macro.

## 6. Conclusão

O maior F1 macro foi de 0,915, compartilhado por Bayes e Árvore. As pontuações descrevem uma única divisão de teste. A discretização perde detalhes dentro das faixas, e os resultados se limitam ao contexto amostrado. Para avaliar a estabilidade da comparação, seria adequado repetir a avaliação com validação cruzada e examinar os erros em cada espécie.
