---
layout: post
title: "Alterando o nome de um aluno com JDBC"
date: 2026-11-19
lang: pt-BR
translation_id: alterando-alunos-jdbc-java
permalink: /alterando-alunos-jdbc-java/
share_text: >-
  O UPDATE do livro troca o nome da aluna de matrícula 1 para Maria da Silva por meio de PreparedStatement.
---

Para alterar um aluno, o exemplo do livro usa um `PreparedStatement` com um comando `UPDATE` na tabela `aluno` do banco PostgreSQL `academico`. A condição `WHERE matricula = ?` escolhe o registro pela chave primária. A variável `c` do trecho é uma conexão JDBC já aberta, e `p` é a variável `PreparedStatement` usada anteriormente no método `main` de `DBExemplo`.

```java
IO.println("Alterando um aluno..."); 
p = c.prepareStatement(
    "update aluno set nome = ? where matricula = ?");
p.setInt(2, 1);
p.setString(1, "Maria da Silva");
p.execute(); 
```

Os parâmetros seguem a ordem dos pontos de interrogação no comando SQL. A posição **1** é o novo nome e a posição **2** é a matrícula. Por isso, o código informa a matrícula com `setInt(2, 1)` e o novo nome com `setString(1, "Maria da Silva")`. `execute()` aplica a alteração.

O livro mostra a sentença SQL equivalente:

```sql
update aluno set nome = 'Maria da Silva' where matricula = 1
```

A alteração transforma o registro `1 - Maria` em `1 - Maria da Silva`. O programa completo lista os alunos novamente após a atualização e fecha as sentenças e a conexão ao final. Se não existir aluno de matrícula 1, o comando não altera nenhuma linha.

---

*Este artigo adapta conteúdo do livro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
