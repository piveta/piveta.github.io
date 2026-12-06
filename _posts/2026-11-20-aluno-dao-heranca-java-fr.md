---
layout: post
title: "StudentDAO hérite de AbstractDAO<Student>"
date: 2026-11-20
lang: fr
translation_id: aluno-dao-heranca-java
permalink: /fr/studentdao-extending-abstractdao-student/
image: /images/dao/diagrama-abstractdao-en.png
share_text: >-
  La sous-classe fournit le SQL des étudiants et convertit les lignes de ResultSet en objets Student.
---

`AbstractDAO<T>` regroupe les opérations JDBC communes. Pour la table `student`, le chapitre définit `StudentDAO extends AbstractDAO<Student>` : `T` devient alors le type `Student`, avec numéro d'inscription et nom.

<figure style="max-width: 540px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-abstractdao-en.png" alt="Hiérarchie de classes du livre avec AbstractDAO, StudentDAO, Student et ConnectionData ; les libellés suivent le code anglais." style="width: 100%; height: auto; display: block;">
  <figcaption>Hiérarchie de classes du livre avec AbstractDAO, StudentDAO, Student et ConnectionData ; les libellés suivent le code anglais.</figcaption>
</figure>

Les importations sont :

```java
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.Collection;
import java.util.List;
```

La sous-classe complète, avec SQL et identifiants anglais, est :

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

`insert`, `update` et `delete` transmettent les instructions et leurs valeurs à `execute`. Chaque `List.of` conserve l'ordre des paramètres `?`. `findAll` transmet une requête triée par `enrollment_number` à `query`. `map(ResultSet rs)` lit `enrollment_number` et `name` et crée un `Student`.

La base est `academic`, avec la table `student(enrollment_number, name)` et les identifiants fixes `postgres`/`postgres` de `ConnectionData`. Le client conserve les mêmes appels publics.

<!-- DAO_RELATIONS_START -->
## Articles associés

- [AbstractDAO : une superclasse générique d'accès aux données](/fr/abstractdao-a-generic-data-access-superclass/)
- [La classe Student dans l'exemple DAO](/fr/the-student-class-in-the-dao-example/)
- [Le client reste inchangé après l'héritage du DAO](/fr/the-client-stays-the-same-after-dao-inheritance/)

En anglais: [Version anglaise](/en/studentdao-extending-abstractdao-student/).
<!-- DAO_RELATIONS_END -->

---

*Cet article adapte le contenu du livre [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), d’Eduardo Kessler Piveta.*
