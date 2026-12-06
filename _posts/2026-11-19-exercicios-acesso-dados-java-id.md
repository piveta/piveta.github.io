---
layout: post
title: "Latihan Akses Data dengan Java"
date: 2026-11-19
lang: id
translation_id: exercicios-acesso-dados-java
permalink: /id/java-data-access-exercises/
share_text: >-
  Sepuluh tugas tentang PostgreSQL, pencarian, penghapusan, pengecualian, dan sumber daya.
---

Latihan berangkat dari `DBExample`, yang memakai JDBC untuk mengakses `academic` dan `student(enrollment_number, name)`. Program menyisipkan, mencari, mengubah, dan menghapus mahasiswa.

1. Instal PostgreSQL atau basis data relasional lain dan implementasikan contoh, termasuk pembuatan basis data.
2. Cari mahasiswa berdasarkan nomor registrasi.
3. Tambahkan penghapusan satu mahasiswa tertentu, bukan semuanya.
4. Tambahkan pencarian berdasarkan nama.
5. Buat nomor registrasi secara otomatis, misalnya dengan *sequence*; periksa dokumentasi DBMS yang dipilih.
6. Tangani pengecualian di `main`, bukan sekadar meneruskannya.
7. Pelajari try-with-resources agar `Connection`, `Statement`, `PreparedStatement`, dan `ResultSet` tidak perlu ditutup manual.
8. Pindahkan daftar semua mahasiswa ke fungsi tersendiri dalam `DBExample`.
9. Pindahkan operasi lain ke metode dalam `DBExample` juga.
10. Buat menu untuk penyisipan, perubahan, penghapusan, penampilan daftar, dan operasi lainnya.

Latihan memperluas program awal; perubahan tersebut belum diterapkan pada kode contoh yang ditampilkan.

---

*Artikel ini mengadaptasi isi buku [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), karya Eduardo Kessler Piveta.*
