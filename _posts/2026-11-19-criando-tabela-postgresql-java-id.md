---
layout: post
title: "Membuat Tabel Mahasiswa di PostgreSQL"
date: 2026-12-04
lang: id
translation_id: criando-tabela-postgresql-java
permalink: /id/creating-the-student-table-in-postgresql/
share_text: >-
  SQL lokal untuk membuat basis data academic dan tabel student pada contoh bahasa Inggris.
---

Versi bahasa Inggris dari contoh ini menggunakan PostgreSQL dan basis data `academic`. Tabel `student` memiliki dua kolom wajib: `enrollment_number`, bilangan bulat yang mengidentifikasi mahasiswa secara unik, dan `name`, teks hingga 100 karakter. Nomor registrasi menjadi kunci primer.

Hubungkan dahulu ke basis data administratif pada server PostgreSQL lokal, lalu jalankan:

```sql
CREATE DATABASE academic;
```

Setelah itu, hubungkan ke `academic` dan buat tabel:

```sql
CREATE TABLE student (
    enrollment_number INTEGER PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

`PRIMARY KEY` menolak nomor yang kosong atau duplikat, sedangkan `NOT NULL` mewajibkan nama. Identifier SQL tetap dalam bahasa Inggris seperti pada kode Java. Program memerlukan PostgreSQL di `localhost:5432` dan driver JDBC PostgreSQL. Nama pengguna dan kata sandi contoh ini sama-sama `postgres`.

---

*Artikel ini mengadaptasi isi buku [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), karya Eduardo Kessler Piveta.*
