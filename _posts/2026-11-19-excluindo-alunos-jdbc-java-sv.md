---
layout: post
title: "Ta bort studenter med JDBC"
date: 2026-12-05
lang: sv
translation_id: excluindo-alunos-jdbc-java
permalink: /sv/deleting-students-with-jdbc-in-java/
share_text: >-
  Statement.executeUpdate tar bort samtliga rader från student i exemplet.
---

Efter infogning, läsning och ändring tar `DBExample` bort **alla** rader i `student`. `s` är ett `Statement` skapat från anslutningen. `executeUpdate` kör kommandot och returnerar antalet berörda rader.

```java
IO.println("Deleting all students..."); 
s.executeUpdate("delete from student");
```

SQL-kommandot som körs är:

```sql
delete from student
```

Utan `WHERE` tas alla rader bort, medan tabellens definition finns kvar. Boken föreslår att ta bort en enskild student efter nummer som övning; den ändringen ingår inte i koden ovan.

---

*Den här artikeln bygger på innehåll från boken [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), av Eduardo Kessler Piveta.*
