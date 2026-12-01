---
layout: post
title: "Menutup Sumber Daya JDBC dalam Java"
date: 2026-12-01
lang: id
translation_id: liberando-recursos-jdbc-java
permalink: /id/closing-jdbc-resources-in-java/
share_text: >-
  ResultSet, Statement, PreparedStatement, dan Connection ditutup secara eksplisit dengan close.
---

Operasi JDBC dapat membuka koneksi, pernyataan, dan himpunan hasil. Pada akhir `DBExample`, variabel `rs`, `s`, `p`, dan `c` ditutup secara eksplisit dalam urutan tersebut:

```java
 rs.close(); 
 s.close();
 p.close();
 c.close();   
```

Antarmuka itu mengimplementasikan `AutoCloseable`, secara langsung atau melalui pewarisan. Kode mempertahankan pemanggilan `close()` secara manual. `main` mendeklarasikan `throws SQLException`; `close()` sendiri juga dapat melempar pengecualian itu. Jika semua operasi selesai dengan normal, keluaran bahasa Inggrisnya adalah:

```text
Inserting students...
Listing students...
1 - Maria
2 - Pedro
3 - João
Updating a student...
Listing students...
1 - Maria da Silva
2 - Pedro
3 - João
Deleting all students...    
```

Keluaran menampilkan mahasiswa yang disisipkan, daftar baru setelah nama Maria diubah, dan pesan penghapusan. Buku menyajikan try-with-resources sebagai latihan.

---

*Artikel ini mengadaptasi isi buku [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), karya Eduardo Kessler Piveta.*
