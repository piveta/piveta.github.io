---
layout: post
title: "Record untuk data koneksi JDBC"
date: 2026-11-20
lang: id
translation_id: dados-conexao-record-java
permalink: /id/a-record-for-jdbc-connection-data/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  ConnectionData memuat URL PostgreSQL, pengguna, dan kata sandi tetap dalam contoh.
---

Untuk membuka koneksi JDBC, DAO memerlukan alamat basis data, nama pengguna, dan kata sandi. Buku menyimpan ketiganya dalam sebuah `record` bernama `ConnectionData` dalam versi Inggris. Record otomatis menyediakan komponen, metode akses, serta `equals`, `hashCode`, dan `toString`.

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="Diagram kelas dari buku yang memuat StudentDAO, Student, dan ConnectionData; label mengikuti kode bahasa Inggris." style="width: 100%; height: auto; display: block;">
  <figcaption>Diagram kelas dari buku yang memuat StudentDAO, Student, dan ConnectionData; label mengikuti kode bahasa Inggris.</figcaption>
</figure>

Kode dengan pengenal dan nama basis data berbahasa Inggris adalah:

```java
public record ConnectionData(String server, 
    String user, String password) {
    public ConnectionData() {
        this("jdbc:postgresql://localhost:5432/academic",
             "postgres", "postgres");
    }
}    
```

Konstruktor tanpa argumen memakai basis data `academic` pada `localhost:5432`, dengan pengguna dan kata sandi `postgres`. DAO membaca `server()`, `user()`, dan `password()` untuk `DriverManager.getConnection`. Nilai tetap ini berasal dari contoh pembelajaran; konfigurasi PostgreSQL lokal harus sesuai agar kode berjalan tanpa perubahan.

<!-- DAO_RELATIONS_START -->
## Artikel terkait

- [Membuat StudentDAO dengan operasi CRUD](/id/building-studentdao-with-crud-operations/)
- [AbstractDAO sebagai superclass generik akses data](/id/abstractdao-a-generic-data-access-superclass/)

Dalam bahasa Inggris: [Versi bahasa Inggris](/en/a-record-for-jdbc-connection-data/).
<!-- DAO_RELATIONS_END -->

---

*Artikel ini mengadaptasi isi buku [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), karya Eduardo Kessler Piveta.*
