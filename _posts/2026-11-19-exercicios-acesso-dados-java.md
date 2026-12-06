---
layout: post
title: "Exercícios de acesso a dados com Java"
date: 2026-11-19
lang: pt-BR
translation_id: exercicios-acesso-dados-java
permalink: /exercicios-acesso-dados-java/
share_text: >-
  Dez exercícios do livro sobre PostgreSQL, busca e exclusão de alunos, autoincremento, exceções, recursos, métodos e menu.
---

[Ver as respostas comentadas]({{ '/respostas-exercicios-acesso-dados-java/' | relative_url }}).

Os exercícios abaixo usam como base o programa `DBExemplo` do livro. Ele acessa o banco `academico` e a tabela `aluno`, com os campos `matricula` e `nome`, por meio de JDBC. O programa insere, lista, altera e exclui alunos. Faça as seguintes alterações e ampliações:

1. Instale o PostgreSQL ou outro banco relacional de sua escolha e implemente o exemplo, incluindo a criação da base de dados.
2. Altere o programa para buscar alunos pela matrícula.
3. Adicione a possibilidade de excluir um aluno específico, em vez de excluir todos os alunos.
4. Inclua a possibilidade de buscar alunos pelo nome.
5. Altere o programa de modo que a matrícula seja um campo de autoincremento, usando uma *sequence*, por exemplo. Consulte a documentação do SGBD escolhido.
6. Altere o programa para que as exceções sejam tratadas pelo método `main`, em vez de simplesmente lançadas quando ocorrerem.
7. Estude `try` com recursos para não precisar fechar manualmente `Connection`, `Statement`, `PreparedStatement` e `ResultSet`.
8. Separe a listagem de todos os alunos em uma função dentro de `DBExemplo`.
9. Separe as demais funcionalidades em métodos da classe `DBExemplo`.
10. Desenvolva um menu para o usuário escolher as operações da tabela de alunos: inserção, alteração, exclusão, listagem e outras.

Essas são as dez propostas do capítulo. Elas modificam o programa usado como ponto de partida; não são alterações aplicadas ao código original do exemplo.

---

*Este artigo adapta conteúdo do livro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
