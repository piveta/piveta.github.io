---
layout: post
title: "Java 예외 처리 연습 문제"
date: 2026-11-18
lang: ko
translation_id: exercicios-excecoes-java
permalink: /ko/java-exception-handling-exercises/
share_text: >-
  열 개의 Java 연습 문제에서 ArithmeticException, 입력 변환, FileReader, 리소스 포함 try 문, throws, 데이터베이스 예외를 다룹니다.
---

다음 문제는 Java 예외의 포착, 전파, 생성을 다룹니다. 각 문제는 설명만으로 이해할 수 있으며, 앞 문제에 의존하는 경우 이를 명시합니다.

1. 정수 두 개를 읽어 첫 번째 수를 두 번째 수로 나누는 프로그램을 작성하세요. 두 번째 수가 0일 때(0으로 나누기) 발생할 수 있는 `ArithmeticException`을 처리하세요.

2. `readInteger(String prompt)`라는 static 메서드가 있는 `Util` 유틸리티 클래스를 만드세요. 이 메서드는 `prompt`라는 `String`을 화면에 표시하고 표준 입력에서 `String`을 읽습니다. 그런 다음 입력을 `Integer`로 변환합니다. 변환할 수 없으면 예외를 포착하고 오류 메시지를 표시한 뒤 다른 수를 요청하세요. `Util`의 `readInteger`를 사용하는 예제 클래스도 만드세요.

3. 앞 문제의 `Util` 클래스에 `readInteger`라는 static 메서드를 하나 더 만드세요.

    ```java
    public class Util{ 
        public static Integer readInteger(String prompt, Integer min, Integer max){
            // Provide the code
        }
    }
    ```

    `OutOfRangeException`이라는 예외를 만드세요. 앞 문제와 같이 메서드를 구현하되 하한과 상한 검사를 추가하세요. 어느 한쪽 범위를 벗어나면 `OutOfRangeException`을 발생시키세요. 메서드와 예외의 사용법을 보여 주는 예제 클래스를 만드세요.

4. `FileReader`로 임의의 파일을 읽고(파일 이름을 `String` 변수에 저장하거나 표준 입력에서 읽습니다) 내용을 출력하는 프로그램을 작성하세요. 발생하는 `IOException`을 포착하세요. `finally` 블록에서 `FileReader`를 닫으세요.

5. 앞 문제를 수정하여 `finally` 블록 대신 리소스 포함 `try` 문을 사용하세요.

6. 앞 문제를 수정하여 `IOException`을 더 이상 포착하지 않도록 하세요. 대신 `throws` 절을 추가하세요.

7. `NullPointerException`이 언제 발생하고, 어떻게 피하며, 어떻게 직접 발생시키는지 설명하세요. 발생을 예방하기 위한 `Optional`과 `@NotNull`의 사용법도 조사하세요.

8. 각 데이터베이스 관리 시스템(DBMS)은 SQL 문 실행 중 발생할 수 있는 오류와 예외에 대해 보통 서로 다른 자체 코드를 제공합니다. 원하는 엔터티의 데이터 접근 객체(DAO)를 만들고, 임의의 DBMS에 해당 엔터티를 삽입하는 메서드를 작성하세요. 기본 키 위반(중복 키 삽입)이 발생할 때 `SQLException`을 포착하고 오류 메시지를 표시하세요.

9. 앞 문제를 확장하여 선택한 데이터베이스와 널리 쓰이는 다른 관계형 데이터베이스에서도 메시지를 처리하세요(서로 다른 데이터베이스는 최대 세 개). 데이터베이스마다 오류 코드가 다르다는 점에 유의하세요. 객체-관계 매핑 프레임워크가 이 문제를 어떻게 다루어 개발자의 작업을 줄이는지도 조사하세요.

10. 앞 문제를 확장하여 `DuplicateKeyException`이라는 예외를 만드세요. `SQLException`을 포착하고 메시지만 표시하는 대신 원래 예외를 포착한 다음, 기본 키 위반이 발생하면 `DuplicateKeyException`을 발생시키세요. DAO를 생성하고 삽입 메서드를 호출한 뒤 중복 키 예외를 포착하는 예제 클래스를 작성하세요.

---

*이 글은 Eduardo Kessler Piveta의 책 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)의 내용을 바탕으로 작성했습니다.*
