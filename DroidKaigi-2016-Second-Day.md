# Droidkaigi 2016 Second Day
## Annotation Processing in Android - @emanuelez

### What is Java Annotation
- provide data about a program that is not part of the program itself.

### What can annotations do
- provide information for the compiler
- allow runtime processing
- allow compile-time processing

### Hot to define an annotation
```
public @interface MyAnnotation {}
```

### Annotations can accespt argments
```
public @interface MyAnnotations {
	String arg1();
	int arg2 default [];
}
```

### Annotations can be annotated
- the most important is `@Retention` which value can be ...
- `@Target`


### Other userfule annotations
`@Documented`
`@Inherited`
`@Repeatable`


### example
```
@Retention(RetentionPolicy.CLASS)	// Available at compile-time
@Target(ElementType.TYPE)
@Interface MyAnnotation {
	...
}
```
- JSR 269

### Hot does it work
- Normal compilation
- First round of annotation processing
- Second round of annotation processing
- ...

### Implementing a processor
```
public abstract class AbstractProcessor implements Processor {
	void init(
		ProcessingEnviroment processingEnv
	);
	
	abstract boolean process(
		SEt<? extends TypeElement> annotations,
		RoundEnvironment roundEnv
	}
}

```

### useful methods
```
Filer getFiler();
Elements getElementUtils();	// use elements to manage
Types getTypeUtils();	// converting type to element
```
```
public AnnoyingProcessor extends AbstractProcessor {
	boolean process(Set<> annotations, RoundEnvironment env) {
		Manager m = processingEnv.getManager();
		...
	}
}
```

### Registering your processor
- Package your processor in a jar file
- The jar file must contain a file called
	- `javaxannotation.processing.~`
- ...

### Testing
- Testing annotations processor is hard because the execution happens at compile time

### needed help
- Googles's compile-testing library

```
assert_()	// it uses the Truth testing library
	.abount(javasource())
	.that(
		JavaFileObjects.forSourceString(
			"HellowWorld", "final class HelloWorld {}"
		)
	....
```

### How about annotation processing in android
- [Probrem] The Android framework does not include `javax.annotation.processing`
	- [Solution] setup your app to be a java module and to inform your users to use the gradle `android-apt` plugin by Hugo Visser

- [Probrem] Both your library and your app might depend on the annotations
	- [Solution] Setup your annotations to be another java moudle on which both the library and the app depend on
	
- [Probrem] Now the jaavdoc of your library does not include the annotations
	- [Solution]
	
	```
	android.libraryVariants.all { valiant ->
		task("jaavdoc${valiant.name.capitalize()}", type: javadoc) {
			description "generates jaavdoc for $valiant.name."
			group "docs"
			source = valiant.javaCompile.source
			source "../annotations/src/main/java"	// <-- THIS!
			ext.androidJar = files(project.android.getBootClasspath())
			...
	```	

### libraries
- ButterKnife, Dagger, Parceler, Realm



## カメラアプリはじめの一歩 - @mhidaka

### Camera2 API Overview
- Android 5.0から追加された新しいパッケージ
	- `android.hardware.camera2`
- Camera APIを置き換える高性能なカメラ制御が特徴
	- リクエストやセッションといった新しい概念

### Camera Use case
- Androidにおけるカメラは次の組み合わせ
	- Point & Shoot
	- DSLR
	- Effects
	- Innovations

### FAQ
- Camera1 APIに価値はなくなったのか？
	- No, 利用価値はまだまだ高い
	- 枯れたAPI＆たくさんのバッドノウハウ
	- This class was deprecated

- Camera2 APIは時期早々か？
	- No, Camera1 APIでは出来ないことが可能に
	- モダンなAPI、高い拡張性

### カメラアプリ作りたい場合
- アプリの一部、Optionとして開発する場合
	- 工数はあまり消費したくない
	- 主機能は別にある

- Camera2 APIは不要
	- Intentによるカメラアプリ連携
	- Google APIなど

- アプリの主機能として開発する場合
- Camera2APIを利用可能
	- 1年後にはAndroid 5.xが70%に。
	- つまり、今日の知識は今後数年生き続ける

### Camera2 API Workflow
- モードレス / パイプライン処理
	- Request, Request Queue, Camera Device, Image Buffer, Surface
	- <---    パイプライン   --->

- Requestによる非同期モデル
	- ストリームを隠蔽したパイプライン処理により複数のリクエスト実行が可能

