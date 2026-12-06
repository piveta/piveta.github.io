---
layout: post
title: "StudentDAO Extending AbstractDAO<Student>"
date: 2026-11-20
lang: en
translation_id: aluno-dao-heranca-java
permalink: /en/studentdao-extending-abstractdao-student/
image: /images/dao/diagrama-abstractdao-en.png
share_text: >-
  StudentDAO supplies student SQL and maps ResultSet rows to Student objects.
---

<!-- DAO_CONTEXT_START -->
**Context:** This subclass completes the [AbstractDAO<T> superclass](/en/abstractdao-a-generic-data-access-superclass/) and handles objects of the [Student class](/en/the-student-class-in-the-dao-example/).
<!-- DAO_CONTEXT_END -->

The abstract superclass `AbstractDAO<T>` groups common JDBC operations such as opening connections, running parameterized commands, and querying results. For the `student` table, the chapter defines `StudentDAO extends AbstractDAO<Student>`. Here `T` represents `Student`, whose fields are an enrollment number and a name.

<figure style="max-width: 540px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-abstractdao-en.png" alt="Book UML diagram showing AbstractDAO, StudentDAO, Student and ConnectionData" style="width: 100%; height: auto; display: block;">
  <figcaption>The book's generic DAO class hierarchy, with labels adapted to the English example.</figcaption>
</figure>

The book shows these imports:

```java
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.Collection;
import java.util.List;
```

Its complete subclass, with identifiers and SQL translated, is:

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

`insert`, `update`, and `delete` pass SQL statements and parameter values to the inherited `execute` method. Each `List.of` keeps the values in the order of the question marks. `findAll` passes a student query, ordered by enrollment number, to the inherited `query` method.

`map(ResultSet rs)` supplies the part that the superclass cannot know: it reads `enrollment_number` and `name` from the current row and creates a `Student`. The common JDBC logic remains in the superclass, while entity-specific details remain in the subclass.

The example uses the `academic` database, table `student(enrollment_number, name)`, and fixed `postgres`/`postgres` credentials supplied by `ConnectionData`. The client still calls `insert`, `update`, `delete`, and `findAll` through `StudentDAO`.

<!-- DAO_RELATIONS_START -->
## Related articles

- [AbstractDAO: A Generic Data Access Superclass](/en/abstractdao-a-generic-data-access-superclass/) — shared infrastructure.
- [The Student Class in the DAO Example](/en/the-student-class-in-the-dao-example/) — student data model.
- [The Client Stays the Same After DAO Inheritance](/en/the-client-stays-the-same-after-dao-inheritance/) — client after refactoring.

Other language: [Portuguese version](/aluno-dao-heranca-java/).
<!-- DAO_RELATIONS_END -->

---

*This article adapts content from the book [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), by Eduardo Kessler Piveta.*
