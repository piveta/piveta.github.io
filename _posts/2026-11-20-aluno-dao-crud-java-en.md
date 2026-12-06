---
layout: post
title: "Building StudentDAO with CRUD Operations"
date: 2026-11-20
lang: en
translation_id: aluno-dao-crud-java
permalink: /en/building-studentdao-with-crud-operations/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  StudentDAO implements insertion, update, deletion, and listing with JDBC and try-with-resources.
---

<!-- DAO_CONTEXT_START -->
**Context:** This example uses the [Student class](/en/the-student-class-in-the-dao-example/) and the [ConnectionData record](/en/a-record-for-jdbc-connection-data/).
<!-- DAO_CONTEXT_END -->

The DAO pattern puts access to an entity in one class. In the book's example, `StudentDAO` handles `Student` objects and the PostgreSQL table `student(enrollment_number, name)` in the `academic` database. The `ConnectionData` record supplies the example's fixed URL, username, and password.

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="Book UML diagram showing StudentDAO, Student and the ConnectionData record" style="width: 100%; height: auto; display: block;">
  <figcaption>The book's StudentDAO class diagram, with labels adapted to the English example.</figcaption>
</figure>

The imports shown in the book are:

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;
```

The full class implementation, with identifiers, SQL, and comments adapted to English, is:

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

`sqlInsert`, `sqlSelect`, `sqlUpdate`, and `sqlDelete` hold the four SQL statements. The private `open()` method reads `ConnectionData` and returns a `Connection`. `insert`, `update`, and `delete` use parameterized `PreparedStatement` objects. `findAll` runs the query, traverses the `ResultSet`, and builds a list of `Student` objects.

Each operation declares its resources in a try-with-resources block, so the connection, statement, and result are closed as the block exits. The book's `catch` blocks print the `SQLException` stack trace; this demonstrates catching the error but is not sufficient error handling for a production application.

The client calls the DAO's public methods without knowing its SQL or connection implementation. A later version of the chapter moves the common infrastructure into a generic superclass.

<!-- DAO_RELATIONS_START -->
## Related articles

- [The Student Class in the DAO Example](/en/the-student-class-in-the-dao-example/) — student data model.
- [A Record for JDBC Connection Data](/en/a-record-for-jdbc-connection-data/) — JDBC connection values.
- [Using StudentDAO from DBExample](/en/using-studentdao-from-dbexample/) — client of the initial DAO.
- [AbstractDAO: A Generic Data Access Superclass](/en/abstractdao-a-generic-data-access-superclass/) — shared infrastructure.

Other language: [Portuguese version](/aluno-dao-crud-java/).
<!-- DAO_RELATIONS_END -->

---

*This article adapts content from the book [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), by Eduardo Kessler Piveta.*
