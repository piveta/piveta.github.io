---
layout: post
title: "Crear StudentDAO con operaciones CRUD"
date: 2026-11-20
lang: es
translation_id: aluno-dao-crud-java
permalink: /es/building-studentdao-with-crud-operations/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  StudentDAO inserta, modifica, elimina y enumera estudiantes con JDBC y try-with-resources.
---

`StudentDAO` concentra el acceso a objetos `Student` y a la tabla PostgreSQL `student(enrollment_number, name)` de la base `academic`. El record `ConnectionData` contiene los datos de conexión fijos del ejemplo.

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="Diagrama de clases del libro con StudentDAO, Student y ConnectionData; las etiquetas siguen el código en inglés." style="width: 100%; height: auto; display: block;">
  <figcaption>Diagrama de clases del libro con StudentDAO, Student y ConnectionData; las etiquetas siguen el código en inglés.</figcaption>
</figure>

Las importaciones del libro son:

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;
```

La clase completa, con SQL, identificadores y comentarios en inglés, es:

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

`sqlInsert`, `sqlSelect`, `sqlUpdate` y `sqlDelete` contienen las cuatro sentencias. `open()` obtiene una `Connection`. `insert`, `update` y `delete` usan `PreparedStatement` con parámetros; `findAll` recorre el `ResultSet` y forma una lista de objetos `Student`.

Cada operación declara sus recursos en un bloque try-with-resources, que los cierra al terminar. Los bloques `catch` del ejemplo imprimen el *stack trace* de `SQLException`; muestran la captura, pero no constituyen un tratamiento de errores suficiente para una aplicación de producción.

<!-- DAO_RELATIONS_START -->
## Artículos relacionados

- [La clase Student en el ejemplo DAO](/es/the-student-class-in-the-dao-example/)
- [Un record para la conexión JDBC](/es/a-record-for-jdbc-connection-data/)
- [Usar StudentDAO desde DBExample](/es/using-studentdao-from-dbexample/)
- [AbstractDAO: una superclase genérica de acceso a datos](/es/abstractdao-a-generic-data-access-superclass/)

En inglés: [Versión en inglés](/en/building-studentdao-with-crud-operations/).
<!-- DAO_RELATIONS_END -->

---

*Este artículo adapta contenido del libro [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), de Eduardo Kessler Piveta.*
