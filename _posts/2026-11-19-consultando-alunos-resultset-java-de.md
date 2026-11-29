---
layout: post
title: "Studierende mit ResultSet abfragen"
date: 2026-11-19
lang: de
translation_id: consultando-alunos-resultset-java
permalink: /de/listing-students-with-resultset-in-java/
share_text: >-
  Statement und ResultSet durchlaufen die nach Matrikelnummer sortierten Datensätze.
---

Bei einer JDBC-Abfrage stellt `Statement` die SQL-Anweisung dar; `ResultSet` enthält die von `executeQuery` gelieferten Zeilen. Der Ausschnitt stammt aus `DBExample`: `c` ist die offene Verbindung zu `academic`, und `student` besitzt die Spalten `enrollment_number` und `name`.

```java
IO.println("Listing students..."); 
var s = c.createStatement();      
var rs = s.executeQuery(
    "select * from student order by enrollment_number");
while (rs.next()) 
    IO.println(rs.getInt("enrollment_number") + " - " + 
        rs.getString("name")); 

```

Der Cursor des `ResultSet` steht zunächst vor der ersten Zeile. `next()` rückt jeweils eine Zeile vor und liefert `true`, solange weitere Zeilen vorhanden sind. `getInt("enrollment_number")` liest die Matrikelnummer, `getString("name")` den Namen der aktuellen Zeile. `ORDER BY enrollment_number` legt die Reihenfolge fest. Das vollständige Programm schließt Ergebnis, Anweisung und Verbindung.

---

*Dieser Artikel beruht auf Inhalten des Buches [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) von Eduardo Kessler Piveta.*
