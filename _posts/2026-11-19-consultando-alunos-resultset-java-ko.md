---
layout: post
title: "ResultSet으로 학생 조회하기"
date: 2026-11-19
lang: ko
translation_id: consultando-alunos-resultset-java
permalink: /ko/listing-students-with-resultset-in-java/
share_text: >-
  Statement와 ResultSet으로 학번순 결과를 순회합니다.
---

`Statement`는 SQL 문장을 나타내고 `ResultSet`은 `executeQuery`가 반환한 행을 담습니다. 이 코드는 `DBExample`의 일부입니다. `c`는 `academic` 연결이고, `student`에는 `enrollment_number`와 `name` 열이 있습니다.

```java
IO.println("Listing students..."); 
var s = c.createStatement();      
var rs = s.executeQuery(
    "select * from student order by enrollment_number");
while (rs.next()) 
    IO.println(rs.getInt("enrollment_number") + " - " + 
        rs.getString("name")); 

```

`ResultSet` 커서는 첫 행 앞에서 시작합니다. `next()`는 다음 행으로 이동하며 행이 있으면 `true`를 반환합니다. `getInt("enrollment_number")`는 학번을, `getString("name")`은 현재 행의 이름을 읽습니다. `ORDER BY enrollment_number`가 순서를 지정합니다. 전체 프로그램은 결과, 문장, 연결을 닫습니다.

---

*이 글은 Eduardo Kessler Piveta의 저서 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)의 내용을 바탕으로 작성했습니다.*
