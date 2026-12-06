---
layout: post
title: "Respostas dos exercícios de DAO em Java"
date: 2026-11-24
lang: pt-BR
translation_id: respostas-exercicios-dao-java
permalink: /respostas-exercicios-dao-java/
share_text: >-
  Soluções comentadas para os 10 exercícios do capítulo 6 do livro Orientação a Objetos com Java.
---

Capítulo 6 de *Orientação a Objetos com Java*.

[Ler os enunciados]({{ '/exercicios-dao-java/' | relative_url }}) · [Ver as respostas dos outros capítulos]({{ '/respostas-exercicios-java/' | relative_url }})

## 1. Inserção com matrícula gerada

Use a tabela `aluno(matricula, nome)` e a coluna de identidade preparadas no [capítulo de acesso a dados]({{ '/respostas-exercicios-acesso-dados-java/' | relative_url }}). Adicione uma sobrecarga a `AlunoDAO`. A sobrecarga permite preservar `inserir(Aluno)` para o cenário com matrícula explícita do exercício 2.

~~~java
public Aluno inserir(String nome) throws SQLException {
    var linhas = consultar("""
            INSERT INTO aluno (nome) VALUES (?) RETURNING matricula, nome
            """, nome);
    return linhas.stream().findFirst()
            .orElseThrow(() -> new SQLException("Matrícula gerada não retornada"));
}
~~~

O método `consultar` da solução 8 aceita uma sentença que produza linhas. `RETURNING` devolve o registro inserido, inclusive a chave atribuída na operação.

## 2. Violação da chave primária

