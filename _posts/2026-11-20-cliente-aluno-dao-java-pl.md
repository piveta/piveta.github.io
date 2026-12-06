---
layout: post
title: "Używanie StudentDAO w DBExample"
date: 2026-11-20
lang: pl
translation_id: cliente-aluno-dao-java
permalink: /pl/using-studentdao-from-dbexample/
share_text: >-
  DBExample usuwa stare wiersze, dodaje troje studentów, wyświetla ich i zmienia jedną nazwę.
---

`DBExample` korzysta z `StudentDAO`. Wywołuje `findAll`, `delete`, `insert` i `update`, nie wykonując bezpośrednio SQL ani nie otwierając połączeń JDBC. Obiekty `Student` zawierają numer albumu i nazwę studenta.

Klasa z książki, z nazwami i komunikatami przełożonymi na angielski:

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

Program najpierw usuwa istniejące rekordy, aby można było uruchomić go ponownie. Następnie wstawia Marię, Pedra i João, wyświetla listę, zmienia nazwę przy numerze 1 na „Maria da Silva” i wyświetla listę ponownie. Metoda pomocnicza `displayList` wypisuje komunikat i elementy `Iterable<?>` przez `IO::println`.

Wynik z książki, tutaj w wersji angielskiej:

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

Istotne jest to, że klient zależy od publicznych metod DAO, a nie od wewnętrznej organizacji dostępu do danych.

<!-- DAO_RELATIONS_START -->
## Powiązane artykuły

- [Tworzenie StudentDAO z operacjami CRUD](/pl/building-studentdao-with-crud-operations/)
- [Klient pozostaje taki sam po wprowadzeniu dziedziczenia DAO](/pl/the-client-stays-the-same-after-dao-inheritance/)

Po angielsku: [Wersja angielska](/en/using-studentdao-from-dbexample/).
<!-- DAO_RELATIONS_END -->

---

*Ten artykuł powstał na podstawie książki [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) napisanej przez Eduardo Kessler Piveta.*
