---
layout: post
title: "Odczyt studentów przez ResultSet"
date: 2026-11-19
lang: pl
translation_id: consultando-alunos-resultset-java
permalink: /pl/listing-students-with-resultset-in-java/
share_text: >-
  Statement i ResultSet przechodzą przez wiersze uporządkowane według numeru studenta.
---

`Statement` reprezentuje instrukcję SQL, a `ResultSet` wiersze zwrócone przez `executeQuery`. Fragment pochodzi z `DBExample`: `c` jest otwartym połączeniem z `academic`, a tabela `student` ma kolumny `enrollment_number` i `name`.

```java
IO.println("Listing students..."); 
var s = c.createStatement();      
var rs = s.executeQuery(
    "select * from student order by enrollment_number");
while (rs.next()) 
    IO.println(rs.getInt("enrollment_number") + " - " + 
        rs.getString("name")); 

```

Kursor `ResultSet` początkowo znajduje się przed pierwszym wierszem. `next()` przechodzi dalej i zwraca `true`, dopóki istnieją następne wyniki. `getInt("enrollment_number")` odczytuje numer, a `getString("name")` nazwę bieżącego wiersza. `ORDER BY enrollment_number` ustala kolejność. Pełny program zamyka wynik, instrukcję i połączenie.

---

*Ten artykuł powstał na podstawie książki [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) napisanej przez Eduardo Kessler Piveta.*
