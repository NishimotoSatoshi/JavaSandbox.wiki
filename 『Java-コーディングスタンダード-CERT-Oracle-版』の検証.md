ここでは、
[Java コーディングスタンダード CERT/Oracle 版](https://www.jpcert.or.jp/java-rules/)
の検証を行っている。

## LCK00-J. 信頼できないコードから使用されるクラスを同期するにはprivate finalロックオブジェクトを使用する

https://www.jpcert.or.jp/java-rules/lck00-j.html

ページの最終更新が「2012-07-06」になっているので、もしかしたら昔は正しかったのかもしれないが、
以下のサンプルコードが紹介されている。

```java
public class SomeObject {

  // オブジェクトのモニタをロックする
  public synchronized void changeValue() { 
    // ...
  }
}

// 信用できないコード
SomeObject someObject = new SomeObject();
synchronized (someObject) {
  while (true) {
    // 無期限にsomeObjectを遅延させる
    Thread.sleep(Integer.MAX_VALUE); 
  }
}
```

このサンプルコードが、もし
「SomeObjectにおいて、任意のインスタンスをロックするだけで、全てのインスタンスのchangeValue()をロックできる」
という意味であるなら、私の認識と異なるので、検証してみた。

### 検証コード
https://github.com/NishimotoSatoshi/JavaSandbox/blob/master/src/jp/co/opst/s029817/sandbox/for_synchronized/Main.java

### 検証結果
同一インスタンスをロックしなければ、changeValue()をロックできない。

### 考察
サンプルコードの下に

    信頼できないコードは、synchronized宣言されたchangeValue()メソッドの呼出しに
    必要となるオブジェクトの固有ロックを取得した後、

と書かれているので、サンプルコードが不明慮なだけで、
同一のインスタンスを奪われない限りは、changeValue()を不正にロックされることはない、
ということかと思われる。

## LCK10-J. ダブルチェックロック手法を誤用しない

https://www.jpcert.or.jp/java-rules/lck10-j.html

「フィールドをvolatile宣言」すると、ダブルチェックロック手法を使用していい、という旨が書かれているが、
[double-checked lockingとSingletonパターン](https://www.ibm.com/developerworks/jp/java/library/j-dcl/index.html)
では、以下のように書かれている。

    要するに、double-checked lockingは (いかなる形式のものであっても)、
    どのJVM実装でも動作するとは保証できないため、使用すべきではありません。
    JSR-133では、メモリー・モデルに関する問題に対処していますが、
    double-checked lockingはこの新規メモリー・モデルではサポートされません。
