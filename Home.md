# Objetivo

O projeto teve por objetivo encontrar uma função que representa-se os dados apresentados em cada arquivo, para bluetooth.csv a classificação e teste1.txt a aproximação. Assim foram implementadas diferentes redes com uma ou mais camadas ocultas de forma a encontrar uma boa solução e comparar uma MLP de uma camada com a MLP multi camadas.

# Introdução

O objetivo geral de uma rede neural é encontrar um conjunto de pesos no treinamento que possa representar e aprender um conjunto de dados e, posteriormente classificar novos dados com este conjunto de pesos encontrados. A partir dos dois
conjuntos de dados foi implementado a MLP que pode-se variar de uma a muitas camadas ocultas para assim comparar os resultados obtidos por rede e de certa forma medir a acurácia (quantidade de acertos) para cada valor de teste.

Para a comparação foram colocadas diferentes arquiteturas de rede com valores de neurônios de forma a parecer com a literatura, começando pelo valor de entrada, dobrando os números de neurônios da camada seguinte e diminuindo este número de neurônios pelas camadas seguintes até chegar na saída, exemplo [3(entradas), 6(intermediária),3(intermediária),1(saída)]. Os dados são aleatorizados e separados dependendo da porcentagem que é colocada para treino e teste, a partir deste momento para cada época que os dados são apresentados na rede são contadas as interações, caso as entradas obtenha um erro médio total maior que o threshold que varia entre 0.1 e
0.01, o conjunto de dados e aleatorizado novamente e repassado até que atinga este limite de erro mínimo.

A figura abaixo representa de forma simbólica a rede implementada. Através de um vetor pode-se mudar a arquitetura da rede que os dados serão mudados, sendo possível colocar o número de neurônios de cada camada e a quantidade de camadas que desejar.

![](https://github.com/alef123vinicius/MLP_Testes/blob/master/rep_desenho.jpg)

## Para o arquivo Bluetooth.csv 

Após realizar o treinamento foi possível notar similaridade e diferenças entre a rede com uma e muitas camadas, colocando os dados em tabelas pode-se notar as similaridades de acertos para cada rede, porém o tempo para convergir e a porcentagem
de dados para treino e teste nota-se o desempenho da rede. A avaliação de acertos e erro no teste foi dada a partir da seguinte fórmula: (esperado – obtido) se maior que threshold: errou, caso contrário acertou.

* Acurácia 1 camada: (15/16)*100 = 94 %
* Acurácia 2 camadas: (16/16)*100 = 100 %

### Alterando os parâmetros e porcentagem de dados para treino e teste:

Treino
* Acurácia 1 camada: (7/8)*100 = 87 %
* Acurácia 2 camadas: (7/8)*100 = 87 %

Teste
* Acurácia 1 camada: (39/40)*100 = 97%
* Acurácia 2 camadas: (35/40)*100 = 87%

A acurácia foi calculada pela fórmula:
* (número de acertos / número total de testes)* 100


Para o arquivo teste1.txt foi implementado da mesma forma, porém a arquitetura utilizada foi modificada para verificar diferenças entre as redes e a quantidade de neurônios por rede.

Para o problema de aproximação foram usadas apenas 1000 interações, pois como foi observado, a rede estava entrando em overfitting ao tentar convergir para a solução correta após esse números de interações. Assim, a cada 100 iterações o erro chega a um determinado limiar ou taxa de erro mínimo e são testados os novos valores. A tabela acima mostra o erro para cada entrada na fase de teste, sendo o erros totais médios obtidos de:

* Para 1 camada: 3.8 erro médio mínimo em 100 interações
* Para 2 camadas: 2.1 erro médio mínimo em 100 interações

A rede neural com duas camadas ocultas obteve uma melhor performance e para este teste acertou todas as saídas mostradas após o treino.

* Para 2 camada: 3.8 erro médio mínimo em 100 interações
* Para 1 camadas: 2.1 erro médio mínimo em 100 interações

# Conclusão

Comparando os resultados obtidos nas duas redes, é relevante observar alguns pontos. A rede com apenas uma camada pode vir a convergir mais rápido pois sua propagação e atualização dos pesos leva menos tempo que uma rede com mais camadas
ocultas, porém o resultado da convergência pode vir a mostrar mais erros quando colocados dados do teste.

No problema de classificação, a rede multicamadas obteve mais sucesso para os testes, e como observado, quanto maior o número de dados para treino melhor será a convergência representando melhor os dados que serão inseridos após
treinamento.

No problemas de aproximação, a rede com uma camada obteve maior sucesso de classificação, porém, ambas as redes obtiveram um erro médio das entradas maior pois a proporção de dados era grande comparadas ao do problema do bluetooth, assim a
convergências custava mais tempo e algumas vezes induzia ao overfitting e sendo necessário repetir o experimento até encontrar um limiar melhor. Assim ficou determinado de se limitar a 1000 interações e após cada rede classificou os testes e obteve resultados significativos.