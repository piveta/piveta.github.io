---
layout: post
title: "Respostas dos exercícios de tratamento de exceções em Java"
date: 2026-11-24
lang: pt-BR
translation_id: respostas-exercicios-excecoes-java
permalink: /respostas-exercicios-excecoes-java/
share_text: >-
  Soluções comentadas para os 10 exercícios do capítulo 7 do livro Orientação a Objetos com Java.
---

Capítulo 7 de *Orientação a Objetos com Java*.

[Ler os enunciados]({{ '/exercicios-excecoes-java/' | relative_url }}) · [Ver as respostas dos outros capítulos]({{ '/respostas-exercicios-java/' | relative_url }})

## 1. Divisão inteira com tratamento de zero

Na divisão de inteiros, dividir por zero lança `ArithmeticException`. Execute com `10` e `3` para obter `3`, ou com `10` e `0` para acionar o tratamento.

~~~java
void main() {
    var a = Integer.parseInt(IO.readln("Dividendo: ").strip());
    var b = Integer.parseInt(IO.readln("Divisor: ").strip());
    try {
        IO.println(a / b);
    } catch (ArithmeticException e) {
        IO.println("Divisão por zero.");
    }
}
~~~

## 2. Leitura de um inteiro com nova tentativa

A leitura fica em `Util.java`. Texto inválido ou um valor fora do intervalo de `Integer` gera `NumberFormatException` e permite outra tentativa. O fim da entrada termina a leitura mediante `NoSuchElementException`.

~~~java
public final class Util {
    private Util() { }

    public static Integer lerInteiro(String legenda) {
        while (true) {
            var linha = IO.readln(legenda);
            if (linha == null) throw new java.util.NoSuchElementException("Fim da entrada");
            try {
                return Integer.valueOf(linha.strip());
            } catch (NumberFormatException e) {
                IO.println("Informe um número inteiro válido.");
            }
        }
    }
}
~~~

Um cliente pode chamar `IO.println(Util.lerInteiro("Idade: "));` dentro de `main`. Digite `abc` e depois `21` para ver a segunda tentativa.

## 3. Sobrecarga com limites inclusivos

Acrescente o método à classe `Util`. A conversão continua a cargo do primeiro método. Um inteiro válido fora da faixa gera uma exceção verificada com o valor e os limites.

~~~java
public static Integer lerInteiro(String legenda, Integer min, Integer max)
        throws LimiteExtrapoladoException {
    if (min > max) throw new IllegalArgumentException("Limites invertidos");
    var valor = lerInteiro(legenda);
    if (valor < min || valor > max)
        throw new LimiteExtrapoladoException(valor, min, max);
    return valor;
}
~~~

Salve a exceção em `LimiteExtrapoladoException.java`.

~~~java
public class LimiteExtrapoladoException extends Exception {
    public LimiteExtrapoladoException(int valor, int min, int max) {
        super("%d fora do intervalo [%d, %d]".formatted(valor, min, max));
    }
}
~~~

~~~java
void main() {
    try {
        IO.println(Util.lerInteiro("Nota inteira: ", 0, 10));
    } catch (LimiteExtrapoladoException e) {
        IO.println(e.getMessage());
    }
}
~~~

## 4. Leitura de arquivo com fechamento em `finally`

O leitor permanece `null` se a abertura falhar. Se a abertura funcionar, o `finally` tenta fechar o arquivo mesmo após uma falha na leitura.

~~~java
import java.io.*;
import java.nio.charset.StandardCharsets;

void main() {
    var caminho = IO.readln("Arquivo UTF-8: ");
    if (caminho == null) return;
    FileReader leitor = null;
    try {
        leitor = new FileReader(caminho, StandardCharsets.UTF_8);
        IO.print(leitor.readAllAsString());
    } catch (IOException e) {
        IO.println("Falha ao abrir ou ler: " + e.getMessage());
    } finally {
        if (leitor != null) {
            try {
                leitor.close();
            } catch (IOException e) {
                IO.println("Falha ao fechar: " + e.getMessage());
            }
        }
    }
}
~~~

## 5. Leitura com `try` com recursos

O compilador providencia o fechamento. Quando a leitura e o fechamento falham, a exceção do fechamento fica disponível em `getSuppressed()` da exceção principal.

~~~java
import java.io.*;
import java.nio.charset.StandardCharsets;

void main() {
    var caminho = IO.readln("Arquivo UTF-8: ");
    if (caminho == null) return;
    try (var leitor = new FileReader(caminho, StandardCharsets.UTF_8)) {
        IO.print(leitor.readAllAsString());
    } catch (IOException e) {
        IO.println("Falha ao processar o arquivo: " + e.getMessage());
    }
}
~~~

## 6. Propagação de `IOException`

O método mantém o fechamento automático e delega o tratamento a quem o chama. Com um arquivo inexistente, a exceção chega ao lançador Java neste programa.

~~~java
import java.io.*;
import java.nio.charset.StandardCharsets;

void main() throws IOException {
    var caminho = IO.readln("Arquivo UTF-8: ");
    if (caminho == null) return;
    try (var leitor = new FileReader(caminho, StandardCharsets.UTF_8)) {
        IO.print(leitor.readAllAsString());
    }
}
~~~

## 7. `NullPointerException`, `Optional` e `@NotNull`

