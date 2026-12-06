---
layout: post
title: "Javaの例外処理演習"
date: 2026-11-18
lang: ja
translation_id: exercicios-excecoes-java
permalink: /ja/java-exception-handling-exercises/
share_text: >-
  10問のJava演習で、ArithmeticException、入力変換、FileReader、リソース付きtry文、throws、データベース例外を扱います。
---

次の演習では、Javaでの例外の捕捉、伝播、作成を扱います。各設問はそれ自体で理解でき、他の演習に依存する場合は明記しています。

1. 整数を二つ読み取り、最初の数を二番目の数で割るプログラムを作成してください。二番目の数がゼロの場合（ゼロ除算）に発生する`ArithmeticException`を処理してください。

2. `readInteger(String prompt)`というstaticメソッドを持つ`Util`というユーティリティクラスを作成してください。このメソッドは`prompt`という`String`を表示し、標準入力から`String`を読み取ります。続いて入力を`Integer`に変換します。変換できない場合は例外を捕捉し、エラーメッセージを表示して別の数の入力を求めてください。`Util`の`readInteger`を使用する例示用クラスも作成してください。

3. 前の演習の`Util`クラスに、別のstaticメソッド`readInteger`を作成してください。

    ```java
    public class Util{ 
        public static Integer readInteger(String prompt, Integer min, Integer max){
            // Provide the code
        }
    }
    ```

    `OutOfRangeException`という例外を作成してください。前の演習と同様にメソッドを実装し、下限と上限の検査を追加します。どちらかの範囲を超えたら`OutOfRangeException`をスローしてください。作成したメソッドと例外の使用例を示すクラスを作成してください。

4. `FileReader`を使って任意のファイルを読み取り（ファイル名を`String`変数に保持するか、標準入力から読み取ります）、その内容を表示するプログラムを作成してください。発生した`IOException`を捕捉し、`finally`ブロックで`FileReader`を閉じてください。

5. 前の演習を変更し、`finally`ブロックの代わりにリソース付き`try`文を使用してください。

6. 前の演習を変更し、`IOException`を捕捉しないようにしてください。代わりに`throws`節を追加してください。

7. `NullPointerException`について、発生する場面、回避方法、この種類の例外をスローする方法を説明してください。発生を防ぐための`Optional`と`@NotNull`の使い方も調べてください。

8. データベース管理システム（DBMS）は、SQL文の実行時に発生するエラーや例外に対して、通常それぞれ異なるコードを提供します。任意のエンティティについてデータアクセスオブジェクト（DAO）を作成し、任意のDBMSに挿入するメソッドを設けてください。主キー違反（重複キーの挿入）が起きた際の`SQLException`を捕捉してエラーメッセージを表示してください。

9. 前の演習を拡張し、選んだデータベースと、現在よく使用される他のリレーショナルデータベースでもメッセージを扱えるようにしてください（対象は異なるデータベース三つまで）。データベースごとにエラーコードが異なる点に注意してください。オブジェクト関係マッピングのフレームワークがこの問題をどのように扱い、開発者の負担を減らすかも調べてください。

10. 前の演習を拡張し、`DuplicateKeyException`という例外を作成してください。`SQLException`を捕捉してメッセージを表示するだけでなく、元の例外を捕捉し、主キー違反が起きたら`DuplicateKeyException`をスローしてください。DAOを生成して挿入メソッドを呼び出し、重複キー例外を捕捉する例示用クラスを作成してください。

---

*この記事は、Eduardo Kessler Piveta著『[Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)』の内容をもとにしています。*
