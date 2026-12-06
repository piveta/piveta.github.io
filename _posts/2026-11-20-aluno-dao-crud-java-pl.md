---
layout: post
title: "Tworzenie StudentDAO z operacjami CRUD"
date: 2026-11-20
lang: pl
translation_id: aluno-dao-crud-java
permalink: /pl/building-studentdao-with-crud-operations/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  StudentDAO wstawia, aktualizuje, usuwa i wyświetla studentów przez JDBC i try-with-resources.
---

`StudentDAO` skupia dostęp do obiektów `Student` i tabeli `student(enrollment_number, name)` w bazie `academic`. Stałe dane połączenia przechowuje `ConnectionData`.

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="Diagram klas z książki przedstawiający StudentDAO, Student i ConnectionData; etykiety odpowiadają kodowi angielskiemu." style="width: 100%; height: auto; display: block;">
  <figcaption>Diagram klas z książki przedstawiający StudentDAO, Student i ConnectionData; etykiety odpowiadają kodowi angielskiemu.</figcaption>
</figure>

Importy z książki:

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;
```

Pełna klasa z SQL, identyfikatorami i komentarzami po angielsku:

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

Pola `sqlInsert`, `sqlSelect`, `sqlUpdate` i `sqlDelete` zawierają cztery instrukcje SQL. `open()` zwraca `Connection`. `insert`, `update` i `delete` używają parametryzowanych `PreparedStatement`, a `findAll` przechodzi przez `ResultSet` i tworzy listę obiektów `Student`.

Zasoby zadeklarowane w try-with-resources są zamykane po wyjściu z bloku. Bloki `catch` w przykładzie wypisują tylko ślad stosu `SQLException`; aplikacja produkcyjna wymaga pełniejszej obsługi błędów.

<!-- DAO_RELATIONS_START -->
## Powiązane artykuły

- [Klasa Student w przykładzie DAO](/pl/the-student-class-in-the-dao-example/)
- [Record z danymi połączenia JDBC](/pl/a-record-for-jdbc-connection-data/)
- [Używanie StudentDAO w DBExample](/pl/using-studentdao-from-dbexample/)
- [AbstractDAO jako generyczna nadklasa dostępu do danych](/pl/abstractdao-a-generic-data-access-superclass/)

Po angielsku: [Wersja angielska](/en/building-studentdao-with-crud-operations/).
<!-- DAO_RELATIONS_END -->

---

*Ten artykuł powstał na podstawie książki [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) napisanej przez Eduardo Kessler Piveta.*
