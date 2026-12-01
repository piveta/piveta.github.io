---
layout: post
title: "Java 中的 throws 子句"
date: 2026-11-30
lang: zh
translation_id: clausula-throws-java
permalink: /zh/throws-clause-in-java/
share_text: >-
  throws 子句声明方法向外传播的异常。示例介绍其语法、泛型异常类型以及传播 SQLException 的 JDBC 方法。
---

如果方法可能抛出受检异常，却无法自行处理，或者由调用者处理更合适，就可以在方法签名中通过 `throws` 子句声明该异常。这样，调用方法就必须负责处理它，或者也用 `throws` 声明不处理。语法如下（注：包含 `throws` 子句的方法语法：<https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4>）：

```text
MethodDeclaration:
    {MethodModifier} MethodHeader MethodBody
MethodHeader:
    Result MethodDeclarator [Throws] 
    TypeParameters {Annotation} Result  
        MethodDeclarator [Throws]
```

在两种方法声明形式中（第 4 行的普通方法和第 5 行的泛型方法），`throws` 都位于方法头的末尾、方法体之前。

以下语法展示了 `throws` 关键字后接异常类型列表的形式：

```text
Throws:
    throws ExceptionTypeList
ExceptionTypeList:
    ExceptionType {, ExceptionType}
ExceptionType:
    ClassType 
    TypeVariable 
```

允许的异常类型（`ExceptionType`）包括继承 `Throwable` 的类（语法中的 `ClassType`，第 6 行），例如：

```text
... throws IOException{...}       
... throws IllegalArgumentException{...} 
```

也可以是由 `TypeVariable` 表示的泛型异常类型（第 7 行）。这种用法不常见，但偶尔会出现在辅助方法或接口中。

下面的代码展示了在名为 `process` 的方法中声明泛型异常。这里的 `E` 通常是类或方法的类型参数。有时方法也以 `E` 为参数，并根据调用时实际传入的对象调整行为：

```java
public <E extends Exception> void process() throws E {
    // code that may throw E
}
```

在下一个示例中，`throwException` 方法接收一个异常作为参数，执行某些操作，然后将该异常抛出。Java 允许在标识符中使用带重音的字母、变音符等特殊字符，但通常不这样做。参数的类型决定抛出的异常类型。例如，第 12 行调用 `throwException` 会抛出 `IllegalArgumentException`，第 20 行的调用则会抛出 `IOException`：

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

运行结果如下：

```text
IllegalArgumentException: Invalid argument
IOException: I/O error
```

在数据库访问示例中，如果不想在方法内部处理 `SQLException`，可以给 `main` 添加 `throws` 子句（第 5 行）；不过在此例中，没有调用者会处理这个异常：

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

此时仍需关闭资源（第 17 至 19 行），因为该示例没有使用 try-with-resources。

---

*本文改编自 Eduardo Kessler Piveta 的著作 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)。*
