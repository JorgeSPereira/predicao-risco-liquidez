# Predição de risco de liquidez em 30 dias

Modelo de classificação probabilística para estimar quais clientes têm maior chance de enfrentar estresse de liquidez nos 30 dias seguintes à data de observação. A entrada é um histórico de seis meses de transações de dinheiro móvel. A saída é uma probabilidade, não uma decisão automática de crédito.

**Resultado em validação interna:** log loss **0,2332** e ROC-AUC **0,9189** em cinco dobras agrupadas por perfil aproximado, não por linha.

**Reprodução:** [guia passo a passo](REPRODUCAO.md), [métricas por dobra](resultados/validacao_pareada.csv) e [métricas agregadas](resultados/validacao_agregada.csv). O gráfico pode ser reconstruído com os arquivos públicos deste repositório; a inferência e o treino do modelo ainda não estão disponíveis. O guia documenta o que falta para liberar um pacote testado.

## Da pergunta ao modelo (CRISP-DM)

1. **Entendimento do problema.** Em vez de classificar diretamente alguém como “em risco”, estimar a probabilidade do evento. Isso separa a previsão da escolha de um limiar, que dependeria do custo de cada ação.
2. **Entendimento dos dados.** Explorar o histórico financeiro e identificar o que cada observação representa. Como um perfil pode aparecer mais de uma vez, linhas distintas não são necessariamente observações independentes.
3. **Preparação.** Transformar os históricos de saldo e movimentação em variáveis tabulares que descrevem nível e mudanças ao longo do tempo. Usar apenas informações anteriores ou disponíveis na data de observação.
4. **Modelagem.** Treinar modelos de *gradient boosting* com CatBoost em Python. Comparar alternativas de engenharia de variáveis e de combinação de modelos, em vez de selecionar apenas pela pontuação pública.
5. **Avaliação.** Separar os grupos de perfis, não apenas as linhas, entre treino e validação. O agrupamento aproxima a identidade; não há garantia de que seja um identificador estável de cliente. Usar as mesmas cinco partições para comparar o modelo selecionado com um concorrente e medir tanto a qualidade das probabilidades quanto a capacidade de ordenar os casos de maior risco.

## O que entrou na análise

A EDA comparou a distribuição do alvo, a composição regional e as trajetórias mensais. Usei uma previsão constante baseada na prevalência e regressão logística como referências. Também comparei divisões por linha e por perfil, examinei correlações e redundância entre variáveis e testei se as mudanças de saldo e depósitos se sustentavam com diferentes sementes. A ordem das observações entre registros de um mesmo perfil não era conhecida: a validação por grupo não substitui um teste de estabilidade ao longo do tempo.

| Família de variáveis | Exemplos |
| --- | --- |
| Saldos | Saldo médio mensal, queda recente e contraste entre janelas recentes e antigas |
| Origem e destino do dinheiro | Depósitos, recebimentos, transferências, saques, pagamentos e envios |
| Intensidade de uso | Valor e contagem de transações, atividade por canal e volume total |
| Fluxo e regularidade | Entradas versus saídas, estabilidade dos valores e variação em relação ao histórico |

Essas são famílias exploradas no projeto, não uma lista de colunas do modelo final. O painel de 268 variáveis pertence ao ensemble comparado abaixo, não necessariamente à solução selecionada.

## O que os experimentos mostraram

Comparação pareada no mesmo conjunto histórico de desenvolvimento, com aproximadamente 32 mil observações:

| Modelo | Log loss ↓ | ROC-AUC ↑ |
| --- | ---: | ---: |
| Modelo selecionado | 0,233234 | 0,918922 |
| Ensemble alternativo de três CatBoost | 0,233947 | 0,918227 |

As métricas da tabela foram calculadas reunindo as previsões de todas as dobras, não fazendo a média das cinco métricas.

![Comparação pareada em cinco dobras: quatro vitórias em log loss e cinco em ROC-AUC](resultados/validacao_pareada.svg)

O modelo selecionado teve menor log loss em **4 de 5 dobras** e maior ROC-AUC em **5 de 5**. O ensemble alternativo parecia promissor em outro recorte, mas não melhorou o modelo quando os dois foram avaliados nos mesmos dados. Essa foi a razão para manter o modelo anterior.

