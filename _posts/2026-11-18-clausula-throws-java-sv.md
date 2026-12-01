---
layout: post
title: "Throws-satsen i Java"
date: 2026-11-30
lang: sv
translation_id: clausula-throws-java
permalink: /sv/throws-clause-in-java/
share_text: >-
  Throws-satsen deklarerar undantag som en metod vidarebefordrar. Exempel visar syntax, generiska undantagstyper och en JDBC-metod som vidarebefordrar SQLException.
---

Om en metod kan kasta ett kontrollerat undantag men inte kan hantera det, eller om anroparen bör hantera det, kan metoden deklarera undantaget med en `throws`-sats i sin signatur. Anroparna ansvarar då för att hantera undantaget (eller själva deklarera med `throws` att de inte heller hanterar det). Syntaxen (Anmärkning: Metodsyntaxen, inklusive `throws`-satsen: <https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4>) är:

```text
MethodDeclaration:
    {MethodModifier} MethodHeader MethodBody
MethodHeader:
    Result MethodDeclarator [Throws] 
    TypeParameters {Annotation} Result  
        MethodDeclarator [Throws]
```

I båda formerna av metoddeklaration (vanliga metoder på rad 4 och generiska metoder på rad 5) står `throws` i slutet av metodhuvudet, före metodkroppen.

Följande grammatik visar nyckelordet `throws` följt av en lista över undantagstyper:

```text
Throws:
    throws ExceptionTypeList
ExceptionTypeList:
    ExceptionType {, ExceptionType}
ExceptionType:
    ClassType 
    TypeVariable 
```

Tillåtna undantagstyper (`ExceptionType`) omfattar klasser som ärver från `Throwable` (`ClassType` i grammatiken, rad 6), till exempel:

```text
... throws IOException{...}       
... throws IllegalArgumentException{...} 
```

Det kan också röra sig om generiska undantagstyper, representerade av `TypeVariable` (rad 7). Dessa är ovanliga men förekommer ibland i hjälpmetoder eller gränssnitt.

Följande kod visar en generisk undantagsdeklaration i metoden `process`. Här anges `E` normalt som en typparameter för klassen eller metoden. Ibland tar metoden även emot `E` som parameter och anpassar sig efter det objekt som faktiskt skickas vid anropet:

```java
public <E extends Exception> void process() throws E {
    // code that may throw E
}
```

I nästa exempel tar metoden `throwException` emot ett undantag som parameter, utför en åtgärd och kastar sedan undantaget. Java tillåter bokstäver med diakritiska tecken och andra specialtecken i identifierare, men det är ovanligt att använda dem. Argumentets typ avgör vilken typ av undantag som kastas. Anropet till `throwException` på rad 12 kastar exempelvis ett `IllegalArgumentException`, medan anropet på rad 20 kastar ett `IOException`:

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

När exemplet körs blir utskriften:

```text
IllegalArgumentException: Invalid argument
IOException: I/O error
```

Om vi i ett exempel med databasåtkomst inte vill hantera ett `SQLException` i metoden kan vi lägga till en `throws`-sats i `main` (rad 5), även om ingen anropare då hanterar det:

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

I det här fallet måste resurserna också stängas (raderna 17–19), eftersom exemplet inte använder try-with-resources.

---

*Den här artikeln bygger på innehåll från boken [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), av Eduardo Kessler Piveta.*
