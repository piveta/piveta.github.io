---
layout: post
title: "使用record保存JDBC连接数据"
date: 2026-11-20
lang: zh
translation_id: dados-conexao-record-java
permalink: /zh/a-record-for-jdbc-connection-data/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  ConnectionData保存示例中固定的PostgreSQL URL、用户名和密码。
---

建立JDBC连接需要数据库地址、用户名和密码。书中把三个值放入`record`，英文代码称为`ConnectionData`。record自动提供组件访问方法以及`equals`、`hashCode`、`toString`。

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="书中的StudentDAO、Student和ConnectionData类图；标签与英文代码一致。" style="width: 100%; height: auto; display: block;">
  <figcaption>书中的StudentDAO、Student和ConnectionData类图；标签与英文代码一致。</figcaption>
</figure>

以下代码的标识符和数据库名称与英文版一致：

```java
public record ConnectionData(String server, 
    String user, String password) {
    public ConnectionData() {
        this("jdbc:postgresql://localhost:5432/academic",
             "postgres", "postgres");
    }
}    
```

无参构造器使用`localhost:5432`上的`academic`数据库，用户名和密码均为`postgres`。DAO读取`server()`、`user()`和`password()`后调用`DriverManager.getConnection`。这些是教学示例中的固定值；直接运行时，本地PostgreSQL配置必须与之相符。

<!-- DAO_RELATIONS_START -->
## 相关文章

- [创建具有CRUD操作的StudentDAO](/zh/building-studentdao-with-crud-operations/)
- [通用数据访问父类AbstractDAO](/zh/abstractdao-a-generic-data-access-superclass/)

英文版: [英文文章](/en/a-record-for-jdbc-connection-data/).
<!-- DAO_RELATIONS_END -->

---

*本文改编自 Eduardo Kessler Piveta 所著的 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)。*
