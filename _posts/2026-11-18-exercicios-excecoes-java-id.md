---
layout: post
title: "Latihan Penanganan Pengecualian dalam Java"
date: 2026-11-18
lang: id
translation_id: exercicios-excecoes-java
permalink: /id/java-exception-handling-exercises/
share_text: >-
  Sepuluh latihan Java membahas ArithmeticException, konversi masukan, FileReader, try-with-resources, throws, dan pengecualian basis data.
---

Latihan berikut membahas cara menangkap, meneruskan, dan membuat pengecualian dalam Java. Setiap tugas dapat dipahami dari deskripsinya sendiri; hubungan antar latihan dinyatakan secara eksplisit.

1. Tulis program yang membaca dua bilangan bulat dan membagi bilangan pertama dengan bilangan kedua. Tangani `ArithmeticException` yang dapat muncul jika bilangan kedua bernilai nol (pembagian dengan nol).

2. Buat kelas utilitas `Util` dengan metode statis `readInteger(String prompt)`. Metode ini menampilkan `String` bernama `prompt` dan membaca sebuah `String` dari masukan standar. Kemudian, metode mengonversi masukan menjadi `Integer`. Jika konversi gagal, tangkap pengecualiannya, tampilkan pesan kesalahan, dan minta bilangan lain. Buat kelas contoh yang menggunakan metode `readInteger` dari `Util`.

3. Buat metode statis `readInteger` lain dalam kelas `Util` dari latihan sebelumnya:

    ```java
    public class Util{ 
        public static Integer readInteger(String prompt, Integer min, Integer max){
            // Provide the code
        }
    }
    ```

    Buat pengecualian bernama `OutOfRangeException`. Implementasikan metode seperti pada latihan sebelumnya, dengan menambahkan pemeriksaan batas bawah dan atas. Jika salah satu batas dilampaui, lempar `OutOfRangeException`. Buat kelas contoh untuk menunjukkan metode dan pengecualian tersebut.

4. Tulis program yang menggunakan `FileReader` untuk membaca berkas apa pun (simpan nama berkas dalam variabel `String` atau baca dari masukan standar) dan menampilkan isinya. Tangkap setiap `IOException` yang muncul. Tutup `FileReader` dalam blok `finally`.

5. Ubah latihan sebelumnya agar menggunakan try-with-resources sebagai pengganti blok `finally`.

6. Ubah latihan sebelumnya agar `IOException` tidak lagi ditangkap. Tambahkan klausa `throws` sebagai gantinya.

7. Jelaskan penggunaan `NullPointerException`: kapan terjadi, bagaimana menghindarinya, dan bagaimana melempar pengecualian jenis ini. Teliti penggunaan `Optional` dan `@NotNull` untuk mencegahnya.

8. Setiap sistem manajemen basis data (DBMS) memiliki kode tersendiri, biasanya berbeda, untuk kesalahan dan pengecualian yang dapat terjadi saat pernyataan SQL dijalankan. Buat objek akses data (DAO) untuk entitas pilihan Anda, dengan metode yang menyisipkannya ke DBMS apa pun. Tangkap `SQLException` ketika terjadi pelanggaran kunci primer (upaya menyisipkan kunci duplikat), lalu tampilkan pesan kesalahan.

9. Perluas latihan sebelumnya agar pesan ditangani untuk basis data pilihan Anda dan beberapa basis data relasional umum lainnya (batasi solusi pada tiga basis data yang berbeda). Setiap basis data memiliki kode kesalahan tersendiri. Selidiki juga bagaimana kerangka kerja pemetaan objek-relasional menangani masalah ini dan mempermudah pekerjaan pengembang.

10. Perluas latihan sebelumnya dengan membuat pengecualian bernama `DuplicateKeyException`. Alih-alih hanya menangkap `SQLException` dan menampilkan pesan, tangkap pengecualian asli lalu lempar `DuplicateKeyException` ketika terjadi pelanggaran kunci primer. Buat kelas contoh yang membuat instans DAO, memanggil metode penyisipan, dan menangkap pengecualian kunci duplikat.

---

*Artikel ini mengadaptasi isi buku [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), karya Eduardo Kessler Piveta.*
