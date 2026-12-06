---
layout: post
title: "Exercícios sobre DAO, herança e acesso a dados"
date: 2026-11-19
lang: pt-BR
translation_id: exercicios-dao-java
permalink: /exercicios-dao-java/
share_text: >-
  Dez exercícios do capítulo sobre auto incremento, exceções, consultas, interfaces DAO e novas entidades.
---

[Ver as respostas comentadas]({{ '/respostas-exercicios-dao-java/' | relative_url }}).

<!-- DAO_CONTEXT_START -->
**Contexto:** Os exercícios partem da [implementação inicial](/aluno-dao-crud-java/) e da [versão com herança](/aluno-dao-heranca-java/).
<!-- DAO_CONTEXT_END -->

Os exercícios do capítulo partem da aplicação com `Aluno`, `AlunoDAO`, `DadosConexao` e `DBExemplo`. O DAO acessa a tabela PostgreSQL `aluno(matricula, nome)` no banco `academico`. A versão mais geral usa `AbstractDAO<Aluno>` como superclasse de `AlunoDAO`. Faça as seguintes modificações e investigações:

1. Use um campo de autoincremento ao inserir alunos: o banco deve gerar a matrícula, por exemplo por uma *sequence*. Faça `inserir` devolver o objeto incluído com a chave gerada.
2. Estude como tratar uma violação de chave primária quando a matrícula de um aluno já existe no banco.
3. Modifique `DBExemplo` para oferecer um menu com as operações básicas da tabela de alunos.
4. Escreva métodos para buscar um aluno pela matrícula e para buscar todos os alunos cujos nomes contenham uma *substring* informada.
5. Altere as classes para que as exceções não sejam apenas capturadas e mostradas por *stack trace*. Faça com que clientes de `AlunoDAO`, como `DBExemplo`, possam capturá-las e tratá-las.
6. Pesquise como `JDBCTemplate`, do Spring, pode simplificar o acesso a dados com JDBC.
7. Estude a API `JdbcClient`, do Spring, e construa um exemplo para a mesma tabela. Compare-o com a implementação do capítulo.
8. Substitua `AbstractDAO` por uma interface DAO. Use métodos `default` para as funcionalidades comuns e faça `AlunoDAO` implementar a interface.
9. Estenda `AbstractDAO` para cadastrar professores, disciplinas e turmas. Adapte o banco e use registros em vez de classes para representar essas entidades e os alunos.
10. Crie um menu interativo para executar as operações implementadas no exercício anterior.

As propostas modificam ou ampliam o programa de exemplo; nenhuma delas altera as listagens de código apresentadas nos demais artigos deste conjunto.

<!-- DAO_RELATIONS_START -->
## Artigos relacionados

- [Criando AlunoDAO com operações CRUD](/aluno-dao-crud-java/) — implementação inicial do DAO.
- [AlunoDAO herdando de AbstractDAO<Aluno>](/aluno-dao-heranca-java/) — DAO após a herança.
- [Links sobre DAO e ferramentas de acesso a dados](/links-dao-java/) — referências para aprofundamento.

Em outro idioma: [Versão em inglês](/en/exercises-on-dao-inheritance-and-data-access/).
<!-- DAO_RELATIONS_END -->

---

*Este artigo adapta conteúdo do livro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
