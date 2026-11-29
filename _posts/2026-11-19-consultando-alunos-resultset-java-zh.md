---
layout: post
title: "使用 ResultSet 查询学生"
date: 2026-11-19
lang: zh
translation_id: consultando-alunos-resultset-java
permalink: /zh/listing-students-with-resultset-in-java/
share_text: >-
  Statement 和 ResultSet 按学号顺序遍历查询结果。
---

`Statement` 表示 SQL 语句，`ResultSet` 保存 `executeQuery` 返回的行。这段代码属于 `DBExample`：`c` 是到 `academic` 的连接，`student` 的列为 `enrollment_number` 和 `name`。

```java
IO.println("Listing students..."); 
var s = c.createStatement();      
var rs = s.executeQuery(
    "select * from student order by enrollment_number");
while (rs.next()) 
    IO.println(rs.getInt("enrollment_number") + " - " + 
        rs.getString("name")); 

```

`ResultSet` 游标最初位于第一行之前。每次调用 `next()` 都前进一步，只要还有行就返回 `true`。`getInt("enrollment_number")` 读取学号，`getString("name")` 读取当前行的姓名。`ORDER BY enrollment_number` 确定顺序。完整程序会关闭结果集、语句和连接。

---

*本文改编自 Eduardo Kessler Piveta 所著的 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)。*
