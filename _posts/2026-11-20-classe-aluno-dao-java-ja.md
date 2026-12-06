---
layout: post
title: "DAOの例で使うStudentクラス"
date: 2026-11-20
lang: ja
translation_id: classe-aluno-dao-java
permalink: /ja/the-student-class-in-the-dao-example/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  Studentは学籍番号と名前を保持し、永続化はStudentDAOが担当します。
---

`student(enrollment_number, name)`の各行は一つの`Student`オブジェクトに対応します。`enrollment_number`は主キーです。このJavaクラスはデータを表し、JDBC操作は含みません。

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="書籍のStudentDAO、Student、ConnectionDataのクラス図。ラベルは英語版コードに合わせています。" style="width: 100%; height: auto; display: block;">
  <figcaption>書籍のStudentDAO、Student、ConnectionDataのクラス図。ラベルは英語版コードに合わせています。</figcaption>
</figure>

書籍のクラスで、独自の識別子とコメントを英語に置き換えたコードです。

```java
public class Student {
    // Attributes
    private Integer enrollmentNumber;
    private String name;
    // Constructor
    public Student(Integer enrollmentNumber, String name) {
        setEnrollmentNumber(enrollmentNumber);
        setName(name);
    }
    // Accessor and mutator methods
    public Integer getEnrollmentNumber() {
        return enrollmentNumber;
    }
    public void setEnrollmentNumber(Integer enrollmentNumber) {
        this.enrollmentNumber = enrollmentNumber;
    }
    public String getName() {
        return name;
    }
    public void setName(String name) {
        this.name = name;
    }
    // Override of toString
    @Override
    public final String toString() {
        return getEnrollmentNumber() + " - " + getName();
    }
} 
```

コンストラクターは学籍番号と名前を受け取り、setterを使って代入します。`getEnrollmentNumber`、`setEnrollmentNumber`、`getName`、`setName`で値を読み書きします。`toString()`は「番号 - 名前」を返します。`StudentDAO`はgetterの値をSQLパラメーターに使い、`ResultSet`の行から`Student`を作ります。書籍は`record`も選択肢として挙げますが、この例ではクラスを使います。

<!-- DAO_RELATIONS_START -->
## 関連記事

- [JavaのデータアクセスにおけるDAOパターン](/ja/the-dao-pattern-for-data-access-in-java/)
- [CRUD操作を持つStudentDAOを作る](/ja/building-studentdao-with-crud-operations/)

英語版: [英語の記事](/en/the-student-class-in-the-dao-example/).
<!-- DAO_RELATIONS_END -->

---

*この記事は Eduardo Kessler Piveta 著 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) の内容を基にしています。*
