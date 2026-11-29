---
layout: post
title: "Läsa studenter med ResultSet"
date: 2026-11-19
lang: sv
translation_id: consultando-alunos-resultset-java
permalink: /sv/listing-students-with-resultset-in-java/
share_text: >-
  Statement och ResultSet går igenom rader sorterade efter studentnummer.
---

`Statement` representerar SQL-satsen och `ResultSet` raderna från `executeQuery`. Utdraget kommer från `DBExample`: `c` är den öppna anslutningen till `academic`, och tabellen `student` har `enrollment_number` och `name`.

```java
IO.println("Listing students..."); 
var s = c.createStatement();      
var rs = s.executeQuery(
    "select * from student order by enrollment_number");
while (rs.next()) 
    IO.println(rs.getInt("enrollment_number") + " - " + 
        rs.getString("name")); 

```

Markören i `ResultSet` står först före den första raden. `next()` går vidare och returnerar `true` så länge fler rader finns. `getInt("enrollment_number")` läser studentnumret och `getString("name")` namnet i aktuell rad. `ORDER BY enrollment_number` bestämmer ordningen. Det fullständiga programmet stänger resultat, sats och anslutning.

---

*Den här artikeln bygger på innehåll från boken [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), av Eduardo Kessler Piveta.*
