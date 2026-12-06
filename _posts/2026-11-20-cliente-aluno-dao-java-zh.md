---
layout: post
title: "在DBExample中使用StudentDAO"
date: 2026-11-20
lang: zh
translation_id: cliente-aluno-dao-java
permalink: /zh/using-studentdao-from-dbexample/
share_text: >-
  DBExample清除旧记录，插入三名学生、列出结果并修改一个姓名。
---

`DBExample`是`StudentDAO`的客户端。它调用`findAll`、`delete`、`insert`和`update`，并不直接执行SQL或打开JDBC连接。`Student`对象包含学号和姓名。

书中客户端类的名称与消息已翻译为英文：

```java
import static java.lang.IO.println;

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

程序先删除已有学生，使示例可以重复运行。随后插入Maria、Pedro和João，列出数据，将学号1的姓名改为“Maria da Silva”，再列出一次。辅助方法`displayList`输出消息，并通过`IO::println`遍历`Iterable<?>`。

书中给出的输出翻译为英文后如下：

```text
Deleting all students...
Inserting students...
Listing students...
1 - Maria
2 - Pedro
3 - João
Updating a student
Listing students...
1 - Maria da Silva
2 - Pedro
3 - João
```

关键在于客户端依赖DAO的公开方法，而不依赖持久化的内部实现。

<!-- DAO_RELATIONS_START -->
## 相关文章

- [创建具有CRUD操作的StudentDAO](/zh/building-studentdao-with-crud-operations/)
- [DAO改用继承后客户端保持不变](/zh/the-client-stays-the-same-after-dao-inheritance/)

英文版: [英文文章](/en/using-studentdao-from-dbexample/).
<!-- DAO_RELATIONS_END -->

---

*本文改编自 Eduardo Kessler Piveta 所著的 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)。*
