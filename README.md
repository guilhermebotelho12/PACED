# Forest Disturbance Detection - PACED Project (Mestrado 2024/25)

Este repositório contém o projeto desenvolvido para a unidade curricular de **PACED** (Processamento e Análise Científica de Dados). O objetivo principal é utilizar dados de satélite para detetar e classificar distúrbios florestais (incêndios, cortes ou colheitas) em Portugal Continental.

## Descrição do Projeto
O trabalho baseia-se num dataset de séries temporais do programa Landsat (de 1984 a fevereiro de 2021). O foco é a análise de dois índices de vegetação fundamentais:
* **NDVI** (Normalized Difference Vegetation Index).
* **NBR** (Normalized Burn Ratio).

Estes índices, que variam entre -1.0 e 1.0, permitem monitorizar a saúde da floresta e identificar quebras súbitas causadas por eventos externos.

## Tarefas Desenvolvidas

### 1. Processamento de Dados
* Implementação de funções para leitura e conversão dos ficheiros `reference.csv`, `changes.csv` e `LandsatTimeSeries.csv` em DataFrames.
* Garantia da tipagem correta das colunas e limpeza de dados ruidosos.

### 2. Análise Exploratória (EDA) e Visualização
* Criação de visualizações de séries temporais para identificar padrões de distúrbio.
* Tratamento de dados em falta causados por interferências atmosféricas ou nuvens.
* Engenharia de características (Feature Engineering): agregação de dados mensais ou bimensais para reduzir o ruído.

### 3. Machine Learning e Classificação
* Treino de classificadores para distinguir entre: **No disturbance, Fire, Harvest, Unknown** ou **Other**.
* Otimização de modelos através de técnicas de redução de dimensionalidade (como PCA) e normalização de features.
* Ajuste de hiperparâmetros utilizando `GridSearchCV` para encontrar a melhor configuração do modelo.

## Estrutura do Dataset
O dataset é composto por:
* **reference.csv:** Contém o histórico de pontos estudados e causas de distúrbio.
* **changes.csv:** Registo do ano e causa específica de cada alteração.
* **LandsatTimeSeries.csv:** Dados brutos de satélite (NBR e NDVI) por data e ponto.

## Referências
* Baseado no artigo: *Creating a forest disturbance dataset for continental Portugal*.
* Fonte dos dados: [GitHub - Portuguese Forest Disturbance Dataset](https://github.com/EduardoFAFernandes/portuguese-forest-disturbance-dataset/).
