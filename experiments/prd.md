# PRD — Ajuste de Capacidade do Modelo

## 1. Problema
O modelo apresenta desempenho limitado na classificação, possivelmente devido à baixa capacidade representacional.

## 2. Base do repositório
Pipeline `src/taia_lab/pipelines/supervised_pipeline.py` configurado pelo YAML `configs/exp04_pipeline.yaml`.

## 3. Entrada e saída
Entrada: Dados tabulares do repositório.
Saída: Modelo de classificação treinado e métricas registradas localmente.

## 4. Abordagem técnica
Execução de pipeline supervisionado treinado via CLI, configurado de forma declarativa por YAML e rastreado no MLflow.

## 5. Modificação proposta
Aumentar o parâmetro `hidden_dim` do modelo de 64 para 128 para avaliar o impacto no desempenho. O experimento foi retratado no novo arquivo `configs/exp04.1_pipeline.yaml`.

## 6. Hipótese
Aumentar a capacidade do modelo (mais neurônios na camada oculta) permite aprender padrões mais complexos, o que pode melhorar a acurácia de validação e reduzir a loss.

## 7. Evidência esperada
Comparação no MLflow entre a execução original e a modificada, comprovando o aumento da acurácia e o comportamento da loss.

## 8. Uso do Antigravity
O Antigravity foi utilizado como copiloto em todo o ciclo: 
1. Criou o plano de implementação a partir do rascunho do PRD;
2. Gerou automaticamente o novo arquivo `configs/exp04.1_pipeline.yaml`;
3. Executou a baseline e o experimento modificado, gerando a tabela de comparação de resultados (Acurácia de 0.9222 para 0.9267);
4. Atualizou o `Makefile` inserindo o novo alvo `exp04.1` e corrigiu erros de caminhos com espaços no ambiente local.