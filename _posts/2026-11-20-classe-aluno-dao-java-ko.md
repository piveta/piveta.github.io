---
layout: post
title: "DAO 예제의 Student 클래스"
date: 2026-11-20
lang: ko
translation_id: classe-aluno-dao-java
permalink: /ko/the-student-class-in-the-dao-example/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  Student는 학번과 이름을 저장하고 StudentDAO는 영속성을 담당합니다.
---

`student(enrollment_number, name)`의 각 행은 `Student` 객체 하나에 대응합니다. `enrollment_number`는 기본 키입니다. Java 클래스는 이 데이터를 표현하지만 JDBC 작업은 포함하지 않습니다.

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="책의 StudentDAO, Student, ConnectionData 클래스 다이어그램입니다. 레이블은 영어 코드와 일치합니다." style="width: 100%; height: auto; display: block;">
  <figcaption>책의 StudentDAO, Student, ConnectionData 클래스 다이어그램입니다. 레이블은 영어 코드와 일치합니다.</figcaption>
</figure>

책의 클래스에서 사용자 정의 식별자와 주석을 영어로 바꾼 코드입니다.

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

생성자는 학번과 이름을 받아 setter로 저장합니다. `getEnrollmentNumber`, `setEnrollmentNumber`, `getName`, `setName`으로 값을 읽거나 변경합니다. `toString()`은 “번호 - 이름”을 반환합니다. `StudentDAO`는 getter를 SQL 매개변수에 사용하고 `ResultSet`의 행에서 `Student` 객체를 만듭니다. 책은 `record`도 가능하다고 설명하지만 이 예제는 클래스를 유지합니다.

<!-- DAO_RELATIONS_START -->
## 관련 글

- [Java 데이터 접근을 위한 DAO 패턴](/ko/the-dao-pattern-for-data-access-in-java/)
- [CRUD 작업을 수행하는 StudentDAO 만들기](/ko/building-studentdao-with-crud-operations/)

영어판: [영어 기사](/en/the-student-class-in-the-dao-example/).
<!-- DAO_RELATIONS_END -->

---

*이 글은 Eduardo Kessler Piveta의 저서 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)의 내용을 바탕으로 작성했습니다.*
