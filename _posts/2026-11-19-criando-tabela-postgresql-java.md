---
layout: post
title: "Criando a tabela de alunos no PostgreSQL"
date: 2026-12-04
lang: pt-BR
translation_id: criando-tabela-postgresql-java
permalink: /criando-tabela-postgresql-java/
share_text: >-
  O banco academico e a tabela aluno do exemplo do livro, criados por SQL local em vez de usar a interface do pgAdmin.
---

O exemplo de acesso a dados do livro usa o PostgreSQL e uma base de dados chamada `academico`. A tabela `aluno` tem duas colunas obrigatórias: `matricula`, um inteiro que identifica unicamente cada aluno, e `nome`, uma cadeia de caracteres de até 100 posições. A matrícula é a chave primária.

Para preparar esse mesmo banco **sem usar a interface do pgAdmin**, execute no PostgreSQL local, conectado a um banco administrativo:

```sql
CREATE DATABASE academico;
```

Em seguida, conecte-se ao banco `academico` e execute:

```sql
CREATE TABLE aluno (
    matricula INTEGER PRIMARY KEY,
    nome VARCHAR(100) NOT NULL
);
```

A restrição `PRIMARY KEY` impede matrículas nulas ou repetidas. `NOT NULL` exige um nome para cada aluno. Os nomes do banco, da tabela e das colunas são os usados pelo programa `DBExemplo` do livro: `academico`, `aluno`, `matricula` e `nome`.

Para acessar esse banco pelo programa Java, o servidor PostgreSQL precisa estar ativo em `localhost` na porta `5432`, e o driver JDBC do PostgreSQL deve estar disponível ao projeto. O exemplo do livro usa o usuário `postgres` e a senha `postgres`. Caso a instalação local tenha outra senha, ajuste a configuração do PostgreSQL para reproduzir esses valores do exemplo.

---

*Este artigo adapta conteúdo do livro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
