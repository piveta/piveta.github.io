---
layout: post
title: "A cláusula throws em Java"
date: 2026-11-18
lang: pt-BR
translation_id: clausula-throws-java
permalink: /clausula-throws-java/
share_text: >-
  A cláusula throws declara exceções propagadas por métodos. O artigo mostra sua sintaxe, exceções genéricas e um exemplo de SQLException.
---

Caso um método lance uma exceção verificada, mas não esteja apto a tratá-la ou seja interessante tratá-la em seu chamador, ele pode optar por não tratar a exceção através da adição da cláusula `throws` na assinatura do método. Neste caso, os chamadores do método passam a ser responsáveis por tratar a exceção lançada (ou também especificarem que não tratam, usando `throws`). A sintaxe (Nota: Sintaxe para métodos (e cláusula `throws`): <https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4>) para `throws` é a seguinte:

```text
MethodDeclaration:
    {MethodModifier} MethodHeader MethodBody
MethodHeader:
    Result MethodDeclarator [Throws] 
    TypeParameters {Annotation} Result  
        MethodDeclarator [Throws]
```

Em ambas as formas de declaração de métodos (métodos simples (linha 4) e métodos genéricos (linha 5)) a sentença `throws` aparece ao final da declaração do método, antes da declaração do corpo do método.

A listagem a seguir, mostra o uso da palavra-chave `throws` seguida de uma lista de tipos de exceção:

```text
Throws:
    throws ExceptionTypeList
ExceptionTypeList:
    ExceptionType {, ExceptionType}
ExceptionType:
    ClassType 
    TypeVariable 
```

Os tipos de exceção (`ExceptionType`) permitidos são classes que estendem `Throwable` (denotadas por `ClassType` no trecho da gramática - linha 6), como por exemplo:

```text
... throws IOException{...}       
... throws IllegalArgumentException{...} 
```

Ou então, são exceções genéricas (incomum, mas esporadicamente elas são usadas em métodos auxiliares ou em interfaces), especificadas através da cláusula `TypeVariable` (linha 7).

A listagem a seguir mostra um exemplo da declaração de uma exceção genérica no método `processar`. Neste caso, o `E` normalmente é informado como parâmetro de tipo da classe do método. Às vezes também, o método recebe `E` como parâmetro e se adapta dependendo do objeto recebido nas chamadas reais:

```java
public <E extends Exception> void processar() throws E {
    // código que pode lançar E
}
```

No exemplo a seguir, há um método chamado `lancar` (Nota: Embora seja permitido o uso de acentuação, cedilha e diversos caracteres especiais em nomes em Java, não é usual - por isso omitimos a cedilha no nome do método.) que recebe uma exceção como parâmetro, realiza alguma operação e, em seguida, lança a exceção recebida. O tipo de objeto passado como argumento determina o tipo de exceção lançada. Por exemplo, a chamada a `lancar` na linha 12 lança uma exceção do tipo `IllegalArgumentException`, enquanto a chamada da linha 20 lança uma exceção do tipo `IOException`:

```java
import java.io.IOException;

public class ExemploExcecaoGenerica {
    public static <E extends Exception> void 
        lancar(E excecao) throws E {
        // Faz alguma lógica e lança a exceção recebida
        throw excecao;
    }
    public static void main(String[] args) {
        try {
            // Chamada passando uma exceção concreta
            lancar(new IllegalArgumentException  
               ("Erro de argumento"));
        } catch (IllegalArgumentException e) {
            IO.println("IllegalArgumentException: " 
                + e.getMessage());
        }
        try {
            // Outra chamada com outra exceção
            lancar(new IOException("Erro de I/O")); 
        } catch (IOException e) {
            IO.println("IOException: " + e.getMessage());
        }
    }
}
```

Caso executássemos este exemplo, a saída seria:

```text
IllegalArgumentException: Erro de argumento
IOException: Erro de I/O
```

Em um exemplo de acesso a banco de dados, caso não quiséssemos tratar uma `SQLException` no próprio método, poderíamos adicionar uma cláusula `throws` ao método `main` — linha 5 (embora, neste caso, ninguém irá tratá-la):

```java
import java.sql.*;

public class DBExemplo {
    public static void main(String[] args) 
        throws SQLException { 
        var c = DriverManager.getConnection(
            "jdbc:postgresql://localhost:5432/academico", 
            "postgres", "postgres");
     
        IO.println("Listando os alunos...");
        var s = c.createStatement();      
        var rs = s.executeQuery(
           "select * from aluno order by matricula");
        while (rs.next()) 
            IO.println(rs.getInt("matricula") + " - " + 
                rs.getString("nome"));
        rs.close(); 
        s.close();
        c.close(); 
    }
}
```

Neste caso, precisaríamos também fechar os recursos (linhas 17 a 19), pois não há `try` com recursos neste caso.

---

*Este artigo adapta conteúdo do livro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
