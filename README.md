# Customer Churn Prediction

Modelo de rede neural com TensorFlow/Keras para prever o cancelamento de clientes (*churn*) a partir de um dataset tabular em CSV.

## Dataset

Coloque o arquivo `customer_churn.csv` no diretório a partir do qual o script será executado (por exemplo, na raiz do repositório). O dataset deve conter uma coluna `Churn` indicando se o cliente cancelou (0/1 ou True/False) e as demais colunas como features.

## Como executar

```bash
pip install -r requirements.txt
python src/app.py
```
