---
layout: post
title: "DAO를 상속 구조로 바꿔도 클라이언트는 그대로"
date: 2026-11-20
lang: ko
translation_id: cliente-dao-generico-java
permalink: /ko/the-client-stays-the-same-after-dao-inheritance/
share_text: >-
  StudentDAO가 AbstractDAO<Student>를 상속해도 DBExample의 호출은 달라지지 않습니다.
---

책에는 두 버전의 `StudentDAO`가 나옵니다. 첫 버전은 JDBC 코드를 한 클래스에 두고, 다음 버전은 공통 처리를 `AbstractDAO<Student>`에서 상속합니다. `findAll`, `delete`, `insert`, `update`가 그대로 제공되므로 `DBExample`을 바꿀 필요가 없습니다.

상속 버전에서 다시 제시한 클라이언트 코드이며 이름과 메시지는 영어입니다.

```java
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

기존 행 삭제, Maria·Pedro·João 삽입, 목록 출력, 학번 1의 이름 수정과 재출력 과정은 같습니다. `dao`의 타입은 `new StudentDAO()`에서 추론됩니다.

책의 두 번째 코드에는 첫 번째에 있었던 정적 import `import static java.lang.IO.println;`가 생략되어 있습니다. 보조 메서드 `displayList`는 `IO::println`을 사용합니다.

<!-- DAO_RELATIONS_START -->
## 관련 글

- [DBExample에서 StudentDAO 사용하기](/ko/using-studentdao-from-dbexample/)
- [AbstractDAO<Student>를 상속하는 StudentDAO](/ko/studentdao-extending-abstractdao-student/)
- [DAO·상속·데이터 접근 연습 문제](/ko/exercises-on-dao-inheritance-and-data-access/)

영어판: [영어 기사](/en/the-client-stays-the-same-after-dao-inheritance/).
<!-- DAO_RELATIONS_END -->

---

*이 글은 Eduardo Kessler Piveta의 저서 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)의 내용을 바탕으로 작성했습니다.*
