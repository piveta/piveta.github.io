---
layout: post
title: "Übungen zu DAO, Vererbung und Datenzugriff"
date: 2026-11-20
lang: de
translation_id: exercicios-dao-java
permalink: /de/exercises-on-dao-inheritance-and-data-access/
share_text: >-
  Zehn Aufgaben zu generierten Schlüsseln, Ausnahmen, Abfragen, DAO-Schnittstellen und neuen Entitäten.
---

Ausgangspunkt sind `Student`, `StudentDAO`, `ConnectionData` und `DBExample` mit `student(enrollment_number, name)` in `academic`. Die allgemeinere Variante lässt `StudentDAO` von `AbstractDAO<Student>` erben.

1. Lassen Sie die Matrikelnummer etwa durch eine *sequence* automatisch erzeugen und `insert` das Objekt mit dem generierten Schlüssel zurückgeben.
2. Untersuchen Sie die Behandlung eines Primärschlüsselkonflikts bei bereits vorhandener Matrikelnummer.
3. Ergänzen Sie `DBExample` um ein Menü für die Grundoperationen der Tabelle.
4. Schreiben Sie Methoden zur Suche nach Matrikelnummer und nach Namen mit einer vorgegebenen Teilzeichenfolge.
5. Sorgen Sie dafür, dass Clients wie `DBExample` Ausnahmen abfangen und behandeln können, statt nur Stacktraces anzuzeigen.
6. Untersuchen Sie, wie Springs `JDBCTemplate` JDBC vereinfachen kann.
7. Erstellen Sie mit Springs `JdbcClient` ein Beispiel für dieselbe Tabelle und vergleichen Sie es mit dem Kapitel.
8. Ersetzen Sie `AbstractDAO` durch eine DAO-Schnittstelle mit `default`-Methoden und implementieren Sie sie in `StudentDAO`.
9. Erweitern Sie `AbstractDAO` für Lehrende, Fächer und Klassen. Passen Sie die Datenbank an und modellieren Sie diese Entitäten und Studierende mit Records.
10. Erstellen Sie ein interaktives Menü für die Operationen der vorigen Aufgabe.

Die Aufgaben erweitern das Beispielprogramm; die Codeblöcke der übrigen Artikel bleiben unverändert.

<!-- DAO_RELATIONS_START -->
## Verwandte Artikel

- [StudentDAO mit CRUD-Operationen erstellen](/de/building-studentdao-with-crud-operations/)
- [StudentDAO erbt von AbstractDAO<Student>](/de/studentdao-extending-abstractdao-student/)
- [Quellen zu DAO und Datenzugriff](/de/dao-and-data-access-references/)

Auf Englisch: [Englische Fassung](/en/exercises-on-dao-inheritance-and-data-access/).
<!-- DAO_RELATIONS_END -->

---

*Dieser Artikel beruht auf Inhalten des Buches [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) von Eduardo Kessler Piveta.*
