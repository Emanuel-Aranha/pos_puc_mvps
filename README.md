# pos_puc_mvps
Este repositório contém os MVPs desenvolvidos durante a minha pós graduação na PUC Rio

Para o módulo de machine learning, acesse o MVP_Previsao_Acoes.ipynb.

Para o módulo de Engenharia de Dados, temos os arquivos
 - MVP_ANAC_VRA.ipynb
 - MVP_Operacao_Aerea.ipynb (semelhante ao MVP_ANAC_VRA.ipynb porém com os outputs e sem a conexão nativa do databricks)
 - baixar_vra_anac.py
 - MVP_Operacao_Aerea.pdf

Para o módulo de Análise de Dados e Boas Práticas, temos os arquivos
- MVP_ENEM.ipynb (análise exploratória e pré-processamento dos microdados do ENEM 2023: desempenho, renda familiar e tipo de escola)
- enem_2023_amostra_BR_parte1.csv.gz a enem_2023_amostra_BR_parte5.csv.gz (amostra aleatória nacional de 1.966.978 participantes, cerca de 50% dos inscritos; fonte: INEP, dados públicos)

Para executar o MVP do ENEM, abra o notebook no Google Colab (https://colab.research.google.com/github/Emanuel-Aranha/pos_puc_mvps/blob/main/MVP_ENEM.ipynb) e use Ambiente de execução → Executar tudo. O notebook lê as 5 partes da amostra diretamente deste repositório, e as dependências (numpy, pandas, matplotlib, seaborn, scipy, scikit-learn e statsmodels) já estão disponíveis no Colab.
