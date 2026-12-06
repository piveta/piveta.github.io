---
layout: post
title: "Använd StudentDAO från DBExample"
date: 2026-11-20
lang: sv
translation_id: cliente-aluno-dao-java
permalink: /sv/using-studentdao-from-dbexample/
share_text: >-
  DBExample tar bort gamla rader, lägger till tre studenter, listar dem och ändrar ett namn.
---

`DBExample` är klient till `StudentDAO`. Klassen anropar `findAll`, `delete`, `insert` och `update` utan att själv köra SQL eller öppna JDBC-anslutningar. `Student`-objekten innehåller studentnummer och namn.

Bokens klientklass med namn och meddelanden översatta till engelska:

```java
import static java.lang.IO.println;

public class DBExample {
    public static void main(String[] args) {          
        var dao = new StudentDAO(); 
        println("Deleting all students...");
        for (var student : dao.findAll())          
            dao.delete(student);          
        println("Inserting students...");
        dao.insert(new Student(1, "Maria"));          
        dao.insert(new Student(2, "Pedro"));
        dao.insert(new Student(3, "João"));          
        displayList("Listing students...", dao.findAll());
        println("Updating a student...");
        dao.update(new Student(1, "Maria da Silva")); 
        displayList("Listing students...", dao.findAll());
    }
    // Helper method - displayList
    private static void displayList(String message, Iterable<?> items) {
        println(message);
        items.forEach(IO::println);
    }
}    
```

Programmet tar först bort befintliga poster så att exemplet kan köras igen. Därefter lägger det till Maria, Pedro och João, visar listan, ändrar namnet för nummer 1 till ”Maria da Silva” och visar listan igen. Hjälpmetoden `displayList` skriver ut ett meddelande och går igenom ett `Iterable<?>` med `IO::println`.

Bokens utskrift, här översatt till engelska:

```text
Deleting all students...
Inserting students...
Listing students...
1 - Maria
2 - Pedro
3 - João
Updating a student
Listing students...
1 - Maria da Silva
2 - Pedro
3 - João
```

Det viktiga är att klienten beror på DAO:ts publika metoder, inte på persistensens interna struktur.

<!-- DAO_RELATIONS_START -->
## Relaterade artiklar

- [Skapa StudentDAO med CRUD-operationer](/sv/building-studentdao-with-crud-operations/)
- [Klienten förblir densamma efter DAO-arv](/sv/the-client-stays-the-same-after-dao-inheritance/)

På engelska: [Engelsk version](/en/using-studentdao-from-dbexample/).
<!-- DAO_RELATIONS_END -->

---

*Den här artikeln bygger på innehåll från boken [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), av Eduardo Kessler Piveta.*
