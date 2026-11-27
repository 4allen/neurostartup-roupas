# Model Card — Classificador de Categoria de Roupas (NeuroStartup)

> **Cenário simulado: nenhum modelo foi treinado ou avaliado.**

- **Uso pretendido:** sugerir automaticamente a categoria (entre 10 tipos de peças) de um produto de moda a partir da foto, para agilizar o cadastro em um marketplace. A sugestão deve ser **confirmada pelo vendedor** quando a confiança for baixa.
- **Não usar para:**
  - tomar decisões automáticas, sem revisão humana, de **remover/bloquear anúncios ou punir vendedores**;
  - classificar **pessoas, corpos ou estilo de pessoas** (o modelo só vê peças de roupa isoladas);
  - fotos reais de celular sem tratamento prévio (foi treinado com imagens 28×28, cinza, fundo preto, peça centralizada);
  - categorias fora das 10 listadas (ex.: relógios, óculos, roupas íntimas);
  - fins de fiscalização, tributação ou qualquer decisão com consequência legal.
- **Dados:** Fashion-MNIST (Zalando, 2017) — 70.000 imagens 28×28 em tons de cinza, 10 categorias. Divisão: 48.000 treino, 12.000 validação e 10.000 teste (cofre, avaliado uma única vez).
- **Modelo:** CNN (cnn_bonus), 24.842 parâmetros, seleção hipotética, configurado para Adam e early stopping; todas as tentativas estão em `experimentos_simulados.csv`.
- **Como medir se está bom:** acurácia no teste (classes balanceadas), acerto por categoria, matriz de confusão e comparação com um baseline simples (regressão logística).
- **Desempenho no teste:** CNN 91,4% × baseline 84,1% (simulados). Pior classe: Camisa (74%); confusão mais comum: Camisa como Camiseta (156 casos simulados)..
- **Limitações:**
  - imagens simplificadas (28×28, cinza) — não representam fotos reais de vendedores;
  - confunde peças parecidas (camiseta, camisa, pulôver, casaco);
  - **confiança ≠ certeza**: o percentual mostrado pode estar alto e a previsão errada;
  - dados de 2017 e de uma única marca: estilos mudam e o modelo não conhece a moda brasileira atual;
  - antes de ir para produção: re-treinar com fotos reais, monitorar o desempenho e rever periodicamente.