O método `inserir(Aluno)` executa `INSERT INTO aluno (matricula, nome) VALUES (?, ?)` na tabela com identidade `BY DEFAULT`. No cliente, trate `23505` como matrícula duplicada quando a chave primária for a única restrição de unicidade da inserção. Outros erros sobem para o tratamento geral. Em uma tabela com mais restrições únicas, confira também qual restrição foi violada. [Códigos do PostgreSQL](https://www.postgresql.org/docs/current/errcodes-appendix.html).

~~~java
static void cadastrarComMatricula(AlunoDAO dao, int matricula, String nome) throws SQLException {
    try {
        dao.inserir(new Aluno(matricula, nome));
    } catch (SQLException e) {
        if (!"23505".equals(e.getSQLState())) throw e;
        IO.println("A matrícula " + matricula + " já existe.");
    }
}
~~~

Reserve a inserção explícita para o exercício. Valores explícitos não adiantam a sequência de identidade. Se forem usados em uma importação, alinhe a sequência com a maior matrícula antes de voltar às inserções automáticas.

## 3. Menu para a tabela de alunos

Coloque o trecho na classe `DBExemplo`, com `import java.sql.SQLException;`, `import java.util.NoSuchElementException;` e `import javax.sql.DataSource;`. Use o `main` da solução 8 para criar `AlunoDAO` e chamar `menuAlunos(dao)`. Na opção de alteração, uma matrícula ausente produz a mensagem correspondente.

~~~java
static String ler(String legenda) {
    var linha = IO.readln(legenda + ": ");
    if (linha == null) throw new NoSuchElementException("Fim da entrada");
    return linha.strip();
}

static int matricula() {
    return Integer.parseInt(ler("Matrícula"));
}

static void menuAlunos(AlunoDAO dao) {
    while (true) {
        try {
            IO.println("1 Inserir | 2 Alterar | 3 Excluir | 4 Listar | 5 Matrícula | 6 Nome | 0 Sair");
            var opcao = ler("Opção");
            if (opcao.equals("0")) return;
            switch (opcao) {
                case "1" -> IO.println(dao.inserir(ler("Nome")));
                case "2" -> IO.println(dao.alterar(new Aluno(matricula(), ler("Novo nome")))
                        ? "Alterado" : "Matrícula ausente");
                case "3" -> IO.println(dao.excluir(matricula()) ? "Excluído" : "Matrícula ausente");
                case "4" -> dao.buscarTodos().forEach(IO::println);
                case "5" -> dao.buscarPorMatricula(matricula()).ifPresentOrElse(
                        IO::println, () -> IO.println("Matrícula ausente"));
                case "6" -> dao.buscarPorNome(ler("Trecho do nome")).forEach(IO::println);
                default -> IO.println("Opção inválida.");
            }
        } catch (NumberFormatException e) {
            IO.println("Informe uma matrícula inteira.");
        } catch (NoSuchElementException e) {
            return;
        } catch (SQLException e) {
            IO.println("Falha ao acessar alunos. SQLSTATE: " + e.getSQLState());
        }
    }
}
~~~

## 4. Busca por matrícula e por trecho do nome

Adicione estes métodos a `AlunoDAO`. A busca por matrícula devolve no máximo um resultado. A busca por nome ignora a distinção de maiúsculas e procura um trecho literal com `strpos`. Por exemplo, `ria` encontra “Maria” e “Mariana”.

~~~java
public Optional<Aluno> buscarPorMatricula(int matricula) throws SQLException {
    return consultar("SELECT matricula, nome FROM aluno WHERE matricula = ?", matricula)
            .stream().findFirst();
}

public List<Aluno> buscarPorNome(String trecho) throws SQLException {
    return consultar("""
            SELECT matricula, nome FROM aluno
            WHERE strpos(lower(nome), lower(?)) > 0 ORDER BY matricula
            """, trecho);
}
~~~

## 5. Tratamento da falha no cliente

Remova os blocos que apenas exibiam a pilha em `AbstractDAO`. Declare `throws SQLException` nas operações do DAO e deixe o `try` com recursos fechar conexão, sentença e resultado. O `catch (SQLException e)` do menu mostra a falha e volta a solicitar uma opção. Uma consulta bem-sucedida sem linhas devolve uma lista vazia. Uma consulta interrompida pelo banco lança a exceção.

## 6. Consulta com Spring `JdbcTemplate`

Adicione `org.springframework:spring-jdbc` e o driver PostgreSQL ao projeto. Configure um `DataSource` para `academico` e passe-o aos dois exemplos com Spring. `JdbcTemplate` vincula os parâmetros, gerencia os recursos JDBC e traduz `SQLException` para a hierarquia `DataAccessException`.

~~~java
import java.util.List;
import javax.sql.DataSource;
import org.springframework.jdbc.core.JdbcTemplate;

class ConsultaComTemplate {
    static List<Aluno> buscarPorNome(DataSource fonte, String trecho) {
        var jdbc = new JdbcTemplate(fonte);
        return jdbc.query("""
                SELECT matricula, nome FROM aluno
                WHERE strpos(lower(nome), lower(?)) > 0 ORDER BY matricula
                """, (rs, linha) -> new Aluno(rs.getInt("matricula"), rs.getString("nome")),
                trecho);
    }
}
~~~

[API de `JdbcTemplate`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/jdbc/core/JdbcTemplate.html).

## 7. Consulta e alteração com Spring `JdbcClient`

`JdbcClient` usa a mesma infraestrutura de JDBC do Spring. A API fluente reúne SQL, parâmetros e operação terminal. `optional()` representa a ausência de linha. `update()` devolve o total de linhas atualizadas. O código continua responsável pela sentença SQL e pelo mapeamento.

~~~java
import java.util.Optional;
import javax.sql.DataSource;
import org.springframework.jdbc.core.simple.JdbcClient;

class ConsultaComClient {
    static Optional<Aluno> buscar(DataSource fonte, int matricula) {
        var jdbc = JdbcClient.create(fonte);
        return jdbc.sql("SELECT matricula, nome FROM aluno WHERE matricula = :matricula")
                .param("matricula", matricula)
                .query((rs, linha) -> new Aluno(rs.getInt("matricula"), rs.getString("nome")))
                .optional();
    }

    static boolean alterar(DataSource fonte, Aluno aluno) {
        var jdbc = JdbcClient.create(fonte);
        return jdbc.sql("UPDATE aluno SET nome = :nome WHERE matricula = :matricula")
                .param("nome", aluno.nome())
                .param("matricula", aluno.matricula())
                .update() > 0;
    }
}
~~~

No DAO manual, o código abre e fecha recursos explicitamente. Com `JdbcTemplate`, a consulta usa um método e argumentos posicionais. Com `JdbcClient`, as etapas aparecem em uma cadeia e os nomes dos parâmetros podem acompanhar o vocabulário da tabela. [API de `JdbcClient`](https://docs.spring.io/spring-framework/docs/current/javadoc-api/org/springframework/jdbc/core/simple/JdbcClient.html).

## 8. Interface DAO com métodos `default`

Os métodos `default` implementam a execução parametrizada. O DAO concreto informa como obter uma conexão e mapear uma linha. Salve o bloco como `AlunoDAO.java`, no mesmo pacote de `DBExemplo`, e inclua em `AlunoDAO` os métodos dos exercícios 1 e 4.

~~~java
import java.sql.*;
import java.util.*;
import javax.sql.DataSource;

interface DAO<T> {
    Connection abrir() throws SQLException;
    T transformar(ResultSet rs) throws SQLException;

    private static void vincular(PreparedStatement ps, Object... valores) throws SQLException {
        for (var i = 0; i < valores.length; i++) ps.setObject(i + 1, valores[i]);
    }

    default int executar(String sql, Object... valores) throws SQLException {
        try (var c = abrir(); var ps = c.prepareStatement(sql)) {
            vincular(ps, valores);
            return ps.executeUpdate();
        }
    }

    default List<T> consultar(String sql, Object... valores) throws SQLException {
        var itens = new ArrayList<T>();
        try (var c = abrir(); var ps = c.prepareStatement(sql)) {
            vincular(ps, valores);
            try (var rs = ps.executeQuery()) {
                while (rs.next()) itens.add(transformar(rs));
            }
        }
        return itens;
    }
}

record Aluno(int matricula, String nome) { }

record AlunoDAO(DataSource fonte) implements DAO<Aluno> {
    public Connection abrir() throws SQLException {
        return fonte.getConnection();
    }

    public Aluno transformar(ResultSet rs) throws SQLException {
        return new Aluno(rs.getInt("matricula"), rs.getString("nome"));
    }

    public void inserir(Aluno aluno) throws SQLException {
        executar("INSERT INTO aluno (matricula, nome) VALUES (?, ?)", aluno.matricula(), aluno.nome());
    }

    public boolean alterar(Aluno aluno) throws SQLException {
        return executar("UPDATE aluno SET nome = ? WHERE matricula = ?", aluno.nome(), aluno.matricula()) > 0;
    }

    public boolean excluir(int matricula) throws SQLException {
        return executar("DELETE FROM aluno WHERE matricula = ?", matricula) > 0;
    }

    public List<Aluno> buscarTodos() throws SQLException {
        return consultar("SELECT matricula, nome FROM aluno ORDER BY matricula");
    }
}
~~~

Este é o ponto de entrada para o menu da solução 3. Inclua o driver pgJDBC e defina `JDBC_URL`, `JDBC_USUARIO` e `JDBC_SENHA`.

~~~java
public static void main(String[] args) {
    var fonte = new org.postgresql.ds.PGSimpleDataSource();
    fonte.setURL(System.getenv("JDBC_URL"));
    fonte.setUser(System.getenv("JDBC_USUARIO"));
    fonte.setPassword(System.getenv("JDBC_SENHA"));
    menuAlunos(new AlunoDAO(fonte));
}
~~~

## 9. DAOs e registros para professores, disciplinas e turmas

As referências de uma turma apontam para uma disciplina e um professor cadastrados. Execute o SQL em `academico`.

~~~sql
CREATE TABLE professor (
    id integer PRIMARY KEY,
    nome varchar(100) NOT NULL
);

CREATE TABLE disciplina (
    id integer PRIMARY KEY,
    nome varchar(100) NOT NULL
);

CREATE TABLE turma (
    id integer PRIMARY KEY,
    disciplina_id integer NOT NULL REFERENCES disciplina(id),
    professor_id integer NOT NULL REFERENCES professor(id)
);
~~~

Nesta variação, `AbstractDAO<T>` volta a ser a classe-base. Ela reaproveita a execução JDBC da interface anterior e acrescenta o contrato de cadastro. As implementações herdam a abertura de conexões e fornecem SQL e transformação próprios. Mantenha também o `record Aluno` da solução 8 para a entidade de alunos.

~~~java
import java.sql.*;
import java.util.List;
import javax.sql.DataSource;

record Professor(int id, String nome) { }
record Disciplina(int id, String nome) { }
record Turma(int id, int disciplinaId, int professorId) { }

abstract class AbstractDAO<T> implements DAO<T> {
    private final DataSource fonte;

    AbstractDAO(DataSource fonte) {
        this.fonte = fonte;
    }

    public Connection abrir() throws SQLException {
        return fonte.getConnection();
    }

    abstract void inserir(T item) throws SQLException;
    abstract boolean alterar(T item) throws SQLException;
    abstract boolean excluir(int id) throws SQLException;
    abstract List<T> buscarTodos() throws SQLException;
}

final class ProfessorDAO extends AbstractDAO<Professor> {
    ProfessorDAO(DataSource fonte) { super(fonte); }
    public Professor transformar(ResultSet rs) throws SQLException {
        return new Professor(rs.getInt("id"), rs.getString("nome"));
    }
    void inserir(Professor p) throws SQLException {
        executar("INSERT INTO professor (id, nome) VALUES (?, ?)", p.id(), p.nome());
    }
    boolean alterar(Professor p) throws SQLException {
        return executar("UPDATE professor SET nome = ? WHERE id = ?", p.nome(), p.id()) > 0;
    }
    boolean excluir(int id) throws SQLException {
        return executar("DELETE FROM professor WHERE id = ?", id) > 0;
    }
    List<Professor> buscarTodos() throws SQLException {
        return consultar("SELECT id, nome FROM professor ORDER BY id");
    }
}

final class DisciplinaDAO extends AbstractDAO<Disciplina> {
    DisciplinaDAO(DataSource fonte) { super(fonte); }
    public Disciplina transformar(ResultSet rs) throws SQLException {
        return new Disciplina(rs.getInt("id"), rs.getString("nome"));
    }
    void inserir(Disciplina d) throws SQLException {
        executar("INSERT INTO disciplina (id, nome) VALUES (?, ?)", d.id(), d.nome());
    }
    boolean alterar(Disciplina d) throws SQLException {
        return executar("UPDATE disciplina SET nome = ? WHERE id = ?", d.nome(), d.id()) > 0;
    }
    boolean excluir(int id) throws SQLException {
        return executar("DELETE FROM disciplina WHERE id = ?", id) > 0;
    }
    List<Disciplina> buscarTodos() throws SQLException {
        return consultar("SELECT id, nome FROM disciplina ORDER BY id");
    }
}

final class TurmaDAO extends AbstractDAO<Turma> {
    TurmaDAO(DataSource fonte) { super(fonte); }
    public Turma transformar(ResultSet rs) throws SQLException {
        return new Turma(rs.getInt("id"), rs.getInt("disciplina_id"), rs.getInt("professor_id"));
    }
    void inserir(Turma t) throws SQLException {
        executar("INSERT INTO turma (id, disciplina_id, professor_id) VALUES (?, ?, ?)",
                t.id(), t.disciplinaId(), t.professorId());
    }
    boolean alterar(Turma t) throws SQLException {
        return executar("UPDATE turma SET disciplina_id = ?, professor_id = ? WHERE id = ?",
                t.disciplinaId(), t.professorId(), t.id()) > 0;
    }
    boolean excluir(int id) throws SQLException {
        return executar("DELETE FROM turma WHERE id = ?", id) > 0;
    }
    List<Turma> buscarTodos() throws SQLException {
        return consultar("SELECT id, disciplina_id, professor_id FROM turma ORDER BY id");
    }
}
~~~

## 10. Menu para professores, disciplinas e turmas

Coloque os métodos em `DBExemplo` e troque a chamada no `main` por `menuAcademico(fonte)`. O mesmo submenu opera sobre cada tipo. Cadastre a professora `1` e a disciplina `2` antes da turma `3` que referencia ambas. Para excluir uma entidade ainda referenciada, altere ou exclua a turma primeiro.

~~~java
static int id(String legenda) {
    return Integer.parseInt(ler(legenda));
}

static void menuAcademico(DataSource fonte) {
    var professores = new ProfessorDAO(fonte);
    var disciplinas = new DisciplinaDAO(fonte);
    var turmas = new TurmaDAO(fonte);
    while (true) {
        try {
            IO.println("1 Professores | 2 Disciplinas | 3 Turmas | 0 Sair");
            var opcao = ler("Cadastro");
            if (opcao.equals("0")) return;
            switch (opcao) {
                case "1" -> operar(professores, () -> new Professor(id("ID"), ler("Nome")));
                case "2" -> operar(disciplinas, () -> new Disciplina(id("ID"), ler("Nome")));
                case "3" -> operar(turmas, () -> new Turma(id("ID da turma"),
                        id("ID da disciplina"), id("ID do professor")));
                default -> IO.println("Cadastro inválido.");
            }
        } catch (NoSuchElementException e) {
            return;
        } catch (NumberFormatException e) {
            IO.println("Informe um ID inteiro.");
        } catch (SQLException e) {
            IO.println("Operação recusada. SQLSTATE: " + e.getSQLState());
        }
    }
}

static <T> void operar(AbstractDAO<T> dao, java.util.function.Supplier<T> lerItem)
        throws SQLException {
    IO.println("1 Inserir | 2 Alterar | 3 Excluir | 4 Listar | 0 Voltar");
    switch (ler("Operação")) {
        case "1" -> dao.inserir(lerItem.get());
        case "2" -> IO.println(dao.alterar(lerItem.get()) ? "Alterado" : "ID ausente");
        case "3" -> IO.println(dao.excluir(id("ID")) ? "Excluído" : "ID ausente");
        case "4" -> dao.buscarTodos().forEach(IO::println);
        case "0" -> IO.println("Voltando ao menu de cadastros.");
        default -> IO.println("Operação inválida.");
    }
}
~~~
