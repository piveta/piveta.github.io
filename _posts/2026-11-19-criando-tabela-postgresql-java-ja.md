---
layout: post
title: "PostgreSQLで学生テーブルを作成する"
date: 2026-12-04
lang: ja
translation_id: criando-tabela-postgresql-java
permalink: /ja/creating-the-student-table-in-postgresql/
share_text: >-
  英語版の例で使うacademicデータベースとstudentテーブルをローカルSQLで作成します。
---

英語版の例では、PostgreSQLのデータベース `academic` とテーブル `student` を使います。必須列は、学生を一意に識別する整数の `enrollment_number` と、最大100文字の `name` です。学籍番号が主キーになります。

まずローカルのPostgreSQLサーバーで管理用データベースに接続し、次を実行します。

```sql
CREATE DATABASE academic;
```

続いて `academic` に接続し、テーブルを作成します。

```sql
CREATE TABLE student (
    enrollment_number INTEGER PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

`PRIMARY KEY` は学籍番号のNULL値と重複を防ぎ、`NOT NULL` は名前を必須にします。SQLの識別子は英語版Javaコードと同じです。実行には `localhost:5432` のPostgreSQLとJDBCドライバーが必要です。この教材例ではユーザー名とパスワードの両方が `postgres` に固定されています。

---

*この記事は Eduardo Kessler Piveta 著 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) の内容を基にしています。*
