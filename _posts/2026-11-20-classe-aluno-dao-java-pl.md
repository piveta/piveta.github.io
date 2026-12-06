---
layout: post
title: "Klasa Student w przykładzie DAO"
date: 2026-11-20
lang: pl
translation_id: classe-aluno-dao-java
permalink: /pl/the-student-class-in-the-dao-example/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  Student przechowuje numer albumu i imię oraz nazwisko, a StudentDAO odpowiada za trwałość danych.
---

Każdy wiersz `student(enrollment_number, name)` odpowiada obiektowi `Student`. `enrollment_number` jest kluczem głównym. Klasa Java reprezentuje te wartości i nie zawiera operacji JDBC.

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="Diagram klas z książki przedstawiający StudentDAO, Student i ConnectionData; etykiety odpowiadają kodowi angielskiemu." style="width: 100%; height: auto; display: block;">
  <figcaption>Diagram klas z książki przedstawiający StudentDAO, Student i ConnectionData; etykiety odpowiadają kodowi angielskiemu.</figcaption>
</figure>

Oto klasa z książki, z identyfikatorami i komentarzami dostosowanymi do angielskiego kodu:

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

Konstruktor przyjmuje numer i nazwę studenta, po czym zapisuje je przez settery. `getEnrollmentNumber`, `setEnrollmentNumber`, `getName` i `setName` odczytują lub zmieniają pola. `toString()` zwraca postać „numer - nazwa”. `StudentDAO` używa getterów do parametrów SQL i tworzy obiekty `Student` z wierszy `ResultSet`. Książka wspomina też o możliwości użycia `record`, lecz w tym przykładzie pozostaje klasa.

<!-- DAO_RELATIONS_START -->
## Powiązane artykuły

- [Wzorzec DAO w dostępie do danych w Javie](/pl/the-dao-pattern-for-data-access-in-java/)
- [Tworzenie StudentDAO z operacjami CRUD](/pl/building-studentdao-with-crud-operations/)

Po angielsku: [Wersja angielska](/en/the-student-class-in-the-dao-example/).
<!-- DAO_RELATIONS_END -->

---

*Ten artykuł powstał na podstawie książki [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) napisanej przez Eduardo Kessler Piveta.*
