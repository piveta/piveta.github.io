---
layout: post
title: "AbstractDAO<Student>를 상속하는 StudentDAO"
date: 2026-11-20
lang: ko
translation_id: aluno-dao-heranca-java
permalink: /ko/studentdao-extending-abstractdao-student/
image: /images/dao/diagrama-abstractdao-en.png
share_text: >-
  하위 클래스는 학생용 SQL과 ResultSet 행의 Student 변환을 제공합니다.
---

`AbstractDAO<T>`에는 공통 JDBC 작업이 들어 있습니다. 학생 테이블에는 `StudentDAO extends AbstractDAO<Student>`를 정의합니다. 따라서 `T`는 학번과 이름을 가진 `Student`를 뜻합니다.

<figure style="max-width: 540px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-abstractdao-en.png" alt="책의 AbstractDAO, StudentDAO, Student, ConnectionData 클래스 계층 다이어그램입니다. 레이블은 영어 코드와 일치합니다." style="width: 100%; height: auto; display: block;">
  <figcaption>책의 AbstractDAO, StudentDAO, Student, ConnectionData 클래스 계층 다이어그램입니다. 레이블은 영어 코드와 일치합니다.</figcaption>
</figure>

사용하는 import입니다.

```java
import java.sql.ResultSet;
import java.sql.SQLException;
import java.util.Collection;
import java.util.List;
```

SQL과 식별자를 영어로 바꾼 전체 하위 클래스입니다.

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

`insert`, `update`, `delete`는 SQL과 값을 상속받은 `execute`에 전달합니다. `List.of`의 값 순서는 SQL의 `?` 순서와 같습니다. `findAll`은 `enrollment_number`순 조회를 `query`에 전달합니다. `map(ResultSet rs)`는 `enrollment_number`와 `name`을 읽어 `Student`를 생성합니다.

예제는 `academic`, `student(enrollment_number, name)`, 그리고 `ConnectionData`의 고정된 `postgres`/`postgres` 자격 증명을 사용합니다. 클라이언트의 공개 메서드 호출은 유지됩니다.

<!-- DAO_RELATIONS_START -->
## 관련 글

- [공통 데이터 접근 상위 클래스 AbstractDAO](/ko/abstractdao-a-generic-data-access-superclass/)
- [DAO 예제의 Student 클래스](/ko/the-student-class-in-the-dao-example/)
- [DAO를 상속 구조로 바꿔도 클라이언트는 그대로](/ko/the-client-stays-the-same-after-dao-inheritance/)

영어판: [영어 기사](/en/studentdao-extending-abstractdao-student/).
<!-- DAO_RELATIONS_END -->

---

*이 글은 Eduardo Kessler Piveta의 저서 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)의 내용을 바탕으로 작성했습니다.*
