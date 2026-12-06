---
layout: post
title: "Java 数据访问练习"
date: 2026-11-19
lang: zh
translation_id: exercicios-acesso-dados-java
permalink: /zh/java-data-access-exercises/
share_text: >-
  十道涵盖 PostgreSQL、搜索、删除、异常和资源管理的练习。
---

练习以 `DBExample` 为起点。该程序通过 JDBC 操作 `academic` 中的 `student(enrollment_number, name)`，完成学生的插入、查询、修改和删除。

1. 安装 PostgreSQL 或另一种关系数据库，并实现包括数据库创建在内的示例。
2. 按学号搜索学生。
3. 支持只删除指定学生，而不是删除所有学生。
4. 增加按姓名搜索。
5. 例如使用 *sequence* 自动生成学号；查阅所选 DBMS 的文档。
6. 在 `main` 中处理异常，而不只是继续抛出。
7. 学习 try-with-resources，避免手动关闭 `Connection`、`Statement`、`PreparedStatement` 和 `ResultSet`。
8. 将列出所有学生的功能拆成 `DBExample` 的单独函数。
9. 也将其他操作拆成 `DBExample` 的方法。
10. 创建菜单，让用户选择插入、修改、删除、列出等操作。

这些练习扩展原始程序；它们尚未应用到所展示的示例代码中。

---

*本文改编自 Eduardo Kessler Piveta 所著的 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)。*
