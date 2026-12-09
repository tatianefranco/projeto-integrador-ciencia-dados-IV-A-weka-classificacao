# Projeto Integrador em Ciência de Dados IV-A: classificação de imagens de faces com Weka

Experimentos de aprendizado de máquina no Weka para distinguir imagens de **faces** de **não faces**, comparando árvore de decisão (J48), Naive Bayes e redes neurais (MultilayerPerceptron).

> **Referência do trabalho:** relatório do Projeto Integrador em Ciência de Dados IV-A, outubro de 2023. Os valores deste README foram transcritos do relatório original.

## Pergunta

Como diferentes algoritmos de classificação e seus parâmetros afetam a taxa de acerto e o tempo de treinamento na tarefa de detectar faces?

## Dados

- **Fonte:** subconjunto da base *CBCL Face Database #1*, produzida pelo MIT Center of Biological and Computation Learning (CBCL), conforme citado no relatório.
- **Conteúdo:** 250 imagens, sendo 129 faces e 122 não faces, reduzidas a 19 x 19 pixels.
- **Atributos:** 361 atributos reais (um por pixel) e uma classe binária (`face` ou `non-face`).
- **Formato:** ARFF (`dataface.arff`). O arquivo não está neste repositório.

## Metodologia

- Avaliação com **Percentage split**: 66% para treino e 34% para teste, com 85 instâncias de teste.
- Ferramenta: Weka Explorer, aba *Classify*.
- Parte 1: árvore de decisão J48, com e sem *reducedErrorPruning*.
- Parte 2: Naive Bayes, com e sem *UseSupervisedDiscretization*.
- Parte 3: redes neurais, variando *learning rate* (0,1 e 0,3), *hidden layers* (5, 10 e 20) e *Training Time*.

## Principais resultados

| Modelo | Configuração | Taxa de acerto |
|---|---|---|
| J48 (árvore de decisão) | padrão | 71,76% |
| Naive Bayes | padrão | 64,71% (55 de 85) |
| MultilayerPerceptron | melhor configuração do experimento (learning rate 0,3, 20 hidden layers) | o relatório indica a opção 6 da tabela como a de melhor taxa |

As capturas das telas do Weka estão em `imagens/`:

![Resultado do J48 no Weka](imagens/01-weka-arvore-j48.png)

![Resultado do Naive Bayes no Weka](imagens/02-weka-naive-bayes.png)

## Conclusões do relatório

- A poda da árvore alterou o tamanho do modelo e a taxa de acerto, e o relatório discute esse efeito.
- A discretização dos atributos mudou o resultado do Naive Bayes.
- Aumentar o tempo de treinamento das redes neurais nem sempre melhora o resultado, porque pode levar a overfitting.

## Limitações

- A base é pequena (250 imagens), o que limita a generalização dos resultados.
- Os experimentos foram feitos com uma única divisão de treino e teste, sem validação cruzada.
- Os resultados foram transcritos do relatório, sem nova execução.

## Referências

- BOUCKAERT, Remco; FRANK, Eibe; HALL, Mark; KIRKBY, Richard; REUTEMANN, Peter; SEEWALD, Alex; SCUSE, David. *WEKA Manual for Version 3-9-3*. The University of Waikato, setembro de 2018.
- WEKA 3: Machine Learning Software in Java. Disponível em: https://www.cs.waikato.ac.nz/ml/weka/.
- WITTEN, Ian H.; FRANK, Eibe; HALL, Mark A. *Data Mining: Practical Machine Learning Tools and Techniques*. 3. ed. Morgan Kaufmann, 2011.

## Tecnologias

Weka 3.

## Status

Experimentos concluídos no trabalho original. Repositório publicado com as capturas de tela.
