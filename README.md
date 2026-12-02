# olist_engenharia_dados
Projeto Prático Integrador A3 - Engenharia de Dados: Refatoração Dimensional, Governança de Dados e Persisteência Colunar
# Engenharia de Dados | Modelagem Dimensional e Otimização de Consultas

Projeto prático de Engenharia de Dados aplicado ao *Brazilian E-Commerce Public Dataset by Olist*, com foco na transformação de dados relacionais em uma estrutura analítica, implementação de regras de qualidade e otimização de consultas utilizando armazenamento colunar.

## 🎯 Objetivo do projeto

Atuar como engenheiros de dados seniores, cncebendo e implementando desacoplamento analitico desse ambiente

O projeto contempla três frentes principais:

- *Módulo A: Modelagem Dimensional (Star Schema):* transformação da estrutura relacional em um Star Schema.
- *Módulo B: Qualidade de Dados como Código (Data Quality):* implementação de regras de validação e tratamento de registros.
- *Módulo C: Persistência Colunar & Otimização* utilização de Apache Parquet e comparação de desempenho entre diferentes formatos de armazenamento.


## 🛠️ Tecnologias utilizadas

- Python
- Pandas
- DuckDB
- PyArrow
- SQL
- Apache Parquet
- Google Colab
- Kaggle (Base de Dados)


## 🏗️ Arquitetura e modelagem de dados

A estrutura analítica foi desenvolvida utilizando o modelo dimensional Star Schema, composto por uma tabela fato e quatro dimensões.

*Tabela fato:*
- fato_vendas

*Dimensões:*
- dim_cliente
- dim_produto
- dim_vendedor
- dim_tempo

A granularidade da tabela fato corresponde a um item de pedido, identificado pela chave composta order_id e order_item_id.

*Volume de dados:*

| Estrutura | Registros |
|---|---:|
| Fato de vendas | 112.098 |
| Dimensão cliente | 99.441 |
| Dimensão produto | 32.951 |
| Dimensão vendedor | 3.095 |
| Dimensão tempo | 774 |


## 🔎 Qualidade e governança de dados

Foram implementadas regras de validação utilizando Python e Pandas, contemplando:

- *Completude:* verificação dos campos obrigatórios.
- *Unicidade:* identificação de registros duplicados.
- *Validade:* identificação de valores negativos.
- *Consistência e integridade:* validação dos cálculos e relacionamentos dimensionais.

*Resultado da validação:*

| Situação | Registros |
|---|---:|
| Aprovados | 112.098 |
| Quarentena | 0 |
| Total avaliado | 112.098 |

Todos os registros avaliados foram aprovados pelas regras implementadas.


## ⚡ Persistência e benchmark

Foi realizada uma comparação entre três abordagens:

1. Consultas SQL sobre o modelo relacional.
2. Leitura integral de um arquivo CSV.
3. Leitura seletiva de arquivos Parquet particionados por ano e mês.

Foram desenvolvidas três consultas analíticas, executadas cinco vezes por abordagem, totalizando 45 medições. A mediana foi utilizada para comparação.

### Comparação de armazenamento

| Formato | Tamanho |
|---|---:|
| SQL relacional | 17,01 MB |
| CSV consolidado | 10,77 MB |
| Parquet não particionado | 5,56 MB |
| Parquet particionado | 48,38 MB |

O Parquet não particionado apresentou uma redução de aproximadamente *48,38%* no espaço ocupado em relação ao CSV.

### Comparação de desempenho

Tempos medianos de execução:

| Consulta | CSV | Parquet seletivo | Relacional |
|---|---:|---:|---:|
| Q1 – Vendas e itens | 0,268 s | 0,75 s | 0,260 s |
| Q2 – Contagem de entidades | 0,190 s | 0,126 s | 0,143 s |
| Q3 – Valores e fretes | 0,159 s | 0,88 s | 0,97 s |

O Parquet seletivo apresentou melhor desempenho em duas das três consultas. Na consulta de contagem de entidades, o modelo relacional apresentou o menor tempo.


## 📊 Principais resultados

- Implementação de um modelo dimensional com quatro dimensões.
- Validação de 112.098 registros, sem reprovações nas regras aplicadas.
- Redução de aproximadamente 48,38% no armazenamento com Parquet não particionado em relação ao CSV.
- Melhor desempenho do Parquet seletivo em duas das três consultas analisadas.
- Comparação experimental entre diferentes estratégias de armazenamento e consulta.


## 📚 Fonte dos dados

OLIST – Brazilian E-Commerce Public Dataset by Olist - https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

---


## 👨‍💻 Autores

*Lucas da Silva Barbosa*  
*Juan Alves Pereira*

Projeto desenvolvido para a unidade curricular de Engenharia de Dados — Bacharelado em Ciência de Dados.

Universidade Anhembi Morumbi | 2026
