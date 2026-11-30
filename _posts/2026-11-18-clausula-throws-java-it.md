---
layout: post
title: "La clausola throws in Java"
date: 2026-11-18
lang: it
translation_id: clausula-throws-java
permalink: /it/throws-clause-in-java/
share_text: >-
  La clausola throws dichiara le eccezioni propagate da un metodo. Gli esempi mostrano sintassi, tipi generici e un metodo JDBC che propaga SQLException.
---

Se un metodo può lanciare un’eccezione controllata ma non può gestirla, oppure se è preferibile gestirla nel chiamante, può dichiararla con una clausola `throws` nella propria firma. I metodi chiamanti diventano responsabili della gestione (o dichiarano a loro volta, con `throws`, che non la gestiranno). La sintassi (Nota: sintassi dei metodi, compresa la clausola `throws`: <https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4>) è la seguente:

```text
MethodDeclaration:
    {MethodModifier} MethodHeader MethodBody
MethodHeader:
    Result MethodDeclarator [Throws] 
    TypeParameters {Annotation} Result  
        MethodDeclarator [Throws]
```

In entrambe le forme di dichiarazione (metodi ordinari alla riga 4 e metodi generici alla riga 5), `throws` compare alla fine dell’intestazione, prima del corpo del metodo.

La grammatica seguente mostra la parola chiave `throws` seguita da un elenco di tipi di eccezione:

```text
Throws:
    throws ExceptionTypeList
ExceptionTypeList:
    ExceptionType {, ExceptionType}
ExceptionType:
    ClassType 
    TypeVariable 
```

I tipi ammessi (`ExceptionType`) comprendono le classi che estendono `Throwable` (`ClassType` nella grammatica, riga 6), per esempio:

```text
... throws IOException{...}       
... throws IllegalArgumentException{...} 
```

Possono anche essere tipi di eccezione generici, rappresentati da `TypeVariable` (riga 7). Sono poco comuni, ma compaiono talvolta in metodi di supporto o interfacce.

Il frammento seguente mostra la dichiarazione di un’eccezione generica in un metodo chiamato `process`. Qui `E` è normalmente indicato come parametro di tipo della classe o del metodo. Talvolta il metodo riceve anche `E` come parametro e si adatta all’oggetto effettivamente passato nella chiamata:

```java
public <E extends Exception> void process() throws E {
    // code that may throw E
}
```

Nell’esempio successivo, il metodo `throwException` riceve un’eccezione come parametro, esegue un’operazione e poi la lancia. Java consente lettere accentate, cediglie e altri caratteri speciali negli identificatori, anche se sono usati raramente. Il tipo dell’argomento determina il tipo dell’eccezione lanciata. La chiamata a `throwException` alla riga 12, per esempio, lancia una `IllegalArgumentException`, mentre quella alla riga 20 lancia una `IOException`:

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

L’esecuzione produrrebbe:

```text
IllegalArgumentException: Invalid argument
IOException: I/O error
```

In un esempio di accesso a un database, se non volessimo gestire una `SQLException` all’interno del metodo, potremmo aggiungere una clausola `throws` a `main` (riga 5), anche se in questo caso nessun chiamante la gestirebbe:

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

In questo caso dobbiamo anche chiudere le risorse (righe da 17 a 19), perché l’esempio non utilizza `try` con risorse.

---

*Questo articolo adatta contenuti del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), di Eduardo Kessler Piveta.*
