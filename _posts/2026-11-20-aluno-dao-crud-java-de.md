---
layout: post
title: "StudentDAO mit CRUD-Operationen erstellen"
date: 2026-11-20
lang: de
translation_id: aluno-dao-crud-java
permalink: /de/building-studentdao-with-crud-operations/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  StudentDAO fügt Studierende ein, ändert und löscht sie und listet sie über JDBC auf.
---

`StudentDAO` bündelt den Zugriff auf `Student`-Objekte und die Tabelle `student(enrollment_number, name)` in der Datenbank `academic`. Die festen Verbindungswerte kommen aus `ConnectionData`.

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="Klassendiagramm aus dem Buch mit StudentDAO, Student und ConnectionData; die Beschriftungen entsprechen dem englischen Code." style="width: 100%; height: auto; display: block;">
  <figcaption>Klassendiagramm aus dem Buch mit StudentDAO, Student und ConnectionData; die Beschriftungen entsprechen dem englischen Code.</figcaption>
</figure>

Das Buch zeigt diese Importe:

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;
```

Die vollständige Klasse mit englischen Bezeichnern, SQL und Kommentaren lautet:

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

Die Felder `sqlInsert`, `sqlSelect`, `sqlUpdate` und `sqlDelete` enthalten die vier SQL-Anweisungen. `open()` liefert eine `Connection`. `insert`, `update` und `delete` verwenden parametrisierte `PreparedStatement`-Objekte. `findAll` durchläuft das `ResultSet` und erzeugt eine Liste von `Student`-Objekten.

Try-with-resources schließt die deklarierten Ressourcen beim Verlassen des Blocks. Die `catch`-Blöcke des Beispiels geben lediglich den Stacktrace einer `SQLException` aus; für eine Produktivanwendung wäre eine weitergehende Fehlerbehandlung nötig.

<!-- DAO_RELATIONS_START -->
## Verwandte Artikel

- [Die Klasse Student im DAO-Beispiel](/de/the-student-class-in-the-dao-example/)
- [Ein record für JDBC-Verbindungsdaten](/de/a-record-for-jdbc-connection-data/)
- [StudentDAO aus DBExample verwenden](/de/using-studentdao-from-dbexample/)
- [AbstractDAO als generische Datenzugriffs-Superklasse](/de/abstractdao-a-generic-data-access-superclass/)

Auf Englisch: [Englische Fassung](/en/building-studentdao-with-crud-operations/).
<!-- DAO_RELATIONS_END -->

---

*Dieser Artikel beruht auf Inhalten des Buches [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) von Eduardo Kessler Piveta.*
