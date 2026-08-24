# ClearBank - Análise Financeira com Python

Projeto desenvolvido para a análise e processamento de transações bancárias utilizando Python e módulos nativos da linguagem.

O notebook realiza a leitura de um arquivo CSV, valida e limpa os dados, remove registros duplicados, calcula métricas financeiras mensais, identifica transações potencialmente suspeitas e gera um relatório em formato JSON.

## Funcionalidades

* Leitura de arquivos CSV utilizando `csv.DictReader`
* Validação e limpeza das transações
* Tratamento de dados inválidos
* Remoção de transações duplicadas
* Conversão e análise de datas com `datetime`
* Agrupamento das transações por mês
* Cálculo de métricas financeiras:

  * Quantidade de transações
  * Total de créditos
  * Total de débitos
  * Saldo mensal
  * Média por transação
  * Maior e menor valor
* Identificação de transações suspeitas acima de `R$ 10.000,00`
* Exibição de relatório formatado
* Exportação dos resultados para `relatorio.json`

## Estrutura do projeto

```text
clearbank-analise/
├── desafio-final.ipynb
├── transacoes.csv
├── relatorio.json
└── README.md
```

## Como executar

1. Abra o arquivo `desafio-final.ipynb` no Google Colab ou em um ambiente Jupyter Notebook.
2. Certifique-se de que o arquivo `transacoes.csv` esteja na mesma pasta do notebook.
3. Execute as células em ordem utilizando **Run All**.
4. Ao final da execução, o relatório será exibido no terminal e o arquivo `relatorio.json` será gerado automaticamente.

## Formato do CSV

O arquivo `transacoes.csv` deve possuir as seguintes colunas:

```text
id,data,cliente_id,tipo,valor,descricao,categoria
```

Onde:

* `id`: identificador numérico da transação
* `data`: data no formato `AAAA-MM-DD`
* `cliente_id`: identificador do cliente
* `tipo`: `credito` ou `debito`
* `valor`: valor positivo da transação
* `descricao`: descrição da transação
* `categoria`: categoria da transação

## Saídas

Ao executar o notebook, são gerados:

* **Relatório no terminal:** apresenta o período analisado, quantidade de transações válidas e inválidas, métricas mensais e transações suspeitas.
* **`relatorio.json`:** contém os resultados completos da análise em formato JSON.

## Tecnologias utilizadas

* Python 3.10+
* `csv`
* `json`
* `datetime`

## Observação

Este projeto utiliza apenas recursos nativos do Python e não depende de `pandas` ou `matplotlib`.