- RequestとSession
	- Camera Deviceに対してキャプチャリクエストとセッションを発行。Requestが操作、Sessionが操作の反映を担当
		- Request: 操作。カメラパラメータの設定
		- セッション: 実行単位。複数のリクエストを受けることで同時処理が可能
		- Camera Device: 処理。結果はSurfcaceへ
	- カメラプレビューの場合
		- プレビュー中の静止画撮影は一旦プレビューをとめて実行する（カメラデバイスは1動作しかできない）
		- Session: 常時プレビューを行うためリクエストをRepeat実行
	- Camera2 Advantage
		- 出力のSurface, ImageBufferの設定次第で自由な表現
		- プレビュー表示：TextureView
		- 録画：MediaRecorder
		- エンコードのみ：MediaCodec
		- YUV処理：RenderScriptAllocation

- 基本的な処理シーケンス
	- カメラデバイスを準備する
	- 準備の完了通知を受け取る
	- キャプチャリクエスト準備
	- キャプチャセッション準備
	- セッションの状態通知を受け取る
	- キャプチャリクエストを発行
	- カメラデバイスの利用を終了
	- 上記が非同期で行われる

- How to use
	- https://github.com/mhidaka/Camera2App

- Camera2 API Classes
	- CameraManager カメラのシステムサービス
	- CameraDevice カメラ制御
	- CaptureRequest 画像の取得リクエスト
	- CameraCaptureSession 画像を取得・処理するセッション

- カメラデバイスを準備する
	- 動作：TextureViewにプレビューを表示するCameraManager
	- 主なメソッド
		- open
		- getCameraIdList
		- getCameeraCharacters
		- close

- Viewに依存する処理
	- 表示サイズに依存してカメラ出力のアスペクト比を計算
		- 表示サイズは画面サイズに依存
		- カメラの出力サイズがデバイスごと固有
		- 画面回転、再描画時でリサイズが必要

	- TextureViewへの描画はImageBuffer経由で実地
		- Camera2ではストリームとして画像を扱う（ファイルではない）
		
	- YUV表色系にするとやたら高速

- リクエストとセッションを使う
	- CameraDevice.createCaptureRequest
	- CaptureRequest.Build.set
	- CaptureRequest.Build.build
	- CameraDevice.createCaptureSession
	- CameraCaptureSession.setRepeatingRequest
	- CameraCaptureSession.capture

- なぜこんなに非同期処理が多いのか
	- ハードウェアデバイスという特性
		- 入力に対して応答までの時差が必ずある
		- CameraManager#openCameraは500ms単位での処理(高コスト)

	- パイプラインの特性
		- 複数リクエストをパイプラインで処理するには独立性を上げる
		- ResutlはリクエストのQueuing時には分からないので（仕方ない）

