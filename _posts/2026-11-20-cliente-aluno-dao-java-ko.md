---
layout: post
title: "DBExample에서 StudentDAO 사용하기"
date: 2026-11-20
lang: ko
translation_id: cliente-aluno-dao-java
permalink: /ko/using-studentdao-from-dbexample/
share_text: >-
  DBExample은 기존 행을 삭제하고 학생 셋을 추가·조회한 뒤 이름 하나를 바꿉니다.
---

`DBExample`은 `StudentDAO`의 클라이언트입니다. SQL을 직접 실행하거나 JDBC 연결을 열지 않고 `findAll`, `delete`, `insert`, `update`를 호출합니다. `Student` 객체에는 학번과 이름이 들어 있습니다.

이름과 메시지를 영어로 바꾼 책의 클라이언트 코드입니다.

```java
import static java.lang.IO.println;

public class DBExample {
    public static void main(String[] args) {          
        var dao = new StudentDAO(); 
        println("Deleting all students...");
        for (var student : dao.findAll())          
            dao.delete(student);          
        println("Inserting students...");
        dao.insert(new Student(1, "Maria"));          
        dao.insert(new Student(2, "Pedro"));
        dao.insert(new Student(3, "João"));          
        displayList("Listing students...", dao.findAll());
        println("Updating a student...");
        dao.update(new Student(1, "Maria da Silva")); 
        displayList("Listing students...", dao.findAll());
    }
    // Helper method - displayList
    private static void displayList(String message, Iterable<?> items) {
        println(message);
        items.forEach(IO::println);
    }
}    
```

먼저 기존 학생을 삭제하여 예제를 반복 실행할 수 있게 합니다. 이어서 Maria, Pedro, João를 추가하고 목록을 표시합니다. 학번 1의 이름을 “Maria da Silva”로 바꾼 뒤 다시 표시합니다. 보조 메서드 `displayList`는 메시지를 출력하고 `IO::println`으로 `Iterable<?>`의 요소를 순회합니다.

책의 출력 내용을 영어로 바꾼 결과입니다.

```text
Deleting all students...
Inserting students...
Listing students...
1 - Maria
2 - Pedro
3 - João
Updating a student
Listing students...
1 - Maria da Silva
2 - Pedro
3 - João
```

핵심은 클라이언트가 영속성 내부 구현이 아니라 DAO의 공개 메서드에 의존한다는 점입니다.

<!-- DAO_RELATIONS_START -->
## 관련 글

- [CRUD 작업을 수행하는 StudentDAO 만들기](/ko/building-studentdao-with-crud-operations/)
- [DAO를 상속 구조로 바꿔도 클라이언트는 그대로](/ko/the-client-stays-the-same-after-dao-inheritance/)

영어판: [영어 기사](/en/using-studentdao-from-dbexample/).
<!-- DAO_RELATIONS_END -->

---

*이 글은 Eduardo Kessler Piveta의 저서 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)의 내용을 바탕으로 작성했습니다.*
