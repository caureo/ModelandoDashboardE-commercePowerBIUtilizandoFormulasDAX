# 📊 Projeto Power BI – Modelagem Dimensional com Star Schema (Financial Sample)

## 🎯 Objetivo do Projeto

Este projeto foi realizado com intuito de transformar a tabela original Financial Sample em um modelo dimensional no formato Star Schema, utilizando a linguagem DAX no Power BI.

Para o desafio foi necessário criar tabelas dimensão e uma tabela fato a partir de uma única tabela de origem, aplicando conceitos de:

- Modelagem dimensional
- Organização em esquema estrela (Star Schema)
- Criação de tabelas calculadas com DAX
- Criação de tabela calendário
- Estabelecimento de relacionamentos entre fato e dimensões

Este modelo permite análises eficientes sobre vendas, produtos, descontos e desempenho financeiro.

---

## 🧱 Estrutura do Modelo Dimensional

O modelo foi organizado da seguinte forma:

### 🔹 Tabela Fato

**F_Vendas** – Contém os dados transacionais de vendas:

- Produto
- Units Sold (Quantidade vendida)
- Sale Price (Preço de venda)
- Discount Band (Faixa de desconto)
- Segment (Segmento)
- Country (País)
- Profit (Lucro)
- Date (Data da venda)

Esta tabela representa o evento principal de análise.

---

### 🔹 Tabelas Dimensão

**D_Produtos**
- Product
- Média de unidades vendidas
- Média de valor de vendas
- Valor máximo de vendas
- Valor mínimo de vendas

**D_Descontos**
- Product
- Discount Band
- Discounts

**D_Calendario**
- Date
- Ano
- Mês
- Nome do mês

Estas tabelas fornecem o contexto descritivo para a tabela fato.

---

## ⚙️ Processo de Construção

### 1. Importação dos dados

O dataset Financial Sample foi importado no Power BI Desktop.

A tabela original foi mantida como:

**financials** (backup e fonte de dados)

---

### 2. Criação da dimensão de produtos

Utilizando a função ADDCOLUMNS e VALUES:

```DAX
D_Produtos =
ADDCOLUMNS(
    VALUES('financials'[Product]),
    "Media_Unidades", CALCULATE(AVERAGE('financials'[Units Sold])),
    "Media_Valor_Vendas", CALCULATE(AVERAGE('financials'[Gross Sales])),
    "Max_Valor_Vendas", CALCULATE(MAX('financials'[Gross Sales])),
    "Min_Valor_Vendas", CALCULATE(MIN('financials'[Gross Sales]))
)
```

---

### 3. Criação da tabela fato

```DAX
F_Vendas =
SELECTCOLUMNS(
    'financials',
    "Produto", 'financials'[Product],
    "Units Sold", 'financials'[Units Sold],
    "Sale Price", 'financials'[Sale Price],
    "Discount Band", 'financials'[Discount Band],
    "Segment", 'financials'[Segment],
    "Country", 'financials'[Country],
    "Profit", 'financials'[Profit],
    "Date", 'financials'[Date]
)
```

---

### 4. Criação da dimensão calendário

```DAX
D_Calendario =
CALENDAR(
    MIN('financials'[Date]),
    MAX('financials'[Date])
)
```

Colunas adicionais:

```DAX
Ano = YEAR(D_Calendario[Date])

Mes = FORMAT(D_Calendario[Date], "MMMM")
```

---

## 🔗 Relacionamentos Criados

Relacionamentos do tipo 1:N foram estabelecidos:

- D_Produtos → F_Vendas
- D_Descontos → F_Vendas
- D_Calendario → F_Vendas

Estrutura final no formato Star Schema.

---

## 🧠 Funções DAX Utilizadas e Explicação

### VALUES()
Retorna uma lista de valores únicos de uma coluna.

Utilizado para criar a base das tabelas dimensão.

---

### ADDCOLUMNS()
Adiciona colunas calculadas a uma tabela existente.

Utilizado para adicionar métricas na dimensão de produtos.

---

### CALCULATE()
Altera o contexto de filtro e permite aplicar funções agregadas corretamente.

Utilizado com:

- AVERAGE()
- MAX()
- MIN()

---

### AVERAGE()
Calcula a média de valores numéricos.

---

### MAX() e MIN()
Retornam os valores máximo e mínimo.

---

### SELECTCOLUMNS()
Cria uma nova tabela selecionando colunas específicas.

Utilizado para criar a tabela fato.

---

### CALENDAR()
Cria uma tabela de datas.

Essencial para análises temporais.

---

### YEAR() e FORMAT()
Utilizadas para extrair informações de data.

---

## 📈 Benefícios do Modelo Star Schema

- Melhor performance em consultas
- Estrutura organizada
- Facilita análises e criação de dashboards
- Modelo padrão utilizado em Business Intelligence

---

## 🛠 Ferramentas Utilizadas

- Power BI Desktop
- Linguagem DAX
- Modelagem Dimensional
- GitHub (documentação e versionamento)

---

## 📷 Evidência do Modelo

Inserir imagem do modelo criada no Power BI (Star Schema View)

---

## 📦 Arquivos do Projeto

- Projeto Power BI (.pbix)
- README.md
- Imagem do Star Schema

---

## 💼 Aplicação Profissional

Este projeto demonstra competências em:

- Modelagem de dados
- Business Intelligence
- Power BI
- DAX
- Organização de dados analíticos

Projeto relevante para áreas como:

- Analista de Dados
- BI Analyst
- Data Analyst

---

##  Autor

Bruno Oliveira

Bacharel em Ciências da Computação

Este projeto foi desenvolvido para fins acadêmicos e demonstração de competências em modelagem dimensional com Power BI.
