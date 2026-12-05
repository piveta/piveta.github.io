---
layout: post
title: "PostgreSQL에 학생 테이블 만들기"
date: 2026-12-04
lang: ko
translation_id: criando-tabela-postgresql-java
permalink: /ko/creating-the-student-table-in-postgresql/
share_text: >-
  영어 예제의 academic 데이터베이스와 student 테이블을 로컬 SQL로 생성합니다.
---

영어판 예제는 PostgreSQL의 `academic` 데이터베이스를 사용합니다. `student` 테이블에는 학생을 고유하게 식별하는 정수 `enrollment_number`와 최대 100자의 `name`이 필수 열로 들어갑니다. 학번이 기본 키입니다.

로컬 PostgreSQL 서버의 관리용 데이터베이스에 연결한 다음 실행합니다.

```sql
CREATE DATABASE academic;
```

이제 `academic`에 연결해 테이블을 만듭니다.

```sql
CREATE TABLE student (
    enrollment_number INTEGER PRIMARY KEY,
    name VARCHAR(100) NOT NULL
);
```

`PRIMARY KEY`는 NULL 또는 중복 학번을 허용하지 않고, `NOT NULL`은 이름을 필수로 만듭니다. SQL 식별자는 영어 Java 코드와 동일하게 유지합니다. 프로그램을 실행하려면 `localhost:5432`의 PostgreSQL과 JDBC 드라이버가 필요합니다. 예제의 사용자 이름과 비밀번호는 모두 `postgres`입니다.

---

*이 글은 Eduardo Kessler Piveta의 저서 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)의 내용을 바탕으로 작성했습니다.*
