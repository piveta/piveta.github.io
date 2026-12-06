---
layout: post
title: "Klienten förblir densamma efter DAO-arv"
date: 2026-11-20
lang: sv
translation_id: cliente-dao-generico-java
permalink: /sv/the-client-stays-the-same-after-dao-inheritance/
share_text: >-
  DBExample använder samma metoder när StudentDAO börjar ärva från AbstractDAO<Student>.
---

Boken visar två versioner av `StudentDAO`: den första innehåller all JDBC-logik, den andra ärver gemensam infrastruktur från `AbstractDAO<Student>`. `findAll`, `delete`, `insert` och `update` finns kvar, så `DBExample` behöver inte ändras.

Den återgivna klientkoden för arvsvarianten, med engelska namn och meddelanden:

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

Programmet tar fortfarande bort gamla poster, lägger till Maria, Pedro och João, listar dem, ändrar namnet för nummer 1 och listar igen. Typen för `dao` härleds från `new StudentDAO()`.

I denna upprepade listning utelämnar boken den statiska importen `import static java.lang.IO.println;` som finns i den första. Hjälpmetoden `displayList` använder `IO::println`.

<!-- DAO_RELATIONS_START -->
## Relaterade artiklar

- [Använd StudentDAO från DBExample](/sv/using-studentdao-from-dbexample/)
- [StudentDAO ärver från AbstractDAO<Student>](/sv/studentdao-extending-abstractdao-student/)
- [Övningar om DAO, arv och dataåtkomst](/sv/exercises-on-dao-inheritance-and-data-access/)

På engelska: [Engelsk version](/en/the-client-stays-the-same-after-dao-inheritance/).
<!-- DAO_RELATIONS_END -->

---

*Den här artikeln bygger på innehåll från boken [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), av Eduardo Kessler Piveta.*
