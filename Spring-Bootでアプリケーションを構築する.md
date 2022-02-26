原典: https://spring.io/guides/gs/spring-boot/
# Spring Bootでアプリケーションを構築する
このガイドはSpring Bootがあなたのアプリケーション開発を加速する方法の例を提供します。もっと多くSpring Getting Startedガイドを読むと、より多くののSpring Bootのユースケースを見るでしょう。このガイドはSpring Bootの簡単な経験を提供するようになっています。もしあなた自身のSpring Bootプロジェクトを作りたい場合は、[Spring Initializr](https://start.spring.io/)を訪れ、プロジェクトの詳細を記入し、オプションを選んでZIPファイルとしてまとまったファイルをダウンロードしてください。

## 構築するもの
Spring Bootで単純なWebアプリケーションを構築して、いくつかの使えるサービスをそれに追加します。

## 必要なもの
* 約15分
* お気に入りのエディタ、もしくはIDE
* JDK 1.8、もしくはそれ以降
* Gradle 4+、もしくは Maven 3.2+
* ソースコードを直接IDEにインポートすることもできます
  * [Spring Tool Suite (STS)](https://spring.io/guides/gs/sts)
  * [IntelliJ IDEA](https://spring.io/guides/gs/intellij-idea/)
## このガイドを完了する方法
ほとんどの[Spring Getting Startedガイド](https://spring.io/guides)のように、最初から初めて全てのステップを完了させることもできますし、あたなが既に知っている基礎的なセットアップステップを飛ばすこともできます。どちらにせよ、最終的にはコードは動きます。

最初から始めるには、「[Spring Initializrで始める](#Spring-Initializrで始める)」に進んでください。

基礎的な事をスキップするには、以下を行ってください。

* 以下をダウンロードしてこのガイド向けのレポジトリをunzipするか、Gitコマンドを使ってcloneする    
  `git clone https://github.com/spring-guides/gs-spring-boot.git`
* `gs-spring-boot/initial`にcdする
* 「[単純なWebアプリケーションを作成する](#単純なWebアプリケーションを作成する)」に飛ぶ

終わったら、コードに対する結果を`gs-spring-boot/complete`の中に確認する事ができます。

## Spring Bootで何ができるかを知る

Spring Bootはアプリケーションを素早く構築する方法を提供します。classpathと設定したbeanを見て、何が足りないか合理的な仮定をし、それらの項目を追加します。Spring Bootによって、ビジネスの機能により集中する事ができ、基盤に集中する必要がなくなります。

以下の例はSpring Bootがあなたの為にできることを示します。

* Spring MVCがclasspathにあるか？ あなたが殆ど毎回必要とするいくつかのbeanがあり、Spring Bootは自動的にそれらを追加します。Spring MVCアプリケーションはサーブレットコンテナも必要とするので、Spring Bootは自動的に組み込みのTomcatを設定します。
* Jettyがクラスパスにあるか？ もしそうなら、あなたはおそらくTomcatは必要ではなく、かわりにJettyが必要です。Spring Bootはそれに対応します。
* Thymeleafがclasspathにあるか？　もしそうなら、あなたのアプリケーションコンテキストにいつも追加しなければならないbeanがいくつかあります。Spring Bootはそれらを追加します。

これらはSpring Bootが提供する自動設定の一部に過ぎません。同時に、Spring Bootはあなたの方法に立ち入りません。例えば、もしThymeleafがあなたのパスにある場合、Spring Bootは自動的に`SpringTemplateEngine`をあなたのアプリケーションコンテキストに追加します。しかしあなたがあなた自身の`SpringTemplateEngine`を設定とともに追加した場合、Spring bootはそれを追加しません。これで少ない労力であなたの部分を管理できます。

### 注意
Spring bootはコードを生成したりあなたのファイルを編集したりしません。代わりに、あなたのアプリケーションがスタートした時、Spring Bootは動的にbeanを繋いで、それらをあなたのアプリケーションに設定し適用します。



## Spring Initializrで始める