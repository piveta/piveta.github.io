---
layout: post
title: "La clause throws en Java"
date: 2026-11-18
lang: fr
translation_id: clausula-throws-java
permalink: /fr/throws-clause-in-java/
share_text: >-
  La clause throws déclare les exceptions propagées par une méthode. Les exemples présentent sa syntaxe, les types génériques et une méthode JDBC qui propage SQLException.
---

Si une méthode peut lever une exception vérifiée mais ne peut pas la traiter, ou s’il est préférable de la traiter dans la méthode appelante, elle peut la déclarer au moyen d’une clause `throws` dans sa signature. Les méthodes appelantes deviennent alors responsables de son traitement (ou déclarent à leur tour, avec `throws`, qu’elles ne la traiteront pas). La syntaxe (Remarque : syntaxe des méthodes, y compris la clause `throws` : <https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4>) est la suivante :

```text
MethodDeclaration:
    {MethodModifier} MethodHeader MethodBody
MethodHeader:
    Result MethodDeclarator [Throws] 
    TypeParameters {Annotation} Result  
        MethodDeclarator [Throws]
```

Dans les deux formes de déclaration (méthodes ordinaires à la ligne 4 et méthodes génériques à la ligne 5), `throws` apparaît à la fin de l’en-tête, avant le corps de la méthode.

La grammaire suivante présente le mot-clé `throws` suivi d’une liste de types d’exception :

```text
Throws:
    throws ExceptionTypeList
ExceptionTypeList:
    ExceptionType {, ExceptionType}
ExceptionType:
    ClassType 
    TypeVariable 
```

Les types autorisés (`ExceptionType`) comprennent les classes qui étendent `Throwable` (`ClassType` dans la grammaire, ligne 6), par exemple :

```text
... throws IOException{...}       
... throws IllegalArgumentException{...} 
```

Il peut aussi s’agir de types d’exception génériques, représentés par `TypeVariable` (ligne 7). Ils sont rares, mais apparaissent parfois dans des méthodes utilitaires ou des interfaces.

L’extrait suivant montre la déclaration d’une exception générique dans une méthode nommée `process`. Ici, `E` est généralement indiqué comme paramètre de type de la classe ou de la méthode. Parfois, la méthode reçoit également `E` en paramètre et s’adapte à l’objet réellement fourni lors de l’appel :

```java
public <E extends Exception> void process() throws E {
    // code that may throw E
}
```

Dans l’exemple suivant, la méthode `throwException` reçoit une exception en paramètre, effectue une opération, puis la lève. Java autorise les lettres accentuées, les cédilles et d’autres caractères spéciaux dans les identifiants, bien que leur emploi soit rare. Le type de l’argument détermine celui de l’exception levée. L’appel de `throwException` à la ligne 12 lève ainsi une `IllegalArgumentException`, tandis que celui de la ligne 20 lève une `IOException` :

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

L’exécution produirait :

```text
IllegalArgumentException: Invalid argument
IOException: I/O error
```

Dans un exemple d’accès à une base de données, si nous ne voulions pas traiter une `SQLException` dans la méthode elle-même, nous pourrions ajouter une clause `throws` à `main` (ligne 5), même si, dans ce cas, aucune méthode appelante ne la traiterait :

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

Il faut également fermer les ressources (lignes 17 à 19), puisque cet exemple n’utilise pas `try` avec ressources.

---

*Cet article adapte le contenu du livre [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), d’Eduardo Kessler Piveta.*
