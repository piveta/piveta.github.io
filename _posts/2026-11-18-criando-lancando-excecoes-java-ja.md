---
layout: post
title: "Javaで例外を作成してスローする"
date: 2026-12-02
lang: ja
translation_id: criando-lancando-excecoes-java
permalink: /ja/creating-and-throwing-exceptions-in-java/
share_text: >-
  銀行口座の例で、一回の引き出し限度額を超えたときの検査例外を作成し、BigDecimalを使ってthrow、throws、catchを示します。
---

通常は標準ライブラリや、フレームワークの開発者など第三者が作成した例外を使用します。しかし、開発するクラスの中で独自の例外を作成してスローする必要がある場合もあります。

`Account`クラスに、一回の引き出し限度額を表す`withdrawalLimit`フィールドがあるとします。この限度額を超える引き出しを試みた際に使う例外クラスを作成できます。

```java
public class WithdrawalLimitExceededException extends 
             Exception {
   public WithdrawalLimitExceededException(String message) {
       super(message);
   }
}
```

このクラスを用いれば、引き出し額が限度を超えたときに例外をスローできます。次の`Account`クラスには、限度額を表す`withdrawalLimit`（4行目）と残高を表す`balance`（5行目）という二つのフィールドがあります。コンストラクタ（6行目から）と`withdraw`メソッド（11行目から）もあります。`withdraw`は`WithdrawalLimitExceededException`をスローすることがあります。`main`メソッド（19行目から）は残高10,000ブラジルレアル、引き出し限度額1,000レアルの口座を作成し、1,500レアルを引き出そうとします。例外が`throw`でスローされ（14行目）、対応する`catch`節が`Limit exceeded!`を表示します。

```java
import java.math.BigDecimal;

public class Account {
    private BigDecimal withdrawalLimit; 
    private BigDecimal balance;
    public Account(BigDecimal balance, 
                   BigDecimal withdrawalLimit){
        this.balance = balance;
        this.withdrawalLimit = withdrawalLimit;
    }
    public void withdraw(BigDecimal amount)
            throws WithdrawalLimitExceededException {
        if (amount.compareTo(withdrawalLimit) > 0)
            throw new WithdrawalLimitExceededException 
                    ("Limit exceeded: " + amount);
        balance = balance.subtract(amount);
    }

    public static void main() { 
        Account account = new Account(new BigDecimal(10000), 
                                      new BigDecimal(1000));
        try {
            account.withdraw(new BigDecimal(1500));
        } catch (WithdrawalLimitExceededException e) {
            IO.println("Limit exceeded!");
        }
    }
}
```

例外をスローする構文は、予約語`throw`の後に例外オブジェクト（`Throwable`オブジェクト）を置きます。

```java
throw exceptionObject;    
```

したがって、次のことが言えます。

- スローするオブジェクトは`Throwable`またはそのサブクラスのインスタンスでなければなりません。ただし、`Throwable`の直接のインスタンスをスローすることは一般的ではありません。
- 検査例外では、メソッドが`throws`で宣言するか、その例外を処理する`catch`節を持つ`try`文の中でスローする必要があります。
- 非検査例外では、`throws`も`try`文も必須ではありません。
- `throw`文は、`catch`節や`finally`ブロックを含め、メソッド本体のどこにでも置けます。

この例では`Exception`を継承するクラスを作ったため、検査例外です。非検査例外が必要なら`RuntimeException`を継承できます。例外のスーパークラスの動作を拡張または変更する必要がある場合には、よく使うコンストラクタを用意しておくことも有用です。

---

*この記事は、Eduardo Kessler Piveta著『[Orientação a Objetos com Java](https://www.amazon.com.br/dp/B0FWZ6HYVP)』の内容をもとにしています。*
