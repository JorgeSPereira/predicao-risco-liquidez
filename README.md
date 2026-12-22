# Predição de risco de liquidez em 30 dias

Modelo de classificação probabilística para estimar quais clientes têm maior chance de enfrentar estresse de liquidez nos 30 dias seguintes à data de observação. A entrada é um histórico de seis meses de transações de dinheiro móvel. A saída é uma probabilidade, não uma decisão automática de crédito.

**Resultado em validação interna:** log loss **0,2332** e ROC-AUC **0,9189** em cinco dobras agrupadas por cliente.

## Da pergunta ao modelo (CRISP-DM)

1. **Entendimento do problema.** Em vez de classificar diretamente alguém como “em risco”, estimar a probabilidade do evento. Isso separa a previsão da escolha de um limiar, que dependeria do custo de cada ação.
2. **Entendimento dos dados.** Explorar o histórico financeiro e identificar o que cada observação representa. Como um cliente pode aparecer mais de uma vez, linhas distintas não são necessariamente observações independentes.
3. **Preparação.** Transformar os históricos de saldo e movimentação em variáveis tabulares que descrevem nível e mudanças ao longo do tempo. Usar apenas informações anteriores ou disponíveis na data de observação.
4. **Modelagem.** Treinar modelos de *gradient boosting* com CatBoost em Python. Comparar alternativas de engenharia de variáveis e de combinação de modelos, em vez de selecionar apenas pela pontuação pública.
5. **Avaliação.** Separar os clientes, não apenas as linhas, entre treino e validação. Usar as mesmas cinco partições para comparar o modelo selecionado com um concorrente e medir tanto a qualidade das probabilidades quanto a capacidade de ordenar os casos de maior risco.

## O que os experimentos mostraram

Comparação pareada no mesmo conjunto histórico de desenvolvimento, com aproximadamente 32 mil observações:

| Modelo | Log loss ↓ | ROC-AUC ↑ |
| --- | ---: | ---: |
| Modelo selecionado | 0,233234 | 0,918922 |
| Ensemble alternativo de três CatBoost | 0,233947 | 0,918227 |

O modelo selecionado teve menor log loss em **4 de 5 dobras** e maior ROC-AUC em **5 de 5**. O ensemble alternativo parecia promissor em outro recorte, mas não melhorou o modelo quando os dois foram avaliados nos mesmos dados. Essa foi a razão para manter o modelo anterior.

O **log loss** penaliza probabilidades muito confiantes quando a previsão está errada. A **ROC-AUC** mede a capacidade de ordenar um caso positivo acima de um negativo. A comparação é retrospectiva, em dados de desenvolvimento utilizados durante a exploração; não é um teste externo independente, não é a pontuação do ranking e não demonstra desempenho em produção.

## Contexto e escopo

Case desenvolvido no [Financial Stress Prediction Challenge](https://zindi.world/competitions/financial-stress-prediction-challenge-2026-11-01). A competição é o contexto; o foco deste case é mostrar como transformar históricos financeiros em previsões probabilísticas, evitar vazamento entre perfis e comparar modelos sob o mesmo protocolo.

Esta versão documenta a metodologia e os resultados agregados. Não inclui dados, registros individuais, identificadores, previsões, pesos treinados, notebooks ou código da submissão.
