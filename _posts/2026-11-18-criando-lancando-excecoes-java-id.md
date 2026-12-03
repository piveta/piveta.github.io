---
layout: post
title: "Membuat dan Melempar Pengecualian dalam Java"
date: 2026-12-02
lang: id
translation_id: criando-lancando-excecoes-java
permalink: /id/creating-and-throwing-exceptions-in-java/
share_text: >-
  Contoh rekening bank membuat pengecualian checked untuk penarikan di atas batas dan menunjukkan throw, throws, serta catch dengan nilai BigDecimal.
---

Sering kali kita menggunakan pengecualian dari pustaka standar atau yang dibuat orang lain, misalnya pengembang kerangka kerja. Namun, dalam beberapa kasus kita perlu membuat dan melempar pengecualian sendiri di kelas yang kita kembangkan.

Misalkan kelas `Account` memiliki batas untuk setiap penarikan, yang diwakili oleh field `withdrawalLimit`. Kita dapat membuat kelas pengecualian untuk digunakan ketika penarikan yang dicoba melampaui batas tersebut:

```java
public class WithdrawalLimitExceededException extends 
             Exception {
   public WithdrawalLimitExceededException(String message) {
       super(message);
   }
}
```

Kelas itu dapat digunakan untuk melempar pengecualian ketika penarikan melampaui batas. Kelas `Account` berikut memiliki dua field: `withdrawalLimit`, yang mewakili batas penarikan (baris 4), dan `balance`, yang mewakili saldo rekening (baris 5). Kelas ini juga memiliki konstruktor (dimulai pada baris 6) dan metode `withdraw` (dimulai pada baris 11). Metode `withdraw` dapat melempar `WithdrawalLimitExceededException`. Metode `main` (dimulai pada baris 19) membuat rekening dengan saldo 10.000 real Brasil dan batas penarikan sebesar 1.000 real. Metode ini mencoba menarik 1.500 real. Pengecualian dilempar dengan `throw` (baris 14), dan klausa `catch` yang sesuai menampilkan `Limit exceeded!`:

```java
import java.math.BigDecimal;

public class Account {
    private BigDecimal withdrawalLimit; 
    private BigDecimal balance;
    public Account(BigDecimal balance, 
                   BigDecimal withdrawalLimit){
        this.balance = balance;
        this.withdrawalLimit = withdrawalLimit;
    }
    public void withdraw(BigDecimal amount)
            throws WithdrawalLimitExceededException {
        if (amount.compareTo(withdrawalLimit) > 0)
            throw new WithdrawalLimitExceededException 
                    ("Limit exceeded: " + amount);
        balance = balance.subtract(amount);
    }

    public static void main() { 
        Account account = new Account(new BigDecimal(10000), 
                                      new BigDecimal(1000));
        try {
            account.withdraw(new BigDecimal(1500));
        } catch (WithdrawalLimitExceededException e) {
            IO.println("Limit exceeded!");
        }
    }
}
```

Sintaks untuk melempar pengecualian terdiri atas kata kunci `throw` diikuti objek pengecualian (objek `Throwable`):

```java
throw exceptionObject;    
```

Karena itu:

- Objek yang dilempar harus merupakan instans `Throwable` atau subkelasnya, meskipun melempar instans `Throwable` secara langsung tidak lazim.
- Untuk pengecualian checked, metode harus mendeklarasikannya dengan `throws` atau melemparkannya di dalam pernyataan `try` dengan klausa `catch` yang menanganinya.
- Untuk pengecualian unchecked, `throws` maupun pernyataan `try` tidak diwajibkan.
- Pernyataan `throw` dapat muncul di mana saja dalam isi metode, termasuk klausa `catch` atau blok `finally`.

Dalam contoh ini, kita membuat kelas yang memperluas `Exception`, sehingga pengecualiannya termasuk checked. Jika diperlukan pengecualian unchecked, kita dapat memperluas `RuntimeException` sebagai gantinya. Sebaiknya sediakan juga konstruktor yang umum digunakan jika perilaku kelas induk perlu diperluas atau diubah.

---

*Artikel ini mengadaptasi isi buku [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP), karya Eduardo Kessler Piveta.*
