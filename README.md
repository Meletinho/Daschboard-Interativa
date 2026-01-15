# 📊 Dashboard de Salários na Área de Dados

Este projeto consiste em um dashboard interativo desenvolvido em **Python** utilizando a biblioteca **Streamlit**. O objetivo é analisar e visualizar dados salariais de profissionais da área de dados (Data Science, Data Engineering, Analytics, etc.) ao redor do mundo, permitindo filtrar por ano, senioridade, tipo de contrato e tamanho da empresa.

## 🚀 Funcionalidades

O painel oferece uma visão geral e detalhada através de:

* **Filtros Dinâmicos (Sidebar):**
    * Ano de referência.
    * Nível de Senioridade (Júnior, Pleno, Sênior, Executivo).
    * Tipo de Contrato (Tempo integral, Freelance, etc.).
    * Tamanho da Empresa (Pequena, Média, Grande).
* **KPIs (Métricas Principais):**
    * Média Salarial (em USD).
    * Salário Máximo registrado.
    * Total de registros filtrados.
    * Cargo mais frequente na seleção.
* **Visualizações Gráficas (Plotly):**
    * 🏆 **Top 10 Cargos:** Gráfico de barras com as maiores médias salariais.
    * 💰 **Distribuição Salarial:** Histograma mostrando a frequência das faixas salariais.
    * 🏠 **Modelo de Trabalho:** Gráfico de pizza comparando trabalho remoto, presencial e híbrido.
    * 🌍 **Mapa Global:** Mapa coroplético mostrando a média salarial de Cientistas de Dados por país.
* **Tabela de Dados:** Visualização da base de dados bruta conforme os filtros aplicados.

## 🛠️ Tecnologias Utilizadas

* [Python](https://www.python.org/)
* [Streamlit](https://streamlit.io/) (Interface Web e Dashboard)
* [Pandas](https://pandas.pydata.org/) (Manipulação de Dados)
* [Plotly Express](https://plotly.com/python/plotly-express/) (Gráficos Interativos)

## 📂 Dados

Os dados são carregados diretamente de um repositório remoto via CSV:
`https://raw.githubusercontent.com/vqrca/dashboard_salarios_dados/refs/heads/main/dados-imersao-final.csv`

## ⚙️ Como Executar o Projeto Localmente

Siga os passos abaixo para rodar o dashboard na sua máquina.

### Pré-requisitos

Certifique-se de ter o **Python** instalado. Em seguida, instale as bibliotecas necessárias.

1. **Clone o repositório (ou baixe o arquivo `.py`):**
   ```bash
   git clone <link-do-seu-repositorio>
   cd nome-do-projeto
