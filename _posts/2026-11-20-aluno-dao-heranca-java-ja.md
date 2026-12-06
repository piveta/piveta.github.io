---
layout: post
title: "AbstractDAO<Student>を継承するStudentDAO"
date: 2026-11-20
lang: ja
translation_id: aluno-dao-heranca-java
permalink: /ja/studentdao-extending-abstractdao-student/
image: /images/dao/diagrama-abstractdao-en.png
share_text: >-
  サブクラスが学生用SQLとResultSetからStudentへの変換を提供します。
---

`AbstractDAO<T>`には共通のJDBC操作があります。学生表用に`StudentDAO extends AbstractDAO<Student>`と定義すると、`T`は学籍番号と名前を持つ`Student`を意味します。

<figure style="max-width: 540px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-abstractdao-en.png" alt="書籍のAbstractDAO、StudentDAO、Student、ConnectionDataのクラス階層図。ラベルは英語版コードに合わせています。" style="width: 100%; height: auto; display: block;">
  <figcaption>書籍のAbstractDAO、StudentDAO、Student、ConnectionDataのクラス階層図。ラベルは英語版コードに合わせています。</figcaption>
</figure>

使用するimportです。

```java
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.Collection;
import java.util.List;
```

SQLと識別子を英語にしたサブクラス全体です。

```java
public class StudentDAO extends AbstractDAO<Student> {
    public void insert(Student student) {
        execute("insert into student (enrollment_number, name) " +
                 "values (?, ?)", 
                 List.of(student.getEnrollmentNumber(), student.getName()));
    }

    public void update(Student student) {
        execute("update student set name = ? " +
                 "where enrollment_number = ?", 
                  List.of(student.getName(), student.getEnrollmentNumber()));
    }

    public void delete(Student student) {
        execute("delete from student where enrollment_number = ?", 
                 List.of(student.getEnrollmentNumber()));
    }

    public Collection<Student> findAll() {
        return query("select * from student " + 
                         "order by enrollment_number");
    }

    protected Student map(ResultSet rs) {
        return new Student(rs.getInt("enrollment_number"), 
                         rs.getString("name"));
    }
}

```

`insert`、`update`、`delete`はSQLと値を継承した`execute`へ渡します。`List.of`の順序はSQL中の`?`の順序に対応します。`findAll`は`enrollment_number`順の検索を`query`へ渡します。`map(ResultSet rs)`は`enrollment_number`と`name`を読み、`Student`を作ります。

例では`academic`、`student(enrollment_number, name)`、`ConnectionData`の固定値`postgres`/`postgres`を使用します。利用側の公開メソッドの呼び出しは変わりません。

<!-- DAO_RELATIONS_START -->
## 関連記事

- [汎用データアクセス基底クラスAbstractDAO](/ja/abstractdao-a-generic-data-access-superclass/)
- [DAOの例で使うStudentクラス](/ja/the-student-class-in-the-dao-example/)
- [DAOを継承に変えても利用側は同じ](/ja/the-client-stays-the-same-after-dao-inheritance/)

英語版: [英語の記事](/en/studentdao-extending-abstractdao-student/).
<!-- DAO_RELATIONS_END -->

---

*この記事は Eduardo Kessler Piveta 著 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) の内容を基にしています。*
