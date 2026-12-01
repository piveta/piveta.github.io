---
layout: post
title: "Javaのthrows節"
date: 2026-11-30
lang: ja
translation_id: clausula-throws-java
permalink: /ja/throws-clause-in-java/
share_text: >-
  throws節はメソッドが伝播させる例外を宣言します。構文、ジェネリックな例外型、SQLExceptionを伝播させるJDBCメソッドを例で説明します。
---

メソッドが検査例外をスローし得るものの自身では処理できない場合、または呼び出し元で処理する方が適切な場合は、シグネチャの`throws`節で例外を宣言できます。呼び出し元はその例外を処理する責任を負うか、自身も`throws`で処理しないことを宣言します。構文は次のとおりです（注: `throws`節を含むメソッド構文: <https://docs.oracle.com/javase/specs/jls/se25/html/jls-8.html#jls-8.4>）。

```text
MethodDeclaration:
    {MethodModifier} MethodHeader MethodBody
MethodHeader:
    Result MethodDeclarator [Throws] 
    TypeParameters {Annotation} Result  
        MethodDeclarator [Throws]
```

二種類のメソッド宣言（4行目の通常のメソッドと5行目のジェネリックメソッド）のどちらでも、`throws`はメソッド本体の前、ヘッダーの末尾に置かれます。

次の文法は、`throws`キーワードの後に例外型のリストが続くことを示します。

```text
Throws:
    throws ExceptionTypeList
ExceptionTypeList:
    ExceptionType {, ExceptionType}
ExceptionType:
    ClassType 
    TypeVariable 
```

許可される例外型（`ExceptionType`）には、`Throwable`を継承するクラス（文法中の`ClassType`、6行目）が含まれます。例を示します。

```text
... throws IOException{...}       
... throws IllegalArgumentException{...} 
```

`TypeVariable`（7行目）で表されるジェネリックな例外型も使用できます。これは珍しいものの、補助メソッドやインターフェースで見られます。

次の例は、`process`というメソッドでジェネリックな例外を宣言します。`E`は通常、クラスまたはメソッドの型パラメータとして指定されます。メソッドが`E`をパラメータとして受け取り、呼び出し時に渡された実際のオブジェクトに合わせる場合もあります。

```java
public <E extends Exception> void process() throws E {
    // code that may throw E
}
```

次の例では、`throwException`メソッドが例外をパラメータとして受け取り、何らかの処理をしてからその例外をスローします。Javaの識別子にはアクセント付き文字やセディーユなどの特殊文字も使えますが、一般的ではありません。引数の型によって、スローされる例外の型が決まります。たとえば12行目の呼び出しは`IllegalArgumentException`を、20行目の呼び出しは`IOException`をスローします。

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

実行結果は次のようになります。

```text
IllegalArgumentException: Invalid argument
IOException: I/O error
```

データベースにアクセスする例で、メソッド内で`SQLException`を処理したくない場合は、`main`に`throws`節を追加できます（5行目）。ただし、この場合に例外を処理する呼び出し元はありません。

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

この例はリソース付き`try`文を使っていないため、リソースを閉じる処理も必要です（17〜19行目）。

---

*この記事は、Eduardo Kessler Piveta著『[Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)』の内容をもとにしています。*
