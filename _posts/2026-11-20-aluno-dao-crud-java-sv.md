---
layout: post
title: "Skapa StudentDAO med CRUD-operationer"
date: 2026-11-20
lang: sv
translation_id: aluno-dao-crud-java
permalink: /sv/building-studentdao-with-crud-operations/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  StudentDAO lägger till, ändrar, tar bort och listar studenter med JDBC och try-with-resources.
---

`StudentDAO` samlar åtkomsten till `Student`-objekt och tabellen `student(enrollment_number, name)` i databasen `academic`. De fasta anslutningsvärdena finns i `ConnectionData`.

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="Klassdiagram från boken med StudentDAO, Student och ConnectionData; etiketterna följer den engelska koden." style="width: 100%; height: auto; display: block;">
  <figcaption>Klassdiagram från boken med StudentDAO, Student och ConnectionData; etiketterna följer den engelska koden.</figcaption>
</figure>

Importer som visas i boken:

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;
```

Hela klassen med SQL, identifierare och kommentarer på engelska:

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

`sqlInsert`, `sqlSelect`, `sqlUpdate` och `sqlDelete` innehåller de fyra SQL-satserna. `open()` returnerar en `Connection`. `insert`, `update` och `delete` använder parametriserade `PreparedStatement`; `findAll` går igenom `ResultSet` och bygger en lista med `Student`-objekt.

Varje operation deklarerar sina resurser i try-with-resources så att de stängs när blocket lämnas. Exemplet skriver endast ut stackspåret för `SQLException` i `catch`-blocken; en produktionsapplikation behöver bättre felhantering.

<!-- DAO_RELATIONS_START -->
## Relaterade artiklar

- [Klassen Student i DAO-exemplet](/sv/the-student-class-in-the-dao-example/)
- [Ett record för JDBC-anslutningsuppgifter](/sv/a-record-for-jdbc-connection-data/)
- [Använd StudentDAO från DBExample](/sv/using-studentdao-from-dbexample/)
- [AbstractDAO som generisk superklass för dataåtkomst](/sv/abstractdao-a-generic-data-access-superclass/)

På engelska: [Engelsk version](/en/building-studentdao-with-crud-operations/).
<!-- DAO_RELATIONS_END -->

---

*Den här artikeln bygger på innehåll från boken [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), av Eduardo Kessler Piveta.*
