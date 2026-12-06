---
layout: post
title: "StudentDAO hereda de AbstractDAO<Student>"
date: 2026-11-20
lang: es
translation_id: aluno-dao-heranca-java
permalink: /es/studentdao-extending-abstractdao-student/
image: /images/dao/diagrama-abstractdao-en.png
share_text: >-
  La subclase aporta SQL de estudiantes y convierte filas de ResultSet en objetos Student.
---

`AbstractDAO<T>` reúne las operaciones JDBC compartidas. Para la tabla `student`, el capítulo define `StudentDAO extends AbstractDAO<Student>`: el parámetro `T` pasa a ser `Student`, con número de matrícula y nombre.

<figure style="max-width: 540px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-abstractdao-en.png" alt="Jerarquía de clases del libro con AbstractDAO, StudentDAO, Student y ConnectionData; las etiquetas siguen el código en inglés." style="width: 100%; height: auto; display: block;">
  <figcaption>Jerarquía de clases del libro con AbstractDAO, StudentDAO, Student y ConnectionData; las etiquetas siguen el código en inglés.</figcaption>
</figure>

Las importaciones son:

```java
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.Collection;
import java.util.List;
```

La subclase completa, con SQL e identificadores en inglés, es:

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

`insert`, `update` y `delete` pasan sentencias y valores a `execute`. Cada `List.of` conserva el orden de los signos `?`. `findAll` entrega una consulta ordenada por `enrollment_number` al método heredado `query`. `map(ResultSet rs)` lee `enrollment_number` y `name` y construye un `Student`.

El ejemplo usa `academic`, la tabla `student(enrollment_number, name)` y las credenciales fijas `postgres`/`postgres` de `ConnectionData`. El cliente sigue llamando a los mismos métodos públicos.

<!-- DAO_RELATIONS_START -->
## Artículos relacionados

- [AbstractDAO: una superclase genérica de acceso a datos](/es/abstractdao-a-generic-data-access-superclass/)
- [La clase Student en el ejemplo DAO](/es/the-student-class-in-the-dao-example/)
- [El cliente permanece igual después de la herencia del DAO](/es/the-client-stays-the-same-after-dao-inheritance/)

En inglés: [Versión en inglés](/en/studentdao-extending-abstractdao-student/).
<!-- DAO_RELATIONS_END -->

---

*Este artículo adapta contenido del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
