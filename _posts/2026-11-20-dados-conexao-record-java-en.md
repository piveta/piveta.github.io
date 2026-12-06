---
layout: post
title: "A Record for JDBC Connection Data"
date: 2026-11-20
lang: en
translation_id: dados-conexao-record-java
permalink: /en/a-record-for-jdbc-connection-data/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  ConnectionData holds the fixed PostgreSQL URL, username, and password used in the DAO example.
---

To open a JDBC connection, the DAO needs a database address, username, and password. The book groups these values in a `record`, translated here as `ConnectionData`. A record concisely declares a group of values and automatically supplies private components, accessors, and implementations of `equals`, `hashCode`, and `toString`.

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="Book UML diagram showing StudentDAO, Student and the ConnectionData record" style="width: 100%; height: auto; display: block;">
  <figcaption>The book's StudentDAO class diagram, with labels adapted to the English example.</figcaption>
</figure>

The book's code, with its own identifiers and database name translated, is:

```java
public record ConnectionData(String server, 
    String user, String password) {
    public ConnectionData() {
        this("jdbc:postgresql://localhost:5432/academic",
             "postgres", "postgres");
    }
}    
```

The no-argument constructor calls the canonical constructor with fixed values: the PostgreSQL database `academic` on `localhost:5432`, username `postgres`, and password `postgres`. The DAO obtains them through `server()`, `user()`, and `password()` before calling `DriverManager.getConnection`.

These credentials belong to the book's teaching example. To run the code unchanged, the local PostgreSQL installation must use those values. The record avoids repeating the three literals in every DAO operation.

<!-- DAO_RELATIONS_START -->
## Related articles

- [Building StudentDAO with CRUD Operations](/en/building-studentdao-with-crud-operations/) — initial DAO implementation.
- [AbstractDAO: A Generic Data Access Superclass](/en/abstractdao-a-generic-data-access-superclass/) — shared infrastructure.

Other language: [Portuguese version](/dados-conexao-record-java/).
<!-- DAO_RELATIONS_END -->

---

*This article adapts content from the book [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), by Eduardo Kessler Piveta.*
