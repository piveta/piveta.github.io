---
layout: post
title: "JDBC로 학생 삭제하기"
date: 2026-12-05
lang: ko
translation_id: excluindo-alunos-jdbc-java
permalink: /ko/deleting-students-with-jdbc-in-java/
share_text: >-
  Statement.executeUpdate로 student의 모든 행을 삭제합니다.
---

삽입, 조회, 수정 후 `DBExample`은 `student`의 **모든 행**을 삭제합니다. `s`는 연결에서 만든 `Statement`입니다. `executeUpdate`는 명령을 실행하고 영향을 받은 행 수를 반환합니다.

```java
IO.println("Deleting all students..."); 
s.executeUpdate("delete from student");
```

실행되는 SQL은 다음과 같습니다.

```sql
delete from student
```

`WHERE`가 없으므로 학생 한 명이 아니라 모든 행을 삭제합니다. 테이블 정의는 남습니다. 학번으로 특정 학생만 삭제하는 것은 책의 연습문제이며 위 코드에는 포함되지 않습니다.

---

*이 글은 Eduardo Kessler Piveta의 저서 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)의 내용을 바탕으로 작성했습니다.*
