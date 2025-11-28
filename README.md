# 💰 Projeto ETL de Finanças: Limpeza e Padronização de Dados de Mercado com Pandas

Este projeto demonstra habilidades fundamentais de **Extração, Transformação e Carga (ETL)** e **Tratamento de Dados Faltantes** utilizando a biblioteca **Pandas** no Python. O objetivo foi transformar um dataset simulado de mercado de ações (conhecido por ser "sujo") em um conjunto de dados limpo e confiável para análise de séries temporais.

## 🛠️ Habilidades e Ferramentas Utilizadas

* **Python:** Linguagem principal para o processo de ETL.
* **Pandas:** Manipulação de dados, tratamento de *missing values* e conversão de tipos.
* **Tratamento de Dados Faltantes (Missing Values):**
    * **Imputação Numérica:** Preenchimento de `NaN` na coluna `Volume` usando a **Média**.
    * **Remoção Seletiva:** Uso de `df.dropna()` para remover linhas com dados **críticos** ausentes (`Date` e `Close_Price`), priorizando a **integridade** do dataset.
* **Padronização de Dados:** Conversão de formatos inconsistentes (`object` -> `float`, `object` -> `datetime`) e padronização de texto (`.str.upper()`).

* ## ⚙️ Processo de Transformação (ETL - Fase T)

O dataset inicial continha 5 tipos principais de "sujeira" que foram resolvidos de forma programática:

| Coluna | Problema Inicial | Solução Aplicada | Função/Método |
| :--- | :--- | :--- | :--- |
| **Close_Price** | Caracteres não-numéricos (`$`) e tipo `object`. | Remoção do cifrão e conversão para `float64`. | `.str.replace()` e `.astype(float)` |
| **Date** | Formatos de data inconsistentes e valores nulos (`NaT`). | Conversão de formatos misturados e remoção de linhas sem data (dado crítico). | `pd.to_datetime()` e `.dropna(subset=['Date'])` |
| **Volume** | Valores ausentes (`NaN`). | **Imputação** preenchendo os `NaN` com a **média** da coluna. | `.mean()` e `.fillna()` |
| **Ticker** | Inconsistência de caixa (`aapl` vs `AAPL`). | Padronização de todos os textos para caixa alta. | `.str.upper()` |
| **Sentiment** | Inconsistência de caixa e `NaN`. | Padronização para caixa alta e imputação categórica de `NaN` para 'UNKNOWN'. | `.fillna('UNKNOWN')` e `.str.upper()` |

*** 

## 📂 Estrutura do Repositório

* `etl_financeiro.ipynb`: O Jupyter Notebook completo com todo o código de ETL e a documentação passo a passo.
* `market_data_dirty.csv`: O dataset bruto simulado.
* `market_data_CLEAN.csv`: **O Resultado Final:** O dataset limpo e pronto para consumo em qualquer ferramenta de BI/Análise.
