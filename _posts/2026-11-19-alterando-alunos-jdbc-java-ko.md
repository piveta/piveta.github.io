---
layout: post
title: "JDBC로 학생 이름 수정하기"
date: 2026-11-19
lang: ko
translation_id: alterando-alunos-jdbc-java
permalink: /ko/updating-a-students-name-with-jdbc/
share_text: >-
  매개변수화한 UPDATE로 학번 1의 이름을 바꿉니다.
---

이 예제는 `academic`의 `student` 한 행을 수정합니다. `WHERE enrollment_number = ?`는 기본 키로 학생을 선택합니다. `c`는 JDBC 연결이고, `p`는 `DBExample`에서 앞서 사용한 `PreparedStatement` 변수입니다.

```java
IO.println("Updating a student..."); 
p = c.prepareStatement(
    "update student set name = ? where enrollment_number = ?");
p.setInt(2, 1);
p.setString(1, "Maria da Silva");
p.execute(); 
```

매개변수 위치는 `?` 순서를 따릅니다. 위치 1은 새 이름, 위치 2는 학번입니다. 따라서 `setInt(2, 1)`로 행을 찾고 `setString(1, "Maria da Silva")`로 이름을 지정합니다. 대응하는 SQL은 다음과 같습니다.

```sql
update student set name = 'Maria da Silva' where enrollment_number = 1
```

학번 1이 존재하면 `1 - Maria`가 `1 - Maria da Silva`로 바뀝니다. 존재하지 않으면 수정되는 행이 없습니다. 전체 프로그램은 수정 후 학생 목록을 다시 표시합니다.

---

*이 글은 Eduardo Kessler Piveta의 저서 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)의 내용을 바탕으로 작성했습니다.*
