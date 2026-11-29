---
layout: post
title: "ResultSetで学生を検索する"
date: 2026-11-19
lang: ja
translation_id: consultando-alunos-resultset-java
permalink: /ja/listing-students-with-resultset-in-java/
share_text: >-
  StatementとResultSetで学籍番号順に結果を読み取ります。
---

`Statement` はSQL文を表し、`ResultSet` は `executeQuery` が返す行を保持します。このコードは `DBExample` の一部で、`c` は `academic` への接続、`student` の列は `enrollment_number` と `name` です。

```java
IO.println("Listing students..."); 
var s = c.createStatement();      
var rs = s.executeQuery(
    "select * from student order by enrollment_number");
while (rs.next()) 
    IO.println(rs.getInt("enrollment_number") + " - " + 
        rs.getString("name")); 

```

`ResultSet` のカーソルは最初の行より前から始まります。`next()` は次の行へ進み、行があれば `true` を返します。`getInt("enrollment_number")` は学籍番号、`getString("name")` は現在行の名前を読み取ります。`ORDER BY enrollment_number` が表示順を決めます。完全なプログラムでは結果、文、接続を閉じます。

---

*この記事は Eduardo Kessler Piveta 著 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) の内容を基にしています。*
