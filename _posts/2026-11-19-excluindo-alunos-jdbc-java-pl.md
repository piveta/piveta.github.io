---
layout: post
title: "Usuwanie studentów przez JDBC"
date: 2026-12-05
lang: pl
translation_id: excluindo-alunos-jdbc-java
permalink: /pl/deleting-students-with-jdbc-in-java/
share_text: >-
  Statement.executeUpdate usuwa w przykładzie wszystkie wiersze tabeli student.
---

Po wstawianiu, odczycie i zmianach `DBExample` usuwa **wszystkie** rekordy z `student`. `s` to `Statement` utworzony z połączenia. `executeUpdate` wykonuje polecenie i zwraca liczbę zmienionych wierszy.

```java
IO.println("Deleting all students..."); 
s.executeUpdate("delete from student");
```

Wykonywane polecenie SQL to:

```sql
delete from student
```

Bez `WHERE` usuwane są wszystkie wiersze, lecz definicja tabeli pozostaje. Usunięcie jednego studenta według numeru jest ćwiczeniem z książki, a nie częścią tego kodu.

---

*Ten artykuł powstał na podstawie książki [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) napisanej przez Eduardo Kessler Piveta.*
