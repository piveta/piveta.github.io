---
layout: post
title: "Java의 throws 절"
date: 2026-11-18
lang: ko
translation_id: clausula-throws-java
permalink: /ko/throws-clause-in-java/
share_text: >-
  throws 절은 메서드가 전파하는 예외를 선언합니다. 문법, 제네릭 예외 타입, SQLException을 전파하는 JDBC 메서드를 예제로 살펴봅니다.
---

메서드가 검사 예외를 던질 수 있지만 직접 처리할 수 없거나 호출자가 처리하는 편이 적절하다면, 시그니처에 `throws` 절을 추가하여 예외를 선언할 수 있습니다. 그러면 호출자는 예외를 처리하거나, 자신도 처리하지 않겠다고 `throws`로 선언해야 합니다. 문법은 다음과 같습니다(참고: `throws` 절을 포함한 메서드 문법: <https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4>).

```text
MethodDeclaration:
    {MethodModifier} MethodHeader MethodBody
MethodHeader:
    Result MethodDeclarator [Throws] 
    TypeParameters {Annotation} Result  
        MethodDeclarator [Throws]
```

두 가지 메서드 선언 형태(4행의 일반 메서드와 5행의 제네릭 메서드) 모두에서 `throws`는 메서드 본문 앞, 헤더 끝에 나타납니다.

다음 문법은 `throws` 키워드 뒤에 예외 타입 목록이 오는 것을 보여 줍니다.

```text
Throws:
    throws ExceptionTypeList
ExceptionTypeList:
    ExceptionType {, ExceptionType}
ExceptionType:
    ClassType 
    TypeVariable 
```

허용되는 예외 타입(`ExceptionType`)에는 `Throwable`을 확장하는 클래스(문법의 `ClassType`, 6행)가 포함됩니다. 예를 들면 다음과 같습니다.

```text
... throws IOException{...}       
... throws IllegalArgumentException{...} 
```

`TypeVariable`(7행)로 표현되는 제네릭 예외 타입도 가능합니다. 드물지만 보조 메서드나 인터페이스에서 사용됩니다.

다음 코드는 `process` 메서드에서 제네릭 예외를 선언합니다. 여기서 `E`는 보통 클래스나 메서드의 타입 매개변수로 주어집니다. 메서드가 `E`를 매개변수로 받아 실제 호출 시 전달된 객체에 맞추는 경우도 있습니다.

```java
public <E extends Exception> void process() throws E {
    // code that may throw E
}
```

다음 예제에서 `throwException` 메서드는 예외를 매개변수로 받아 어떤 작업을 수행한 뒤 그 예외를 던집니다. Java 식별자에는 악센트 문자와 세디유 등 특수 문자도 사용할 수 있지만 흔하지 않습니다. 전달된 인자의 타입이 던져지는 예외의 타입을 결정합니다. 12행의 `throwException` 호출은 `IllegalArgumentException`을, 20행의 호출은 `IOException`을 던집니다.

```java
import java.io.IOException;

public class GenericExceptionExample {
    public static <E extends Exception> void 
        throwException(E exception) throws E {
        // Perform some logic and throw the received exception
        throw exception;
    }
    public static void main(String[] args) {
        try {
            // Call with a concrete exception
            throwException(new IllegalArgumentException  
               ("Invalid argument"));
        } catch (IllegalArgumentException e) {
            IO.println("IllegalArgumentException: " 
                + e.getMessage());
        }
        try {
            // Another call with another exception
            throwException(new IOException("I/O error")); 
        } catch (IOException e) {
            IO.println("IOException: " + e.getMessage());
        }
    }
}
```

실행 결과는 다음과 같습니다.

```text
IllegalArgumentException: Invalid argument
IOException: I/O error
```

데이터베이스 접근 예제에서 메서드 안에서 `SQLException`을 처리하지 않으려면 `main`에 `throws` 절을 추가할 수 있습니다(5행). 다만 이 경우에는 예외를 처리할 호출자가 없습니다.

```java
import java.sql.*;

public class DBExample {
    public static void main(String[] args) 
        throws SQLException { 
        var c = DriverManager.getConnection(
            "jdbc:postgresql://localhost:5432/academic", 
            "postgres", "postgres");
     
        IO.println("Listing students...");
        var s = c.createStatement();      
        var rs = s.executeQuery(
           "select * from student order by enrollment_number");
        while (rs.next()) 
            IO.println(rs.getInt("enrollment_number") + " - " + 
                rs.getString("name"));
        rs.close(); 
        s.close();
        c.close(); 
    }
}
```

이 예제는 리소스 포함 `try` 문을 사용하지 않으므로 리소스를 닫아야 합니다(17~19행).

---

*이 글은 Eduardo Kessler Piveta의 책 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)의 내용을 바탕으로 작성했습니다.*
