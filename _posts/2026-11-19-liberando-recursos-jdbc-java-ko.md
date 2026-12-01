---
layout: post
title: "Java에서 JDBC 자원 닫기"
date: 2026-12-01
lang: ko
translation_id: liberando-recursos-jdbc-java
permalink: /ko/closing-jdbc-resources-in-java/
share_text: >-
  ResultSet, Statement, PreparedStatement, Connection을 close로 직접 닫습니다.
---

JDBC 작업은 연결, 문장, 결과 집합을 열어 둡니다. `DBExample`의 끝에서는 `rs`, `s`, `p`, `c`를 이 순서대로 명시적으로 닫습니다.

```java
 rs.close(); 
 s.close();
 p.close();
 c.close();   
```

이 인터페이스들은 직접 또는 상속을 통해 `AutoCloseable`을 구현합니다. 예제는 수동 `close()` 호출을 유지합니다. `main`은 `throws SQLException`을 선언하며 `close()`도 이 예외를 던질 수 있습니다. 모든 작업이 정상 완료되면 영어 출력은 다음과 같습니다.

```text
Inserting students...
Listing students...
1 - Maria
2 - Pedro
3 - João
Updating a student...
Listing students...
1 - Maria da Silva
2 - Pedro
3 - João
Deleting all students...    
```

삽입한 학생, Maria의 이름을 바꾼 뒤의 목록, 전체 삭제 메시지를 볼 수 있습니다. 책은 try-with-resources를 연습문제로 제시합니다.

---

*이 글은 Eduardo Kessler Piveta의 저서 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)의 내용을 바탕으로 작성했습니다.*
