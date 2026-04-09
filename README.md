# Forest Disturbance Detection - PACED Project (Mestrado 2024/25)

Este repositório contém o projeto desenvolvido para a unidade curricular de **PACED** (Processamento e Análise Científica de Dados). [cite_start]O objetivo principal é utilizar dados de satélite para detetar e classificar distúrbios florestais (incêndios, cortes ou colheitas) em Portugal Continental.

## Descrição do Projeto
[cite_start]O trabalho baseia-se num dataset de séries temporais do programa Landsat (de 1984 a fevereiro de 2021)[cite: 9]. O foco é a análise de dois índices de vegetação fundamentais:
* [cite_start]**NDVI** (Normalized Difference Vegetation Index)[cite: 9, 10].
* [cite_start]**NBR** (Normalized Burn Ratio)[cite: 9, 10].

[cite_start]Estes índices, que variam entre -1.0 e 1.0, permitem monitorizar a saúde da floresta e identificar quebras súbitas causadas por eventos externos[cite: 11, 12].

## Tarefas Desenvolvidas

### 1. Processamento de Dados
* [cite_start]Implementação de funções para leitura e conversão dos ficheiros `reference.csv`, `changes.csv` e `LandsatTimeSeries.csv` em DataFrames[cite: 7, 8, 9, 17].
* [cite_start]Garantia da tipagem correta das colunas e limpeza de dados ruidosos[cite: 19].

### 2. Análise Exploratória (EDA) e Visualização
* [cite_start]Criação de visualizações de séries temporais para identificar padrões de distúrbio[cite: 21, 22].
* [cite_start]Tratamento de dados em falta causados por interferências atmosféricas ou nuvens[cite: 12, 23].
* [cite_start]Engenharia de características (Feature Engineering): agregação de dados mensais ou bimensais para reduzir o ruído[cite: 28].

### 3. Machine Learning e Classificação
* [cite_start]Treino de classificadores para distinguir entre: **No disturbance, Fire, Harvest, Unknown** ou **Other**[cite: 35, 36].
* [cite_start]Otimização de modelos através de técnicas de redução de dimensionalidade (como PCA) e normalização de features[cite: 38, 39].
* [cite_start]Ajuste de hiperparâmetros utilizando `GridSearchCV` para encontrar a melhor configuração do modelo[cite: 40, 41].

## Estrutura do Dataset
O dataset é composto por:
* [cite_start]**reference.csv:** Contém o histórico de pontos estudados e causas de distúrbio[cite: 7].
* [cite_start]**changes.csv:** Registo do ano e causa específica de cada alteração[cite: 8].
* [cite_start]**LandsatTimeSeries.csv:** Dados brutos de satélite (NBR e NDVI) por data e ponto[cite: 9].

## Referências
* [cite_start]Baseado no artigo: *Creating a forest disturbance dataset for continental Portugal*[cite: 3].
* [cite_start]Fonte dos dados: [GitHub - Portuguese Forest Disturbance Dataset](https://github.com/EduardoFAFernandes/portuguese-forest-disturbance-dataset/)[cite: 4].
