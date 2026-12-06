---
layout: post
title: "JDBC 연결 데이터를 담는 record"
date: 2026-11-20
lang: ko
translation_id: dados-conexao-record-java
permalink: /ko/a-record-for-jdbc-connection-data/
image: /images/dao/diagrama-aluno-dao-en.png
share_text: >-
  ConnectionData는 예제의 고정된 PostgreSQL URL, 사용자, 비밀번호를 보관합니다.
---

JDBC 연결에는 데이터베이스 주소와 사용자 이름, 비밀번호가 필요합니다. 책은 세 값을 `record`에 모읍니다. 영어 코드에서는 `ConnectionData`라고 합니다. record는 구성 요소 접근자와 `equals`, `hashCode`, `toString`을 자동으로 제공합니다.

<figure style="max-width: 900px; margin: 1.5rem auto;">
  <img src="/images/dao/diagrama-aluno-dao-en.png" alt="책의 StudentDAO, Student, ConnectionData 클래스 다이어그램입니다. 레이블은 영어 코드와 일치합니다." style="width: 100%; height: auto; display: block;">
  <figcaption>책의 StudentDAO, Student, ConnectionData 클래스 다이어그램입니다. 레이블은 영어 코드와 일치합니다.</figcaption>
</figure>

식별자와 데이터베이스 이름을 영어로 바꾼 코드입니다.

```java
public record ConnectionData(String server, 
    String user, String password) {
    public ConnectionData() {
        this("jdbc:postgresql://localhost:5432/academic",
             "postgres", "postgres");
    }
}    
```

인수가 없는 생성자는 `localhost:5432`의 `academic` 데이터베이스와 사용자·비밀번호 `postgres`를 설정합니다. DAO는 `server()`, `user()`, `password()`를 읽어 `DriverManager.getConnection`에 전달합니다. 이는 교육용 예제의 고정값이므로, 그대로 실행하려면 로컬 PostgreSQL 설정과 일치해야 합니다.

<!-- DAO_RELATIONS_START -->
## 관련 글

- [CRUD 작업을 수행하는 StudentDAO 만들기](/ko/building-studentdao-with-crud-operations/)
- [공통 데이터 접근 상위 클래스 AbstractDAO](/ko/abstractdao-a-generic-data-access-superclass/)

영어판: [영어 기사](/en/a-record-for-jdbc-connection-data/).
<!-- DAO_RELATIONS_END -->

---

*이 글은 Eduardo Kessler Piveta의 저서 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)의 내용을 바탕으로 작성했습니다.*
