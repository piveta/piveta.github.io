---
layout: post
title: "AlunoDAO herdando de AbstractDAO<Aluno>"
date: 2026-11-19
lang: pt-BR
translation_id: aluno-dao-heranca-java
permalink: /aluno-dao-heranca-java/
image: /images/dao/diagrama-abstractdao.png
share_text: >-
  A subclasse AlunoDAO fornece SQL e transforma linhas do ResultSet em objetos Aluno.
---

<!-- DAO_CONTEXT_START -->
**Contexto:** Esta subclasse completa a [superclasse AbstractDAO<T>](/abstractdao-generico-java/) e manipula objetos da [classe Aluno](/classe-aluno-dao-java/).
<!-- DAO_CONTEXT_END -->

A superclasse abstrata `AbstractDAO<T>` reúne operações comuns de JDBC, como abrir conexões, executar SQL parametrizada e consultar resultados. Para trabalhar com a tabela `aluno`, o capítulo define uma subclasse concreta `AlunoDAO extends AbstractDAO<Aluno>`. Assim, o parâmetro de tipo `T` passa a representar a classe `Aluno`, que contém matrícula e nome.

<figure style="max-width: 540px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-abstractdao.png" alt="Diagrama de herança entre AbstractDAO e AlunoDAO e das relações com Aluno e DadosConexao" style="width: 100%; height: auto; display: block;">
  <figcaption>Relação de herança entre a superclasse genérica e o DAO de alunos.</figcaption>
</figure>

O livro mostra estas importações:

```java
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.Collection;
import java.util.List;
```

E apresenta a subclasse completa:

```java
public class AlunoDAO extends AbstractDAO<Aluno> {
    public void inserir(Aluno a) {
        executar("insert into aluno (matricula, nome) " +
                 "values (?, ?)", 
                 List.of(a.getMatricula(), a.getNome()));
    }

    public void alterar(Aluno a) {
        executar("update aluno set nome = ? " +
                 "where matricula = ?", 
                  List.of(a.getNome(), a.getMatricula()));
    }

    public void excluir(Aluno a) {
        executar("delete from aluno where matricula = ?", 
                 List.of(a.getMatricula()));
    }

    public Collection<Aluno> buscarTodos() {
        return consultar("select * from aluno " + 
                         "order by matricula");
    }

    protected Aluno transformar(ResultSet rs) {
        return new Aluno(rs.getInt("matricula"), 
                         rs.getString("nome"));
    }
}

```

`inserir`, `alterar` e `excluir` fornecem as sentenças SQL e os valores de cada parâmetro à operação herdada `executar`. A lista criada por `List.of` mantém os valores na mesma ordem dos pontos de interrogação da sentença. `buscarTodos` entrega a consulta de alunos, ordenada por matrícula, ao método herdado `consultar`.

O método `transformar(ResultSet rs)` especifica a parte que a superclasse não pode conhecer: lê `matricula` e `nome` da linha atual e cria um objeto `Aluno`. Dessa maneira, a lógica comum de JDBC fica na superclasse e os detalhes da entidade ficam na subclasse.

O banco usado pelo exemplo é `academico`, com a tabela `aluno(matricula, nome)` e credenciais fixas `postgres`/`postgres` fornecidas por `DadosConexao`. A classe `AlunoDAO` não muda a interface usada pelo cliente: ele continua chamando `inserir`, `alterar`, `excluir` e `buscarTodos`.

<!-- DAO_RELATIONS_START -->
## Artigos relacionados

- [AbstractDAO: uma superclasse genérica para acesso a dados](/abstractdao-generico-java/) — infraestrutura compartilhada.
- [A classe Aluno no exemplo de DAO](/classe-aluno-dao-java/) — modelo dos dados do aluno.
- [O cliente continua igual após a herança no DAO](/cliente-dao-generico-java/) — cliente após a refatoração.

Em outro idioma: [Versão em inglês](/en/studentdao-extending-abstractdao-student/).
<!-- DAO_RELATIONS_END -->

---

*Este artigo adapta conteúdo do livro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
