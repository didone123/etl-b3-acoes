# 📈 ETL B3 — Análise de Ações com IA Generativa

Projeto de portfólio desenvolvido no bootcamp da **DIO**, inspirado no desafio Santander Dev Week 2023.

## 📌 Sobre

Pipeline ETL aplicado ao mercado financeiro brasileiro (B3), usando IA Generativa para gerar recomendações simuladas de investimento.

| Etapa | Ferramenta | O que faz |
|---|---|---|
| **E**xtração | `yfinance` | Coleta dados reais da B3 |
| **T**ransformação | `Groq (LLaMA 3.3)` | IA gera recomendação simulada |
| **L**oading | `json` | Salva resultado acumulado por data |

## 🚀 Como executar

1. Instale as dependências:
```bash
pip install yfinance groq pandas
```

2. Gere sua chave gratuita em [console.groq.com/keys](https://console.groq.com/keys) e cole no notebook:
```python
groq_api_key = 'sua_chave_aqui'
```

3. Execute o notebook `Projeto_IA_generativa_mensagem.ipynb` no Google Colab ou Jupyter.

## 🛠️ Tecnologias

- **yfinance** — dados reais do Yahoo Finance
- **Groq + LLaMA 3.3** — IA generativa gratuita
- **pandas** — manipulação dos dados

## ⚠️ Disclaimer

As recomendações são **simuladas e educacionais**, não constituem aconselhamento financeiro real.
