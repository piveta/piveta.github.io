---
layout: post
title: "Kelas Student dalam contoh DAO"
date: 2026-11-20
lang: id
translation_id: classe-aluno-dao-java
permalink: /id/the-student-class-in-the-dao-example/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  Student menyimpan nomor registrasi dan nama, sedangkan StudentDAO menangani persistensi.
---

Setiap baris `student(enrollment_number, name)` berkaitan dengan satu objek `Student`. `enrollment_number` adalah kunci primer. Kelas Java mewakili kedua nilai itu tanpa menjalankan operasi JDBC.

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="Diagram kelas dari buku yang memuat StudentDAO, Student, dan ConnectionData; label mengikuti kode bahasa Inggris." style="width: 100%; height: auto; display: block;">
  <figcaption>Diagram kelas dari buku yang memuat StudentDAO, Student, dan ConnectionData; label mengikuti kode bahasa Inggris.</figcaption>
</figure>

Berikut kelas dari buku dengan pengenal dan komentar yang disesuaikan ke bahasa Inggris:

```java
public class Student {
    // Attributes
    private Integer enrollmentNumber;
    private String name;
    // Constructor
    public Student(Integer enrollmentNumber, String name) {
        setEnrollmentNumber(enrollmentNumber);
        setName(name);
    }
    // Accessor and mutator methods
    public Integer getEnrollmentNumber() {
        return enrollmentNumber;
    }
    public void setEnrollmentNumber(Integer enrollmentNumber) {
        this.enrollmentNumber = enrollmentNumber;
    }
    public String getName() {
        return name;
    }
    public void setName(String name) {
        this.name = name;
    }
    // Override of toString
    @Override
    public final String toString() {
        return getEnrollmentNumber() + " - " + getName();
    }
} 
```

Konstruktor menerima nomor registrasi dan nama, lalu mengisinya melalui setter. `getEnrollmentNumber`, `setEnrollmentNumber`, `getName`, dan `setName` membaca atau mengubah atribut. `toString()` menghasilkan “nomor - nama”. `StudentDAO` memakai getter untuk parameter SQL dan membangun objek `Student` dari baris `ResultSet`. Buku menyebut bahwa `record` juga dapat dipakai, tetapi contoh ini tetap menggunakan kelas.

<!-- DAO_RELATIONS_START -->
## Artikel terkait

- [Pola DAO untuk akses data dalam Java](/id/the-dao-pattern-for-data-access-in-java/)
- [Membuat StudentDAO dengan operasi CRUD](/id/building-studentdao-with-crud-operations/)

Dalam bahasa Inggris: [Versi bahasa Inggris](/en/the-student-class-in-the-dao-example/).
<!-- DAO_RELATIONS_END -->

---

*Artikel ini mengadaptasi isi buku [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), karya Eduardo Kessler Piveta.*
