---
layout: post
title: "CRUD 작업을 수행하는 StudentDAO 만들기"
date: 2026-11-20
lang: ko
translation_id: aluno-dao-crud-java
permalink: /ko/building-studentdao-with-crud-operations/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  StudentDAO는 JDBC와 try-with-resources로 학생을 삽입, 수정, 삭제, 조회합니다.
---

`StudentDAO`는 `Student` 객체와 `academic` 데이터베이스의 `student(enrollment_number, name)` 테이블을 처리합니다. 고정된 연결 정보는 `ConnectionData`에 있습니다.

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="책의 StudentDAO, Student, ConnectionData 클래스 다이어그램입니다. 레이블은 영어 코드와 일치합니다." style="width: 100%; height: auto; display: block;">
  <figcaption>책의 StudentDAO, Student, ConnectionData 클래스 다이어그램입니다. 레이블은 영어 코드와 일치합니다.</figcaption>
</figure>

책에 나오는 import입니다.

```java
import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;
import java.util.ArrayList;
import java.util.List;
```

SQL, 식별자, 주석을 영어로 맞춘 전체 클래스입니다.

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

`sqlInsert`, `sqlSelect`, `sqlUpdate`, `sqlDelete`는 네 SQL 문을 저장합니다. `open()`은 `Connection`을 반환합니다. `insert`, `update`, `delete`는 매개변수화된 `PreparedStatement`를 사용하고, `findAll`은 `ResultSet`을 순회하여 `Student` 목록을 만듭니다.

각 작업은 try-with-resources 블록에 자원을 선언하여 블록을 나갈 때 닫습니다. 예제의 `catch`는 `SQLException` 스택 추적을 출력할 뿐이므로, 실제 서비스에는 별도의 오류 처리가 필요합니다.

<!-- DAO_RELATIONS_START -->
## 관련 글

- [DAO 예제의 Student 클래스](/ko/the-student-class-in-the-dao-example/)
- [JDBC 연결 데이터를 담는 record](/ko/a-record-for-jdbc-connection-data/)
- [DBExample에서 StudentDAO 사용하기](/ko/using-studentdao-from-dbexample/)
- [공통 데이터 접근 상위 클래스 AbstractDAO](/ko/abstractdao-a-generic-data-access-superclass/)

영어판: [영어 기사](/en/building-studentdao-with-crud-operations/).
<!-- DAO_RELATIONS_END -->

---

*이 글은 Eduardo Kessler Piveta의 저서 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)의 내용을 바탕으로 작성했습니다.*
