---
layout: post
title: "DAO・継承・データアクセスの演習"
date: 2026-11-20
lang: ja
translation_id: exercicios-dao-java
permalink: /ja/exercises-on-dao-inheritance-and-data-access/
share_text: >-
  自動生成キー、例外、検索、DAOインターフェース、新しいエンティティについての十問です。
---

演習は`Student`、`StudentDAO`、`ConnectionData`、`DBExample`を使用します。表は`academic`の`student(enrollment_number, name)`です。汎用版では`StudentDAO`が`AbstractDAO<Student>`を継承します。

1. データベースに学籍番号を自動生成させ、たとえば*sequence*を使い、`insert`から生成キー付きのオブジェクトを返してください。
2. 既存の学籍番号を挿入したときの主キー違反の扱いを調べてください。
3. `DBExample`に学生表の基本操作を選ぶメニューを追加してください。
4. 学籍番号による検索と、名前に指定の部分文字列を含む学生の検索を実装してください。
5. 例外を単に表示するのではなく、`DBExample`などの利用側で捕捉し処理できるようにしてください。
6. Springの`JDBCTemplate`がJDBCをどう簡単にするか調べてください。
7. Springの`JdbcClient`で同じ表の例を作り、この章の実装と比較してください。
8. `AbstractDAO`をDAOインターフェースに置き換え、共通機能を`default`メソッドとして`StudentDAO`に実装させてください。
9. 教員、科目、クラスも扱えるよう`AbstractDAO`とデータベースを拡張し、学生を含むエンティティをrecordで表してください。
10. 前問の操作を実行する対話式メニューを作ってください。

これらは例題プログラムの拡張であり、他の記事のコードを変更するものではありません。

<!-- DAO_RELATIONS_START -->
## 関連記事

- [CRUD操作を持つStudentDAOを作る](/ja/building-studentdao-with-crud-operations/)
- [AbstractDAO<Student>を継承するStudentDAO](/ja/studentdao-extending-abstractdao-student/)
- [DAOとデータアクセスの参考資料](/ja/dao-and-data-access-references/)

英語版: [英語の記事](/en/exercises-on-dao-inheritance-and-data-access/).
<!-- DAO_RELATIONS_END -->

---

*この記事は Eduardo Kessler Piveta 著 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) の内容を基にしています。*
