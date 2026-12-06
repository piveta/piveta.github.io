---
layout: post
title: "Using StudentDAO from DBExample"
date: 2026-11-20
lang: en
translation_id: cliente-aluno-dao-java
permalink: /en/using-studentdao-from-dbexample/
share_text: >-
  DBExample deletes old rows, inserts three students, lists them, and updates one name through StudentDAO.
---

<!-- DAO_CONTEXT_START -->
**Context:** This client uses the [first StudentDAO implementation](/en/building-studentdao-with-crud-operations/).
<!-- DAO_CONTEXT_END -->

In the book's example, `DBExample` is a client of `StudentDAO`. The DAO offers `findAll`, `delete`, `insert`, and `update`; it receives or returns `Student` objects with an enrollment number and a name. The client does not run SQL or open JDBC connections directly.

The book's client class, with its own identifiers and messages translated, is:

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

Before the insertions, `findAll()` returns existing students and the loop calls `delete` for each one. This lets the example run repeatedly without duplicating enrollment numbers 1, 2, and 3. It then inserts Maria, Pedro, and João, displays the list, changes the name associated with enrollment number 1 to Maria da Silva, and displays the list again.

The helper `displayList` receives a message and an `Iterable<?>`; it prints the message and uses `IO::println` for each element. The code statically imports `println` from `java.lang.IO`.

If all operations finish, the book shows the following output, translated here:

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

This small example keeps presentation and business rules in one client class. A larger application could separate them. The relevant point here is that the client depends on the DAO's public operations, not on how persistence is organized internally.

<!-- DAO_RELATIONS_START -->
## Related articles

- [Building StudentDAO with CRUD Operations](/en/building-studentdao-with-crud-operations/) — initial DAO implementation.
- [The Client Stays the Same After DAO Inheritance](/en/the-client-stays-the-same-after-dao-inheritance/) — client after refactoring.

Other language: [Portuguese version](/cliente-aluno-dao-java/).
<!-- DAO_RELATIONS_END -->

---

*This article adapts content from the book [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), by Eduardo Kessler Piveta.*
