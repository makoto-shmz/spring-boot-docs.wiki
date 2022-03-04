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


***

Spring bootはコードを生成したりあなたのファイルを編集したりしません。代わりに、あなたのアプリケーションがスタートした時、Spring Bootは動的にbeanを繋いで、それらをあなたのアプリケーションに設定し適用します。

***

## Spring Initializrで始める
この[事前に初期化されたプロジェクト](https://start.spring.io/#!type=maven-project&language=java&platformVersion=2.5.5&packaging=jar&jvmVersion=11&groupId=com.example&artifactId=spring-boot&name=spring-boot&description=Demo%20project%20for%20Spring%20Boot&packageName=com.example.spring-boot&dependencies=web)を使って、GenerateをクリックしてZIPファイルをダウンロードすることができます。このプロジェクトはこのチュートリアルの例に合うように設定されています。

手動でプロジェクトを初期化するために：
1. [https://start.spring.io/](https://start.spring.io)に飛びます。このサービスはあなたがアプリケーションに必要とする依存関係を全て引っ張ってきて、殆どのセットアップを行います。
2. GradleかMavenのどちらか、そして使いたい言語を選びます。このガイドではあなたがJavaを選んだと仮定します。
3. **Dependencies**をクリックし、**Spring Web**を選びます。
4. **Generate**をクリックします。
5. 生成されたZIPファイルをダウンロードします。これはあなたが選んだ内容で設定されたWebアプリケーションのアーカイブです。

***

もしあなたのIDEがSpring Initializr機能を持っている場合、あなたのIDEからこのプロセスを完了することができます。

***

***

このプロジェクトをGithubからフォークして、それをあなたのIDEや他のエディタで開くこともできます。

***

## シンプルなWebアプリケーションを作成する
以下のリスト(`src/main/java/com/example/springboot/HelloController.java`)が示すように、シンプルなWebアプリケーションのためのWebコントローラーを作成することができます。
```
package com.example.springboot;

import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.RestController;

@RestController
public class HelloController {

	@GetMapping("/")
	public String index() {
		return "Greetings from Spring Boot!";
	}

}
```
このクラスは`@RestController`として目印がつけられていて、それはWebリクエストを処理するために、Spring　MVCによる利用の準備ができていることを意味します。`@GetMapping`は`/`を`index()`メソッドにマップしています。ブラウザもしくはコマンドラインでのcurlの利用によって呼び出されると、このメソッドは純粋なテキストを返します。これは`@RestController`が`@Controller`と`@ResponseBody`という２つのアノテーションを結合しているからであり、これが結果としてWebリクエストがビューではなくデータを返す事になります。

## アプリケーションクラスを作成する
Spring Initializrはシンプルなアプリケーションクラスを作成します。しかしながら、この場合、シンプル過ぎます。アプリケーションケーションクラスを下記リストに合うように変更する必要があります。（`src/main/java/com/example/springboot/Application.java`)
```
package com.example.springboot;

import java.util.Arrays;

import org.springframework.boot.CommandLineRunner;
import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;
import org.springframework.context.ApplicationContext;
import org.springframework.context.annotation.Bean;

@SpringBootApplication
public class Application {

	public static void main(String[] args) {
		SpringApplication.run(Application.class, args);
	}

	@Bean
	public CommandLineRunner commandLineRunner(ApplicationContext ctx) {
		return args -> {

			System.out.println("Let's inspect the beans provided by Spring Boot:");

			String[] beanNames = ctx.getBeanDefinitionNames();
			Arrays.sort(beanNames);
			for (String beanName : beanNames) {
				System.out.println(beanName);
			}

		};
	}

}
```
`@SpringBootApplication`は以下の全てを追加する便利なアノテーションです。
* `@Configuration`: アプリケーションキンテキストにこのクラスをbean定義のソースだとタグづけします。
* `@EnableAutoConfiguration`: classpath設定、他のbean、そして様々なプロパティ設定を基にしてbeanを追加する事を開始するようSpring Bootに伝えます。例えば、もし`spring-webmvc`がclasspathにあれば、このアノテーションはアプリケーションをWebアプリケーションであるとフラグをつけ、`DispatcherServlet`を設定するような重要な振る舞いを活性化します。
* `@ComponentScan`: `com/example`にある他のコンポーネント、設定、サービスを探すようSpringに伝え、コントローラーを見つけさせます。

`main()`メソッドは、アプリケーションを起動するためにSpring Bootの`SpringApplication.run()`を使います。XMLが１行も存在しないことに気づきましたか？ `web.xml`ファイルもありません。このWebアプリケーションは100%純粋なJavaで、どんな配管やインフラも扱わなくてもよかったです。