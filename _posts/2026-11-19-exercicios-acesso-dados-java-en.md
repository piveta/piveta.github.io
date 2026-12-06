---
layout: post
title: "Java Data Access Exercises"
date: 2026-11-19
lang: en
translation_id: exercicios-acesso-dados-java
permalink: /en/java-data-access-exercises/
share_text: >-
  Ten book exercises on PostgreSQL, student searches and deletion, generated IDs, exceptions, resources, methods, and a menu.
---

The following exercises use the English adaptation of the book's `DBExample` program as a starting point. It accesses the `academic` database and the `student` table, with `enrollment_number` and `name` columns, through JDBC. The program inserts, lists, updates, and deletes students. Make the following changes and extensions:

1. Install PostgreSQL or another relational database of your choice and implement the example, including database creation.
2. Change the program to search for students by enrollment number.
3. Add the ability to delete a particular student instead of deleting all students.
4. Add the ability to search for students by name.
5. Change the program so the enrollment number is generated automatically, for example using a *sequence*. Consult the documentation for the chosen DBMS.
6. Change the program so `main` handles exceptions instead of simply propagating them when they occur.
7. Study try-with-resources so there is no need to close `Connection`, `Statement`, `PreparedStatement`, and `ResultSet` manually.
8. Move the operation that lists all students into a separate function inside `DBExample`.
9. Move the remaining operations into methods of `DBExample` as well.
10. Create a menu that lets the user choose operations on the student table: insertion, update, deletion, listing, and others.

These are the chapter's ten proposed exercises. They change the program used as a starting point; the changes are not applied to the original example code.

---

*This article adapts content from the book [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), by Eduardo Kessler Piveta.*
