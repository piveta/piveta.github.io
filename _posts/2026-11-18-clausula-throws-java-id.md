---
layout: post
title: "Klausa throws dalam Java"
date: 2026-11-30
lang: id
translation_id: clausula-throws-java
permalink: /id/throws-clause-in-java/
share_text: >-
  Klausa throws menyatakan pengecualian yang diteruskan metode. Contoh mencakup sintaks, tipe pengecualian generik, dan metode JDBC yang meneruskan SQLException.
---

Jika suatu metode dapat melempar pengecualian checked tetapi tidak dapat menanganinya, atau jika penanganan oleh pemanggil lebih tepat, metode dapat mendeklarasikan pengecualian tersebut dengan klausa `throws` dalam tanda tangannya. Pemanggil kemudian bertanggung jawab menanganinya (atau mendeklarasikan dengan `throws` bahwa mereka juga tidak menanganinya). Sintaksnya (Catatan: Sintaks metode, termasuk klausa `throws`: <https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4>) adalah:

```text
MethodDeclaration:
    {MethodModifier} MethodHeader MethodBody
MethodHeader:
    Result MethodDeclarator [Throws] 
    TypeParameters {Annotation} Result  
        MethodDeclarator [Throws]
```

Dalam kedua bentuk deklarasi metode (metode biasa pada baris 4 dan metode generik pada baris 5), `throws` muncul di akhir header metode, sebelum isi metode.

Tata bahasa berikut menunjukkan kata kunci `throws` yang diikuti daftar tipe pengecualian:

```text
Throws:
    throws ExceptionTypeList
ExceptionTypeList:
    ExceptionType {, ExceptionType}
ExceptionType:
    ClassType 
    TypeVariable 
```

Tipe pengecualian (`ExceptionType`) yang diizinkan meliputi kelas yang memperluas `Throwable` (`ClassType` dalam tata bahasa, baris 6), misalnya:

```text
... throws IOException{...}       
... throws IllegalArgumentException{...} 
```

Tipe tersebut juga dapat berupa tipe pengecualian generik, yang diwakili oleh `TypeVariable` (baris 7). Bentuk ini jarang digunakan, tetapi kadang muncul dalam metode pembantu atau antarmuka.

Potongan kode berikut menunjukkan deklarasi pengecualian generik dalam metode bernama `process`. Di sini, `E` biasanya diberikan sebagai parameter tipe kelas atau metode. Kadang metode juga menerima `E` sebagai parameter dan menyesuaikan diri dengan objek yang benar-benar diberikan saat pemanggilan:

```java
public <E extends Exception> void process() throws E {
    // code that may throw E
}
```

Pada contoh berikutnya, metode `throwException` menerima pengecualian sebagai parameter, menjalankan suatu operasi, lalu melempar pengecualian tersebut. Java mengizinkan huruf beraksen dan karakter khusus lainnya dalam identifier, walaupun penggunaannya tidak lazim. Tipe argumen menentukan tipe pengecualian yang dilempar. Pemanggilan `throwException` pada baris 12, misalnya, melempar `IllegalArgumentException`, sedangkan pemanggilan pada baris 20 melempar `IOException`:

```java
import java.io.IOException;

public class GenericExceptionExample {
    public static <E extends Exception> void 
        throwException(E exception) throws E {
        // Perform some logic and throw the received exception
        throw exception;
    }
    public static void main(String[] args) {
        try {
            // Call with a concrete exception
            throwException(new IllegalArgumentException  
               ("Invalid argument"));
        } catch (IllegalArgumentException e) {
            IO.println("IllegalArgumentException: " 
                + e.getMessage());
        }
        try {
            // Another call with another exception
            throwException(new IOException("I/O error")); 
        } catch (IOException e) {
            IO.println("IOException: " + e.getMessage());
        }
    }
}
```

Menjalankan contoh ini menghasilkan:

```text
IllegalArgumentException: Invalid argument
IOException: I/O error
```

Dalam contoh akses basis data, jika kita tidak ingin menangani `SQLException` di dalam metode, kita dapat menambahkan klausa `throws` ke `main` (baris 5), meskipun dalam hal ini tidak ada pemanggil yang menanganinya:

```java
import java.sql.*;

public class DBExample {
    public static void main(String[] args) 
        throws SQLException { 
        var c = DriverManager.getConnection(
            "jdbc:postgresql://localhost:5432/academic", 
            "postgres", "postgres");
     
        IO.println("Listing students...");
        var s = c.createStatement();      
        var rs = s.executeQuery(
           "select * from student order by enrollment_number");
        while (rs.next()) 
            IO.println(rs.getInt("enrollment_number") + " - " + 
                rs.getString("name"));
        rs.close(); 
        s.close();
        c.close(); 
    }
}
```

Dalam kasus ini, sumber daya juga harus ditutup (baris 17 hingga 19), karena contoh tersebut tidak menggunakan try-with-resources.

---

*Artikel ini mengadaptasi isi buku [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), karya Eduardo Kessler Piveta.*
