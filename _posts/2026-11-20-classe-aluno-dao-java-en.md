---
layout: post
title: "The Student Class in the DAO Example"
date: 2026-11-20
lang: en
translation_id: classe-aluno-dao-java
permalink: /en/the-student-class-in-the-dao-example/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  Student stores an enrollment number and name while StudentDAO handles persistence.
---

In the book's data access example, each row of the `student` table corresponds to a `Student` object. The table has an integer `enrollment_number` primary key and a `name` column. The Java class represents those values without taking on JDBC operations.

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="Book UML diagram showing StudentDAO, Student and the ConnectionData record" style="width: 100%; height: auto; display: block;">
  <figcaption>The book's StudentDAO class diagram, with labels adapted to the English example.</figcaption>
</figure>

The book's class, with identifiers and comments adapted to English, is:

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

The fields are private. The constructor receives an enrollment number and a name and assigns them through the setter methods. `getEnrollmentNumber`, `setEnrollmentNumber`, `getName`, and `setName` expose those values. `toString()` returns `enrollment number - name`, which is useful when the object is displayed.

`Student` models the application entity; `StudentDAO` inserts, finds, updates, and deletes its data. The DAO uses the getters to fill SQL parameters and creates new `Student` objects from `ResultSet` rows.

The book notes that a `record` could represent a student more concisely. This example keeps a class, as in the original listing.

<!-- DAO_RELATIONS_START -->
## Related articles

- [The DAO Pattern for Data Access in Java](/en/the-dao-pattern-for-data-access-in-java/) — overview of the DAO pattern.
- [Building StudentDAO with CRUD Operations](/en/building-studentdao-with-crud-operations/) — initial DAO implementation.

Other language: [Portuguese version](/classe-aluno-dao-java/).
<!-- DAO_RELATIONS_END -->

---

*This article adapts content from the book [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), by Eduardo Kessler Piveta.*
