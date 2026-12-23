# Guia de reprodução

## O que dá para rodar hoje

| Objetivo | Estado |
| --- | --- |
| Conferir a comparação por dobra e recriar o gráfico | Disponível com os CSVs do repositório; não exige conta nem dados de clientes |
| Rodar inferência com os pesos exatos | Não disponível publicamente; exige o pacote de inferência e o esquema de entrada |
| Retreinar do zero e reproduzir o escore da competição | Não disponível; exige dados autorizados, notebooks, partições originais e validação sem cache |

**Ponto de atenção:** carregar os pesos e rodar uma previsão não é a mesma coisa que reconstruir o treinamento. A igualdade entre as duas cadeias precisa ser demonstrada separadamente.

## Conferir os resultados publicados

O gráfico do README parte de [cinco resultados por dobra](resultados/validacao_pareada.csv). A tabela usa [métricas calculadas sobre todas as previsões fora de dobra reunidas](resultados/validacao_agregada.csv). Não é preciso baixar dados de clientes para auditar o gráfico, mas o CSV por dobra não contém o necessário para recalcular as métricas agregadas.

1. Abra o CSV no Excel, LibreOffice ou Google Sheets. Use vírgula como delimitador e ponto como separador decimal na importação.
2. A média simples das cinco dobras deve dar **0,233252 / 0,919088** para o modelo selecionado e **0,233965 / 0,918337** para o alternativo (log loss / ROC-AUC). É uma checagem separada, não o resultado principal.
3. Para reconstruir o gráfico, crie duas séries de diferenças por dobra, ambas multiplicadas por 1.000: `log loss alternativo − log loss selecionado` e `ROC-AUC selecionado − ROC-AUC alternativo`. Use barras horizontais com eixo em zero: valores positivos favorecem o modelo selecionado. A primeira série deve ser positiva em quatro dobras, a segunda em cinco.

Para obter os números principais **0,233234 / 0,918922** do zero, é necessário reunir os pares de rótulo e probabilidade previstos fora de dobra e calcular log loss e ROC-AUC uma única vez sobre as 32 mil observações de desenvolvimento. Os pares individuais não são publicados. A ROC-AUC agregada inclui comparações entre casos de dobras diferentes; não é a média das ROC-AUCs por dobra. Nenhum desses resultados é do teste oficial.

## Arquivos oficiais e ponto de partida

Baixe os arquivos pela [aba Data da edição](https://zindi.world/competitions/financial-stress-prediction-challenge-2026-11-01/data), conforme o acesso e os termos da plataforma. O repositório aponta para a origem; não hospeda cópias.

| Arquivo | Uso |
| --- | --- |
| `Train.csv` | 40.000 linhas rotuladas no treino histórico do modelo-base. Um recorte fixo de 32.000 linhas de desenvolvimento alimentou as cinco dobras de validação agrupadas por perfil aproximado e o ajuste residual. |
| `Test.csv` | 30.000 linhas sem rótulo para inferência da competição; não entram na avaliação interna. |
| `SampleSubmission.csv` | Referência da ordem e do formato das previsões; não é usado como dado de treinamento. |

**Onde o trabalho parou:** o modelo selecionado é a combinação de modelos tabulares com correção de probabilidades descrita no README. Em 23/12/2026, a execução local refez o treino-base a partir dos arquivos oficiais e recalculou as cinco dobras, sem usar a previsão intermediária arquivada nem checkpoints. A saída final de 30.000 probabilidades coincidiu byte a byte com a submissão de referência. O teste confirma a paridade no ambiente verificado, não a execução em outra máquina. O pacote executável e os pesos não estão publicados. Para propor melhorias, preserve primeiro a referência, compare nas mesmas partições e reporte log loss e ROC-AUC separadamente. Não trate a validação de desenvolvimento como novo teste independente.

## Reprodução integral: ordem de execução

**Status: este repositório ainda não permite treinar o modelo selecionado do zero.** Não há script público de treino ou notebook executável da solução; os passos abaixo descrevem a ordem e os insumos necessários, não um comando que já funcione.

1. **Obter os dados na fonte.** Na [edição de novembro do desafio](https://zindi.world/competitions/financial-stress-prediction-challenge-2026-11-01/data), obter os arquivos oficiais e o dicionário. Não usar identificadores como preditores nem misturar o conjunto de teste com o treino.
2. **Reconstruir a EDA e o particionamento.** Verificar distribuição do alvo, repetição de perfis e trajetórias mensais; contrastar validação por linha e por perfil. Para reproduzir a comparação do README, usar exatamente as mesmas 32 mil observações e máscaras agrupadas de cinco dobras. A aproximação de perfil não garante identificação real do cliente. Um novo sorteio mede outra amostra e não deve ser comparado como reprodução exata.
3. **Rodar o modelo-base por dobra.** Recriar o painel de atributos, ajustar CatBoost só nas linhas de treino de cada dobra e prever as linhas mantidas fora. Repetir para gerar as previsões fora de dobra usadas no ajuste residual, sem usar a dobra avaliada para ajustar essa correção.
4. **Refazer a transformação e a correção residual.** Treinar o modelo-base com o conjunto oficial e calcular novamente o resultado intermediário. Foi esse procedimento, e não a reutilização do arquivo arquivado, que passou no teste local de 23/12. Em seguida, refazer os ajustes a partir das previsões fora de dobra e aplicar a correção nos dados de teste. A comparação alternativa usa um painel de 268 atributos e três sementes; seus parâmetros não substituem os do modelo-base selecionado.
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

## Como será validado o pacote de inferência

O binário do estimador, sozinho, não reproduz a solução. O pacote precisa trazer o modelo-base e as demais peças efetivamente usadas: transformação de entrada, ordem e tipos das colunas, tratamento de valores ausentes, configuração de ambiente e ajuste de probabilidade. Se alguma parte da cadeia não estiver serializada, deve ser reconstruída e testada antes de rotular o pacote como reproduzível.

Critérios de aceite para uma eventual distribuição:

- **Entrada documentada:** esquema versionado com tipos, unidades, datas de referência, categorias desconhecidas e tratamento de ausências. Um exemplo artificial, claramente identificado, pode testar a interface sem expor clientes; ele não comprova o escore.
- **Inferência em ambiente limpo:** gerar probabilidades finitas no intervalo [0, 1] sem depender de cache pessoal ou de CSV de predições arquivado. Validar número e ordem das linhas; testar a igualdade com uma referência mantida localmente, em tolerância declarada.
- **Treino em ambiente limpo:** fixar versões e sementes, reconstruir as mesmas cinco dobras, ajustar transformações e correções só nos dados permitidos em cada dobra e conferir métricas por dobra e reunidas. Reportar qualquer diferença em vez de prometer igualdade entre ambientes.
- **Empacotamento:** registrar versão, origem e integridade do artefato. Revisar também metadados, tabelas auxiliares e vocabulários aprendidos; não incluir base bruta, identificadores, previsões individuais, segredos ou caminhos locais.
- **Publicação:** as [regras gerais da Zindi](https://zindi.world/rules) exigem que código compartilhado esteja acessível aos participantes na plataforma e que a redistribuição de dados siga a regra da edição. Não presumimos que isso conceda permissão para distribuir o artefato treinado. Ele fica fora deste repositório até confirmar as condições da edição e revisar o conteúdo do pacote.

Para aplicar o método a outro problema sem reutilizar pesos nem dados da competição, veja [Aplicações em outros projetos financeiros](README.md#aplicações-em-outros-projetos-financeiros).
