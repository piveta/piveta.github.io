---
layout: post
title: "StudentDAO mewarisi AbstractDAO<Student>"
date: 2026-11-20
lang: id
translation_id: aluno-dao-heranca-java
permalink: /id/studentdao-extending-abstractdao-student/
image: /images/dao/diagrama-abstractdao-en.png
share_text: >-
  Subclass menyediakan SQL mahasiswa dan mengubah baris ResultSet menjadi Student.
---

`AbstractDAO<T>` berisi operasi JDBC bersama. Untuk tabel `student`, bab ini mendefinisikan `StudentDAO extends AbstractDAO<Student>`, sehingga `T` berarti kelas `Student` dengan nomor registrasi dan nama.

<figure style="max-width: 540px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-abstractdao-en.png" alt="Hierarki kelas dari buku yang memuat AbstractDAO, StudentDAO, Student, dan ConnectionData; label mengikuti kode bahasa Inggris." style="width: 100%; height: auto; display: block;">
  <figcaption>Hierarki kelas dari buku yang memuat AbstractDAO, StudentDAO, Student, dan ConnectionData; label mengikuti kode bahasa Inggris.</figcaption>
</figure>

Import yang dipakai adalah:

```java
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.Collection;
import java.util.List;
```

Subclass lengkap dengan SQL dan pengenal bahasa Inggris adalah:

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

`insert`, `update`, dan `delete` memberikan SQL serta nilai kepada `execute` yang diwarisi. Urutan nilai `List.of` harus sesuai dengan tanda `?`. `findAll` menyerahkan kueri berurutan menurut `enrollment_number` kepada `query`. `map(ResultSet rs)` membaca `enrollment_number` dan `name`, lalu membuat `Student`.

Contoh menggunakan `academic`, tabel `student(enrollment_number, name)`, dan kredensial tetap `postgres`/`postgres` dari `ConnectionData`. Panggilan publik klien tidak berubah.

<!-- DAO_RELATIONS_START -->
## Artikel terkait

- [AbstractDAO sebagai superclass generik akses data](/id/abstractdao-a-generic-data-access-superclass/)
- [Kelas Student dalam contoh DAO](/id/the-student-class-in-the-dao-example/)
- [Klien tetap sama setelah DAO memakai pewarisan](/id/the-client-stays-the-same-after-dao-inheritance/)

Dalam bahasa Inggris: [Versi bahasa Inggris](/en/studentdao-extending-abstractdao-student/).
<!-- DAO_RELATIONS_END -->

---

*Artikel ini mengadaptasi isi buku [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), karya Eduardo Kessler Piveta.*
