---
layout: post
title: "Closing JDBC Resources in Java"
date: 2026-12-01
lang: en
translation_id: liberando-recursos-jdbc-java
permalink: /en/closing-jdbc-resources-in-java/
share_text: >-
  The book's example explicitly closes ResultSet, Statement, PreparedStatement, and Connection with close calls.
---

The book's data access program opens a connection (`Connection`), an ordinary statement (`Statement`), a parameterized statement (`PreparedStatement`), and a result set (`ResultSet`). These objects use resources in both the program and the database and must be released when they are no longer needed.

At the end of the `main` method of `DBExample`, the variables `rs`, `s`, `p`, and `c` are explicitly closed in this order with `close()`:

```java
 rs.close(); 
 s.close();
 p.close();
 c.close();   
```

These interfaces implement `AutoCloseable`, directly or through inheritance. The book shows manual calls because, at this point in the example, JDBC exceptions are propagated with `throws SQLException` rather than handled in `main`. The `close()` calls can also throw `SQLException`.

If all operations complete normally, the English version of the book's complete output is:

```text
Inserting students...
Listing students...
1 - Maria
2 - Pedro
3 - João
Updating a student...
Listing students...
1 - Maria da Silva
2 - Pedro
3 - João
Deleting all students...    
```

The output includes the three students after insertion, a new listing after Maria's name changes, and the message for deleting all rows. The book also proposes studying try-with-resources as an exercise to avoid manual `close()` calls. That exercise **does not change the code reproduced in this article**.

---

*This article adapts content from the book [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), by Eduardo Kessler Piveta.*
