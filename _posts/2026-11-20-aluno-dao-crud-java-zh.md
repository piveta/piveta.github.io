---
layout: post
title: "创建具有CRUD操作的StudentDAO"
date: 2026-11-20
lang: zh
translation_id: aluno-dao-crud-java
permalink: /zh/building-studentdao-with-crud-operations/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  StudentDAO使用JDBC和try-with-resources插入、更新、删除及列出学生。
---

`StudentDAO`负责`Student`对象和`academic`数据库中的`student(enrollment_number, name)`表。固定的连接值保存在`ConnectionData`中。

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="书中的StudentDAO、Student和ConnectionData类图；标签与英文代码一致。" style="width: 100%; height: auto; display: block;">
  <figcaption>书中的StudentDAO、Student和ConnectionData类图；标签与英文代码一致。</figcaption>
</figure>

书中使用的import如下：

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;
```

下面是完整的类，SQL、标识符和注释已改为英文：

```java
public class StudentDAO {
    // SQL statements - CRUD operations
    private String sqlInsert = 
        "insert into student (enrollment_number, name) values (?, ?)";
    private String sqlSelect = 
        "select * from student order by enrollment_number";
    private String sqlUpdate = 
        "update student set name = ? where enrollment_number = ?";
    private String sqlDelete = 
        "delete from student where enrollment_number = ?"; 
    // Opens the database connection
    private Connection open() throws SQLException {  
        var data = new ConnectionData();
        return DriverManager.getConnection(data.server(), 
            data.user(), data.password()
        );
    } 
    // Student insertion
    public void insert(Student student) { 
        try (var conn = open(); 
            var p = conn.prepareStatement(sqlInsert);) {
            p.setInt(1, student.getEnrollmentNumber()); 
            p.setString(2, student.getName()); 
            p.execute(); 
        } catch (SQLException e) { 
            e.printStackTrace();
        }
    }
    // Student update
    public void update(Student student) {  
        try (var conn = open(); 
             var p = conn.prepareStatement(sqlUpdate);) {
            p.setString(1, student.getName());
            p.setInt(2, student.getEnrollmentNumber());
            p.execute();
       } catch (SQLException e) {
            e.printStackTrace();
       }
    }
    // Student deletion
    public void delete(Student student) {  
        try (var conn = open(); 
             var p = conn.prepareStatement(sqlDelete);) {
            p.setInt(1, student.getEnrollmentNumber());
            p.execute();
       } catch (SQLException e) {
            e.printStackTrace();
       }   
    }
    // Find/list students
    public List<Student> findAll() {  
        var students = new ArrayList<Student>();
        try (var conn = open(); 
             var s = conn.createStatement(); 
             var rs = s.executeQuery(sqlSelect);) {
            while (rs.next())
                students.add(
                    new Student(rs.getInt("enrollment_number"),
                              rs.getString("name")));
        } catch (SQLException e) {
            e.printStackTrace();
        }
        return students;
    }
} 
```

`sqlInsert`、`sqlSelect`、`sqlUpdate`和`sqlDelete`保存四条SQL语句。`open()`返回`Connection`。`insert`、`update`、`delete`使用参数化的`PreparedStatement`；`findAll`遍历`ResultSet`并构造`Student`列表。

每项操作都在try-with-resources中声明资源，离开代码块时自动关闭。示例中的`catch`仅输出`SQLException`的堆栈信息；实际应用还需要更完整的错误处理。

<!-- DAO_RELATIONS_START -->
## 相关文章

- [DAO示例中的Student类](/zh/the-student-class-in-the-dao-example/)
- [使用record保存JDBC连接数据](/zh/a-record-for-jdbc-connection-data/)
- [在DBExample中使用StudentDAO](/zh/using-studentdao-from-dbexample/)
- [通用数据访问父类AbstractDAO](/zh/abstractdao-a-generic-data-access-superclass/)

英文版: [英文文章](/en/building-studentdao-with-crud-operations/).
<!-- DAO_RELATIONS_END -->

---

*本文改编自 Eduardo Kessler Piveta 所著的 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)。*
