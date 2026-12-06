---
layout: post
title: "StudentDAO dziedziczy po AbstractDAO<Student>"
date: 2026-11-20
lang: pl
translation_id: aluno-dao-heranca-java
permalink: /pl/studentdao-extending-abstractdao-student/
image: /images/dao/diagrama-abstractdao-en.png
share_text: >-
  Podklasa dostarcza SQL dla studentów i mapuje wiersze ResultSet na obiekty Student.
---

`AbstractDAO<T>` zawiera wspólne operacje JDBC. Dla tabeli `student` rozdział definiuje `StudentDAO extends AbstractDAO<Student>`; `T` oznacza wówczas klasę `Student` z numerem albumu i nazwą.

<figure style="max-width: 540px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-abstractdao-en.png" alt="Hierarchia klas z książki przedstawiająca AbstractDAO, StudentDAO, Student i ConnectionData; etykiety odpowiadają kodowi angielskiemu." style="width: 100%; height: auto; display: block;">
  <figcaption>Hierarchia klas z książki przedstawiająca AbstractDAO, StudentDAO, Student i ConnectionData; etykiety odpowiadają kodowi angielskiemu.</figcaption>
</figure>

Importy:

```java
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.Collection;
import java.util.List;
```

Pełna podklasa z angielskim SQL i identyfikatorami:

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

`insert`, `update` i `delete` przekazują instrukcje i wartości do odziedziczonego `execute`. Kolejność w `List.of` odpowiada znakom `?`. `findAll` wysyła do `query` zapytanie uporządkowane według `enrollment_number`. `map(ResultSet rs)` odczytuje `enrollment_number` i `name` oraz tworzy `Student`.

Przykład używa bazy `academic`, tabeli `student(enrollment_number, name)` i stałych danych `postgres`/`postgres` z `ConnectionData`. Publiczne wywołania klienta się nie zmieniają.

<!-- DAO_RELATIONS_START -->
## Powiązane artykuły

- [AbstractDAO jako generyczna nadklasa dostępu do danych](/pl/abstractdao-a-generic-data-access-superclass/)
- [Klasa Student w przykładzie DAO](/pl/the-student-class-in-the-dao-example/)
- [Klient pozostaje taki sam po wprowadzeniu dziedziczenia DAO](/pl/the-client-stays-the-same-after-dao-inheritance/)

Po angielsku: [Wersja angielska](/en/studentdao-extending-abstractdao-student/).
<!-- DAO_RELATIONS_END -->

---

*Ten artykuł powstał na podstawie książki [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) napisanej przez Eduardo Kessler Piveta.*
