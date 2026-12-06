---
layout: post
title: "Menghapus Mahasiswa dengan JDBC"
date: 2026-12-05
lang: id
translation_id: excluindo-alunos-jdbc-java
permalink: /id/deleting-students-with-jdbc-in-java/
share_text: >-
  Statement.executeUpdate menghapus semua baris student pada contoh.
---

Setelah menyisipkan, mengambil, dan mengubah data, `DBExample` menghapus **semua** baris dalam `student`. Variabel `s` adalah `Statement` yang dibuat dari koneksi. `executeUpdate` menjalankan perintah dan mengembalikan jumlah baris yang terpengaruh.

```java
IO.println("Deleting all students..."); 
s.executeUpdate("delete from student");
```

Perintah SQL yang dijalankan adalah:

```sql
delete from student
```

Tanpa `WHERE`, semua baris dihapus, tetapi definisi tabel tetap ada. Buku mengusulkan penghapusan satu mahasiswa berdasarkan nomor registrasi sebagai latihan; perubahan itu belum ada pada kode di atas.

---

*Artikel ini mengadaptasi isi buku [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), karya Eduardo Kessler Piveta.*
