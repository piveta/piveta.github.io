---
layout: post
title: "La cláusula throws en Java"
date: 2026-11-18
lang: es
translation_id: clausula-throws-java
permalink: /es/throws-clause-in-java/
share_text: >-
  La cláusula throws declara las excepciones que propaga un método. Los ejemplos muestran su sintaxis, tipos de excepción genéricos y un método JDBC que propaga SQLException.
---

Si un método puede lanzar una excepción verificada pero no puede tratarla, o si es preferible tratarla en el código que lo llama, puede declararla mediante una cláusula `throws` en su firma. Los métodos que lo llaman pasan entonces a ser responsables de tratar la excepción (o de declarar, también con `throws`, que no la tratarán). La sintaxis (Nota: Sintaxis de los métodos, incluida la cláusula `throws`: <https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4>) es la siguiente:

```text
MethodDeclaration:
    {MethodModifier} MethodHeader MethodBody
MethodHeader:
    Result MethodDeclarator [Throws] 
    TypeParameters {Annotation} Result  
        MethodDeclarator [Throws]
```

En las dos formas de declaración de métodos (métodos ordinarios en la línea 4 y métodos genéricos en la línea 5), `throws` aparece al final de la cabecera, antes del cuerpo del método.

La siguiente gramática muestra la palabra clave `throws` seguida de una lista de tipos de excepción:

```text
Throws:
    throws ExceptionTypeList
ExceptionTypeList:
    ExceptionType {, ExceptionType}
ExceptionType:
    ClassType 
    TypeVariable 
```

Entre los tipos de excepción permitidos (`ExceptionType`) están las clases que extienden `Throwable` (`ClassType` en la gramática, línea 6), por ejemplo:

```text
... throws IOException{...}       
... throws IllegalArgumentException{...} 
```

También pueden ser tipos de excepción genéricos, representados por `TypeVariable` (línea 7). Son poco habituales, pero aparecen ocasionalmente en métodos auxiliares o interfaces.

El siguiente fragmento muestra la declaración de una excepción genérica en un método llamado `process`. Aquí, `E` suele indicarse como parámetro de tipo de la clase o del método. A veces el método también recibe `E` como parámetro y se adapta al objeto que se pasa realmente en la llamada:

```java
public <E extends Exception> void process() throws E {
    // code that may throw E
}
```

En el siguiente ejemplo, un método llamado `throwException` recibe una excepción como parámetro, realiza alguna operación y después la lanza. Java permite letras acentuadas, cedillas y otros caracteres especiales en los identificadores, aunque su uso es poco frecuente. El tipo del argumento determina el tipo de excepción lanzada. La llamada a `throwException` de la línea 12, por ejemplo, lanza una `IllegalArgumentException`, mientras que la llamada de la línea 20 lanza una `IOException`:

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

Al ejecutar este ejemplo se obtendría:

```text
IllegalArgumentException: Invalid argument
IOException: I/O error
```

En un ejemplo de acceso a una base de datos, si no quisiéramos tratar una `SQLException` dentro del propio método, podríamos añadir una cláusula `throws` a `main` (línea 5), aunque en este caso ningún método que lo llame la trataría:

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

En este caso también hay que cerrar los recursos (líneas 17 a 19), ya que el ejemplo no utiliza `try` con recursos.

---

*Este artículo adapta contenido del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