O **log loss** penaliza probabilidades muito confiantes quando a previsão está errada. A **ROC-AUC** mede a capacidade de ordenar um caso positivo acima de um negativo. A comparação é retrospectiva, em dados de desenvolvimento utilizados durante a exploração; não é um teste externo independente, não é a pontuação do ranking e não demonstra desempenho em produção.

### O que mudou na reta final

Depois das comparações de validação e engenharia de variáveis, o trabalho virou ajuste fino: testar novas combinações de fluxos, sementes, ensembles, configurações de boosting e correções de probabilidades. Foi uma busca mais intensiva por ganhos marginais. Mais testes não se traduziram automaticamente em um modelo melhor: por exemplo, o ensemble de três sementes perdeu cerca de 0,00071 de log loss na comparação controlada. A melhoria esperada precisava aparecer nas mesmas partições, não só em um recorte novo.

### Distância no placar público

No [recorte público verificado em 22/12/2026](https://zindi.world/competitions/financial-stress-prediction-challenge-2026-11-01/leaderboard), a melhor submissão marcou **0,738746**, em **97º**. Faltavam **0,001254** para a meta de 0,74. O primeiro lugar aparecia com **0,783699**, uma diferença de **0,044953**; o segundo, com **0,746831**, estava **0,008085** à frente. A proximidade de 0,74 não era proximidade do líder. O placar usa um escore composto de log loss (60%) e ROC-AUC (40%) e não é comparável diretamente aos valores internos da tabela. É um recorte datado, não o resultado final.

## Aplicações em outros projetos financeiros

O que vale reaproveitar é o desenho do problema: definir **o evento, quem ou o que é previsto, o instante da previsão e a janela futura**; montar atributos disponíveis naquele instante; comparar com uma referência acessível; e decidir como usar a previsão só depois de testar a qualidade dela. Não é recomendável transportar os pesos ou o limiar do desafio.

| Outro caso | Como adaptar | Como saber se ajuda |
| --- | --- | --- |
| **Atraso no pagamento** | Prever a chance de entrar em atraso nos próximos 30 dias por contrato. Usar atrasos anteriores e histórico de pagamento disponível na data da previsão, nunca o pagamento ocorrido depois dela. | Usar um período posterior para validação, controlar repetição de clientes e checar calibração e capacidade de detectar casos na capacidade real de atendimento. Não converter o escore automaticamente em recusa. |
| **Falta de caixa em uma operação** | Prever risco de insuficiência de saldo em 7 ou 30 dias por unidade. Usar entradas, saídas, sazonalidade, calendário e compromissos já conhecidos no corte. | Fazer testes retrospectivos com janelas móveis. Comparar com regras simples de estoque ou saldo e medir faltas evitáveis versus custo de manter caixa extra. |
| **Risco de descasamento em contas a receber** | Prever chance de uma fatura não liquidar até a data planejada. Usar prazo, regularidade do pagador e concentração da carteira; somar valores ponderados pela probabilidade para estimar caixa esperado. | Comparar com o plano de recebimentos e com uma regra histórica. Medir calibração e erro de caixa agregado; testar a sensibilidade à concentração e a atrasos correlacionados. |

**O aprendizado do case:** uma melhoria que só aparece em um recorte não basta. Mantenha partições comparáveis, teste em datas posteriores quando houver timestamp confiável e monitore calibração, cobertura e mudança no perfil dos dados. Para decisões sobre pessoas, valide também desempenho por grupos relevantes quando permitido e mantenha revisão humana. Os exemplos são propostas de adaptação, não aplicações já validadas.

## Contexto e escopo

Case desenvolvido no [Financial Stress Prediction Challenge](https://zindi.world/competitions/financial-stress-prediction-challenge-2026-11-01). A competição é o contexto; o foco deste case é mostrar como transformar históricos financeiros em previsões probabilísticas, evitar vazamento entre perfis e comparar modelos sob o mesmo protocolo.

Esta versão documenta a metodologia e inclui os resultados agregados, o gráfico e um guia que separa o que já pode ser reproduzido do que ainda depende de arquivos não publicados. Não inclui dados, registros individuais, identificadores, previsões, pesos treinados, notebooks ou código da submissão.
