# deteccao-anomalias-transacoes
# Detecção de Fraudes em Transações

Projeto desenvolvido no desafio da DIO.

## Objetivo

Detectar fraudes em transações de cartão de crédito utilizando Machine Learning.

## Tecnologias

- Python
- Pandas
- NumPy
- Scikit-Learn
- XGBoost
- SHAP

## Modelos testados

- Regressão Logística
- Random Forest
- XGBoost

## Métricas

- Recall
- Precisão
- F1-score

## Dataset

https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv
## Desbalanceamento dos Dados

A base possui aproximadamente 99,8% de transações normais e apenas 0,17% de fraudes. Por isso, a acurácia não é uma métrica adequada para avaliar o desempenho do modelo.

## Métricas Utilizadas

- Recall: mede quantas fraudes reais foram detectadas.
- Precisão: mede quantas transações classificadas como fraude realmente eram fraude.
- F1-score: equilíbrio entre recall e precisão.

## Ajuste do Limiar

Além do limiar padrão de 0.5, foi testado o threshold de 0.3 para aumentar a detecção de fraudes.

## Explicabilidade

Foi utilizada a biblioteca SHAP para identificar as variáveis que mais influenciaram as decisões do modelo.
## Conclusão

A detecção de fraudes é um problema altamente desbalanceado, tornando a acurácia uma métrica insuficiente.

Os modelos Regressão Logística, Random Forest e XGBoost foram comparados com foco em Recall, Precisão e F1-score da classe fraude.

O ajuste do limiar de decisão permitiu aumentar a identificação de fraudes, enquanto o SHAP forneceu interpretabilidade ao modelo, indicando as variáveis mais relevantes para as previsões.
