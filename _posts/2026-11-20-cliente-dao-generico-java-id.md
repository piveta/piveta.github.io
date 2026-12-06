---
layout: post
title: "Klien tetap sama setelah DAO memakai pewarisan"
date: 2026-11-20
lang: id
translation_id: cliente-dao-generico-java
permalink: /id/the-client-stays-the-same-after-dao-inheritance/
share_text: >-
  DBExample memakai metode yang sama ketika StudentDAO mewarisi AbstractDAO<Student>.
---

Buku menampilkan dua versi `StudentDAO`: versi pertama menaruh semua logika JDBC dalam satu kelas, sedangkan versi kedua mewarisi infrastruktur bersama dari `AbstractDAO<Student>`. Metode `findAll`, `delete`, `insert`, dan `update` tetap tersedia, sehingga `DBExample` tidak perlu diubah.

Inilah kode klien yang ditampilkan ulang untuk versi pewarisan, dengan nama dan pesan bahasa Inggris:

```java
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

Seperti sebelumnya, program menghapus baris lama, menambah Maria, Pedro, dan João, menampilkan daftar, mengubah nama nomor 1, lalu menampilkan daftar lagi. Tipe `dao` disimpulkan dari `new StudentDAO()`.

Pada penayangan ulang ini buku menghilangkan import statis `import static java.lang.IO.println;` yang ada pada versi pertama. Metode bantu `displayList` menggunakan `IO::println`.

<!-- DAO_RELATIONS_START -->
## Artikel terkait

- [Memakai StudentDAO dari DBExample](/id/using-studentdao-from-dbexample/)
- [StudentDAO mewarisi AbstractDAO<Student>](/id/studentdao-extending-abstractdao-student/)
- [Latihan DAO, pewarisan, dan akses data](/id/exercises-on-dao-inheritance-and-data-access/)

Dalam bahasa Inggris: [Versi bahasa Inggris](/en/the-client-stays-the-same-after-dao-inheritance/).
<!-- DAO_RELATIONS_END -->

---

*Artikel ini mengadaptasi isi buku [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), karya Eduardo Kessler Piveta.*
