---
layout: post
title: "DAOを継承に変えても利用側は同じ"
date: 2026-11-20
lang: ja
translation_id: cliente-dao-generico-java
permalink: /ja/the-client-stays-the-same-after-dao-inheritance/
share_text: >-
  StudentDAOがAbstractDAO<Student>を継承してもDBExampleの呼び出しは変わりません。
---

書籍は二つの`StudentDAO`を示します。最初はJDBC処理を一つのクラスに置き、次は共通処理を`AbstractDAO<Student>`から継承します。公開メソッド`findAll`、`delete`、`insert`、`update`が同じなので、`DBExample`を変更する必要はありません。

継承版で再掲された利用側のコードです。名前とメッセージは英語に合わせています。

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

既存行の削除、Maria・Pedro・Joãoの追加、一覧表示、番号1の名前の変更という処理は同じです。`dao`の型は`new StudentDAO()`から推論されます。

この再掲では、最初のコードにあった`import static java.lang.IO.println;`が省略されています。補助メソッド`displayList`は`IO::println`を使用します。

<!-- DAO_RELATIONS_START -->
## 関連記事

- [DBExampleからStudentDAOを使う](/ja/using-studentdao-from-dbexample/)
- [AbstractDAO<Student>を継承するStudentDAO](/ja/studentdao-extending-abstractdao-student/)
- [DAO・継承・データアクセスの演習](/ja/exercises-on-dao-inheritance-and-data-access/)

英語版: [英語の記事](/en/the-client-stays-the-same-after-dao-inheritance/).
<!-- DAO_RELATIONS_END -->

---

*この記事は Eduardo Kessler Piveta 著 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) の内容を基にしています。*
