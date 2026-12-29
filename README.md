# Detecção de Fraudes em Transações com Cartão de Crédito

Projeto de aprendizado de máquina para identificar transações potencialmente fraudulentas em uma base pública altamente desbalanceada.

## Objetivo
Comparar Regressão Logística, Random Forest e XGBoost, priorizando as métricas da classe fraude (`Class = 1`): precisão, recall e F1-score. A acurácia não deve ser usada isoladamente porque a proporção de fraudes é muito pequena.

## Tecnologias
- Python
- Pandas e NumPy
- Matplotlib e Seaborn
- Scikit-learn
- XGBoost
- SHAP
- Google Colab

## Dataset
A base é carregada diretamente da URL:
https://storage.googleapis.com/download.tensorflow.org/data/creditcard.csv

O CSV não deve ser incluído neste repositório.

## Como executar
1. Abra `deteccao_fraudes.ipynb` no Google Colab.
2. Execute as células em ordem.
3. Aguarde o carregamento da base e o treinamento.
4. Revise os resultados, gráficos e explicações SHAP.
5. Preencha a seção de conclusões do notebook e deste README com os resultados realmente obtidos.

## Etapas
1. Exploração e análise do desbalanceamento.
2. Transformação logarítmica de `Amount` e divisão estratificada.
3. Treinamento de Regressão Logística, Random Forest e XGBoost.
4. Comparação por precisão, recall, F1, ROC-AUC e PR-AUC.
5. Análise de limiares de decisão.
6. Busca de hiperparâmetros com GridSearchCV.
7. Importância de variáveis e explicabilidade SHAP.

## Resultados
> Preencha esta seção depois de executar o notebook. Não publique números estimados ou inventados.

| Modelo | Precisão (fraude) | Recall (fraude) | F1 (fraude) |
|---|---:|---:|---:|
| Regressão Logística | A preencher | A preencher | A preencher |
| Random Forest | A preencher | A preencher | A preencher |
| XGBoost | A preencher | A preencher | A preencher |

**Limiar escolhido:** a preencher.

**Justificativa:** explique o equilíbrio entre fraudes detectadas e falsos positivos.

## Limitações
- V1 a V28 são variáveis transformadas por PCA e não têm interpretação direta.
- SHAP explica o comportamento do modelo, não causalidade.
- A escolha do limiar deve considerar o custo de falsos positivos e falsos negativos.
- Este projeto é educacional e não deve ser usado sozinho para decisões financeiras reais.

## Estrutura
```text
deteccao-fraudes-cartao-python/
├── deteccao_fraudes.ipynb
└── README.md
```
