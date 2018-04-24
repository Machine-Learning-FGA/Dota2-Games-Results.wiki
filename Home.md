
# **Dota2 Games Results**


|Alunos|Matrícula|
|---------|----------|
|Gustavo de Brito|140142657|
|Mateus Augusto Sousa|150062869|
|Marcelo Martins de Oliveira|130143928|
|Gabriel Silva|160028361|
|Weyler Almeida Gomes|140053298|
|Samuel Borges|160054389|
|Eduardo Yoshida|160027225|

## 1. Problema

O problema apresentado nesse relatório, tem dados provenientes ao jogo Dota 2, que é um MOBA(Multiplayer online battle arena), os dados são informações em relação ao Draft(escolha de personagens) determinar o time vencedor do jogo, onde são 2 os valores possíveis, 1 para Radiant, -1 para Dire.

Classificação Supervisionada
Problemas de aprendizagem supervisionados são classificados em problemas de “regressão” e “classificação”. Em um problema de regressão, estamos tentando prever os resultados em uma saída contínua, o que significa que estamos a tentando mapear variáveis ​​de entrada para alguma função contínua. Em um problema de classificação, estamos tentando prever os resultados em uma saída discreta. Em outras palavras, estamos tentando mapear variáveis ​​de entrada em categorias distintas (Medium, 2018).


## 2. Etapas do AM que envolve o problema
 

