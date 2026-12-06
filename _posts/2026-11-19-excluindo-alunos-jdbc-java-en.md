---
layout: post
title: "Deleting Students with JDBC in Java"
date: 2026-12-05
lang: en
translation_id: excluindo-alunos-jdbc-java
permalink: /en/deleting-students-with-jdbc-in-java/
share_text: >-
  The book's example uses Statement.executeUpdate to delete all rows from the student table.
---

After inserting, listing, and updating students, the translated `DBExample` program deletes **all** rows from the `student` table in the PostgreSQL database `academic`. The variable `s` in the excerpt below is a `Statement` created from the JDBC connection. The code uses `executeUpdate`, a method that returns the number of affected rows:

```java
IO.println("Deleting all students..."); 
s.executeUpdate("delete from student");
```

The executed command is exactly:

```sql
delete from student
```

Because there is no `WHERE` clause, this operation deletes every row in the table, rather than a single student. The table itself remains; only its records are removed. In the complete program, the `Statement` and connection are closed explicitly at the end.

One of the book's exercises proposes deleting a specific student instead of all students. That change would require selecting the row by enrollment number. It **is not part of the example code shown above**.

---

*This article adapts content from the book [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), by Eduardo Kessler Piveta.*
