---
layout: post
title: "StudentDAO erbt von AbstractDAO<Student>"
date: 2026-11-20
lang: de
translation_id: aluno-dao-heranca-java
permalink: /de/studentdao-extending-abstractdao-student/
image: /images/dao/diagrama-abstractdao-en.png
share_text: >-
  Die Unterklasse liefert studentenspezifisches SQL und wandelt ResultSet-Zeilen in Student um.
---

`AbstractDAO<T>` enthält gemeinsame JDBC-Operationen. Für `student` definiert das Kapitel `StudentDAO extends AbstractDAO<Student>`: Damit bezeichnet `T` die Klasse `Student` mit Matrikelnummer und Namen.

<figure style="max-width: 540px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-abstractdao-en.png" alt="Klassenhierarchie aus dem Buch mit AbstractDAO, StudentDAO, Student und ConnectionData; die Beschriftungen entsprechen dem englischen Code." style="width: 100%; height: auto; display: block;">
  <figcaption>Klassenhierarchie aus dem Buch mit AbstractDAO, StudentDAO, Student und ConnectionData; die Beschriftungen entsprechen dem englischen Code.</figcaption>
</figure>

Die Importe lauten:

```java
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.Collection;
import java.util.List;
```

Die vollständige Unterklasse mit englischem SQL und Bezeichnern lautet:

```java
public class StudentDAO extends AbstractDAO<Student> {
    public void insert(Student student) {
        execute("insert into student (enrollment_number, name) " +
                 "values (?, ?)", 
                 List.of(student.getEnrollmentNumber(), student.getName()));
    }

    public void update(Student student) {
        execute("update student set name = ? " +
                 "where enrollment_number = ?", 
                  List.of(student.getName(), student.getEnrollmentNumber()));
    }

    public void delete(Student student) {
        execute("delete from student where enrollment_number = ?", 
                 List.of(student.getEnrollmentNumber()));
    }

    public Collection<Student> findAll() {
        return query("select * from student " + 
                         "order by enrollment_number");
    }

    protected Student map(ResultSet rs) {
        return new Student(rs.getInt("enrollment_number"), 
                         rs.getString("name"));
    }
}

```

`insert`, `update` und `delete` geben SQL und Parameterwerte an `execute` weiter. `List.of` hält die Reihenfolge der Werte passend zu den Fragezeichen. `findAll` übergibt eine nach `enrollment_number` sortierte Abfrage an `query`. `map(ResultSet rs)` liest `enrollment_number` und `name` und erzeugt daraus `Student`.

Das Beispiel nutzt `academic`, `student(enrollment_number, name)` und die festen Zugangsdaten `postgres`/`postgres` aus `ConnectionData`. Die Aufrufe des Clients bleiben unverändert.

<!-- DAO_RELATIONS_START -->
## Verwandte Artikel

- [AbstractDAO als generische Datenzugriffs-Superklasse](/de/abstractdao-a-generic-data-access-superclass/)
- [Die Klasse Student im DAO-Beispiel](/de/the-student-class-in-the-dao-example/)
- [Der Client bleibt nach der DAO-Vererbung gleich](/de/the-client-stays-the-same-after-dao-inheritance/)

Auf Englisch: [Englische Fassung](/en/studentdao-extending-abstractdao-student/).
<!-- DAO_RELATIONS_END -->

---

*Dieser Artikel beruht auf Inhalten des Buches [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) von Eduardo Kessler Piveta.*
