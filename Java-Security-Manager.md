参考
----

[Java / Java SE / 11 / セキュリティ開発者ガイド](https://docs.oracle.com/javase/jp/11/security/java-se-platform-security-architecture.html#GUID-D6C53B30-01F9-49F1-9F61-35815558422B)

概要
----

JVM起動時に `Java Security Manager` を有効にして、ポリシーファイルを指定することで、
プロパティやファイルなどへのアクセスを制限することができる。
これは、万が一、セキュリティ・ホール等々によって悪意のあるコードが実行されたとしても、
最初からアクセスを制限しておけば安心、という考え方である。

Java APIは、実行前にJava Security Managerを介してポリシーを確認しており、
ポリシーに反していれば `java.security.AccessControlException` 例外を発生させる。
この仕組みは、アプリケーション開発者も利用することができる。

この仕組みを用いると、例えば、
`File` オブジェクトが、ポリシーファイルで許可されていないファイル操作を行おうとするのを
止めることができる。

考察
----

`Default Policy Implementation`で検索すると、Oracleの古い記事がいくつか出てくるが、
これを見ると、元々JSMはユーザーが実装するものだったのかもしれない。
ただし、JSMの実装についての具体的なドキュメントはまだ見つけていない。

この機能は、JVMを起動する側が、JVM上で実行するアプリを、用意したセキュリティポリシーに従わせるためのものである。

セキュリティポリシーファイル (UTF-8) を作成して、アプリに与える権限を記述する。
作成したセキュリティポリシーファイルをJVM起動ディレクトリに配置する。

JVM起動時に、以下のオプションを指定する。

```
-Djava.security.manager
-Djava.security.policy={セキュリティポリシーファイル名}
```

すると、アプリがセキュリティポリシーで許可されていないJava API呼び出しを行った時、
`AccessControlException` 例外が発生して、処理が中断される。
