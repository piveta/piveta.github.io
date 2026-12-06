---
layout: post
title: "Latihan DAO, pewarisan, dan akses data"
date: 2026-11-20
lang: id
translation_id: exercicios-dao-java
permalink: /id/exercises-on-dao-inheritance-and-data-access/
share_text: >-
  Sepuluh soal tentang kunci otomatis, pengecualian, kueri, antarmuka DAO, dan entitas baru.
---

Latihan berangkat dari `Student`, `StudentDAO`, `ConnectionData`, dan `DBExample`, dengan tabel `student(enrollment_number, name)` di `academic`. Pada versi umum, `StudentDAO` mewarisi `AbstractDAO<Student>`.

1. Biarkan basis data membuat nomor registrasi secara otomatis, misalnya dengan *sequence*, dan buat `insert` mengembalikan objek dengan kunci hasilnya.
2. Pelajari penanganan pelanggaran kunci primer ketika nomor tersebut sudah ada.
3. Tambahkan menu operasi dasar tabel mahasiswa pada `DBExample`.
4. Tulis metode pencarian berdasarkan nomor dan berdasarkan potongan teks pada nama.
5. Izinkan klien seperti `DBExample` menangkap serta menangani pengecualian, bukan hanya menampilkan stack trace.
6. Pelajari bagaimana `JDBCTemplate` dari Spring menyederhanakan JDBC.
7. Buat contoh untuk tabel yang sama dengan `JdbcClient` Spring dan bandingkan dengan bab ini.
8. Ganti `AbstractDAO` dengan antarmuka DAO yang memiliki metode `default` dan implementasikan melalui `StudentDAO`.
9. Perluas `AbstractDAO` untuk dosen, mata kuliah, dan kelas. Sesuaikan basis data serta gunakan record untuk entitas tersebut dan mahasiswa.
10. Buat menu interaktif untuk operasi pada latihan sebelumnya.

Latihan ini memperluas program contoh tanpa mengubah daftar kode pada artikel lain.

<!-- DAO_RELATIONS_START -->
## Artikel terkait

- [Membuat StudentDAO dengan operasi CRUD](/id/building-studentdao-with-crud-operations/)
- [StudentDAO mewarisi AbstractDAO<Student>](/id/studentdao-extending-abstractdao-student/)
- [Referensi DAO dan akses data](/id/dao-and-data-access-references/)

Dalam bahasa Inggris: [Versi bahasa Inggris](/en/exercises-on-dao-inheritance-and-data-access/).
<!-- DAO_RELATIONS_END -->

---

*Artikel ini mengadaptasi isi buku [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), karya Eduardo Kessler Piveta.*