- キャプチャリクエストを発行する
- 静止画を撮影する
	- CameraCaptureSession.StateCallback
	- CameraCaptureSession.CaptureCallback
		- onCaptureProgressed, onCaptureCompleted
		- onCaptureProgressdメソッドは、リクエストの内容に応じて、複数回呼び出されることがある点に注意
		- (CaptureRequest.Buil.setをパラメータごと複数回指定できるから）

- 複雑すぎませんか？
	- 間違いなく難しいが、自由度は著しく向上している
	- カメラのステートマシンはアプリの機能要件に依存が強く、性質が特異。きちんと使いこなすにはカメラの知識が必要
	
	- アプリで必要な要件を満たすために、カメラ制御（非同期処理）とステートマシンを密結合するケースが多くなり、複雑度が増す

- Abyss of Camera2
	- Camera HAL3 Overview
	- Metadataを制御できるのがCamera2の意義
	- HAL subsytem
		- ハードウェアを抽象化
			- レンズ、センサーフラッシュ
			- 動作モード
			- YUV表色系変換
	- 内部ではRequestをみて、撮影フレームごとに設定値を変更、処理に備える
	- Captureのタイミングでキューイング
	- ハードウェア処理：Requestをパイプライン処理できる
	- Requestごとの設定：Surfaceへの書き出し

- Tips
	- 3A Modes
		- AF, AE, AWの設定のこと
		- カメラデバイス起動時はオートフォーカス、自動露光、ホワイトバランスいずれも"STATE_INACTIVE"
	- CTS requirements
		- Android 5.0以降はCamera1, Camera2両方サポートしなさい

- まとめ
	- 多くの開発者は新しい体験を作りたい
		- 簡単を追求していくとCamera1 API
		- 手間のかかる部分をサンプルとしてまとめて作って公開、多分誰がよい抽象化実装を作ると流行りだす

	- Camera2 APIはCamera1 APIのrebase, rebuild
		- 近年のAndroid API（MediaCodec, BLE, NFCなど）は内部構造に深くアクセス出来るようになっており、その流れの中では自然
	
	- カメラという言葉には人を引き付ける沼っぽさがある

	

## Advanced Kotlin for Android - @ngsw_taro

### What is Kotlin
- target JVM, Javascript, Android
- developed by JetBrains
- Statically typed
- Object-oriented
- Modern grammar & features
- The so-called "Better Java"

```
package sample
fun main(args: Array<String>) {
	"world".hello()
}
fun String.hello() {
	println("Hello, $this")
}
```

- 1.0 was released only a few days ago
- Some companies started to use Kotlin

### How to use Kotlin in Android projects
- start Kotlin in Android Projects
	- launch Android Studio
	- open "Preferences"
	- click "install JetBrains plugin..."
	- find "Kotlin" ...
	- Convert Java to Kotlin
	- add config for Kotlin to build.gradel (tools menu)  
```
apply plugin: 'com.android.application'
apply plugin: 'kotlin-android'
```
	- rename a directory "java" to "kotlin"
	- options
		- kotlin version to gradle.properties

- kaptを利用すればAptが使える

### Real world Android Kotlin
- Extensions (拡張関数)
- http://goo.gl/Ec1Gpi
- delegate other ojects to property access

- Kotter Knife
	- View binding library for Kotlin
	- developed by Jake Wharton
	- use delegated properties

- Nullable

```
val s1: String = null	// NG
val s2: String? = null	// OK
s2.toUpperCase()			// NG
if(s2 != null)
	s2.toUpperCase()		// OK
s2?.toUpperCase()			// OK (s2がnullだったらnullが返される)
```

- let is useful, but if here are multiple nullable...
- use if expression
- When foo, bar, baz are "var" properties...
	- Answer1: early returns  

	```
	fun method() {
		val foo = foo ?: return
		val bar = bar ?: return
		val baz = baz ?: return
		execute(foo, bar, baz)
	}
	```

	- Answer2: early returns + "run"

	```
	fun method() {
		run {
			val foo = foo ?* return@run
			val bar = bar ?: return@run
			val baz = baz ?: return@run
			execute(foo, bar, baz)
		}
		Log.d(TAG, "done!!")
	}
	```

### Offensive Kotlin
- Extensions in a interface
- RxAndroid + RxLifecycle

```
apiClient.findArticle(id)
	.compose(bindToLifecycle<Article>())	// bindToLifecycleの拡張関数を作ってしまえばいい
	.observeOn(AndroidSchedulers.main())
	.subscribe {
		articleView.article = it
	}
```

- Extensions in a interface which has abstract methods
	- Can such a function be defined?

	```
	createIntent(this)
		...
		.startActivity()
	```
	```
	interface IntentFeature {
		fun startActivity(intent: Intent)
		fun Intent.startActivity() {
			startActivity(this)
		}
	}
	```

- Double context extension
	- Without interfaces version

	```
	// provide a extension property
	val Activity.startActivity: Intent.()->Unit
	get() = {
		intent -> startActivity(intent)
	}
	```

### Sumary
- Kotlin is pragmatic language for Android
- The time has come!
- Getting started is eash
- Extensions & scope functions are your fiends
- It's easy to deal with nullable
- Interfaces make extensions more powerful
- "Double context extensions", my idea


## 既存のAndroidプロジェクトにKotlinを導入した話 - @boohbah

### Kotlin導入経緯、実記録
- そもそもJavaのコードに不満
	- ボイラープレートが多い
	- Null安全ではない
	- 型推論されない
	- RxJavaとかで無名クラスつらい
- プロジェクトメンバがすでにkotlinを使いはじめていた

- 導入時に増加するapkのサイズは823KB (1.0.0現在)
- メンバーの反応
	- はじめはKotlinに及び腰
	- ついつい慣れたJavaで書いてしまう
	- レビューに時間がかかる

- 推進力
	- 個人の興味
		- 魅力に気づくと早い
		- m13でsealed class導入でやる気になった

	- レビューによる知識の共有
		- Kotlinの便利な機能を知る -> さらに興味が出てくる

	- iOSエンジニアからも受けが良い
		- Swiftに似ているのでiOSエンジニアでもレビューしやすい
		- 実装の知見をAndroid / iOSで共有出来る

### 使ってよかった所
- Java: 160 lines / file
- Kotlin: 76 lines / file

- 圧倒的な効率と安全性
- コードレビューが効率的
	- 作りこむ機能に対してコード量が少ない
	- ボイラープレートが少ないので、コード上の読むべき箇所が分かりやすい
	- コード上の匂いのする場所が浮き彫りになりやすくなる
		- なぜvarを使ってるのか？
		- Single expressionで書けないメソッドは？
		- !!を使っている箇所

### 大変だったこと
- ある程度メジャーなバージョンアップ後に、アプリ起動出来なかったりした
- いきなりProguardでエラー発生
- Snapshotバージョン指定の問題
	- バージョンにSNAPSHOT指定されている場合、同じバージョンでも異なるライブラリがリリース可能
	- 取得する側では常に最新のライブラリを取得する

- JitPack
	- JVM / Androidライブラリの特定のコミットを取得して、jarをビルドして配布してくれるサービス

- ハマったライブラリ
	- kotterknife
	- fragmentで使おうとすると...

	```
	override fun onCreate(savedInstanState: Bundle?) {
		retainInstance = true	// 画面回転時にはFragmentインスタンスは開放されずにViewが再生成される
	}
	```
	viewが再生成されても、再生成前のViewが残る

	- kapt
		- kotlinのソースに付与されたアノテーションを解釈する
		- DataBindingライブラリとの相性が悪く導入出来ていない
		- いまのところAnnotationで生成されたクラスへの参照はJavaからしか参照出来ない

### Java環境と上手に共存するtips
- Kotlinは100%Java互換
- Kotlinのコードは全てJavaから参照することが出来る
- JavaからもKotlin参照可

- KotlinコードをJavaから参照する
	- @JvmField - fieldに直接アクセス可能(public)
	- @file:JvmName() - 拡張関数などをUtilクラス経由で参照  
	`e.g) @file:JvmName("StringUtils")`
	
- Null安全とJava
	- [kotlin] notNullなパラメータにnullを代入するとコンパイルエラー
	- kotlin関連のcrash原因トップ：non-nullで指定された変数がnull
	- 実はJavaから渡された変数
		- getString()でnullを返す
		- `String!`として定義される　(StringとしてもString?としても可能)
		- `@Nullable` / `@NotNull` アノテーションをJavaのコードに記述する
		- @Nullableアノテーションを付けることで、KotlinからNonNullなプロパティで受けようとするとコンパイルエラー
		- ただし、Javaでは`@NonNull`つけてもエラーにはならないので注意

### まとめ
- 大変だったことのほとんどはバージョンアップに伴う問題
- 今Javaのプロジェクトをやっている人でも安心してKotlinを導入出来る


## Build Your Custom Observable/Operator - @hydrakecat
- speakerdec.com/hkurokawa/operator
- github.com/hkurokawa/rxhearby

### When you need custom Observable/Operator?
- Retrofit, RxBinding

### Nearby Messaging API
- Subscribe messages from other Android devices
	- Modelled as Observable
- Publish messages to other Android devices
	- Modelled as Operator

### Why Operator?
- When and how do you want a message is published?
	- publish when user clicks a button
	- publish when the app loads data from local DB or a server

- Why don't you handle such trigger as an Observable?

### Publishing a message
- Trigger Events (ex. button click)
	- Message Published Events (operator)

### What is Observable?, What is Operator?
- Obseravabe is something to emit a sequence of events to the given Subscriber
	- From impl points of view, we create an OnSubscribe instead of Observable itself

	```
	Observable.create(new OnSubscribe() {...})
	```
	
- Operator converts an Observable to another Observable
	- From implementation points of view, we implement a method to return a subscriber from the given subscriber

`Subscriber is the core of RxJava`

- OnSubscribe Example: range
- Operator Example: map

### How Operator works
- Operator defines how to create a new parent subscriber from the given child subscriber
- When subscribed, it invokes its onSubscribe with that new parent subscriber
- When the operators are chained, the onSubscribe invocations are also chained from child to parent
- The onNext invocations are chained from ...

### MessageSubscribeOnSubscribe
```
Nearby.Messages
	.subscribe(apiClient, listener)
	.setResultCallback(callback);
apiClient.connect();
```
```
Nearby.Message
	.subscribe(apiClient, new MessageListener() {
	})
	.setResultCallback(status -> {
	});
api.client.connect();
```

### Takeaways
- Basically do not do anything until it is subscribed
- Make sure any resources is released when unsubscribed
- To make it back-pressure aware, use Subscriber#setProducer()
- The thread of OnSubscribe#call() can be specified with subscribeOn() operator
- There is a contract See http://reactivex.io/documentation/contract.html

### Summary
- Subscriber is the core of RxJava
- Custom Observable is pretty easy to create
- Custom Operator is a bit more hard
	- Take care of subscriptions and back pressure
- Read "RxJava Advanced"
	- Pitfalls of operator implementations (part 1)


## 5年続く「はてなブックマーク」アプリを継続開発する技術 - @nobuoka

### 歩み
- 2011-02-04 最初のリリース
	- API level 4+ 対応
	- 最新のAndroidは2.3という時代
- 2015年からエンジニア2(+1)人体制
	- 大きな機能追加や変更が可能に

- 長く開発しているアプリで遭遇する問題
	- 機能追加、変更時に既存の設計では対応出来ない
	- Androidプラットフォームの変化への追従

### ソフトウェアテスト
- Instrumented tests
- Local unit tests (gradle plugin 1.1より)

- テストは開発を助けてくれる
	- バグの早期発見
	- テストしやすく　→　より良い設計

### B!アプリ開発とテスト
-  標準のテストツールをベースに
	- Testing Concepts (Android Developers)
	- AndroidJUnitRunner, Espresso
- Test用のビルドタイプを用意
	- Build Config / Proguard / テスト用コード

### 目的を意識してテストを書く
- あらゆる状況／動作をテストをするのは困難
- 手動での動作確認では発見しづらい項目の検査。スクリーンビューの記録とか
- 将来変更するときに見逃しそうな部分
- 複雑な処理が期待通りに動くか
- 外部とのやり取り

### テストを自動で実行する
- 手動だと面倒、テストに落ちるのに気づくのが送れる
- jenkins, Android SDKのエミュレータ、SDK セットアップ `sdk-manager-plugin`

### テスト結果のフィードバック
- 目に入る場所にフィードバックする
- Slackのチャンネル、GHEのPull Requestなど

### 最近進めていること
- JenkinsのPipeline pluginの利用
- ジョブの処理をGroovy のDSLで記述　→　柔軟に書きやすく
- Androidエミュレータの起動・終了をGradleタスクに　→　Jenkins依存少なく

### リリースの流れ
- 手動だとミスが起こりがち。アップロードすべきパッケージを間違う
- Gradle
	- apk作成、GHE"リリース"作成＆アップロード
	- 将来的にはGoogle Play Storeへも
- CIサーバ上で実行

### 開発フロー
- Trello, Slack, GHE, Jenkins
- Git flow
- レビューされやすいように適切な規模(数100行)、変更目的を明確に(複数の変更混ぜない)したPR

### リファクタリング
- 機能追加、変更前に必要なリファクタリングを見極めづらい
- 他の変更とコンフリクトする
- リファクタリングと機能追加は分ける
	- 混ざるとレビュー出来ない
- 不必要なリファクタリングは行わない
- 小さな単位でリファクタリング

### Previewと大規模な新機能開発
- Preview版でのみ機能を有効（product flavor）
- 規模が大きい場合は有効

### メンテしやすいコードを生み出す体制
- コードレビューしよう
- 必要なリファクタ

### 古いAPIレベルをサポートする自前の実装
- Support Libraryの実装を参考に
- progressBarの色変更など
	- progressBarのサブクラスを作って対応
- elevation or Drawableで分岐

### アノテーションサポート
- Annotations Support Libraryを使おう
- @Nullable / @NonNull
- 各種リソース(@StringRes など)
- @MainThread

### Activity, Fragemnt
- 各コールバックメソッドで色々な処理
- 同じような処理が複数のActivity / Fragmentに存在
- Activity, Fragmentから処理を分離
- CallbacksAppComponents
	- 自作ライブラリ。
	- ActivityやFragmentのベースクラスを提供

### 複雑な処理はライブラリ
- 複雑な機能は2つに分けて考える
	- 機能に特化した部分
	- 汎用的で複雑な部分
- 複雑な処理はライブラリに押し込んでしまう
- アプリケーションコードは単にライブラリを使うだけ

### まとめ
- コード変更を行いやすく・コード品質を高める	- ソフトウェアテスト（自動化・フィードバック）
	- リファクタリング（機能開発とは分ける）
	- コードレビュー
	- アプリケーションの設計・実装

- さらに自動化
	- Gradleのタスクを書くところからはじめよう
