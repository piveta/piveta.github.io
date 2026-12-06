---
layout: post
title: "Créer StudentDAO avec les opérations CRUD"
date: 2026-11-20
lang: fr
translation_id: aluno-dao-crud-java
permalink: /fr/building-studentdao-with-crud-operations/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  StudentDAO insère, modifie, supprime et liste les étudiants avec JDBC et try-with-resources.
---

`StudentDAO` centralise l'accès aux objets `Student` et à la table PostgreSQL `student(enrollment_number, name)` de la base `academic`. Le record `ConnectionData` fournit les valeurs fixes de connexion.

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="Diagramme de classes du livre avec StudentDAO, Student et ConnectionData ; les libellés suivent le code anglais." style="width: 100%; height: auto; display: block;">
  <figcaption>Diagramme de classes du livre avec StudentDAO, Student et ConnectionData ; les libellés suivent le code anglais.</figcaption>
</figure>

Les importations du livre sont :

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;
```

Voici la classe complète, avec SQL, identifiants et commentaires en anglais :

```java
public class StudentDAO {
    // SQL statements - CRUD operations
    private String sqlInsert = 
        "insert into student (enrollment_number, name) values (?, ?)";
    private String sqlSelect = 
        "select * from student order by enrollment_number";
    private String sqlUpdate = 
        "update student set name = ? where enrollment_number = ?";
    private String sqlDelete = 
        "delete from student where enrollment_number = ?"; 
    // Opens the database connection
    private Connection open() throws SQLException {  
        var data = new ConnectionData();
        return DriverManager.getConnection(data.server(), 
            data.user(), data.password()
        );
    } 
    // Student insertion
    public void insert(Student student) { 
        try (var conn = open(); 
            var p = conn.prepareStatement(sqlInsert);) {
            p.setInt(1, student.getEnrollmentNumber()); 
            p.setString(2, student.getName()); 
            p.execute(); 
        } catch (SQLException e) { 
            e.printStackTrace();
        }
    }
    // Student update
    public void update(Student student) {  
        try (var conn = open(); 
             var p = conn.prepareStatement(sqlUpdate);) {
            p.setString(1, student.getName());
            p.setInt(2, student.getEnrollmentNumber());
            p.execute();
       } catch (SQLException e) {
            e.printStackTrace();
       }
    }
    // Student deletion
    public void delete(Student student) {  
        try (var conn = open(); 
             var p = conn.prepareStatement(sqlDelete);) {
            p.setInt(1, student.getEnrollmentNumber());
            p.execute();
       } catch (SQLException e) {
            e.printStackTrace();
       }   
    }
    // Find/list students
    public List<Student> findAll() {  
        var students = new ArrayList<Student>();
        try (var conn = open(); 
             var s = conn.createStatement(); 
             var rs = s.executeQuery(sqlSelect);) {
            while (rs.next())
                students.add(
                    new Student(rs.getInt("enrollment_number"),
                              rs.getString("name")));
        } catch (SQLException e) {
            e.printStackTrace();
        }
        return students;
    }
} 
```

`sqlInsert`, `sqlSelect`, `sqlUpdate` et `sqlDelete` contiennent les quatre instructions SQL. `open()` retourne une `Connection`. `insert`, `update` et `delete` utilisent des `PreparedStatement` paramétrés ; `findAll` parcourt le `ResultSet` et construit une liste d'objets `Student`.

Chaque opération déclare ses ressources dans un bloc try-with-resources qui les ferme à la sortie. Dans cet exemple, les blocs `catch` affichent la trace de `SQLException` ; ce n'est pas une gestion des erreurs suffisante pour une application de production.

<!-- DAO_RELATIONS_START -->
## Articles associés

- [La classe Student dans l'exemple DAO](/fr/the-student-class-in-the-dao-example/)
- [Un record pour les données de connexion JDBC](/fr/a-record-for-jdbc-connection-data/)
- [Utiliser StudentDAO depuis DBExample](/fr/using-studentdao-from-dbexample/)
- [AbstractDAO : une superclasse générique d'accès aux données](/fr/abstractdao-a-generic-data-access-superclass/)

En anglais: [Version anglaise](/en/building-studentdao-with-crud-operations/).
<!-- DAO_RELATIONS_END -->

---

*Cet article adapte le contenu du livre [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), d’Eduardo Kessler Piveta.*
