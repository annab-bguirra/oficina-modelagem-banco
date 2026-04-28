# oficina-modelagem-banco
# 🔧 Sistema de Oficina Mecânica - Modelo Conceitual

Projeto desenvolvido como parte dos desafios da DIO, com foco na criação de um esquema conceitual para um sistema de gerenciamento de ordens de serviço em uma oficina mecânica.

---

## 🎯 Objetivo

Criar um modelo conceitual completo para representar o funcionamento de uma oficina mecânica, considerando clientes, veículos, mecânicos, equipes e ordens de serviço.

---

## 📖 Contexto do Problema

Clientes levam veículos à oficina para manutenção ou revisão. Cada veículo é analisado por uma equipe de mecânicos, que define os serviços a serem realizados e gera uma Ordem de Serviço (OS).

O valor total da OS é composto por:

* Serviços executados (com base em tabela de mão de obra)
* Peças utilizadas

A execução dos serviços depende da autorização do cliente.

---

## 🧠 Regras de Negócio

* Um cliente pode possuir vários veículos
* Um veículo pertence a apenas um cliente
* Um veículo pode ter várias ordens de serviço
* Cada OS é associada a uma equipe de mecânicos
* Uma equipe possui vários mecânicos
* Mecânicos possuem especialidades
* A OS deve ser autorizada pelo cliente antes da execução
* O valor da OS é calculado com base em serviços e peças
* Cada OS possui status (Ex: Aberta, Em execução, Concluída)

---

## 🏗️ Entidades e Atributos

### 👤 Cliente

* id_cliente (PK)
* nome
* telefone

### 🚗 Veículo

* id_veiculo (PK)
* placa
* modelo
* id_cliente (FK)

### 👨‍🔧 Mecânico

* id_mecanico (PK)
* nome
* endereço
* especialidade

### 👥 Equipe

* id_equipe (PK)

### 🔗 Equipe_Mecânico

* id_equipe (FK)
* id_mecanico (FK)

### 📄 Ordem de Serviço (OS)

* id_os (PK)
* data_emissao
* data_conclusao
* status
* valor_total
* autorizado (boolean)
* id_veiculo (FK)
* id_equipe (FK)

### 🛠️ Serviço

* id_servico (PK)
* descricao
* valor_mao_obra

### 🔩 Peça

* id_peca (PK)
* nome
* valor

### 🔗 OS_Serviço

* id_os (FK)
* id_servico (FK)
* quantidade

### 🔗 OS_Peça

* id_os (FK)
* id_peca (FK)
* quantidade

---

## 🔗 Relacionamentos

* Cliente **1:N** Veículo
* Veículo **1:N** Ordem de Serviço
* Equipe **N:N** Mecânico
* Ordem de Serviço **1:N** Serviço
* Ordem de Serviço **1:N** Peça

---

## 📊 Diagrama Conceitual (resumo)

```
Cliente ───< Veículo ───< Ordem de Serviço >─── Equipe ───< Mecânico
                                │
                                ├──< Serviço
                                └──< Peça
```

---

## 💻 Tecnologias Utilizadas

* Modelagem de Dados
* Banco de Dados Relacional
* Ferramentas sugeridas:

  * MySQL Workbench
  * Draw.io
  * DB Designer

---

## 📈 Melhorias Futuras

* Histórico de status da OS
* Cadastro de fornecedores de peças
* Controle de estoque
* Sistema de agendamento

---

## 👩‍💻 Autor

Desenvolvido por **Anna Beatriz** 🚀

[LinkedIn](#) | [GitHub](#)

---

## 🏆 Conclusão

Este projeto demonstra a capacidade de análise e modelagem de sistemas reais, aplicando boas práticas de banco de dados e organização de entidades e relacionamentos.

---

💡 *"Um bom sistema começa com um bom modelo."*
