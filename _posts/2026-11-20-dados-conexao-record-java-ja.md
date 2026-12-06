---
layout: post
title: "JDBC接続情報をまとめるrecord"
date: 2026-11-20
lang: ja
translation_id: dados-conexao-record-java
permalink: /ja/a-record-for-jdbc-connection-data/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  ConnectionDataは例で使うPostgreSQLのURL、ユーザー名、パスワードを保持します。
---

JDBC接続にはデータベースのアドレス、ユーザー名、パスワードが必要です。書籍ではこれらを`record`にまとめます。英語版の名前は`ConnectionData`です。recordにはコンポーネントのアクセサーと`equals`、`hashCode`、`toString`が自動的に用意されます。

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="書籍のStudentDAO、Student、ConnectionDataのクラス図。ラベルは英語版コードに合わせています。" style="width: 100%; height: auto; display: block;">
  <figcaption>書籍のStudentDAO、Student、ConnectionDataのクラス図。ラベルは英語版コードに合わせています。</figcaption>
</figure>

識別子とデータベース名を英語に合わせたコードです。

```java
public record ConnectionData(String server, 
    String user, String password) {
    public ConnectionData() {
        this("jdbc:postgresql://localhost:5432/academic",
             "postgres", "postgres");
    }
}    
```

引数のないコンストラクターは`localhost:5432`上の`academic`データベース、ユーザー名`postgres`、パスワード`postgres`を設定します。DAOは`server()`、`user()`、`password()`を読み、`DriverManager.getConnection`へ渡します。これらは教材用の固定値なので、そのまま実行するにはローカルのPostgreSQLを同じ値で設定します。

<!-- DAO_RELATIONS_START -->
## 関連記事

- [CRUD操作を持つStudentDAOを作る](/ja/building-studentdao-with-crud-operations/)
- [汎用データアクセス基底クラスAbstractDAO](/ja/abstractdao-a-generic-data-access-superclass/)

英語版: [英語の記事](/en/a-record-for-jdbc-connection-data/).
<!-- DAO_RELATIONS_END -->

---

*この記事は Eduardo Kessler Piveta 著 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) の内容を基にしています。*
