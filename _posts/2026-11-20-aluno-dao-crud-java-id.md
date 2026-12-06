---
layout: post
title: "Membuat StudentDAO dengan operasi CRUD"
date: 2026-11-20
lang: id
translation_id: aluno-dao-crud-java
permalink: /id/building-studentdao-with-crud-operations/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  StudentDAO menambah, mengubah, menghapus, dan mendaftar mahasiswa dengan JDBC dan try-with-resources.
---

`StudentDAO` memusatkan akses ke objek `Student` dan tabel `student(enrollment_number, name)` pada basis data `academic`. Nilai koneksi tetap disediakan oleh `ConnectionData`.

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="Diagram kelas dari buku yang memuat StudentDAO, Student, dan ConnectionData; label mengikuti kode bahasa Inggris." style="width: 100%; height: auto; display: block;">
  <figcaption>Diagram kelas dari buku yang memuat StudentDAO, Student, dan ConnectionData; label mengikuti kode bahasa Inggris.</figcaption>
</figure>

Import yang ditampilkan buku adalah:

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;
```

Berikut kelas lengkap dengan SQL, pengenal, dan komentar dalam bahasa Inggris:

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

`sqlInsert`, `sqlSelect`, `sqlUpdate`, dan `sqlDelete` menyimpan empat perintah SQL. `open()` menghasilkan `Connection`. `insert`, `update`, dan `delete` memakai `PreparedStatement` berparameter. `findAll` menelusuri `ResultSet` dan membuat daftar objek `Student`.

Setiap operasi mendeklarasikan sumber daya dalam try-with-resources sehingga ditutup saat blok berakhir. Blok `catch` dalam contoh hanya mencetak stack trace `SQLException`; aplikasi produksi memerlukan penanganan kesalahan yang lebih lengkap.

<!-- DAO_RELATIONS_START -->
## Artikel terkait

- [Kelas Student dalam contoh DAO](/id/the-student-class-in-the-dao-example/)
- [Record untuk data koneksi JDBC](/id/a-record-for-jdbc-connection-data/)
- [Memakai StudentDAO dari DBExample](/id/using-studentdao-from-dbexample/)
- [AbstractDAO sebagai superclass generik akses data](/id/abstractdao-a-generic-data-access-superclass/)

Dalam bahasa Inggris: [Versi bahasa Inggris](/en/building-studentdao-with-crud-operations/).
<!-- DAO_RELATIONS_END -->

---

*Artikel ini mengadaptasi isi buku [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), karya Eduardo Kessler Piveta.*