![Fluxo de trabalho de am](https://github.com/Machine-Learning-FGA/Dota2-Games-Results/blob/master/unnamed.png)    
Figura 1 – Fluxo de Trabalho de AM - (CORRÊIA DE LIMA, 2014)

A Figura 1 mostra o fluxo de Aprendizado de Máquina para se chegar a um modelo satisfatório. Várias dessas etapas podem ser repetidas até que o modelo esteja refinado o suficiente.


## 3. Aquisição de Dados 

Os dados de entrada usados, são do repositório Dota2 Games Results Data Set (https://archive.ics.uci.edu/ml/datasets/Dota2+Games+Results). Os dados são de jogos disputados num espaço de tempo de até 2 horas no dia 13 de agosto de 2016. Os dados foram coletados usando a API dota2ApiLoader.py (https://gist.github.com/da-steve101/1a7ae319448db431715bd75391a66e1b).                 
	Cada tupla de dados é um único jogo com os seguintes itens (em ordem do vetor):
1. A equipe que venceu o jogo (1 para uma equipe e -1 para a outra equipe);
2. ID do Cluster (Localização);
3. Modo de jogo (All Pick, Single Draft, Captain’s Mode, Random Draft, Least Played, Limited Heroes, All Random);
4. Tipo de Jogo;
5. A partir do quinto elemento será indicado o herói que um time escolheu, 1 se um time escolheu e -1 se o outro time escolheu. Cada posição a partir do quinto elemento da tupla se refere a um herói na ordem de seu ID seguindo o arquivo heroes.json (https://github.com/kronusme/dota2-api/blob/master/data/heroes.json). 

## 4. Modelagem dos dados
* Variáveis de interesse
		Estão presentes a partir da coluna 5. Elas representam apenas os personagens escolhidos, já que as variáveis presentes nas primeiras colunas não influenciam muito no resultado do jogo.

* Variáveis independentes
Todas informações a partir da coluna 2 do dataset, mas no caso foram utilizadas apenas a coluna 5 para frente que são as informações relacionadas aos personagens escolhidos.

* Relevância dos dados 
		Realizar a predição de um resultado em um jogo a partir apenas dos heróis não é algo simples, já que existem várias outras características que determinam o resultado final, como por exemplo duração do jogo, onde alguns personagens tem mais vantagem com a maior duração do jogo. Seria muito mais interessante um dataset que é oferecido pelo mesmo problema no Kaggle.

* Optimização dos dados
		De forma que os dados apresentam 117 colunas para cada linha do dataset, observou-se que a partir da coluna 5 os valores representam a escolha de heróis para o time Radiant (1) ou Dire (-1), as linhas constituíam de vários zeros que representavam a não-escolha do personagem, com isso foram montados dois notebooks. Um utilizando de todas as informações da linha e outro em que foram retirados os zeros.
		Outra otimização de dados foi observada a partir do Plot da matriz de correlação das variáveis onde as 3 primeiras colunas quase não interferem no resultado, o que faz sentido sendo que elas representam Região onde ocorreu o jogo, Modo de jogo, Tipo de jogo.

## 5. Métodos usados na solução

*  KNN - k-Nearest Neighbor
	É um algoritmo não paramétrico supervisionado para classificação e regressão. O KNN, é considerado um algoritmo de aprendizagem preguiçoso, ele consiste em encontrar ‘K’ exemplos rotulados mais próximos do exemplo não classificado, e com base no rótulo desse exemplo mais próximo é tomada a decisão relativa à classe do exemplo não rotulado (FERRERO, 2009).    
	Três parâmetros devem ser determinados para execução do algoritmo:
1. quais exemplos rotulados, exemplos de treinamento, devem ser lembrados;
2. qual a medida que quantifica a similaridade dentre o exemplo não classificado e os exemplos de treinamento;
3. quantos/quais vizinhos mais próximos devem ser considerados.        

*  Naives Bayes       
	É um algoritmo classificador probabilístico baseado no “Teorema de Bayes”. Se tornou popular na área de Aprendizado de Máquina para caracterizar textos baseado na frequência das palavras usadas. Por ser muito simples e rápido, possui um desempenho relativamente maior do que outros classificadores; e só necessita de um pequeno número de dados de teste para concluir classificações com uma boa precisão. O algoritmo de Naive Bayes consiste em encontrar a probabilidade de um evento A acontecer caso um evento B seja verdadeiro 'P(A|B)', multiplicando a  probabilidade do evento B acontecer caso A seja verdadeiro 'P(B|A)' pela probabilidade do evento A acontecer independentemente 'P(A)' dividido pela probabilidade do evento B acontecer 'P(B)'. A fórmula se apresenta da seguinte maneira:
<p align="center">
<img src="https://user-images.githubusercontent.com/21064965/38967302-c55a4570-435c-11e8-8d9b-4b092c09bb04.png" width="300">
</p>

*  Random Forest       
          Random Forest é um algoritmo de aprendizado supervisionado que, como poder ser observado pelo seu nome, cria uma floresta e a torna aleatória. Ela constrói um conjunto de Decision Trees, na maioria das vezes treinadas com o método “bagging”. A ideia geral desse método é que uma combinação de modelos de aprendizagem aumenta o resultado geral.

* Logistic regression                
	A regressão logística é um método estatístico para analisar um conjunto de dados no qual há uma ou mais variáveis ​​independentes que determinam um resultado. O resultado é medido com uma variável dicotômica (na qual existem apenas dois resultados possíveis). Na regressão logística, a variável dependente é binária ou dicotômica, isto é, contém apenas dados codificados como 1 (VERDADEIRO, sucesso, grávida, etc.) ou 0 (FALSO, falha, não-grávida, etc.). O objetivo da regressão logística é encontrar o melhor modelo (ainda biologicamente razoável) para descrever a relação entre a característica dicotômica de interesse (variável dependente = resposta ou variável de resultado) e um conjunto de variáveis ​​independentes (preditoras ou explicativas). 

## 6.Análise de Resultados das diversas soluções

Utilizando do dataframe apenas anulando as 3 primeiras colunas de variáveis independentes o resultado foi o abaixo.

![](https://i.imgur.com/8YlYrcg.png)

Na tabela em que os dados foram tratados, o resultado foi o seguinte:
![](https://i.imgur.com/nFTGGvD.png)

## 7.Optimizar Resultados

Notamos que poderíamos encontrar melhores resultados preditivos se tivéssemos um dataset mais robusto, em relação a dados mais relevantes no resultado da partida. 
A exemplo disso, existe o dataset dota-2-maches, da Kaggle:
	
https://www.kaggle.com/devinanzelmo/dota-2-matches

## 8. Referências

FERRERO, Carlos Andres. Algoritmo kNN para previsão de dados temporais: funções de previsão e critérios de seleção de vizinhos próximos aplicados a variáveis ambientais em limnologia. 2009. Dissertação (Mestrado em Ciências de Computação e Matemática Computacional) - Instituto de Ciências Matemáticas e de Computação, Universidade de São Paulo, São Carlos, 2009. doi:10.11606/D.55.2009.tde-19052009-135128. Acesso em: 2018-04-10.

Medium. (2018). Aprendizagem de Máquina: Supervisionada ou Não Supervisionada?. [online] Disponível em: https://medium.com/opensanca/aprendizagem-de-maquina-supervisionada-ou-n%C3%A3o-supervisionada-7d01f78cd80a [Acessado 14 Abr. 2018].

Anon, (2018). Algoritmo de Classificação Naive Bayes. [online] Disponível em: https://www.organicadigital.com/seeds/algoritmo-de-classificacao-naive-bayes/
[Acessado 15 Abr. 2018].

SCHNEIDER, Stefan, (2016). Feedless Data Science Application. [online] Disponível em: https://www.scribd.com/document/321717058/Feedless-Data-Science-Application-Stefan-Schneider

WANG, Kaixiang; SHANG, Wenqian, (2017). Outcome prediction of DOTA2 based on Naïve Bayes classifier. [online] Disponível em: https://ieeexplore.ieee.org/document/7960061/?reload=true

WIDIN, Viktor; ADLER, Julien, (2017). On using Artificial Neural Network models to predict game outcomes in Dota 2. [online] Disponível em: https://pdfs.semanticscholar.org/796c/8a7a655f5bdeab7084baca2fa0b9a4f6a01e.pdf

MedCalc, (2018). Logistic Regression. [online] Disponível em: https://www.medcalc.org/manual/logistic_regression.php

Donges, Niklas. (2018). The Random Forest Algorithm. [online] Disponível em: https://towardsdatascience.com/the-random-forest-algorithm-d457d499ffcd

CORRÊIA DE LIMA, Gustavo . Pesquisa e Desenvolvimento de um Método de Aprendizagem de Máquina com Aprendizado Incremental. 2014. 51 p. Trabalho de Conclusão de Curso (Engenharia de Software)- Faculdade UnB Gama, UnB, Brasília, DF, 2014. Disponível em: <https://fga.unb.br/articles/0000/7764/tcc_GustavoCorreiaDeLima.pdf>. Acesso em: 07 abr. 2018.
