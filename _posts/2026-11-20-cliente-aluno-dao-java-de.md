---
layout: post
title: "StudentDAO aus DBExample verwenden"
date: 2026-11-20
lang: de
translation_id: cliente-aluno-dao-java
permalink: /de/using-studentdao-from-dbexample/
share_text: >-
  DBExample löscht alte Zeilen, fügt drei Studierende ein, listet sie auf und ändert einen Namen.
---

`DBExample` ist Client von `StudentDAO`. Die Klasse ruft `findAll`, `delete`, `insert` und `update` auf, ohne selbst SQL auszuführen oder JDBC-Verbindungen zu öffnen. Die `Student`-Objekte enthalten Matrikelnummer und Namen.

Die Buchklasse mit englisch übersetzten Namen und Meldungen lautet:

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

Zunächst entfernt das Programm vorhandene Datensätze, damit es erneut ausgeführt werden kann. Danach fügt es Maria, Pedro und João ein, zeigt die Liste, ändert den Namen zur Matrikelnummer 1 in „Maria da Silva“ und zeigt die Liste erneut. Die Hilfsmethode `displayList` gibt eine Meldung und die Elemente eines `Iterable<?>` über `IO::println` aus.

Die im Buch gezeigte Ausgabe, hier ins Englische übertragen, lautet:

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

Entscheidend ist die Abhängigkeit des Clients von den öffentlichen DAO-Methoden statt von den internen Details der Persistenz.

<!-- DAO_RELATIONS_START -->
## Verwandte Artikel

- [StudentDAO mit CRUD-Operationen erstellen](/de/building-studentdao-with-crud-operations/)
- [Der Client bleibt nach der DAO-Vererbung gleich](/de/the-client-stays-the-same-after-dao-inheritance/)

Auf Englisch: [Englische Fassung](/en/using-studentdao-from-dbexample/).
<!-- DAO_RELATIONS_END -->

---

*Dieser Artikel beruht auf Inhalten des Buches [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) von Eduardo Kessler Piveta.*
