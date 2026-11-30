---
layout: post
title: "使用 JDBC 修改学生姓名"
date: 2026-11-19
lang: zh
translation_id: alterando-alunos-jdbc-java
permalink: /zh/updating-a-students-name-with-jdbc/
share_text: >-
  参数化 UPDATE 修改学号为1的学生姓名。
---

示例修改 `academic` 数据库中 `student` 表的一行。`WHERE enrollment_number = ?` 按主键选择学生。`c` 是 JDBC 连接，`p` 是 `DBExample` 中此前使用的 `PreparedStatement` 变量。

```java
IO.println("Updating a student..."); 
p = c.prepareStatement(
    "update student set name = ? where enrollment_number = ?");
p.setInt(2, 1);
p.setString(1, "Maria da Silva");
p.execute(); 
```

参数位置按照 `?` 的顺序编号：位置1是新姓名，位置2是学号。因此 `setInt(2, 1)` 选定记录，`setString(1, "Maria da Silva")` 设置新姓名。相应 SQL 为：

```sql
update student set name = 'Maria da Silva' where enrollment_number = 1
```

如果学号1存在，`1 - Maria` 会变成 `1 - Maria da Silva`；否则没有行被修改。完整程序在更新后再次列出学生。

---

*本文改编自 Eduardo Kessler Piveta 所著的 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)。*
