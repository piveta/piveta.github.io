---
layout: post
title: "Memakai StudentDAO dari DBExample"
date: 2026-11-20
lang: id
translation_id: cliente-aluno-dao-java
permalink: /id/using-studentdao-from-dbexample/
share_text: >-
  DBExample menghapus baris lama, menambah tiga mahasiswa, menampilkan daftar, dan mengubah satu nama.
---

`DBExample` adalah klien `StudentDAO`. Kelas ini memanggil `findAll`, `delete`, `insert`, dan `update` tanpa menjalankan SQL atau membuka koneksi JDBC secara langsung. Objek `Student` menyimpan nomor registrasi dan nama.

Kelas klien dari buku dengan nama dan pesan dalam bahasa Inggris adalah:

```java
import static java.lang.IO.println;

public class DBExample {
    public static void main(String[] args) {          
        var dao = new StudentDAO(); 
        println("Deleting all students...");
        for (var student : dao.findAll())          
            dao.delete(student);          
        println("Inserting students...");
        dao.insert(new Student(1, "Maria"));          
        dao.insert(new Student(2, "Pedro"));
        dao.insert(new Student(3, "João"));          
        displayList("Listing students...", dao.findAll());
        println("Updating a student...");
        dao.update(new Student(1, "Maria da Silva")); 
        displayList("Listing students...", dao.findAll());
    }
    // Helper method - displayList
    private static void displayList(String message, Iterable<?> items) {
        println(message);
        items.forEach(IO::println);
    }
}    
```

Program lebih dulu menghapus data lama agar contoh dapat dijalankan kembali. Setelah itu Maria, Pedro, dan João ditambahkan dan ditampilkan. Nama dengan nomor 1 diubah menjadi “Maria da Silva”, lalu daftar ditampilkan lagi. Metode bantu `displayList` mencetak pesan dan menelusuri `Iterable<?>` dengan `IO::println`.

Keluaran yang ditunjukkan buku, diterjemahkan ke bahasa Inggris, adalah:

```text
Deleting all students...
Inserting students...
Listing students...
1 - Maria
2 - Pedro
3 - João
Updating a student
Listing students...
1 - Maria da Silva
2 - Pedro
3 - João
```

Hal pentingnya ialah klien bergantung pada metode publik DAO, bukan pada susunan internal persistensi.

<!-- DAO_RELATIONS_START -->
## Artikel terkait

- [Membuat StudentDAO dengan operasi CRUD](/id/building-studentdao-with-crud-operations/)
- [Klien tetap sama setelah DAO memakai pewarisan](/id/the-client-stays-the-same-after-dao-inheritance/)

Dalam bahasa Inggris: [Versi bahasa Inggris](/en/using-studentdao-from-dbexample/).
<!-- DAO_RELATIONS_END -->

---

*Artikel ini mengadaptasi isi buku [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), karya Eduardo Kessler Piveta.*
