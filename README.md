# pos_puc_mvps

Este repositório contém os MVPs desenvolvidos durante a minha pós-graduação na PUC-Rio.

## Machine Learning

- MVP_Previsao_Acoes.ipynb

## Engenharia de Dados

- MVP_ANAC_VRA.ipynb
- MVP_Operacao_Aerea.ipynb (semelhante ao MVP_ANAC_VRA.ipynb, porém com os outputs e sem a conexão nativa do Databricks)
- baixar_vra_anac.py
- MVP_Operacao_Aerea.pdf

## Análise de Dados e Boas Práticas — ENEM 2023

**Tema:** desempenho no ENEM 2023 e sua relação com renda familiar, tipo de escola, acesso à internet e estado (hipóteses H1 a H4).

**Arquivos**

| Arquivo | Conteúdo |
|---|---|
| MVP_ENEM.ipynb | Notebook do MVP: análise exploratória, pré-processamento e conclusões |
| enem_2023_amostra_BR_parte1.csv.gz a parte5.csv.gz | Amostra aleatória nacional de 1.966.978 participantes (cerca de 50% dos inscritos), 68 colunas |

**Fonte dos dados:** Microdados do ENEM 2023, INEP (dados públicos): https://www.gov.br/inep/pt-br/acesso-a-informacao/dados-abertos/microdados/enem

**Como executar**

1. Abra o notebook no Google Colab: https://colab.research.google.com/github/Emanuel-Aranha/pos_puc_mvps/blob/main/MVP_ENEM.ipynb
2. Use Ambiente de execução → Executar tudo.
3. O notebook lê as 5 partes da amostra direto deste repositório (URLs raw), sem arquivos locais nem credenciais.

**Dependências:** Python 3, numpy, pandas, matplotlib, seaborn e scipy, já disponíveis no Colab (as versões são impressas na seção 3 do notebook).
