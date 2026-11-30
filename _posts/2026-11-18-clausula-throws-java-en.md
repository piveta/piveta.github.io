---
layout: post
title: "The throws Clause in Java"
date: 2026-11-18
lang: en
translation_id: clausula-throws-java
permalink: /en/throws-clause-in-java/
share_text: >-
  The throws clause declares exceptions propagated by a method. Examples cover its syntax, generic exception types, and a JDBC method that propagates SQLException.
---

If a method may throw a checked exception but cannot handle it, or if handling it in the caller is preferable, the method can declare the exception with a `throws` clause in its signature. The callers then become responsible for handling the exception (or for declaring, with `throws`, that they will not handle it either). The syntax (Note: Method syntax, including the `throws` clause: <https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4>) is as follows:

```text
MethodDeclaration:
    {MethodModifier} MethodHeader MethodBody
MethodHeader:
    Result MethodDeclarator [Throws] 
    TypeParameters {Annotation} Result  
        MethodDeclarator [Throws]
```

In both forms of method declaration (ordinary methods on line 4 and generic methods on line 5), `throws` appears at the end of the method header, before the method body.

The following grammar shows the `throws` keyword followed by a list of exception types:

```text
Throws:
    throws ExceptionTypeList
ExceptionTypeList:
    ExceptionType {, ExceptionType}
ExceptionType:
    ClassType 
    TypeVariable 
```

Allowed exception types (`ExceptionType`) include classes that extend `Throwable` (`ClassType` in the grammar, line 6), for example:

```text
... throws IOException{...}       
... throws IllegalArgumentException{...} 
```

They may also be generic exception types, represented by `TypeVariable` (line 7). These are uncommon but occasionally appear in helper methods or interfaces.

The following listing shows a generic exception declaration in a method named `process`. Here, `E` is normally supplied as a type parameter of the class or method. Sometimes the method also receives `E` as a parameter and adapts to the object actually passed at a call site:

```java
public <E extends Exception> void process() throws E {
    // code that may throw E
}
```

In the next example, a method named `throwException` receives an exception as a parameter, performs some operation, and then throws that exception. Java permits accented letters, cedillas, and other special characters in identifiers, although their use is uncommon. The type of the argument determines the type of exception thrown. The call to `throwException` on line 12, for example, throws an `IllegalArgumentException`, while the call on line 20 throws an `IOException`:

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

Running this example would produce:

```text
IllegalArgumentException: Invalid argument
IOException: I/O error
```

In a database access example, if we did not want to handle a `SQLException` within the method, we could add a `throws` clause to `main` (line 5), although in this case no caller would handle it:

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

In this case, we must also close the resources (lines 17 to 19), since this example does not use try-with-resources.

---

*This article adapts content from the book [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), by Eduardo Kessler Piveta.*
