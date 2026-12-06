---
layout: post
title: "使用 JDBC 删除学生"
date: 2026-12-05
lang: zh
translation_id: excluindo-alunos-jdbc-java
permalink: /zh/deleting-students-with-jdbc-in-java/
share_text: >-
  示例通过 Statement.executeUpdate 删除 student 中的所有行。
---

插入、查询和修改之后，`DBExample` 删除 `student` 中的**所有记录**。变量 `s` 是从连接创建的 `Statement`。`executeUpdate` 执行命令并返回受影响的行数。

```java
IO.println("Deleting all students..."); 
s.executeUpdate("delete from student");
```

实际执行的 SQL 是：

```sql
delete from student
```

由于没有 `WHERE`，删除的是所有行，而不是某一名学生；表结构仍然保留。按学号删除特定学生是书中的练习，并非上述代码的一部分。

---

*本文改编自 Eduardo Kessler Piveta 所著的 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)。*
