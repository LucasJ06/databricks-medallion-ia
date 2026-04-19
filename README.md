# 🛒 E-commerce Data Architecture & AI Agent

## 📖 Sobre o Projeto
Este repositório contém um projeto completo de Engenharia de Dados construído no **Databricks**. O objetivo foi simular o fluxo de dados de um E-commerce, desde a ingestão de dados brutos até a disponibilização de insights de negócios através de Inteligência Artificial.

A arquitetura foi construída baseada no modelo **Medallion** (Bronze, Silver e Gold) e governada pelo **Unity Catalog**. 

O grande diferencial deste projeto é a camada de consumo, que utiliza IA para democratizar o acesso aos dados através de duas frentes:
1. **Databricks Genie:** Para análises ad-hoc e gráficos em linguagem natural internamente.
2. **Telegram Bot:** Um agente construído em Python conectado via API, permitindo consultar o faturamento diretamente pelo celular.

---

## 🚀 Tecnologias e Ferramentas Utilizadas
* **Plataforma de Dados:** Databricks
* **Linguagens:** PySpark, SQL, Python
* **Governança:** Unity Catalog
* **Inteligência de Dados:** Databricks Genie Spaces
* **Bibliotecas Externas:** `Faker` (geração de dados sintéticos) e `pyTelegramBotAPI` (integração com Telegram).

---

## 🏗️ Arquitetura de Dados (Medallion)

A jornada dos dados foi dividida em três camadas dentro do catálogo `ecommerce_ia`:

* 🥉 **Camada Bronze (`bronze`):** Ingestão de dados brutos e sem tratamento de Clientes, Produtos e Vendas (gerados via Faker).
* 🥈 **Camada Silver (`silver`):** Refinamento dos dados. Aqui foram aplicados filtros de negócio (ex: apenas produtos da categoria "Livros" e pedidos com status "concluido") e padronização de strings.
* 🥇 **Camada Gold (`gold`):** Criação da *One Big Table* (`vendas_analiticas`), consolidando as informações em um modelo analítico otimizado. Foram adicionados metadados e dicionários de dados nas colunas para otimizar a interpretação da IA (Genie).

---

## 🤖 Agente no Telegram
Um script em Python utiliza a biblioteca `telebot` e o `SparkSession` para manter um bot ativo no Telegram. Ele recebe comandos do usuário (ex: digitar a sigla de um estado brasileiro), realiza uma query SQL na camada Gold em tempo real e devolve o cálculo do faturamento total formatado em moeda (R$).

> **Nota de Segurança:** O token de acesso da API do Telegram foi omitido do código-fonte público por questões de segurança.

---

## 📸 Demonstração
*(Dica: Suba prints da tela do seu Databricks Genie respondendo com gráficos e do seu Bot no Telegram funcionando, e coloque os links das imagens aqui para ilustrar seu projeto!)*
