---
layout: post
title: "The Client Stays the Same After DAO Inheritance"
date: 2026-11-20
lang: en
translation_id: cliente-dao-generico-java
permalink: /en/the-client-stays-the-same-after-dao-inheritance/
share_text: >-
  DBExample continues to use StudentDAO when the implementation begins to inherit from AbstractDAO<Student>.
---

<!-- DAO_CONTEXT_START -->
**Context:** Compare the [first client](/en/using-studentdao-from-dbexample/) with the [StudentDAO that extends AbstractDAO](/en/studentdao-extending-abstractdao-student/).
<!-- DAO_CONTEXT_END -->

The book presents two implementations of `StudentDAO`. The first keeps all JDBC logic in one class; the second inherits the shared infrastructure from `AbstractDAO<Student>`. The client still has `findAll`, `delete`, `insert`, and `update`. Therefore, `DBExample` does not need to change when the DAO's internal implementation is reorganized.

This is the client listing repeated by the book for the inheritance-based version, with names and messages translated:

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

As in the first version, the code deletes previously registered students, inserts Maria, Pedro, and João, lists the rows, changes the name for enrollment number 1, and lists again. The type of `dao` is inferred from `new StudentDAO()`; the client does not need to know that the class now extends `AbstractDAO<Student>`.

In this repeated listing, the book omits the static `println` import shown with the first client listing: `import static java.lang.IO.println;`. The method calls above otherwise follow the book's listing; the `displayList` helper uses `IO::println`.

The unchanged client demonstrates the value of separating responsibilities. Data access code can be reorganized for reuse without spreading connection, SQL, or inheritance details into the client.

<!-- DAO_RELATIONS_START -->
## Related articles

- [Using StudentDAO from DBExample](/en/using-studentdao-from-dbexample/) — client of the initial DAO.
- [StudentDAO Extending AbstractDAO<Student>](/en/studentdao-extending-abstractdao-student/) — DAO after inheritance.
- [Exercises on DAO, Inheritance, and Data Access](/en/exercises-on-dao-inheritance-and-data-access/) — practice exercises.

Other language: [Portuguese version](/cliente-dao-generico-java/).
<!-- DAO_RELATIONS_END -->

---

*This article adapts content from the book [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), by Eduardo Kessler Piveta.*
