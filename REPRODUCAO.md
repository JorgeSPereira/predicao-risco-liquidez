# Guia de reprodução

## O que já pode ser reproduzido

O gráfico do README parte de [cinco resultados por dobra](resultados/validacao_pareada.csv). A tabela usa [métricas calculadas sobre todas as previsões fora de dobra reunidas](resultados/validacao_agregada.csv). Não é preciso baixar dados de clientes para auditar o gráfico, mas o CSV por dobra não contém o necessário para recalcular as métricas agregadas.

1. Abra o CSV no Excel, LibreOffice ou Google Sheets. Use vírgula como delimitador e ponto como separador decimal na importação.
2. A média simples das cinco dobras deve dar **0,233252 / 0,919088** para o modelo selecionado e **0,233965 / 0,918337** para o alternativo (log loss / ROC-AUC). É uma checagem separada, não o resultado principal.
3. Para reconstruir o gráfico, crie duas séries de diferenças por dobra, ambas multiplicadas por 1.000: `log loss alternativo − log loss selecionado` e `ROC-AUC selecionado − ROC-AUC alternativo`. Use barras horizontais com eixo em zero: valores positivos favorecem o modelo selecionado. A primeira série deve ser positiva em quatro dobras, a segunda em cinco.

Para obter os números principais **0,233234 / 0,918922** do zero, é necessário reunir os pares de rótulo e probabilidade previstos fora de dobra e calcular log loss e ROC-AUC uma única vez sobre as 32 mil observações de desenvolvimento. Os pares individuais não são publicados. A ROC-AUC agregada inclui comparações entre casos de dobras diferentes; não é a média das ROC-AUCs por dobra. Nenhum desses resultados é do teste oficial.

## Como o treino precisaria ser reproduzido

**Status: este repositório ainda não permite treinar o modelo selecionado do zero.** Não há script público de treino ou notebook executável da solução; os passos abaixo descrevem a ordem e os insumos necessários, não um comando que já funcione.

1. **Obter os dados na fonte.** Na [edição de novembro do desafio](https://zindi.world/competitions/financial-stress-prediction-challenge-2026-11-01/data), obter os arquivos oficiais e o dicionário. Não usar identificadores como preditores nem misturar o conjunto de teste com o treino.
2. **Reconstruir a EDA e o particionamento.** Verificar distribuição do alvo, repetição de perfis e trajetórias mensais; contrastar validação por linha e por perfil. Para reproduzir a comparação do README, usar exatamente as mesmas 32 mil observações e máscaras agrupadas de cinco dobras. A aproximação de perfil não garante identificação real do cliente. Um novo sorteio mede outra amostra e não deve ser comparado como reprodução exata.
3. **Rodar o modelo-base por dobra.** Recriar o painel de atributos, ajustar CatBoost só nas linhas de treino de cada dobra e prever as linhas mantidas fora. Repetir para gerar as previsões fora de dobra usadas no ajuste residual, sem usar a dobra avaliada para ajustar essa correção.
4. **Refazer a transformação e a correção residual.** A cadeia histórica verificou as cinco dobras de desenvolvimento sem cache, mas a etapa final de inferência ainda depende de uma previsão intermediária arquivada. Para eliminar essa dependência, é necessário executar e validar o treino integral do modelo-base e exportar a previsão intermediária no formato e na ordem esperados. A comparação alternativa usa um painel de 268 atributos e três sementes; seus parâmetros não substituem os do modelo-base selecionado.
5. **Verificar os resultados.** Rodar em um ambiente limpo, confirmar a separação dos perfis, reproduzir as cinco métricas por modelo e comparar a inferência reconstruída com a referência local. O trabalho histórico foi executado em Windows/CPU; a igualdade em outro sistema não foi verificada.

### Ambiente da comparação histórica

| Componente | Versão |
| --- | --- |
| Python | 3.11.2 |
| NumPy | 1.26.4 |
| pandas | 1.5.3 |
| SciPy | 1.12.0 |
| scikit-learn | 1.4.1.post1 |
| CatBoost | 1.2.10 |
| LightGBM | 4.6.0 |

Essa é a referência do ambiente observado, não uma garantia de treino idêntico só pela instalação das bibliotecas. Para uma distribuição executável ainda faltam os notebooks sanitizados de EDA, treino e verificação, os auxiliares e dependências necessários, um caminho testado que elimine os arquivos intermediários e a revisão das [regras de publicação da competição](https://zindi.world/competitions/financial-stress-prediction-challenge-2026-11-01). Nenhum dado individual, previsão ou arquivo de submissão é distribuído aqui.
