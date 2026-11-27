# NeuroStartup — Classificador de categoria de roupas por foto
Atividade Prática 4 · IA e Machine Learning · FMU · Prof. Hercules Ramos

**AVISO: resultados simulados, sem execução ou treinamento.**

## Integrantes
Ana Carolina Sampaio dos Santos - 1680952

Giovanni Pinheiro Bonifatto - 1635819

Hellen Cristhine Souza Atanasio - 1821616

Marcus Vinicius Ladeia Correa - 1515134

Vitória Pereira Cardoso da Silva - 1642685

Yohann Madureira Mazario - 1755472

## Problema e solução
Marketplaces de moda podem perder visibilidade de produtos cadastrados incorretamente. A proposta é sugerir uma das dez categorias a partir da foto, com confirmação humana.

## Dados
Fashion-MNIST: 70.000 imagens 28×28 em cinza; 48.000 treino, 12.000 validação, 10.000 teste. Classes balanceadas. Peças superiores semelhantes tendem a ser mais difíceis de distinguir.

![Distribuição teórica](imagens/grafico_2_classes.png)

## Experimentos simulados
| Modelo | Validação | Treino | Épocas |
|---|---:|---:|---:|
| baseline_logistica | 84.5% | 86.2% | — |
| densa_64 | 87.1% | 89.7% | 25 |
| densa_128 | 88.3% | 91.2% | 28 |
| densa_256_128 | 89.1% | 93.4% | 30 |
| cnn_bonus | 91.8% | 96.2% | 32 |

![Curvas simuladas](imagens/curvas_aprendizado_simuladas.png)

## Teste simulado
Baseline: 84,1%; CNN: 91,4%. Seleção hipotética pela validação.

A cada 1.000 produtos fotografados, a rede sugere a categoria correta em 914 casos (o modelo simples acerta 841): são 73 erros a menos por 1.000 produtos (46% menos erros que o baseline), no cenário simulado.

![Matriz simulada](imagens/matriz_confusao_simulada.png)

## Produto
O notebook implementa salvamento e recarga do modelo, função classificar_roupa e painel interativo por índice. Não foi executado; não existe arquivo de pesos treinados nem captura real. Exemplos ilustrativos: índice 0, Bota 98%, Tênis 1%, Sandália 1%; índice 7, Camisa 72%, Camiseta 20%, Pulôver 8% (categorias e probabilidades hipotéticas).

## Execução futura
Abra atividade_pratica_4.ipynb no Colab e execute todas as células para obter métricas reais, modelo .keras e gráficos. Substitua a simulação pelos resultados reais se exigido.

## Documentação
[Model Card](MODEL_CARD.md). [Experimentos simulados](experimentos_simulados.csv).

## Uso de IA
ChatGPT: revisão estática, documentação e resultados ilustrativos.
