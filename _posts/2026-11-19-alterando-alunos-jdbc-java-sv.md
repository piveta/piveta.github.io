---
layout: post
title: "Ändra en students namn med JDBC"
date: 2026-11-19
lang: sv
translation_id: alterando-alunos-jdbc-java
permalink: /sv/updating-a-students-name-with-jdbc/
share_text: >-
  En parameteriserad UPDATE ändrar namnet för studentnummer 1.
---

Exemplet ändrar en rad i `student` i databasen `academic`. `WHERE enrollment_number = ?` väljer studenten med primärnyckeln. `c` är JDBC-anslutningen och `p` den `PreparedStatement`-variabel som redan använts i `DBExample`.

```java
IO.println("Updating a student..."); 
p = c.prepareStatement(
    "update student set name = ? where enrollment_number = ?");
p.setInt(2, 1);
p.setString(1, "Maria da Silva");
p.execute(); 
```

Positionerna följer frågetecknens ordning: 1 är det nya namnet och 2 studentnumret. Därför väljer `setInt(2, 1)` raden och `setString(1, "Maria da Silva")` anger namnet. Motsvarande SQL är:

```sql
update student set name = 'Maria da Silva' where enrollment_number = 1
```

Om studentnummer 1 finns blir `1 - Maria` till `1 - Maria da Silva`; annars ändras ingen rad. Det fullständiga programmet listar studenterna på nytt.

---

*Den här artikeln bygger på innehåll från boken [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), av Eduardo Kessler Piveta.*
