---
layout: post
title: "DAO、继承与数据访问练习"
date: 2026-11-20
lang: zh
translation_id: exercicios-dao-java
permalink: /zh/exercises-on-dao-inheritance-and-data-access/
share_text: >-
  十项有关生成键、异常、查询、DAO接口和新实体的练习。
---

练习以`Student`、`StudentDAO`、`ConnectionData`和`DBExample`为起点，使用`academic`中的`student(enrollment_number, name)`表。通用版让`StudentDAO`继承`AbstractDAO<Student>`。

1. 让数据库自动生成学号，例如使用*sequence*，并让`insert`返回包含生成键的对象。
2. 研究学号已经存在时如何处理主键冲突。
3. 为`DBExample`添加执行学生表基本操作的菜单。
4. 编写按学号查找学生以及按姓名子字符串查找学生的方法。
5. 让`DBExample`等客户端捕获并处理异常，而不是只输出堆栈信息。
6. 研究Spring的`JDBCTemplate`如何简化JDBC数据访问。
7. 使用Spring的`JdbcClient`为同一张表编写示例，并与本章实现比较。
8. 用带有`default`方法的DAO接口替换`AbstractDAO`，由`StudentDAO`实现该接口。
9. 扩展`AbstractDAO`以管理教师、课程和班级，调整数据库，并使用record表示这些实体和学生。
10. 为上一题实现的操作创建交互式菜单。

这些任务扩展示例程序，不改变其他文章中的代码清单。

<!-- DAO_RELATIONS_START -->
## 相关文章

- [创建具有CRUD操作的StudentDAO](/zh/building-studentdao-with-crud-operations/)
- [继承AbstractDAO<Student>的StudentDAO](/zh/studentdao-extending-abstractdao-student/)
- [DAO与数据访问参考资料](/zh/dao-and-data-access-references/)

英文版: [英文文章](/en/exercises-on-dao-inheritance-and-data-access/).
<!-- DAO_RELATIONS_END -->

---

*本文改编自 Eduardo Kessler Piveta 所著的 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)。*
