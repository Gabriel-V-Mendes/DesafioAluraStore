# DesafioAluraStore

# 📊 Análise Estratégica de Vendas - Alura Store

![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Status](https://img.shields.io/badge/Status-Concluído-success)
![Lib](https://img.shields.io/badge/Library-Pandas%20|%20Seaborn-orange)

## 📝 Descrição do Projeto

Este projeto consiste em uma análise exploratória de dados (EDA) para a rede de e-commerce **Alura Store**. O objetivo principal é auxiliar o proprietário, Sr. João, em uma tomada de decisão estratégica: identificar qual das quatro filiais possui o menor desempenho geral para que possa ser vendida, gerando capital para novos investimentos.

A análise baseou-se em métricas fundamentais de varejo, incluindo faturamento, satisfação do cliente (NPS/Avaliação), logística (frete) e mix de produtos.

## 🎯 Objetivos de Negócio

* Consolidar dados de 4 lojas distintas.
* Comparar o faturamento total entre as unidades.
* Analisar a satisfação dos clientes através das avaliações de compra.
* Identificar custos logísticos (frete médio).
* Mapear a distribuição geográfica das vendas.
* **Entregar uma recomendação baseada em dados sobre qual loja vender.**

## 🛠️ Tecnologias Utilizadas

O projeto foi desenvolvido em **Python** utilizando o ambiente **Jupyter Notebook**. As principais bibliotecas aplicadas foram:

* **[Pandas](https://pandas.pydata.org/):** Manipulação, limpeza e agregação de dados (DataFrames).
* **[Matplotlib](https://matplotlib.org/) & [Seaborn](https://seaborn.pydata.org/):** Criação de visualizações estáticas e gráficos estatísticos.

## 📂 Estrutura dos Dados

O dataset é composto por 4 arquivos `.csv` (um por loja), contendo as seguintes variáveis principais:
* `Preço`: Valor da venda.
* `Frete`: Custo de envio.
* `Avaliação da compra`: Nota dada pelo cliente (1-5).
* `Categoria do Produto`: Tipo de item vendido.
* `lat` / `lon`: Coordenadas geográficas da entrega.

## 📊 Metodologia e Análise

O pipeline de análise seguiu os seguintes passos:

1.  **Coleta e Tratamento:** Importação dos dados via URL (GitHub) e unificação em um único Dataset. Conversão de tipos de dados para garantir precisão nos cálculos.
2.  **Análise Financeira:** Cálculo do faturamento bruto por loja.
3.  **Análise de Produto:** Identificação de categorias "bestsellers" e produtos com baixa saída.
4.  **Análise Logística e Qualidade:** Comparação de frete médio e nota média de avaliação.
5.  **Análise Geoespacial:** Plotagem de vendas por latitude/longitude para entender o alcance de cada loja.

## 📈 Resultados e Insights

Principais descobertas extraídas dos dados:

* **Faturamento:** A **Loja 1** apresentou o maior faturamento, enquanto a **Loja 4** obteve o menor desempenho financeiro acumulado.
* **Satisfação:** As Lojas 2 e 3 lideram em avaliações positivas. A Loja 1, apesar do alto volume de vendas, possui a menor média de avaliação, indicando possíveis problemas operacionais.
* **Frete:** A Loja 4 possui o frete mais competitivo (barato), mas isso não foi suficiente para alavancar seu faturamento total.
* **Geografia:** As vendas estão distribuídas nacionalmente, sem uma concentração geográfica que justifique manter uma loja física específica por região.

## 🚀 Conclusão e Recomendação

Com base na análise quantitativa, a recomendação para o Sr. João é a **venda da Loja 4**.

> **Justificativa:** A Loja 4 apresenta o menor faturamento total entre todas as filiais, com uma diferença significativa para a líder. Apesar de ter custos logísticos baixos, ela não gera o volume de receita necessário para superar as outras unidades. A venda desta unidade é a que trará menor impacto negativo no fluxo de caixa total da rede.

---

## 💻 Como executar o projeto

1.  Clone este repositório.
2.  Instale as dependências:
    ```bash
    pip install pandas matplotlib seaborn
    ```
3.  Abra o arquivo `AluraStoreBrasil.ipynb` no Jupyter Notebook ou Google Colab.
4.  Execute as células sequencialmente para visualizar as análises e gráficos.

---
*Desenvolvido por Gabriel V Mendes*
