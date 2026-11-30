---
layout: post
title: "Mengubah Nama Mahasiswa dengan JDBC"
date: 2026-11-19
lang: id
translation_id: alterando-alunos-jdbc-java
permalink: /id/updating-a-students-name-with-jdbc/
share_text: >-
  UPDATE berparameter mengubah nama mahasiswa bernomor registrasi 1.
---

Contoh ini mengubah satu baris `student` di basis data `academic`. `WHERE enrollment_number = ?` memilih mahasiswa berdasarkan kunci primer. `c` adalah koneksi JDBC dan `p` merupakan variabel `PreparedStatement` yang sebelumnya digunakan dalam `DBExample`.

```java
IO.println("Updating a student..."); 
p = c.prepareStatement(
    "update student set name = ? where enrollment_number = ?");
p.setInt(2, 1);
p.setString(1, "Maria da Silva");
p.execute(); 
```

Nomor parameter mengikuti urutan `?`: posisi 1 adalah nama baru, posisi 2 adalah nomor registrasi. Karena itu, `setInt(2, 1)` memilih baris dan `setString(1, "Maria da Silva")` menetapkan nama. SQL yang setara adalah:

```sql
update student set name = 'Maria da Silva' where enrollment_number = 1
```

Jika nomor 1 ada, `1 - Maria` berubah menjadi `1 - Maria da Silva`. Jika tidak ada, tidak ada baris yang berubah. Program lengkap menampilkan kembali daftar mahasiswa sesudahnya.

---

*Artikel ini mengadaptasi isi buku [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), karya Eduardo Kessler Piveta.*
