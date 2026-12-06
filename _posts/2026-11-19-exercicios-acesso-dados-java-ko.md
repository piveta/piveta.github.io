---
layout: post
title: "Java 데이터 접근 연습문제"
date: 2026-11-19
lang: ko
translation_id: exercicios-acesso-dados-java
permalink: /ko/java-data-access-exercises/
share_text: >-
  PostgreSQL, 검색, 삭제, 예외, 자원 관리 등을 다루는 열 가지 문제입니다.
---

다음 과제는 JDBC로 `academic`의 `student(enrollment_number, name)`에 접근하는 `DBExample`을 바탕으로 합니다. 프로그램은 학생을 삽입, 조회, 수정, 삭제합니다.

1. PostgreSQL 또는 다른 관계형 데이터베이스를 설치하고 데이터베이스 생성부터 예제를 구현합니다.
2. 학번으로 학생을 검색합니다.
3. 모든 학생 대신 특정 학생만 삭제할 수 있게 합니다.
4. 이름으로 검색하는 기능을 추가합니다.
5. *sequence* 등을 사용해 학번을 자동 생성합니다. 사용하는 DBMS 문서를 확인합니다.
6. 예외를 전파하기만 하지 말고 `main`에서 처리합니다.
7. try-with-resources를 살펴보고 `Connection`, `Statement`, `PreparedStatement`, `ResultSet`을 수동으로 닫지 않도록 합니다.
8. 전체 학생 목록을 `DBExample`의 별도 함수로 분리합니다.
9. 나머지 작업도 `DBExample`의 메서드로 분리합니다.
10. 삽입, 수정, 삭제, 목록 등 작업을 고르는 메뉴를 만듭니다.

이 과제는 출발점 프로그램을 확장하는 것이며, 제시한 예제 코드에는 아직 적용되지 않았습니다.

---

*이 글은 Eduardo Kessler Piveta의 저서 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)의 내용을 바탕으로 작성했습니다.*
