---
layout: post
title: "Listing Students with ResultSet in Java"
date: 2026-11-19
lang: en
translation_id: consultando-alunos-resultset-java
permalink: /en/listing-students-with-resultset-in-java/
share_text: >-
  The book uses Statement and ResultSet to list students by enrollment number with next, getInt, and getString.
---

In the English adaptation of the book's example, the query against the `student` table in the PostgreSQL database `academic` uses two JDBC interfaces. `Statement` represents the SQL statement; `ResultSet` represents the rows returned by `executeQuery`. The table has `enrollment_number` (integer) and `name` (text) columns.

The translated excerpt below belongs to the `main` method of `DBExample`. The variable `c` is a `Connection` already opened to this database. The code creates the statement, executes the query, and displays the students:

```java
IO.println("Listing students..."); 
var s = c.createStatement();      
var rs = s.executeQuery(
    "select * from student order by enrollment_number");
while (rs.next()) 
    IO.println(rs.getInt("enrollment_number") + " - " + 
        rs.getString("name")); 

```

The `ResultSet` cursor initially sits before the first row. Each call to `next()` advances one row and returns `true` while more results exist. For the current row, `getInt("enrollment_number")` reads the enrollment number and `getString("name")` reads the name. `ORDER BY enrollment_number` defines the listing order.

If the inserted students are 1 — Maria, 2 — Pedro, and 3 — João, the program displays those three rows in that order. In the book's complete program, the `ResultSet`, `Statement`, and connection are closed explicitly after the operations.

---

*This article adapts content from the book [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), by Eduardo Kessler Piveta.*