A exceção ocorre, por exemplo, ao chamar um método em uma referência nula ou ao converter implicitamente um `Integer` nulo para `int`. Valide parâmetros obrigatórios na fronteira do método. Use `Optional` quando a ausência fizer parte do resultado esperado.

~~~java
static String rotulo(String nome) {
    return java.util.Objects.requireNonNull(nome, "nome obrigatório").strip();
}

static String apelidoVisivel(String apelido) {
    return java.util.Optional.ofNullable(apelido).map(String::strip).orElse("Visitante");
}
~~~

`requireNonNull` lança `NullPointerException` de propósito ao receber `null`. Uma anotação como `org.jetbrains.annotations.NotNull` documenta o contrato e ajuda a análise estática. `jakarta.validation.constraints.NotNull` só é verificada em execução quando a validação é acionada. [Anotações da JetBrains](https://www.jetbrains.com/help/idea/annotating-source-code.html) · [Jakarta Validation](https://jakarta.ee/specifications/bean-validation/).

## 8. Diagnóstico de chave primária duplicada no PostgreSQL

Crie a tabela abaixo no banco de testes. A chave primária é a única restrição de unicidade, então uma violação de unicidade na inserção indica duplicidade de código.

~~~sql
CREATE TABLE produto (
    codigo integer PRIMARY KEY,
    nome varchar(100) NOT NULL
);
~~~

Na versão inicial, mantenha o método `inserirLinha` da implementação final e trate a operação no DAO desta forma. `23505` significa violação de unicidade no PostgreSQL. [Códigos do PostgreSQL](https://www.postgresql.org/docs/current/errcodes-appendix.html).

~~~java
void inserir(int codigo, String nome) throws java.sql.SQLException {
    try {
        inserirLinha(codigo, nome);
    } catch (java.sql.SQLException e) {
        if (!"23505".equals(e.getSQLState())) throw e;
        IO.println("Já existe um produto com o código " + codigo);
    }
}
~~~

## 9. Diagnóstico em três bancos

Use `getSQLState()` e `getErrorCode()` conforme o driver. Os códigos abaixo identificam duplicidade. Em uma tabela com outras restrições únicas, o diagnóstico de chave primária também exige identificar a restrição violada.

| SGBD | Condição para duplicidade |
| --- | --- |
| PostgreSQL | SQLSTATE `23505` |
| MySQL | SQLSTATE `23000` e código `1062` |
| SQL Server | Código `2627` ou `2601` |

O SQLSTATE `23000` abrange outras falhas de integridade. No Hibernate, `org.hibernate.exception.ConstraintViolationException` oferece uma representação comum e pode expor o nome da restrição quando o dialeto consegue extraí-lo. [MySQL](https://dev.mysql.com/doc/mysql-errors/8.4/en/server-error-reference.html#error_er_dup_entry) · [SQL Server](https://learn.microsoft.com/en-us/sql/relational-databases/errors-events/database-engine-events-and-errors-2000-to-2999) · [Hibernate](https://docs.hibernate.org/orm/7.1/javadocs/org/hibernate/exception/ConstraintViolationException.html).

## 10. Exceção própria com a causa original

Agora o DAO converte a duplicidade em `ChaveDuplicadaException` e o cliente escolhe a mensagem. As demais falhas de banco continuam como `SQLException`. Salve como `ExemploProduto.java`, selecione o driver JDBC no classpath e informe as variáveis de conexão. Em uma tabela vazia, a segunda tentativa com o código `1` dispara a exceção.

~~~java
import java.sql.*;
import java.util.Locale;

public class ExemploProduto {
    static final class ChaveDuplicadaException extends Exception {
        ChaveDuplicadaException(int codigo, SQLException causa) {
            super("Já existe um produto com o código " + codigo, causa);
        }
    }

    record ProdutoDAO(Connection conexao) {
        void inserirLinha(int codigo, String nome) throws SQLException {
            try (var ps = conexao.prepareStatement("INSERT INTO produto (codigo, nome) VALUES (?, ?)")) {
                ps.setInt(1, codigo);
                ps.setString(2, nome);
                ps.executeUpdate();
            }
        }

        void inserir(int codigo, String nome) throws SQLException, ChaveDuplicadaException {
            var banco = conexao.getMetaData().getDatabaseProductName().toLowerCase(Locale.ROOT);
            try {
                inserirLinha(codigo, nome);
            } catch (SQLException e) {
                if (duplicada(banco, e)) throw new ChaveDuplicadaException(codigo, e);
                throw e;
            }
        }
    }

    static boolean duplicada(String banco, SQLException e) {
        return switch (banco) {
            case "postgresql" -> "23505".equals(e.getSQLState());
            case "mysql" -> "23000".equals(e.getSQLState()) && e.getErrorCode() == 1062;
            case "microsoft sql server" -> e.getErrorCode() == 2627 || e.getErrorCode() == 2601;
            default -> false;
        };
    }

    public static void main(String[] args) {
        try (var c = DriverManager.getConnection(System.getenv("JDBC_URL"),
                System.getenv("JDBC_USUARIO"), System.getenv("JDBC_SENHA"))) {
            var dao = new ProdutoDAO(c);
            dao.inserir(1, "Caderno");
            dao.inserir(1, "Caneta");
        } catch (ChaveDuplicadaException e) {
            IO.println(e.getMessage());
        } catch (SQLException e) {
            IO.println("Falha no banco. SQLSTATE: " + e.getSQLState());
        }
    }
}
~~~
