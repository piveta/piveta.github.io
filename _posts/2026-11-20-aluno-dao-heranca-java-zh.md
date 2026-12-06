---
layout: post
title: "继承AbstractDAO<Student>的StudentDAO"
date: 2026-11-20
lang: zh
translation_id: aluno-dao-heranca-java
permalink: /zh/studentdao-extending-abstractdao-student/
image: /images/dao/diagrama-abstractdao-en.png
share_text: >-
  子类提供学生专用SQL，并将ResultSet行转换为Student对象。
---

`AbstractDAO<T>`包含公共JDBC操作。针对`student`表，本章定义`StudentDAO extends AbstractDAO<Student>`，此时`T`代表具有学号和姓名的`Student`。

<figure style="max-width: 540px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-abstractdao-en.png" alt="书中的AbstractDAO、StudentDAO、Student和ConnectionData类层次图；标签与英文代码一致。" style="width: 100%; height: auto; display: block;">
  <figcaption>书中的AbstractDAO、StudentDAO、Student和ConnectionData类层次图；标签与英文代码一致。</figcaption>
</figure>

所需import如下：

```java
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.Collection;
import java.util.List;
```

下面是SQL和标识符均采用英文的完整子类：

```java
public class StudentDAO extends AbstractDAO<Student> {
    public void insert(Student student) {
        execute("insert into student (enrollment_number, name) " +
                 "values (?, ?)", 
                 List.of(student.getEnrollmentNumber(), student.getName()));
    }

    public void update(Student student) {
        execute("update student set name = ? " +
                 "where enrollment_number = ?", 
                  List.of(student.getName(), student.getEnrollmentNumber()));
    }

    public void delete(Student student) {
        execute("delete from student where enrollment_number = ?", 
                 List.of(student.getEnrollmentNumber()));
    }

    public Collection<Student> findAll() {
        return query("select * from student " + 
                         "order by enrollment_number");
    }

    protected Student map(ResultSet rs) {
        return new Student(rs.getInt("enrollment_number"), 
                         rs.getString("name"));
    }
}

```

`insert`、`update`、`delete`把SQL和参数传给继承的`execute`。`List.of`中值的顺序对应SQL中的`?`。`findAll`把按`enrollment_number`排序的查询交给`query`。`map(ResultSet rs)`读取`enrollment_number`和`name`，创建`Student`。

示例使用`academic`、`student(enrollment_number, name)`以及`ConnectionData`中固定的`postgres`/`postgres`凭据。客户端仍调用相同的公开方法。

<!-- DAO_RELATIONS_START -->
## 相关文章

- [通用数据访问父类AbstractDAO](/zh/abstractdao-a-generic-data-access-superclass/)
- [DAO示例中的Student类](/zh/the-student-class-in-the-dao-example/)
- [DAO改用继承后客户端保持不变](/zh/the-client-stays-the-same-after-dao-inheritance/)

英文版: [英文文章](/en/studentdao-extending-abstractdao-student/).
<!-- DAO_RELATIONS_END -->

---

*本文改编自 Eduardo Kessler Piveta 所著的 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)。*
