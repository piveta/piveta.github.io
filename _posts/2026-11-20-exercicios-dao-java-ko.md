---
layout: post
title: "DAO·상속·데이터 접근 연습 문제"
date: 2026-11-20
lang: ko
translation_id: exercicios-dao-java
permalink: /ko/exercises-on-dao-inheritance-and-data-access/
share_text: >-
  생성 키, 예외, 조회, DAO 인터페이스, 새 엔터티를 다루는 열 가지 문제입니다.
---

연습은 `Student`, `StudentDAO`, `ConnectionData`, `DBExample`을 사용합니다. 테이블은 `academic`의 `student(enrollment_number, name)`입니다. 일반화한 버전은 `StudentDAO`가 `AbstractDAO<Student>`를 상속합니다.

1. 예를 들어 *sequence*로 학번을 데이터베이스가 자동 생성하게 하고, `insert`가 생성 키를 담은 객체를 반환하게 하세요.
2. 이미 존재하는 학번을 삽입할 때 기본 키 위반을 어떻게 처리할지 조사하세요.
3. `DBExample`에 학생 테이블의 기본 작업을 선택하는 메뉴를 추가하세요.
4. 학번으로 학생을 찾고 이름에 특정 부분 문자열이 포함된 학생을 찾는 메서드를 작성하세요.
5. 예외의 스택 추적만 출력하지 말고 `DBExample` 같은 클라이언트가 예외를 잡아 처리할 수 있게 하세요.
6. Spring의 `JDBCTemplate`이 JDBC 접근을 어떻게 단순화하는지 조사하세요.
7. Spring `JdbcClient`로 같은 테이블의 예제를 만들고 이 장의 구현과 비교하세요.
8. `AbstractDAO`를 `default` 메서드를 가진 DAO 인터페이스로 대체하고 `StudentDAO`가 구현하게 하세요.
9. 교사, 과목, 반을 다루도록 `AbstractDAO`와 데이터베이스를 확장하고 학생을 포함한 엔터티를 record로 표현하세요.
10. 앞 문제의 작업을 실행하는 대화형 메뉴를 만드세요.

이 문제들은 예제 프로그램을 확장하지만 다른 글의 코드 목록은 변경하지 않습니다.

<!-- DAO_RELATIONS_START -->
## 관련 글

- [CRUD 작업을 수행하는 StudentDAO 만들기](/ko/building-studentdao-with-crud-operations/)
- [AbstractDAO<Student>를 상속하는 StudentDAO](/ko/studentdao-extending-abstractdao-student/)
- [DAO와 데이터 접근 참고 자료](/ko/dao-and-data-access-references/)

영어판: [영어 기사](/en/exercises-on-dao-inheritance-and-data-access/).
<!-- DAO_RELATIONS_END -->

---

*이 글은 Eduardo Kessler Piveta의 저서 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)의 내용을 바탕으로 작성했습니다.*
