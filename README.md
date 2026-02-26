# 🍕 Pizza Price Predictor

Aplicação simples de Machine Learning que prevê o preço de uma pizza com base no seu diâmetro utilizando **Regressão Linear**.

---

##  Sobre o Projeto

Este projeto utiliza um modelo de **Linear Regression (Scikit-Learn)** para aprender a relação entre:

-  Diâmetro da pizza
-  Preço da pizza

---

##  Dataset

Arquivo: `pizzas.csv`

| Diâmetro (cm) | Preço (R$) |
|---------------|------------|
| 20            | 50         |
| 30            | 75         |
| 40            | 100        |

---

## 🛠 Tecnologias

- Python 3.11
- Pandas
- Scikit-Learn
- Streamlit
- Poetry

---

##  Como Executar

```bash
poetry install
poetry run streamlit run app.py