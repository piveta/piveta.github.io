---
layout: post
title: "Um record para os dados de conexão JDBC"
date: 2026-11-19
lang: pt-BR
translation_id: dados-conexao-record-java
permalink: /dados-conexao-record-java/
share_text: >-
  O record DadosConexao reúne URL, usuário e senha fixos do banco PostgreSQL usado pelo DAO.
---

Para abrir uma conexão JDBC, o DAO precisa do endereço do banco, do usuário e da senha. O livro reúne esses três valores no `record` `DadosConexao`. Um `record` declara um agregado de valores de forma concisa e fornece automaticamente componentes privados, métodos de acesso e implementações de `equals`, `hashCode` e `toString`.

O código do livro é:

```java
public record DadosConexao(String servidor, 
    String usuario, String senha) {
    public DadosConexao() {
        this("jdbc:postgresql://localhost:5432/academico",
             "postgres", "postgres");
    }
}    
```

O construtor sem argumentos chama o construtor principal do registro com valores fixos do exemplo: o banco PostgreSQL `academico` em `localhost:5432`, o usuário `postgres` e a senha `postgres`. O DAO obtém esses valores pelos métodos `servidor()`, `usuario()` e `senha()` para chamar `DriverManager.getConnection`.

Essas credenciais são as usadas no exemplo didático do livro. Para executar o código como está, o banco e o usuário devem estar configurados com esses valores no PostgreSQL local. O registro evita repetir os três literais em cada operação do DAO.

<!-- DAO_RELATIONS_START -->
## Artigos relacionados

- [Criando AlunoDAO com operações CRUD](/aluno-dao-crud-java/) — implementação inicial do DAO.
- [AbstractDAO: uma superclasse genérica para acesso a dados](/abstractdao-generico-java/) — infraestrutura compartilhada.

Em outro idioma: [Versão em inglês](/en/a-record-for-jdbc-connection-data/).
<!-- DAO_RELATIONS_END -->

---

*Este artigo adapta conteúdo do livro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
