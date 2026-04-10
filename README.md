# 🎯 R6 Team Analyzer

Ferramenta de inteligência tática para **Rainbow Six Siege**. O sistema realiza a raspagem de dados em tempo real do R6 Tracker para analisar o desempenho de jogadores, mapas e operadores, fornecendo insights estratégicos para banimentos e escolhas durante partidas competitivas.

## 🚀 Funcionalidades

- **🗺️ Análise de Mapas:** Identifica os índices de vitória (Win Rate) do adversário e do seu próprio time para sugerir bans e picks.
- **🎖️ Operadores do Adversário:** Ranking detalhado com Score, Win Rate e KD dos operadores mais usados pelos oponentes.
- **📊 Comparativo:** Visão lado a lado das estatísticas para facilitar o planejamento tático.
- **🔥 Fase dos Jogadores:** Histórico recente de vitórias e derrotas para entender o "momentum" da equipe.

## 🛠️ Tecnologias Utilizadas

- [Python](https://www.python.org/)
- [Streamlit](https://streamlit.io/) (Interface Web)
- [Selenium](https://www.selenium.dev/) / [Undetected Chromedriver](https://github.com/ultrafunkamsterdam/undetected-chromedriver) (Raspagem de Dados)
- [Plotly](https://plotly.com/) & [Echarts](https://echarts.apache.org/) (Gráficos Interativos)

## 📋 Pré-requisitos

- Python 3.8+
- Google Chrome instalado

## 🔧 Instalação

1. Clone o repositório:
```bash
git clone https://github.com/CMFA14/R6-Team-Analyzer.git
```

2. Instale as dependências:
```bash
pip install -r requirements.txt
```

3. Configure os jogadores iniciais no arquivo `config.py`.

## 🏃 Como rodar

Execute o comando abaixo na pasta do projeto:
```bash
streamlit run app.py
```

---
*Desenvolvido para auxiliar equipes de R6 na preparação tática.*
