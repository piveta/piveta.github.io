---
layout: post
title: "Klauzula throws w Javie"
date: 2026-11-18
lang: pl
translation_id: clausula-throws-java
permalink: /pl/throws-clause-in-java/
share_text: >-
  Klauzula throws deklaruje wyjątki propagowane przez metodę. Przykłady pokazują składnię, generyczne typy wyjątków oraz metodę JDBC propagującą SQLException.
---

Jeśli metoda może zgłosić wyjątek sprawdzany, ale sama nie potrafi go obsłużyć, albo lepiej zrobić to w metodzie wywołującej, może zadeklarować wyjątek klauzulą `throws` w swojej sygnaturze. Wtedy wywołujące ją metody odpowiadają za obsługę wyjątku (lub także deklarują przez `throws`, że go nie obsłużą). Składnia (Uwaga: składnia metod, w tym klauzuli `throws`: <https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4>) jest następująca:

```text
MethodDeclaration:
    {MethodModifier} MethodHeader MethodBody
MethodHeader:
    Result MethodDeclarator [Throws] 
    TypeParameters {Annotation} Result  
        MethodDeclarator [Throws]
```

W obu formach deklaracji (zwykła metoda w wierszu 4 i metoda generyczna w wierszu 5) `throws` występuje na końcu nagłówka metody, przed jej ciałem.

Poniższa gramatyka przedstawia słowo kluczowe `throws`, po którym następuje lista typów wyjątków:

```text
Throws:
    throws ExceptionTypeList
ExceptionTypeList:
    ExceptionType {, ExceptionType}
ExceptionType:
    ClassType 
    TypeVariable 
```

Do dozwolonych typów (`ExceptionType`) należą klasy rozszerzające `Throwable` (`ClassType` w gramatyce, wiersz 6), na przykład:

```text
... throws IOException{...}       
... throws IllegalArgumentException{...} 
```

Mogą to być także generyczne typy wyjątków reprezentowane przez `TypeVariable` (wiersz 7). Są rzadkie, ale czasami występują w metodach pomocniczych lub interfejsach.

Poniższy fragment pokazuje deklarację generycznego wyjątku w metodzie `process`. `E` zwykle jest parametrem typu klasy lub metody. Czasem metoda otrzymuje też `E` jako parametr i dostosowuje się do obiektu faktycznie przekazanego podczas wywołania:

```java
public <E extends Exception> void process() throws E {
    // code that may throw E
}
```

W następnym przykładzie metoda `throwException` otrzymuje wyjątek jako parametr, wykonuje pewną operację, a następnie zgłasza ten wyjątek. Java dopuszcza znaki akcentowane, cedyle i inne znaki specjalne w identyfikatorach, choć rzadko się ich używa. Typ argumentu określa typ zgłaszanego wyjątku. Wywołanie `throwException` w wierszu 12 zgłasza na przykład `IllegalArgumentException`, a wywołanie w wierszu 20 — `IOException`:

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

Uruchomienie przykładu dałoby wynik:

```text
IllegalArgumentException: Invalid argument
IOException: I/O error
```

Jeśli w przykładzie dostępu do bazy danych nie chcemy obsługiwać `SQLException` w samej metodzie, możemy dodać klauzulę `throws` do `main` (wiersz 5), choć tutaj żaden wywołujący jej nie obsłuży:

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

Musimy także zamknąć zasoby (wiersze 17–19), ponieważ przykład nie używa instrukcji `try` z zasobami.

---

*Artykuł opracowano na podstawie książki [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) autorstwa Eduardo Kessler Piveta.*
