---
layout: post
title: "Klient pozostaje taki sam po wprowadzeniu dziedziczenia DAO"
date: 2026-11-20
lang: pl
translation_id: cliente-dao-generico-java
permalink: /pl/the-client-stays-the-same-after-dao-inheritance/
share_text: >-
  DBExample zachowuje wywołania, gdy StudentDAO zaczyna dziedziczyć po AbstractDAO<Student>.
---

Książka pokazuje dwie wersje `StudentDAO`: pierwszą z całą logiką JDBC w jednej klasie i drugą ze wspólną nadklasą `AbstractDAO<Student>`. Metody `findAll`, `delete`, `insert` i `update` nadal są dostępne, więc `DBExample` nie wymaga zmian.

Ponownie przedstawiony kod klienta, z angielskimi nazwami i komunikatami:

```java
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

Program tak samo usuwa poprzednie dane, wstawia Marię, Pedra i João, wyświetla wyniki, zmienia nazwę przy numerze 1 i ponownie je wyświetla. Typ `dao` wynika z `new StudentDAO()`.

W tym powtórzonym listingu książka pomija import statyczny `import static java.lang.IO.println;` widoczny w pierwszym. Metoda `displayList` używa `IO::println`.

<!-- DAO_RELATIONS_START -->
## Powiązane artykuły

- [Używanie StudentDAO w DBExample](/pl/using-studentdao-from-dbexample/)
- [StudentDAO dziedziczy po AbstractDAO<Student>](/pl/studentdao-extending-abstractdao-student/)
- [Ćwiczenia z DAO, dziedziczenia i dostępu do danych](/pl/exercises-on-dao-inheritance-and-data-access/)

Po angielsku: [Wersja angielska](/en/the-client-stays-the-same-after-dao-inheritance/).
<!-- DAO_RELATIONS_END -->

---

*Ten artykuł powstał na podstawie książki [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) napisanej przez Eduardo Kessler Piveta.*
