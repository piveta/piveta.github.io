---
layout: post
title: "JDBCで学生を削除する"
date: 2026-12-05
lang: ja
translation_id: excluindo-alunos-jdbc-java
permalink: /ja/deleting-students-with-jdbc-in-java/
share_text: >-
  Statement.executeUpdateでstudentの全行を削除する例です。
---

追加、検索、変更の後、`DBExample` は `student` の**全レコード**を削除します。`s` は接続から作られた `Statement` です。`executeUpdate` は影響を受けた行数を返します。

```java
IO.println("Deleting all students..."); 
s.executeUpdate("delete from student");
```

実行するSQLは次のとおりです。

```sql
delete from student
```

`WHERE` がないため、1人だけではなく全行が削除されます。テーブルの定義は残ります。学籍番号で特定の学生だけを削除する変更は、本の練習問題です。

---

*この記事は Eduardo Kessler Piveta 著 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) の内容を基にしています。*
