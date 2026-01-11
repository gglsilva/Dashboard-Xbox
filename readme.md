# 📊 Dashboard de Vendas – Xbox Game Pass

Este projeto consiste em um **dashboard interativo de vendas do Xbox Game Pass**, desenvolvido para fins **educacionais, analíticos e demonstrativos**, utilizando **dados fictícios**. O objetivo é analisar o desempenho de vendas ao longo do tempo, permitindo visualizações **mensais, trimestrais e anuais**.

---

## 🎯 Objetivo do Projeto

O dashboard foi criado para:

* Analisar a evolução das vendas do **Xbox Game Pass** ao longo de 2025
* Comparar períodos (mês, trimestre e ano)
* Identificar tendências de crescimento ou queda
* Servir como base para estudos de **BI, Excel, Power BI ou Data Analytics**

---

## 🧩 Tecnologias Utilizadas

* **Microsoft Excel (versão Web)**
* Tabelas estruturadas
* Tabelas Dinâmicas
* Gráficos dinâmicos

> ⚠️ O projeto foi pensado para funcionar **integralmente no Excel Online**, respeitando suas limitações.

---

## 🗂️ Estrutura do Projeto

```
📁 dashboard-xbox-game-pass
 ├── 📄 README.md
 ├── 📊 vendas_xbox_game_pass.xlsx
 └── 📈 dashboard (aba no Excel)
```

---

## 📑 Dados Utilizados

Os dados são **100% fictícios** e foram criados apenas para simulação.

### 📋 Campos da Base de Dados

| Coluna         | Descrição                             |
| -------------- | ------------------------------------- |
| Data           | Data da venda                         |
| Plano          | Tipo do plano (Ultimate, PC, Console) |
| Região         | Região da venda                       |
| Quantidade     | Assinaturas vendidas                  |
| Valor Unitário | Preço da assinatura (R$)              |
| Valor Total    | Quantidade × Valor Unitário           |
| Ano            | Ano da venda (coluna auxiliar)        |
| Mês            | Mês da venda                          |
| Trimestre      | Trimestre da venda                    |

### 📌 Observações

* Datas abrangem todo o **ano de 2025**
* Valores simulam preços reais de mercado
* Colunas auxiliares foram necessárias devido às limitações do Excel Web

---

## 🔄 Preparação dos Dados

1. Os dados foram organizados no formato **tabular (base limpa)**
2. A base foi convertida em **Tabela do Excel** (`Ctrl + T`)
3. Foram adicionadas colunas auxiliares:

```text
Ano        → =ANO(Data)
Mês        → =TEXTO(Data;"mmmm")
Trimestre  → ="T"&ARREDONDAR.PARA.CIMA(MÊS(Data)/3;0)
```

---

## 📊 Construção do Dashboard

### 1️⃣ Tabela Dinâmica

* Linhas: Mês / Trimestre / Ano
* Valores: Soma de Valor Total
* Filtros: Plano e Região

### 2️⃣ Gráficos

* 📈 Gráfico de Linhas → Evolução das vendas
* 📊 Gráfico de Colunas → Comparação entre períodos

Os gráficos estão **diretamente conectados às Tabelas Dinâmicas**, permitindo atualização automática ao alterar filtros.

---

## 🎛️ Interatividade

O dashboard permite:

* Filtrar por **Ano**
* Alternar entre **visão mensal, trimestral e anual**
* Comparar planos do Game Pass
* Visualizar totais e tendências

---

## ▶️ Como Reproduzir o Projeto

### Pré-requisitos

* Conta Microsoft
* Acesso ao **Excel Online**

### Passo a Passo

1. Baixe ou clone este repositório
2. Abra o arquivo `vendas_xbox_game_pass.xlsx` no Excel Web
3. Navegue até a aba **Dashboard**
4. Utilize os filtros para explorar os dados

---

## 🚀 Possíveis Evoluções

* Migração para **Power BI**
* Inclusão de KPIs (Ticket Médio, Crescimento %)
* Dashboard responsivo
* Integração com dados reais via API

---

## ⚠️ Aviso Legal

Este projeto **não possui vínculo com a Microsoft ou Xbox**.
Todos os dados são **fictícios** e utilizados apenas para fins educacionais.

---

## 👨‍💻 Autor

Projeto desenvolvido para fins de estudo em **Análise de Dados e Business Intelligence**.

---

⭐ Se este projeto te ajudou, sinta-se à vontade para adaptá-lo ou expandi-lo!

