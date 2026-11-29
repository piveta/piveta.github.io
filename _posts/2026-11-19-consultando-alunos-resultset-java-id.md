---
layout: post
title: "Mengambil Data Mahasiswa dengan ResultSet"
date: 2026-11-19
lang: id
translation_id: consultando-alunos-resultset-java
permalink: /id/listing-students-with-resultset-in-java/
share_text: >-
  Statement dan ResultSet menelusuri baris berdasarkan urutan nomor registrasi.
---

`Statement` mewakili pernyataan SQL, sedangkan `ResultSet` memuat baris hasil `executeQuery`. Potongan ini berasal dari `DBExample`: `c` adalah koneksi terbuka ke `academic`, dan `student` memiliki kolom `enrollment_number` serta `name`.

```java
IO.println("Listing students..."); 
var s = c.createStatement();      
var rs = s.executeQuery(
    "select * from student order by enrollment_number");
while (rs.next()) 
    IO.println(rs.getInt("enrollment_number") + " - " + 
        rs.getString("name")); 

```

Kursor `ResultSet` mula-mula berada sebelum baris pertama. `next()` maju satu baris dan mengembalikan `true` selama masih ada hasil. `getInt("enrollment_number")` membaca nomor registrasi dan `getString("name")` membaca nama pada baris aktif. `ORDER BY enrollment_number` menentukan urutan. Program lengkap menutup hasil, pernyataan, dan koneksi.

---

*Artikel ini mengadaptasi isi buku [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), karya Eduardo Kessler Piveta.*
