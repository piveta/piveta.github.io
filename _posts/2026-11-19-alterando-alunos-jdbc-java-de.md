---
layout: post
title: "Einen Studierendennamen mit JDBC ändern"
date: 2026-11-19
lang: de
translation_id: alterando-alunos-jdbc-java
permalink: /de/updating-a-students-name-with-jdbc/
share_text: >-
  Ein parametrisiertes UPDATE ändert den Namen zur Matrikelnummer 1.
---

Das Beispiel ändert einen Datensatz in `student` innerhalb der Datenbank `academic`. `WHERE enrollment_number = ?` wählt die Zeile über ihren Primärschlüssel aus. `c` ist eine JDBC-Verbindung und `p` die bereits zuvor in `DBExample` verwendete `PreparedStatement`-Variable.

```java
IO.println("Updating a student..."); 
p = c.prepareStatement(
    "update student set name = ? where enrollment_number = ?");
p.setInt(2, 1);
p.setString(1, "Maria da Silva");
p.execute(); 
```

Die Positionen entsprechen der Reihenfolge der Fragezeichen: 1 steht für den neuen Namen, 2 für die Matrikelnummer. Deshalb identifiziert `setInt(2, 1)` die Zeile und `setString(1, "Maria da Silva")` setzt den Namen. Die entsprechende SQL-Anweisung lautet:

```sql
update student set name = 'Maria da Silva' where enrollment_number = 1
```

Ist Matrikelnummer 1 vorhanden, wird `1 - Maria` zu `1 - Maria da Silva`. Andernfalls ändert sich keine Zeile. Das vollständige Programm listet die Studierenden anschließend erneut auf.

---

*Dieser Artikel beruht auf Inhalten des Buches [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) von Eduardo Kessler Piveta.*
