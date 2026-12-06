---
layout: post
title: "Creare StudentDAO con operazioni CRUD"
date: 2026-11-20
lang: it
translation_id: aluno-dao-crud-java
permalink: /it/building-studentdao-with-crud-operations/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  StudentDAO inserisce, aggiorna, elimina ed elenca studenti con JDBC e try-with-resources.
---

`StudentDAO` concentra l'accesso agli oggetti `Student` e alla tabella PostgreSQL `student(enrollment_number, name)` nel database `academic`. Il record `ConnectionData` fornisce i valori fissi della connessione.

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="Diagramma delle classi del libro con StudentDAO, Student e ConnectionData; le etichette seguono il codice inglese." style="width: 100%; height: auto; display: block;">
  <figcaption>Diagramma delle classi del libro con StudentDAO, Student e ConnectionData; le etichette seguono il codice inglese.</figcaption>
</figure>

Gli import mostrati nel libro sono:

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;
```

La classe completa, con SQL, identificatori e commenti in inglese, è:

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

`sqlInsert`, `sqlSelect`, `sqlUpdate` e `sqlDelete` contengono le quattro istruzioni SQL. `open()` restituisce una `Connection`. `insert`, `update` e `delete` usano `PreparedStatement` parametrizzati. `findAll` percorre il `ResultSet` e costruisce una lista di oggetti `Student`.

Ogni operazione dichiara le risorse in un blocco try-with-resources che le chiude all'uscita. I blocchi `catch` dell'esempio stampano soltanto lo stack trace di `SQLException`, non una gestione degli errori adatta alla produzione.

<!-- DAO_RELATIONS_START -->
## Articoli correlati

- [La classe Student nell'esempio DAO](/it/the-student-class-in-the-dao-example/)
- [Un record per i dati di connessione JDBC](/it/a-record-for-jdbc-connection-data/)
- [Usare StudentDAO da DBExample](/it/using-studentdao-from-dbexample/)
- [AbstractDAO come superclasse generica di accesso ai dati](/it/abstractdao-a-generic-data-access-superclass/)

In inglese: [Versione inglese](/en/building-studentdao-with-crud-operations/).
<!-- DAO_RELATIONS_END -->

---

*Questo articolo adatta contenuti del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), di Eduardo Kessler Piveta.*
