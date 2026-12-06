---
layout: post
title: "Criando AlunoDAO com operações CRUD"
date: 2026-11-19
lang: pt-BR
translation_id: aluno-dao-crud-java
permalink: /aluno-dao-crud-java/
image: /images/dao/diagrama-aluno-dao.png
share_text: >-
  AlunoDAO concentra inserção, alteração, exclusão e listagem de alunos usando JDBC e try com recursos.
---

<!-- DAO_CONTEXT_START -->
**Contexto:** Este exemplo usa a [classe Aluno](/classe-aluno-dao-java/) e o [record DadosConexao](/dados-conexao-record-java/).
<!-- DAO_CONTEXT_END -->

O padrão DAO concentra o acesso a uma entidade em uma classe. No exemplo do livro, `AlunoDAO` trabalha com objetos `Aluno`, que possuem matrícula e nome, e com a tabela PostgreSQL `aluno(matricula, nome)` no banco `academico`. Os dados da conexão ficam no `record` `DadosConexao`, com URL, usuário e senha fixos do exemplo.

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao.png" alt="Diagrama de classes com AlunoDAO, Aluno e o record DadosConexao" style="width: 100%; height: auto; display: block;">
  <figcaption>Diagrama de classes do DAO de alunos apresentado no livro.</figcaption>
</figure>

As importações mostradas no livro são:

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;
```

A implementação da classe é:

```java
public class AlunoDAO {
    // Sentenças SQL - Operações CRUD
    private String sqlInsert = 
        "insert into aluno (matricula, nome) values (?, ?)";
    private String sqlSelect = 
        "select * from aluno order by matricula";
    private String sqlUpdate = 
        "update aluno set nome = ? where matricula = ?";
    private String sqlDelete = 
        "delete from aluno where matricula = ?"; 
    // Abre a conexão com o banco de dados
    private Connection abrir() throws SQLException {  
        var data = new DadosConexao();
        return DriverManager.getConnection(data.servidor(), 
            data.usuario(), data.senha()
        );
    } 
    // Inserção de aluno
    public void inserir(Aluno a) { 
        try (var conn = abrir(); 
            var p = conn.prepareStatement(sqlInsert);) {
            p.setInt(1, a.getMatricula()); 
            p.setString(2, a.getNome()); 
            p.execute(); 
        } catch (SQLException e) { 
            e.printStackTrace();
        }
    }
    // Alteração de aluno
    public void alterar(Aluno a) {  
        try (var conn = abrir(); 
             var p = conn.prepareStatement(sqlUpdate);) {
            p.setString(1, a.getNome());
            p.setInt(2, a.getMatricula());
            p.execute();
       } catch (SQLException e) {
            e.printStackTrace();
       }
    }
    // Exclusão de aluno
    public void excluir(Aluno a) {  
        try (var conn = abrir(); 
             var p = conn.prepareStatement(sqlDelete);) {
            p.setInt(1, a.getMatricula());
            p.execute();
       } catch (SQLException e) {
            e.printStackTrace();
       }   
    }
    // Busca/Listagem de alunos
    public List<Aluno> buscarTodos() {  
        var alunos = new ArrayList<Aluno>();
        try (var conn = abrir(); 
             var s = conn.createStatement(); 
             var rs = s.executeQuery(sqlSelect);) {
            while (rs.next())
                alunos.add(
                    new Aluno(rs.getInt("matricula"),
                              rs.getString("nome")));
        } catch (SQLException e) {
            e.printStackTrace();
        }
        return alunos;
    }
} 
```

Os atributos `sqlInsert`, `sqlSelect`, `sqlUpdate` e `sqlDelete` guardam as quatro instruções SQL. O método privado `abrir()` lê `DadosConexao` e devolve uma `Connection`. `inserir`, `alterar` e `excluir` usam `PreparedStatement` e parâmetros; `buscarTodos` executa a consulta, percorre o `ResultSet` e monta uma lista de objetos `Aluno`.

Cada operação abre seus recursos dentro de um `try` com recursos. Assim, conexão, sentença e resultado são fechados ao sair do bloco. Nos blocos `catch`, o exemplo imprime o *stack trace* de `SQLException`; ele demonstra a captura, mas não fornece um tratamento de erro apropriado para uma aplicação de produção.

O cliente chama os métodos públicos do DAO sem conhecer a SQL nem a implementação do acesso ao banco. A classe é específica para alunos; o capítulo também apresenta uma etapa posterior em que a infraestrutura comum é movida para uma superclasse genérica.

<!-- DAO_RELATIONS_START -->
## Artigos relacionados

- [A classe Aluno no exemplo de DAO](/classe-aluno-dao-java/) — modelo dos dados do aluno.
- [Um record para os dados de conexão JDBC](/dados-conexao-record-java/) — valores da conexão JDBC.
- [Usando AlunoDAO na classe DBExemplo](/cliente-aluno-dao-java/) — cliente da implementação inicial.
- [AbstractDAO: uma superclasse genérica para acesso a dados](/abstractdao-generico-java/) — infraestrutura compartilhada.

Em outro idioma: [Versão em inglês](/en/building-studentdao-with-crud-operations/).
<!-- DAO_RELATIONS_END -->

---

*Este artigo adapta conteúdo do livro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
