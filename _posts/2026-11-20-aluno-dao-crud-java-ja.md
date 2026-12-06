---
layout: post
title: "CRUD操作を持つStudentDAOを作る"
date: 2026-11-20
lang: ja
translation_id: aluno-dao-crud-java
permalink: /ja/building-studentdao-with-crud-operations/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  StudentDAOはJDBCとtry-with-resourcesを使って追加、更新、削除、一覧取得を行います。
---

`StudentDAO`は`Student`オブジェクトと、`academic`データベースの`student(enrollment_number, name)`表を扱います。接続情報の固定値は`ConnectionData`から取得します。

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="書籍のStudentDAO、Student、ConnectionDataのクラス図。ラベルは英語版コードに合わせています。" style="width: 100%; height: auto; display: block;">
  <figcaption>書籍のStudentDAO、Student、ConnectionDataのクラス図。ラベルは英語版コードに合わせています。</figcaption>
</figure>

書籍で示すimportです。

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;
```

SQL、識別子、コメントを英語に合わせたクラス全体です。

```java
public class StudentDAO {
    // SQL statements - CRUD operations
    private String sqlInsert = 
        "insert into student (enrollment_number, name) values (?, ?)";
    private String sqlSelect = 
        "select * from student order by enrollment_number";
    private String sqlUpdate = 
        "update student set name = ? where enrollment_number = ?";
    private String sqlDelete = 
        "delete from student where enrollment_number = ?"; 
    // Opens the database connection
    private Connection open() throws SQLException {  
        var data = new ConnectionData();
        return DriverManager.getConnection(data.server(), 
            data.user(), data.password()
        );
    } 
    // Student insertion
    public void insert(Student student) { 
        try (var conn = open(); 
            var p = conn.prepareStatement(sqlInsert);) {
            p.setInt(1, student.getEnrollmentNumber()); 
            p.setString(2, student.getName()); 
            p.execute(); 
        } catch (SQLException e) { 
            e.printStackTrace();
        }
    }
    // Student update
    public void update(Student student) {  
        try (var conn = open(); 
             var p = conn.prepareStatement(sqlUpdate);) {
            p.setString(1, student.getName());
            p.setInt(2, student.getEnrollmentNumber());
            p.execute();
       } catch (SQLException e) {
            e.printStackTrace();
       }
    }
    // Student deletion
    public void delete(Student student) {  
        try (var conn = open(); 
             var p = conn.prepareStatement(sqlDelete);) {
            p.setInt(1, student.getEnrollmentNumber());
            p.execute();
       } catch (SQLException e) {
            e.printStackTrace();
       }   
    }
    // Find/list students
    public List<Student> findAll() {  
        var students = new ArrayList<Student>();
        try (var conn = open(); 
             var s = conn.createStatement(); 
             var rs = s.executeQuery(sqlSelect);) {
            while (rs.next())
                students.add(
                    new Student(rs.getInt("enrollment_number"),
                              rs.getString("name")));
        } catch (SQLException e) {
            e.printStackTrace();
        }
        return students;
    }
} 
```

`sqlInsert`、`sqlSelect`、`sqlUpdate`、`sqlDelete`に四つのSQL文を保持します。`open()`は`Connection`を返します。`insert`、`update`、`delete`はパラメーター付きの`PreparedStatement`を使用し、`findAll`は`ResultSet`をたどって`Student`のリストを作ります。

各操作はtry-with-resourcesにリソースを宣言し、ブロック終了時に閉じます。この例の`catch`は`SQLException`のスタックトレースを表示するだけです。本番アプリケーションでは別途エラー処理が必要です。

<!-- DAO_RELATIONS_START -->
## 関連記事

- [DAOの例で使うStudentクラス](/ja/the-student-class-in-the-dao-example/)
- [JDBC接続情報をまとめるrecord](/ja/a-record-for-jdbc-connection-data/)
- [DBExampleからStudentDAOを使う](/ja/using-studentdao-from-dbexample/)
- [汎用データアクセス基底クラスAbstractDAO](/ja/abstractdao-a-generic-data-access-superclass/)

英語版: [英語の記事](/en/building-studentdao-with-crud-operations/).
<!-- DAO_RELATIONS_END -->

---

*この記事は Eduardo Kessler Piveta 著 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) の内容を基にしています。*
