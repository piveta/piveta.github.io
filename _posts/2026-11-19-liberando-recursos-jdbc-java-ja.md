---
layout: post
title: "JavaでJDBCリソースを閉じる"
date: 2026-12-01
lang: ja
translation_id: liberando-recursos-jdbc-java
permalink: /ja/closing-jdbc-resources-in-java/
share_text: >-
  ResultSet、Statement、PreparedStatement、Connectionをcloseで明示的に閉じます。
---

JDBC操作では接続、SQL文、結果セットを開きます。`DBExample` の最後では、`rs`、`s`、`p`、`c` をこの順に閉じます。

```java
 rs.close(); 
 s.close();
 p.close();
 c.close();   
```

これらのインターフェースは直接または間接的に `AutoCloseable` を実装します。例のコードは手動の `close()` 呼び出しを維持します。`main` は `throws SQLException` を宣言し、`close()` 自体も同じ例外を投げる場合があります。正常に終了したときの英語版出力は次のとおりです。

```text
Inserting students...
Listing students...
1 - Maria
2 - Pedro
3 - João
Updating a student...
Listing students...
1 - Maria da Silva
2 - Pedro
3 - João
Deleting all students...    
```

追加した学生、Mariaの名前を変更した後の一覧、全削除のメッセージが表示されます。本ではtry-with-resourcesを練習問題として扱います。

---

*この記事は Eduardo Kessler Piveta 著 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP) の内容を基にしています。*
