---
layout: post
title: "Listando alunos com ResultSet em Java"
date: 2026-11-19
lang: pt-BR
translation_id: consultando-alunos-resultset-java
permalink: /consultando-alunos-resultset-java/
share_text: >-
  O exemplo do livro usa Statement e ResultSet para listar alunos por matrícula, com next, getInt e getString.
---

No exemplo do livro, a consulta à tabela `aluno` do banco PostgreSQL `academico` usa duas interfaces JDBC. `Statement` representa a sentença SQL; `ResultSet` representa as linhas devolvidas por `executeQuery`. A tabela tem as colunas `matricula` (inteiro) e `nome` (texto).

O trecho abaixo pertence ao método `main` de `DBExemplo`. A variável `c` é uma `Connection` já aberta para esse banco. O código cria a sentença, executa a consulta e mostra os alunos:

```java
IO.println("Listando os alunos..."); 
var s = c.createStatement();      
var rs = s.executeQuery(
    "select * from aluno order by matricula");
while (rs.next()) 
    IO.println(rs.getInt("matricula") + " - " + 
        rs.getString("nome")); 

```

O cursor do `ResultSet` começa antes da primeira linha. Cada chamada a `next()` avança uma linha e devolve `true` enquanto houver resultados. Para a linha atual, `getInt("matricula")` obtém a matrícula e `getString("nome")` obtém o nome. O `ORDER BY matricula` define a ordem da listagem.

Se os alunos inseridos forem 1 — Maria, 2 — Pedro e 3 — João, o programa mostra essas três linhas nessa ordem. No programa completo do livro, o `ResultSet`, o `Statement` e a conexão são fechados explicitamente depois das operações.

---

*Este artigo adapta conteúdo do livro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
