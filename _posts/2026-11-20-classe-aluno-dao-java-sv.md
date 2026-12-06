---
layout: post
title: "Klassen Student i DAO-exemplet"
date: 2026-11-20
lang: sv
translation_id: classe-aluno-dao-java
permalink: /sv/the-student-class-in-the-dao-example/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  Student lagrar studentnummer och namn medan StudentDAO ansvarar för persistensen.
---

Varje rad i `student(enrollment_number, name)` motsvarar ett `Student`-objekt. `enrollment_number` är primärnyckel. Java-klassen representerar dessa värden men utför inte JDBC-operationer.

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="Klassdiagram från boken med StudentDAO, Student och ConnectionData; etiketterna följer den engelska koden." style="width: 100%; height: auto; display: block;">
  <figcaption>Klassdiagram från boken med StudentDAO, Student och ConnectionData; etiketterna följer den engelska koden.</figcaption>
</figure>

Här är bokens klass med egna identifierare och kommentarer anpassade till engelska:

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

Konstruktorn tar emot nummer och namn och tilldelar dem via setter-metoder. `getEnrollmentNumber`, `setEnrollmentNumber`, `getName` och `setName` läser eller ändrar fälten. `toString()` ger ”nummer - namn”. `StudentDAO` använder getter-metoderna för SQL-parametrar och skapar `Student` från `ResultSet`-rader. Boken nämner att ett `record` också vore möjligt, men använder här en klass.

<!-- DAO_RELATIONS_START -->
## Relaterade artiklar

- [DAO-mönstret för dataåtkomst i Java](/sv/the-dao-pattern-for-data-access-in-java/)
- [Skapa StudentDAO med CRUD-operationer](/sv/building-studentdao-with-crud-operations/)

På engelska: [Engelsk version](/en/the-student-class-in-the-dao-example/).
<!-- DAO_RELATIONS_END -->

---

*Den här artikeln bygger på innehåll från boken [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), av Eduardo Kessler Piveta.*
