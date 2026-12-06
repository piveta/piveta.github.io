---
layout: post
title: "DAO改用继承后客户端保持不变"
date: 2026-11-20
lang: zh
translation_id: cliente-dao-generico-java
permalink: /zh/the-client-stays-the-same-after-dao-inheritance/
share_text: >-
  StudentDAO继承AbstractDAO<Student>后，DBExample仍使用相同的方法。
---

书中给出两个版本的`StudentDAO`：第一版把JDBC逻辑放在一个类中，第二版从`AbstractDAO<Student>`继承公共部分。`findAll`、`delete`、`insert`、`update`保持可用，因此`DBExample`无需修改。

下面是书中为继承版再次给出的客户端代码，名称与消息已改为英文：

```java
public class DBExample {
    public static void main(String[] args) {
        var dao = new StudentDAO();
        println("Deleting all students...");
        for (var student : dao.findAll())
            dao.delete(student);
        println("Inserting students...");
        dao.insert(new Student(1, "Maria"));
        dao.insert(new Student(2, "Pedro"));
        dao.insert(new Student(3, "João"));
        displayList("Listing students...", dao.findAll());
        println("Updating a student...");
        dao.update(new Student(1, "Maria da Silva"));
        displayList("Listing students...", dao.findAll());
    }
    // Helper method - displayList
    private static void displayList(String message, Iterable<?> items) {
        println(message);
        items.forEach(IO::println);
    }
}
```

删除旧记录、插入Maria、Pedro、João、列出结果、修改学号1的姓名再重新列出的过程与之前相同。`dao`的类型由`new StudentDAO()`推断。

这段再次给出的代码省略了第一版中的静态import：`import static java.lang.IO.println;`。辅助方法`displayList`仍使用`IO::println`。

<!-- DAO_RELATIONS_START -->
## 相关文章

- [在DBExample中使用StudentDAO](/zh/using-studentdao-from-dbexample/)
- [继承AbstractDAO<Student>的StudentDAO](/zh/studentdao-extending-abstractdao-student/)
- [DAO、继承与数据访问练习](/zh/exercises-on-dao-inheritance-and-data-access/)

英文版: [英文文章](/en/the-client-stays-the-same-after-dao-inheritance/).
<!-- DAO_RELATIONS_END -->

---

*本文改编自 Eduardo Kessler Piveta 所著的 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)。*
