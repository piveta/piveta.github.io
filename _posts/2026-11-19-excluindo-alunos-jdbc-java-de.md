---
layout: post
title: "Studierende mit JDBC löschen"
date: 2026-12-05
lang: de
translation_id: excluindo-alunos-jdbc-java
permalink: /de/deleting-students-with-jdbc-in-java/
share_text: >-
  Statement.executeUpdate entfernt im Beispiel sämtliche Zeilen aus student.
---

Nach dem Einfügen, Abfragen und Ändern löscht `DBExample` **alle** Datensätze aus `student`. Die Variable `s` ist ein aus der Verbindung erzeugtes `Statement`. `executeUpdate` führt den Befehl aus und liefert die Anzahl der betroffenen Zeilen.

```java
IO.println("Deleting all students..."); 
s.executeUpdate("delete from student");
```

Der ausgeführte SQL-Befehl lautet:

```sql
delete from student
```

Ohne `WHERE` werden alle Zeilen gelöscht, nicht nur ein einzelner Student. Die Tabelle selbst bleibt bestehen. Das Buch schlägt das gezielte Löschen nach Matrikelnummer als Übung vor; es gehört nicht zu diesem Code.

---

*Dieser Artikel beruht auf Inhalten des Buches [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) von Eduardo Kessler Piveta.*
