---
layout: post
title: "StudentDAO eredita da AbstractDAO<Student>"
date: 2026-11-20
lang: it
translation_id: aluno-dao-heranca-java
permalink: /it/studentdao-extending-abstractdao-student/
image: /images/dao/diagrama-abstractdao-en.png
share_text: >-
  La sottoclasse fornisce SQL degli studenti e converte righe di ResultSet in oggetti Student.
---

`AbstractDAO<T>` contiene le operazioni JDBC comuni. Per la tabella `student`, il capitolo definisce `StudentDAO extends AbstractDAO<Student>`: `T` diventa quindi la classe `Student`, con numero di matricola e nome.

<figure style="max-width: 540px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-abstractdao-en.png" alt="Gerarchia delle classi del libro con AbstractDAO, StudentDAO, Student e ConnectionData; le etichette seguono il codice inglese." style="width: 100%; height: auto; display: block;">
  <figcaption>Gerarchia delle classi del libro con AbstractDAO, StudentDAO, Student e ConnectionData; le etichette seguono il codice inglese.</figcaption>
</figure>

Gli import sono:

```java
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.Collection;
import java.util.List;
```

La sottoclasse completa, con SQL e identificatori inglesi, è:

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

`insert`, `update` e `delete` passano istruzioni e valori a `execute`; ogni `List.of` mantiene l'ordine dei parametri `?`. `findAll` invia a `query` una ricerca ordinata per `enrollment_number`. `map(ResultSet rs)` legge `enrollment_number` e `name` e crea uno `Student`.

L'esempio usa `academic`, `student(enrollment_number, name)` e le credenziali fisse `postgres`/`postgres` di `ConnectionData`. Il client continua a usare gli stessi metodi pubblici.

<!-- DAO_RELATIONS_START -->
## Articoli correlati

- [AbstractDAO come superclasse generica di accesso ai dati](/it/abstractdao-a-generic-data-access-superclass/)
- [La classe Student nell'esempio DAO](/it/the-student-class-in-the-dao-example/)
- [Il client resta invariato dopo l'ereditarietà del DAO](/it/the-client-stays-the-same-after-dao-inheritance/)

In inglese: [Versione inglese](/en/studentdao-extending-abstractdao-student/).
<!-- DAO_RELATIONS_END -->

---

*Questo articolo adatta contenuti del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), di Eduardo Kessler Piveta.*
