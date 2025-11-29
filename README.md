# 📚 Sistema de Banco de Dados - Livraria Saber

Este repositório contém o projeto lógico e a implementação física de um banco de dados relacional para a **Livraria Saber**, um estabelecimento que comercializa Livros e artigos de Papelaria.

O projeto foi desenvolvido como parte da disciplina de **Modelagem de Banco de Dados**, aplicando conceitos de normalização, integridade referencial e manipulação de dados via SQL.

## 📋 Sobre o Projeto

O objetivo principal foi criar uma estrutura robusta para gerenciar as operações de venda e estoque da livraria. O grande desafio deste projeto foi modelar um cenário onde existem dois tipos distintos de produtos (**Livros** e **Papelaria**) que compartilham o processo de venda, mas possuem atributos e regras de negócio diferentes.

### Principais Funcionalidades:
* **Gestão de Produtos Híbrida:** Separação lógica entre Livros (com ISBN, Autores, Editoras) e Papelaria (com Marca, Fornecedores).
* **Controle de Vendas:** Registro de vendas vinculadas a Clientes e Vendedores, com cálculo de valores e histórico.
* **Gestão de Estoque:** Controle de quantidade disponível para ambos os tipos de produtos.
* **Integridade de Dados:** Uso de Chaves Estrangeiras (FK) e Constraints (como Check Constraints para preços e validação XOR em itens de venda) para garantir a consistência das informações.

## 🛠️ Tecnologias Utilizadas

* **Linguagem:** SQL (Structured Query Language)
* **SGBD:** MySQL 8.0
* **Ferramentas:** MySQL Workbench / VS Code
* **Conceitos:** Modelagem DER, Normalização (até 3FN), DDL e DML.

## 🗂️ Estrutura do Banco de Dados

O banco de dados `livraria_saber` é composto pelas seguintes tabelas principais:

### 1. Pessoas e Agentes
* `cliente`: Dados cadastrais dos clientes (CPF único).
* `vendedor`: Equipe de vendas e cálculo de comissões.
* `autor`: Autores dos livros.
* `fornecedor`: Empresas que fornecem itens de papelaria.
* `editora`: Editoras responsáveis pela publicação dos livros.

### 2. Produtos
* `livro`: Título, ISBN, preço e vínculo com Editora.
* `livro_autor`: Tabela associativa (N:N) ligando livros aos seus autores.
* `papelaria`: Itens de escritório/escolar vinculados a Fornecedores.

### 3. Operações
* `venda`: Cabeçalho da transação (Data, Cliente, Vendedor, Total).
* `item_venda`: Detalhes da venda. **Destaque:** Esta tabela resolve o relacionamento N:N entre Vendas e Produtos, permitindo registrar tanto livros quanto itens de papelaria na mesma estrutura através de chaves estrangeiras opcionais e validação lógica.

## 🚀 Como Executar o Projeto

### Pré-requisitos
* Ter o **MySQL Server** instalado.
* Ter um cliente SQL (MySQL Workbench, DBeaver ou terminal).

### Passo a Passo

1.  **Clone o repositório:**
    ```bash
    git clone [https://github.com/letyxlira/Sistema-de-Banco-de-Dados.git](https://github.com/letyxlira/Sistema-de-Banco-de-Dados.git)
    ```

2.  **Importe o Script SQL:**
    O arquivo `Livraria_s.sql` contém toda a estrutura (DDL) e dados iniciais (DML).

    **Via terminal:**
    ```bash
    mysql -u seu_usuario -p < Livraria_s.sql
    ```

    **Via MySQL Workbench:**
    * Abra o Workbench.
    * Vá em `File` > `Open SQL Script`.
    * Selecione o arquivo `Livraria_s.sql`.
    * Execute o script (ícone do raio ⚡).

3.  **Teste a Instalação:**
    Execute uma consulta simples para verificar os dados:
    ```sql
    USE livraria_saber;
    SELECT * FROM livro;
    ```

## 📊 Consultas de Exemplo

Aqui estão alguns exemplos do que é possível extrair deste banco de dados:

**1. Relatório de Vendas por Cliente:**
```sql
SELECT c.nome AS Cliente, v.data_venda, v.valor_total
FROM venda v
JOIN cliente c ON v.id_cliente = c.id_cliente;
```

**2. Listar Livros e seus Autores:**
```sql
SELECT l.titulo, a.nome AS Autor
FROM livro l
JOIN livro_autor la ON l.id_livro = la.id_livro
JOIN autor a ON la.id_autor = a.id_autor;
```

✒️ Autor
Letycia L. Barbosa - Modelagem e Implementação

Projeto desenvolvido para a Atividade Prática de Banco de Dados.
