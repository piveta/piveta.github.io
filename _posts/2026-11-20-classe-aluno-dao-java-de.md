---
layout: post
title: "Die Klasse Student im DAO-Beispiel"
date: 2026-11-20
lang: de
translation_id: classe-aluno-dao-java
permalink: /de/the-student-class-in-the-dao-example/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  Student speichert Matrikelnummer und Namen, während StudentDAO die Persistenz übernimmt.
---

Jede Zeile von `student(enrollment_number, name)` entspricht einem `Student`-Objekt. Die Matrikelnummer ist der Primärschlüssel. Die Java-Klasse bildet diese Werte ab, ohne selbst JDBC-Operationen auszuführen.

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="Klassendiagramm aus dem Buch mit StudentDAO, Student und ConnectionData; die Beschriftungen entsprechen dem englischen Code." style="width: 100%; height: auto; display: block;">
  <figcaption>Klassendiagramm aus dem Buch mit StudentDAO, Student und ConnectionData; die Beschriftungen entsprechen dem englischen Code.</figcaption>
</figure>

Die Buchklasse mit englisch angepassten Bezeichnern und Kommentaren lautet:

```java
public class Student {
    // Attributes
    private Integer enrollmentNumber;
    private String name;
    // Constructor
    public Student(Integer enrollmentNumber, String name) {
        setEnrollmentNumber(enrollmentNumber);
        setName(name);
    }
    // Accessor and mutator methods
    public Integer getEnrollmentNumber() {
        return enrollmentNumber;
    }
    public void setEnrollmentNumber(Integer enrollmentNumber) {
        this.enrollmentNumber = enrollmentNumber;
    }
    public String getName() {
        return name;
    }
    public void setName(String name) {
        this.name = name;
    }
    // Override of toString
    @Override
    public final String toString() {
        return getEnrollmentNumber() + " - " + getName();
    }
} 
```

Der Konstruktor übernimmt Matrikelnummer und Namen über die Setter. `getEnrollmentNumber`, `setEnrollmentNumber`, `getName` und `setName` lesen oder ändern die Felder. `toString()` gibt „Nummer - Name“ zurück. `StudentDAO` verwendet die Getter für SQL-Parameter und erstellt `Student`-Objekte aus `ResultSet`-Zeilen. Das Buch erwähnt, dass auch ein `record` möglich wäre; hier bleibt es bei einer Klasse.

<!-- DAO_RELATIONS_START -->
## Verwandte Artikel

- [Das DAO-Muster für Datenzugriff in Java](/de/the-dao-pattern-for-data-access-in-java/)
- [StudentDAO mit CRUD-Operationen erstellen](/de/building-studentdao-with-crud-operations/)

Auf Englisch: [Englische Fassung](/en/the-student-class-in-the-dao-example/).
<!-- DAO_RELATIONS_END -->

---

*Dieser Artikel beruht auf Inhalten des Buches [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) von Eduardo Kessler Piveta.*
