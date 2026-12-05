---
layout: post
title: "在 PostgreSQL 中创建学生表"
date: 2026-12-04
lang: zh
translation_id: criando-tabela-postgresql-java
permalink: /zh/creating-the-student-table-in-postgresql/
share_text: >-
  使用本地 SQL 创建英文示例中的 academic 数据库和 student 表。
---

英文示例使用 PostgreSQL 数据库 `academic`。`student` 表有两个必填列：唯一标识学生的整数 `enrollment_number`，以及最多100个字符的 `name`。学号是主键。

先连接本地 PostgreSQL 服务器上的管理数据库，执行：

```sql
CREATE DATABASE academic;
```

然后连接 `academic`，创建表：

```sql
CREATE TABLE student (
    enrollment_number INTEGER PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

`PRIMARY KEY` 禁止学号为空或重复，`NOT NULL` 要求提供姓名。SQL 标识符与英文 Java 代码一致。运行程序还需要 `localhost:5432` 上的 PostgreSQL 和 PostgreSQL JDBC 驱动。教学示例将用户名和密码都固定为 `postgres`。

---

*本文改编自 Eduardo Kessler Piveta 所著的 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)。*
