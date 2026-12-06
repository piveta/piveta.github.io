---
layout: post
title: "DBExampleからStudentDAOを使う"
date: 2026-11-20
lang: ja
translation_id: cliente-aluno-dao-java
permalink: /ja/using-studentdao-from-dbexample/
share_text: >-
  DBExampleは古い行を削除し、三人を追加・一覧表示して、一人の名前を更新します。
---

`DBExample`は`StudentDAO`の利用側です。SQLを直接実行したりJDBC接続を開いたりせず、`findAll`、`delete`、`insert`、`update`を呼び出します。`Student`は学籍番号と名前を保持します。

独自の名前とメッセージを英語にした書籍のクラスです。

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

最初に既存の学生を削除するので、同じ例を再実行できます。その後Maria、Pedro、Joãoを追加して一覧を表示し、番号1の名前を「Maria da Silva」に変えて再表示します。補助メソッド`displayList`はメッセージを表示し、`Iterable<?>`の要素を`IO::println`で出力します。

書籍に掲載された出力を英語にしたものです。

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

重要なのは、利用側が永続化の内部実装ではなくDAOの公開メソッドに依存することです。

<!-- DAO_RELATIONS_START -->
## 関連記事

- [CRUD操作を持つStudentDAOを作る](/ja/building-studentdao-with-crud-operations/)
- [DAOを継承に変えても利用側は同じ](/ja/the-client-stays-the-same-after-dao-inheritance/)

英語版: [英語の記事](/en/using-studentdao-from-dbexample/).
<!-- DAO_RELATIONS_END -->

---

*この記事は Eduardo Kessler Piveta 著 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) の内容を基にしています。*
