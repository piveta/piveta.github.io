---
layout: post
title: "Updating a Student's Name with JDBC"
date: 2026-11-19
lang: en
translation_id: alterando-alunos-jdbc-java
permalink: /en/updating-a-students-name-with-jdbc/
share_text: >-
  The book's UPDATE changes the name for enrollment number 1 to Maria da Silva through PreparedStatement.
---

To update a student, the English adaptation of the book's example uses a `PreparedStatement` with an `UPDATE` command on the `student` table in the PostgreSQL database `academic`. The condition `WHERE enrollment_number = ?` selects the row by its primary key. In the translated excerpt, `c` is an open JDBC connection, and `p` is the `PreparedStatement` variable previously used in the `main` method of `DBExample`.

```java
IO.println("Updating a student..."); 
p = c.prepareStatement(
    "update student set name = ? where enrollment_number = ?");
p.setInt(2, 1);
p.setString(1, "Maria da Silva");
p.execute(); 
```

The parameters follow the order of the question marks in the SQL command. Position **1** is the new name, and position **2** is the enrollment number. The code therefore supplies the enrollment number with `setInt(2, 1)` and the new name with `setString(1, "Maria da Silva")`. `execute()` applies the update.

The corresponding SQL statement in the English adaptation is:

```sql
update student set name = 'Maria da Silva' where enrollment_number = 1
```

The operation changes `1 - Maria` into `1 - Maria da Silva`. The complete program lists the students again after the update and closes the statements and connection at the end. If no student has enrollment number 1, the command changes no rows.

---

*This article adapts content from the book [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), by Eduardo Kessler Piveta.*
