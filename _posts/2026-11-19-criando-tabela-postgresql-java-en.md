---
layout: post
title: "Creating the Student Table in PostgreSQL"
date: 2026-12-04
lang: en
translation_id: criando-tabela-postgresql-java
permalink: /en/creating-the-student-table-in-postgresql/
share_text: >-
  Create the English adaptation's academic database and student table with local SQL instead of the pgAdmin interface.
---

This English adaptation of the book's data access example uses PostgreSQL and a database named `academic`. Its `student` table has two required columns: `enrollment_number`, an integer that uniquely identifies each student, and `name`, a string of up to 100 characters. The enrollment number is the primary key.

To prepare the same database **without using the pgAdmin interface**, connect to an administrative database on your local PostgreSQL server and run:

```sql
CREATE DATABASE academic;
```

Then connect to `academic` and run:

```sql
CREATE TABLE student (
    enrollment_number INTEGER PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

The `PRIMARY KEY` constraint prevents null or duplicate enrollment numbers. `NOT NULL` requires a name for every student. The identifiers `academic`, `student`, `enrollment_number`, and `name` are the English equivalents used consistently throughout these SQL and Java examples.

To access this database from Java, the PostgreSQL server must be running on `localhost` at port `5432`, and the PostgreSQL JDBC driver must be available to the project. The book's example uses `postgres` for both the username and password. If the local installation has another password, configure PostgreSQL to reproduce the values used in the example.

---

*This article adapts content from the book [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), by Eduardo Kessler Piveta.*
