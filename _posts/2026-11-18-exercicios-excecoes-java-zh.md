---
layout: post
title: "Java 异常处理练习"
date: 2026-11-18
lang: zh
translation_id: exercicios-excecoes-java
permalink: /zh/java-exception-handling-exercises/
share_text: >-
  十道 Java 练习涵盖 ArithmeticException、输入转换、FileReader、try-with-resources、throws 和数据库异常。
---

以下练习涉及 Java 异常的捕获、传播和创建。每道题都可根据自身的描述理解；如果依赖前面的练习，会明确指出。

1. 编写一个程序，读取两个整数并用第一个数除以第二个数。处理第二个数为零时（除以零）可能发生的 `ArithmeticException`。

2. 创建一个名为 `Util` 的工具类，其中包含静态方法 `readInteger(String prompt)`。该方法显示名为 `prompt` 的 `String`，再从标准输入读取一个 `String`，并将其转换为 `Integer`。如果无法转换，捕获异常、显示错误消息，并要求重新输入一个数。再创建一个使用 `Util.readInteger` 的示例类。

3. 在上一题的 `Util` 类中再创建一个名为 `readInteger` 的静态方法：

    ```java
    public class Util{ 
        public static Integer readInteger(String prompt, Integer min, Integer max){
            // Provide the code
        }
    }
    ```

    创建名为 `OutOfRangeException` 的异常。参照上一题实现该方法，并加入下界和上界检查。如果超出任一边界，抛出 `OutOfRangeException`。创建一个示例类，展示该方法和异常的用法。

4. 编写一个使用 `FileReader` 读取任意文件并显示内容的程序（将文件名保存在 `String` 变量中，或从标准输入读取）。捕获可能发生的 `IOException`，并在 `finally` 块中关闭 `FileReader`。

5. 修改上一题，使用 try-with-resources 而不是 `finally` 块。

6. 修改上一题，不再捕获 `IOException`，而是添加 `throws` 子句。

7. 说明 `NullPointerException` 的用法：它何时发生、如何避免，以及如何主动抛出这种异常。研究如何利用 `Optional` 和 `@NotNull` 减少其发生。

8. 每种数据库管理系统（DBMS）都会为执行 SQL 语句时可能发生的错误和异常提供自己的代码，通常彼此不同。为任选的实体创建数据访问对象（DAO），包含一个将实体插入某种 DBMS 的方法。发生主键冲突（试图插入重复键）时捕获 `SQLException` 并显示错误消息。

9. 扩展上一题，使消息处理既适用于所选数据库，也适用于其他常见关系数据库（总计不超过三种不同数据库）。注意各数据库的错误代码并不相同。同时研究对象关系映射框架如何处理这一问题，从而减轻开发者的工作。

10. 扩展上一题，创建名为 `DuplicateKeyException` 的异常。不要仅捕获 `SQLException` 并显示消息，而要捕获原始异常，并在发生主键冲突时抛出 `DuplicateKeyException`。创建一个示例类，实例化 DAO、调用插入方法并捕获重复键异常。

---

*本文改编自 Eduardo Kessler Piveta 的著作 [Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)。*
