---
layout: post
title: "在 Java 中关闭 JDBC 资源"
date: 2026-12-01
lang: zh
translation_id: liberando-recursos-jdbc-java
permalink: /zh/closing-jdbc-resources-in-java/
share_text: >-
  用 close 显式关闭 ResultSet、Statement、PreparedStatement 和 Connection。
---

一次 JDBC 操作可能打开连接、SQL 语句和结果集。`DBExample` 最后按顺序显式关闭 `rs`、`s`、`p` 和 `c`：

```java
 rs.close(); 
 s.close();
 p.close();
 c.close();   
```

这些接口直接或间接实现 `AutoCloseable`。示例仍使用手动 `close()`。`main` 声明 `throws SQLException`，而 `close()` 自身也可能抛出这种异常。如果所有操作正常完成，英文输出如下：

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

输出包括插入的学生、Maria 改名后的列表以及删除消息。本书将 try-with-resources 作为练习提出；此处展示的代码没有采用它。

---

*本文改编自 Eduardo Kessler Piveta 所著的 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)。*
