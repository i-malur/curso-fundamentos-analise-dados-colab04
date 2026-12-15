# FUNDAMENTOS DE ANÁLISE DE DADOS E INTRODUÇÃO À IA - Qualidade de Dados e Preparação para IA

Projeto desenvolvido durante o curso Fundamentos de Inteligência Artificial e Análise de Dados, do SENAI, com foco na qualidade, limpeza e preparação de dados utilizando Python e Pandas.

A atividade simula o trabalho de uma pessoa analista de dados em uma empresa fictícia de delivery, com o objetivo de identificar inconsistências em uma base de pedidos, aplicar técnicas de tratamento e garantir maior confiabilidade das informações para futuras análises e aplicações de Inteligência Artificial.

## 🎯 Objetivo

Explorar e tratar uma base de dados de pedidos de delivery para identificar problemas de qualidade e aplicar técnicas de preparação dos dados, como:

- Existem registros duplicados na base?
- Há inconsistências na padronização das informações?
- Quais colunas apresentam valores ausentes?
- Como tratar informações incompletas sem comprometer a integridade dos dados?
- Como garantir que a base esteja adequada para análises futuras?

## 🔍 Etapas desenvolvidas

- Exploração dos dados: importação da base, análise de dimensões, colunas e tipos de dados.
- Identificação de inconsistências: investigação de registros duplicados, valores ausentes e problemas de padronização.
- Remoção de duplicatas: identificação e exclusão de registros repetidos.
- Padronização textual: correção de espaços, letras maiúsculas e minúsculas e uniformização de categorias.
- Tratamento de valores ausentes: análise dos campos incompletos e aplicação de estratégias adequadas para preenchimento.
- Preparação dos dados: organização e validação da base após as transformações.
- Exportação: geração de um arquivo CSV com os dados tratados.

## 📊 Principais resultados

O processo de tratamento permitiu melhorar a consistência e a confiabilidade da base de pedidos.

| Indicador | Resultado |
|---|---:|
| Registros iniciais | 1.224 |
| Registros duplicados removidos | 24 |
| Registros após tratamento | 1.200 |
| Duplicatas restantes | 0 |
| Tempos de entrega estimados | 26 |
| Valores de pedidos estimados | 44 |

Além da remoção das duplicatas, foram realizadas padronizações textuais e estratégias de tratamento para os valores ausentes, considerando o contexto de cada informação.

## 🛠️ Tecnologias utilizadas

- Python
- Pandas
- Google Colab
- CSV

## 📚 Principais conceitos praticados

**Qualidade de Dados**

- Identificação de inconsistências.
- Dados duplicados e valores ausentes.
- Padronização de informações.
- Validação e integridade dos dados.

**Pandas**

- Series e DataFrames.
- Leitura de arquivos CSV.
- Inspeção e exploração de dados.
- Remoção de duplicatas com `drop_duplicates()`.
- Identificação de valores ausentes com `isnull()`.
- Tratamento de dados com `fillna()`.
- Manipulação e transformação de colunas.
- Exportação de DataFrames para CSV.

**Preparação para Inteligência Artificial**

- Importância da qualidade dos dados.
- Processo ETL (Extract, Transform, Load).
- Preparação de bases para análises e modelos de IA.
- Tomada de decisões durante o tratamento dos dados.

## 🎓 Sobre o desenvolvimento

Projeto desenvolvido como parte das atividades práticas do curso Fundamentos de Inteligência Artificial e Análise de Dados — SENAI.

O notebook tem finalidade educacional e utiliza uma base de dados de pedidos de delivery para exercitar conceitos fundamentais de qualidade, limpeza e preparação de dados.

## 👩‍💻 Autora

Maria Luiza Fernandes

---

⭐ Projeto desenvolvido para consolidar conhecimentos em Python, Pandas e Qualidade de Dados.
