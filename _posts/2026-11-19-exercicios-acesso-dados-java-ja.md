---
layout: post
title: "Javaのデータアクセス練習問題"
date: 2026-11-19
lang: ja
translation_id: exercicios-acesso-dados-java
permalink: /ja/java-data-access-exercises/
share_text: >-
  PostgreSQL、検索、削除、例外処理、リソース管理などの10問。
---

練習問題は `DBExample` を出発点とします。プログラムはJDBCで `academic` の `student(enrollment_number, name)` を操作し、学生の追加、検索、変更、削除を行います。

1. PostgreSQLまたは別のリレーショナルデータベースを導入し、データベース作成を含む例を実装します。
2. 学籍番号で学生を検索します。
3. 全員ではなく特定の学生を削除できるようにします。
4. 名前による検索を追加します。
5. *sequence* などで学籍番号を自動生成します。DBMSの文書を確認してください。
6. 例外を伝播するだけでなく、`main` で処理します。
7. try-with-resourcesを調べ、`Connection`、`Statement`、`PreparedStatement`、`ResultSet` を手動で閉じずに済むようにします。
8. 全学生の一覧表示を `DBExample` の独立した関数にします。
9. ほかの操作も `DBExample` のメソッドに分けます。
10. 追加、変更、削除、一覧などを選べるメニューを作ります。

これらは元のプログラムを拡張する課題であり、掲載した例のコードには反映されていません。

---

*この記事は Eduardo Kessler Piveta 著 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) の内容を基にしています。*
