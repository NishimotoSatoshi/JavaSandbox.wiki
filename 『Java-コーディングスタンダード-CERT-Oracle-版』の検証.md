ここでは、
[Java コーディングスタンダード CERT/Oracle 版](https://www.jpcert.or.jp/java-rules/)
の検証を行っている。

## LCK00-J. 信頼できないコードから使用されるクラスを同期するにはprivate finalロックオブジェクトを使用する

https://www.jpcert.or.jp/java-rules/lck00-j.html

ページの最終更新が「2012-07-06」になっているので、もしかしたら昔は正しかったのかもしれないが、
以下のサンプルコードが紹介されている。

```java
public class SomeObject {
changeValue()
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

検証コード：
https://github.com/NishimotoSatoshi/JavaSandbox/blob/master/src/jp/co/opst/s029817/sandbox/for_synchronized/Main.java

検証結果：
同一インスタンスをロックしなければ、changeValue()をロックできない。
