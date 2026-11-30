---
layout: post
title: "Die throws-Klausel in Java"
date: 2026-11-18
lang: de
translation_id: clausula-throws-java
permalink: /de/throws-clause-in-java/
share_text: >-
  Die throws-Klausel deklariert Ausnahmen, die eine Methode weitergibt. Beispiele erläutern Syntax, generische Ausnahmetypen und eine JDBC-Methode mit SQLException.
---

Wenn eine Methode eine geprüfte Ausnahme auslösen kann, sie aber nicht selbst behandeln kann oder die Behandlung beim Aufrufer sinnvoller ist, kann sie die Ausnahme mit einer `throws`-Klausel in ihrer Signatur deklarieren. Die aufrufenden Methoden sind dann für die Behandlung verantwortlich (oder deklarieren ihrerseits mit `throws`, dass sie die Ausnahme nicht behandeln). Die Syntax (Hinweis: Methodensyntax einschließlich `throws`: <https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4>) lautet:

```text
MethodDeclaration:
    {MethodModifier} MethodHeader MethodBody
MethodHeader:
    Result MethodDeclarator [Throws] 
    TypeParameters {Annotation} Result  
        MethodDeclarator [Throws]
```

Bei beiden Formen der Methodendeklaration (gewöhnliche Methoden in Zeile 4 und generische Methoden in Zeile 5) steht `throws` am Ende des Methodenkopfes, vor dem Methodenrumpf.

Die folgende Grammatik zeigt das Schlüsselwort `throws`, gefolgt von einer Liste von Ausnahmetypen:

```text
Throws:
    throws ExceptionTypeList
ExceptionTypeList:
    ExceptionType {, ExceptionType}
ExceptionType:
    ClassType 
    TypeVariable 
```

Zulässige Ausnahmetypen (`ExceptionType`) sind unter anderem Klassen, die `Throwable` erweitern (`ClassType` in der Grammatik, Zeile 6), zum Beispiel:

```text
... throws IOException{...}       
... throws IllegalArgumentException{...} 
```

Auch generische Ausnahmetypen, dargestellt durch `TypeVariable` (Zeile 7), sind möglich. Sie sind selten, kommen aber gelegentlich in Hilfsmethoden oder Interfaces vor.

Das folgende Beispiel zeigt die Deklaration einer generischen Ausnahme in einer Methode namens `process`. `E` wird normalerweise als Typparameter der Klasse oder Methode angegeben. Manchmal erhält die Methode `E` auch als Parameter und richtet sich nach dem tatsächlich beim Aufruf übergebenen Objekt:

```java
public <E extends Exception> void process() throws E {
    // code that may throw E
}
```

Im nächsten Beispiel erhält die Methode `throwException` eine Ausnahme als Parameter, führt eine Operation aus und löst danach diese Ausnahme aus. Java erlaubt Akzentbuchstaben, Cedillen und weitere Sonderzeichen in Bezeichnern, ihre Verwendung ist jedoch unüblich. Der Typ des Arguments bestimmt den Typ der ausgelösten Ausnahme. Der Aufruf von `throwException` in Zeile 12 löst beispielsweise eine `IllegalArgumentException` aus, der Aufruf in Zeile 20 eine `IOException`:

```java
import java.io.IOException;

public class GenericExceptionExample {
    public static <E extends Exception> void 
        throwException(E exception) throws E {
        // Perform some logic and throw the received exception
        throw exception;
    }
    public static void main(String[] args) {
        try {
            // Call with a concrete exception
            throwException(new IllegalArgumentException  
               ("Invalid argument"));
        } catch (IllegalArgumentException e) {
            IO.println("IllegalArgumentException: " 
                + e.getMessage());
        }
        try {
            // Another call with another exception
            throwException(new IOException("I/O error")); 
        } catch (IOException e) {
            IO.println("IOException: " + e.getMessage());
        }
    }
}
```

Bei der Ausführung ergäbe sich folgende Ausgabe:

```text
IllegalArgumentException: Invalid argument
IOException: I/O error
```

Wenn wir in einem Datenbankbeispiel eine `SQLException` nicht innerhalb der Methode behandeln möchten, können wir `main` eine `throws`-Klausel hinzufügen (Zeile 5), obwohl hier kein Aufrufer sie behandeln würde:

```java
import java.sql.*;

public class DBExample {
    public static void main(String[] args) 
        throws SQLException { 
        var c = DriverManager.getConnection(
            "jdbc:postgresql://localhost:5432/academic", 
            "postgres", "postgres");
     
        IO.println("Listing students...");
        var s = c.createStatement();      
        var rs = s.executeQuery(
           "select * from student order by enrollment_number");
        while (rs.next()) 
            IO.println(rs.getInt("enrollment_number") + " - " + 
                rs.getString("name"));
        rs.close(); 
        s.close();
        c.close(); 
    }
}
```

In diesem Fall müssen wir die Ressourcen ebenfalls schließen (Zeilen 17 bis 19), da das Beispiel kein `try` mit Ressourcen verwendet.

---

*Dieser Artikel basiert auf Inhalten des Buches [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) von Eduardo Kessler Piveta.*
