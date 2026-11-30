---
layout: post
title: "JDBCで学生の名前を変更する"
date: 2026-11-19
lang: ja
translation_id: alterando-alunos-jdbc-java
permalink: /ja/updating-a-students-name-with-jdbc/
share_text: >-
  パラメーター付きUPDATEで学籍番号1の名前を変更します。
---

この例は `academic` の `student` テーブルの1行を変更します。`WHERE enrollment_number = ?` は主キーで学生を選びます。`c` はJDBC接続、`p` は `DBExample` で先に使用した `PreparedStatement` 変数です。

```java
IO.println("Updating a student..."); 
p = c.prepareStatement(
    "update student set name = ? where enrollment_number = ?");
p.setInt(2, 1);
p.setString(1, "Maria da Silva");
p.execute(); 
```

パラメーター番号は `?` の順番に従います。位置1が新しい名前、位置2が学籍番号です。したがって `setInt(2, 1)` で行を選び、`setString(1, "Maria da Silva")` で名前を設定します。対応するSQLは次のとおりです。

```sql
update student set name = 'Maria da Silva' where enrollment_number = 1
```

学籍番号1が存在すれば `1 - Maria` が `1 - Maria da Silva` になります。存在しなければ変更されません。完全なプログラムは更新後に学生を再表示します。

---

*この記事は Eduardo Kessler Piveta 著 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) の内容を基にしています。*
