---
layout: post
title: "Exercises on DAO, Inheritance, and Data Access"
date: 2026-11-20
lang: en
translation_id: exercicios-dao-java
permalink: /en/exercises-on-dao-inheritance-and-data-access/
share_text: >-
  Ten chapter exercises on generated keys, exceptions, queries, DAO interfaces, and new entities.
---

<!-- DAO_CONTEXT_START -->
**Context:** The exercises build on the [initial implementation](/en/building-studentdao-with-crud-operations/) and the [inheritance-based version](/en/studentdao-extending-abstractdao-student/).
<!-- DAO_CONTEXT_END -->

The chapter exercises start from an application with `Student`, `StudentDAO`, `ConnectionData`, and `DBExample`. The DAO accesses the PostgreSQL table `student(enrollment_number, name)` in the `academic` database. The more general version has `StudentDAO` extend `AbstractDAO<Student>`. Make the following changes and investigations:

1. Use an automatically generated field when inserting students. The database should generate the enrollment number, for example through a *sequence*. Make `insert` return the object with its generated key.
2. Study how to handle a primary key violation when a student's enrollment number already exists in the database.
3. Modify `DBExample` to provide a menu for the student table's basic operations.
4. Write methods to find one student by enrollment number and all students whose names contain a specified substring.
5. Change the classes so exceptions are not merely caught and displayed as stack traces. Let clients of `StudentDAO`, such as `DBExample`, catch and handle them.
6. Investigate how Spring's `JDBCTemplate` can simplify JDBC data access.
7. Study Spring's `JdbcClient` API and build an example for the same table. Compare it with the chapter's implementation.
8. Replace `AbstractDAO` with a DAO interface. Use `default` methods for common functionality and have `StudentDAO` implement the interface.
9. Extend `AbstractDAO` to manage professors, courses, and classes. Adapt the database and use records instead of classes to represent those entities and students.
10. Create an interactive menu for the operations implemented in the previous exercise.

These tasks modify or extend the example program; they do not change the code listings in the other articles.

<!-- DAO_RELATIONS_START -->
## Related articles

- [Building StudentDAO with CRUD Operations](/en/building-studentdao-with-crud-operations/) — initial DAO implementation.
- [StudentDAO Extending AbstractDAO<Student>](/en/studentdao-extending-abstractdao-student/) — DAO after inheritance.
- [DAO and Data Access References](/en/dao-and-data-access-references/) — further references.

Other language: [Portuguese version](/exercicios-dao-java/).
<!-- DAO_RELATIONS_END -->

---

*This article adapts content from the book [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), by Eduardo Kessler Piveta.*
