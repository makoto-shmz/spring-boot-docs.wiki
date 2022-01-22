# Spring Bootでアプリケーションを構築する
このガイドはSpring Bootがあなたのアプリケーション開発を加速する方法の例を提供します。もっと多くSpring Getting Startedガイドを読むと、より多くののSpring Bootのユースケースを見るでしょう。このガイドはSpring Bootの簡単な経験を提供するようになっています。もしあなた自身のSpring Bootプロジェクトを作りたい場合は、[Spring Initializr](https://start.spring.io/)を訪れ、プロジェクトの詳細を記入し、オプションを選んでZIPファイルとしてまとまったファイルをダウンロードしてください。

## 構築するもの
Spring Bootで単純なWebアプリケーションを構築して、いくつかの使えるサービスをそれに追加します。

## 必要なもの
* 約１５分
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


## Spring Initializrで始める