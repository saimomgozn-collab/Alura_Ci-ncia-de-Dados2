# Alura_Ciencia-de-Dados2
Segundo desafio ciencia de dados

Telecom X - Análise de Evasão de Clientes (Churn)

![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?style=for-the-badge&logo=pandas)
![Status](https://img.shields.io/badge/Status-Concluído-green?style=for-the-badge)

## 📖Sobre o Projeto
Este projeto simula um desafio técnico de Data Science para a empresa fictícia **Telecom X**. O objetivo principal foi atuar como Assistente de Dados para investigar o alto índice de **Churn** (cancelamento de clientes) e identificar padrões que ajudem a equipe de estratégia a reduzir a evasão.

O desafio envolveu desde a conexão com uma API (simulada via JSON) até a geração de insights estratégicos baseados em dados.

##  Objetivos
- **ETL (Extração, Transformação e Carga):** Consumir dados brutos de um arquivo JSON aninhado e estruturá-los.
- **Limpeza de Dados:** Tratar valores nulos, converter tipos de dados (strings para floats) e padronizar textos.
- **Análise Exploratória (EDA):** Investigar o comportamento dos clientes através de visualizações gráficas.
- **Storytelling:** Gerar recomendações de negócio baseadas nos gráficos.

##  Tecnologias Utilizadas
- **Python** (Linguagem principal)
- **Pandas** (Manipulação e tratamento de dados)
- **Matplotlib & Seaborn** (Visualização de dados)
- **Requests & JSON** (Consumo e normalização de dados da API)
- **Google Colab** (Ambiente de desenvolvimento)

##  Principais Insights
Durante a análise exploratória, identificamos os seguintes padrões críticos:

1.  **Tipo de Contrato:** Clientes com contratos **mensais (Month-to-month)** representam a esmagadora maioria dos cancelamentos. Contratos de 1 ou 2 anos possuem fidelidade muito superior.
2.  **Método de Pagamento:** O pagamento via **Cheque Eletrônico (Electronic check)** tem uma correlação forte com a evasão.
3.  **Tempo de Casa (Tenure):** O risco de churn é crítico nos primeiros meses de contrato. Após o primeiro ano, a curva de cancelamento cai drasticamente.
4.  **Mensalidade:** Clientes que cancelam tendem a ter uma **mensalidade média mais alta** do que os clientes fiéis, indicando sensibilidade a preço.

##  Estrutura do Notebook
O projeto foi dividido nas seguintes etapas dentro do Jupyter Notebook:
1.  **Ingestão:** Leitura do JSON bruto via URL.
2.  **Normalização:** Uso de `json_normalize` para transformar dados aninhados em colunas.
3.  **Tratamento:** Correção da coluna `TotalCharges` (conversão de object para float e preenchimento de vazios).
4.  **EDA Categórica:** Análise de Gênero, Contrato e Pagamento.
5.  **EDA Numérica:** Boxplots de Mensalidade e Tempo de Contrato.
6.  **Relatório Final:** Conclusão textual com recomendações.

## 🚀 Como Executar
1. Clone este repositório.
2. Abra o arquivo `.ipynb` no Google Colab ou Jupyter Notebook.
3. Execute todas as células para visualizar a coleta de dados e os gráficos gerados.

---
Desenvolvido por Saimom Goz Siebem como parte de um desafio prático de Data Science.
