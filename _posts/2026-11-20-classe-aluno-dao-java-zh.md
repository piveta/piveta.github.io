---
layout: post
title: "DAO示例中的Student类"
date: 2026-11-20
lang: zh
translation_id: classe-aluno-dao-java
permalink: /zh/the-student-class-in-the-dao-example/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  Student保存学号和姓名，StudentDAO负责持久化。
---

`student(enrollment_number, name)`中的每一行对应一个`Student`对象。`enrollment_number`是主键。Java类表示这些数据，本身不执行JDBC操作。

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="书中的StudentDAO、Student和ConnectionData类图；标签与英文代码一致。" style="width: 100%; height: auto; display: block;">
  <figcaption>书中的StudentDAO、Student和ConnectionData类图；标签与英文代码一致。</figcaption>
</figure>

下面是书中的类，其自定义标识符和注释已改为英文：

```java
public class Student {
    // Attributes
    private Integer enrollmentNumber;
    private String name;
    // Constructor
    public Student(Integer enrollmentNumber, String name) {
        setEnrollmentNumber(enrollmentNumber);
        setName(name);
    }
    // Accessor and mutator methods
    public Integer getEnrollmentNumber() {
        return enrollmentNumber;
    }
    public void setEnrollmentNumber(Integer enrollmentNumber) {
        this.enrollmentNumber = enrollmentNumber;
    }
    public String getName() {
        return name;
    }
    public void setName(String name) {
        this.name = name;
    }
    // Override of toString
    @Override
    public final String toString() {
        return getEnrollmentNumber() + " - " + getName();
    }
} 
```

构造器接收学号和姓名，并通过setter赋值。`getEnrollmentNumber`、`setEnrollmentNumber`、`getName`和`setName`用于读取或修改字段。`toString()`返回“编号 - 姓名”。`StudentDAO`使用getter填充SQL参数，并从`ResultSet`行构造`Student`对象。书中指出也可以使用`record`，这里仍采用类。

<!-- DAO_RELATIONS_START -->
## 相关文章

- [Java数据访问中的DAO模式](/zh/the-dao-pattern-for-data-access-in-java/)
- [创建具有CRUD操作的StudentDAO](/zh/building-studentdao-with-crud-operations/)

英文版: [英文文章](/en/the-student-class-in-the-dao-example/).
<!-- DAO_RELATIONS_END -->

---

*本文改编自 Eduardo Kessler Piveta 所著的 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)。*
