---
layout: post
title: "Excluindo alunos com JDBC em Java"
date: 2026-12-05
lang: pt-BR
translation_id: excluindo-alunos-jdbc-java
permalink: /excluindo-alunos-jdbc-java/
share_text: >-
  O exemplo do livro usa Statement.executeUpdate para excluir todos os registros da tabela aluno.
---

Depois de inserir, listar e alterar alunos, o programa `DBExemplo` do livro exclui **todos** os registros da tabela `aluno`, no banco PostgreSQL `academico`. A variável `s` do trecho abaixo é um `Statement` criado a partir da conexão JDBC. O código original usa `executeUpdate`, método que devolve o número de linhas afetadas:

```java
IO.println("Apagando todos os alunos..."); 
s.executeUpdate("delete from aluno");
```

O comando executado é exatamente este:

```sql
delete from aluno
```

Como não há cláusula `WHERE`, a exclusão alcança todas as linhas da tabela, não apenas um aluno. A tabela continua existindo; o que se apaga são os registros. No programa completo, o `Statement` e a conexão são fechados explicitamente no final.

Uma alteração proposta nos exercícios do livro é excluir um aluno específico em vez de todos. Para isso, a operação teria de selecionar o registro pela matrícula. Essa mudança **não faz parte do código do exemplo acima**.

---

*Este artigo adapta conteúdo do livro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
