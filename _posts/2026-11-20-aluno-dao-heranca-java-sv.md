---
layout: post
title: "StudentDAO ärver från AbstractDAO<Student>"
date: 2026-11-20
lang: sv
translation_id: aluno-dao-heranca-java
permalink: /sv/studentdao-extending-abstractdao-student/
image: /images/dao/diagrama-abstractdao-en.png
share_text: >-
  Subklassen ger SQL för studenter och omvandlar ResultSet-rader till Student-objekt.
---

`AbstractDAO<T>` innehåller gemensamma JDBC-operationer. För tabellen `student` definierar kapitlet `StudentDAO extends AbstractDAO<Student>`; då betecknar `T` klassen `Student` med studentnummer och namn.

<figure style="max-width: 540px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-abstractdao-en.png" alt="Klasshierarki från boken med AbstractDAO, StudentDAO, Student och ConnectionData; etiketterna följer den engelska koden." style="width: 100%; height: auto; display: block;">
  <figcaption>Klasshierarki från boken med AbstractDAO, StudentDAO, Student och ConnectionData; etiketterna följer den engelska koden.</figcaption>
</figure>

Importer:

```java
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.Collection;
import java.util.List;
```

Hela subklassen med SQL och identifierare på engelska:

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

`insert`, `update` och `delete` lämnar SQL och parametervärden till ärvda `execute`. Ordningen i `List.of` motsvarar frågetecknen. `findAll` lämnar en fråga sorterad efter `enrollment_number` till `query`. `map(ResultSet rs)` läser `enrollment_number` och `name` och skapar ett `Student`-objekt.

Exemplet använder `academic`, tabellen `student(enrollment_number, name)` och de fasta uppgifterna `postgres`/`postgres` från `ConnectionData`. Klientens publika anrop ändras inte.

<!-- DAO_RELATIONS_START -->
## Relaterade artiklar

- [AbstractDAO som generisk superklass för dataåtkomst](/sv/abstractdao-a-generic-data-access-superclass/)
- [Klassen Student i DAO-exemplet](/sv/the-student-class-in-the-dao-example/)
- [Klienten förblir densamma efter DAO-arv](/sv/the-client-stays-the-same-after-dao-inheritance/)

På engelska: [Engelsk version](/en/studentdao-extending-abstractdao-student/).
<!-- DAO_RELATIONS_END -->

---

*Den här artikeln bygger på innehåll från boken [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), av Eduardo Kessler Piveta.*
