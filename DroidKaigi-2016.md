
## Master of Canvas - @amyu_san
- WaveSweipeRefreshLayout  
Path#cubicTo  
TypeEvaluator  
Interpolator
- BeerSwipeRefreshLayout  
Path#op
- ColoringLoading  
TextMorphingView

### Path#cubicTo
`public void cubicTo(float x1, float y1, floatx2, float y2, float x3, floaty3)`

### TypeEvaluator
- ArgbEvaluator
- RectEvaluator
- PointFEvaluator

### Interpolator
- アニメーションの変化率を計算
- mac app - Grapher
- タテヨコ伸縮のinterpolator

### Path#op
- Added in API level 19
- 演算によって表示する箇所が違う

### ColoringLoading, TextMorphingView
- ExtendScript Toolkit 

### Extra
- https://github.com/amyu/Pikasan


## Flugments: Why, How, and What For?

### Why
- Smaller View Controllers
- Responsible UI & Logic Components
	- Address device fragmentation

### How do they work?

### Static vs Dynamic
- xml or java

### Destruction
- setRetainInstance(true)
	- Retain this fragment across configration changes.

### Speicfying Layouts Based on ScreenPortrait
- Tabletの場合、activityLayoutに2fragment配置

#### Determining Which Layout to Display
- layout.xmlをsw600dpなどで分ける
- 端末大きさ別のxmlにidを定義し、nullかどうかを判定し、twoPainかどうか

### DialogFragment
- Two ways
	- @Override onCreateView
	- @Override onCreateDialog

#### Dismissing a DialogFragment
#### Communicating with the Parent Activity
- create interface

### extra
- github.com/kenodoggy
- @kenodoggy


## Android Dev Tools Knowledge - @operandoOS

### study
- shinobu.apk
- まったりAndroid Framework Code Reading

### 便利なコマンド
#### adb
- `brew install android-sdk`
- adb-peco
	- 複数のAndroid端末を同時繋いでる時に便利
	- alias adb='adbp'
- input text
	- 入力が楽に出来る
	- `adb shell input text droidkaigi`
	- フォーム入力など
- dumpsys
	- dump system services status
	- `adb shell dumpsys | grep "DUMP OF SERVICE"`
	- Activityの状態をDump出来る
	- `adb shell dumpsys activity top`
	- `adb shell dumpsys activity ~ grep -B 1 "Run #[0-9]*:"`
	- `adb shell dumpsys activity activities | grep apk`
	- Viewの階層や、attachしているFragmentなどが見れる
- Settings
	- 設定にどんな値が入ってるか確認できる
	- `adb shell settings list [system/global/secure]`
- screenrecord
	- 画面録画機能、fpsも見れるoptionがある
	- `adb shell screenrecord /adcard/launch.mp4`
- Systrace
	- システムのパフォーマンスを見る
	- generate an HTML report
	- http://developer.android.com/intl/ja/tools/help
	- `python systrace.py`
	- /sdk/platform-tools/systrace
- atrace
	- atrace = Android System Trace
	- `adb shell atrace --async_start -a com.kouzoh.mercari -c -b 16000 res`
	- `adb shell atrace --async_stop -a com.kouzoh.mercari -c -b 16000 res`
- Android-Command-Note
	- https://github.com/operando/Android-Commando-Note
	- https://github.com/cesards/AndroidShell

#### gradle plugin
- dexcount-gradle-plugin
	- https://github.com/KeepSafe/dexcount-gradle-plugin
- gradle-versions-plugin
	- 使っているライブラリにあtらしいバージョンがあるかどうかをチェック出来る
	- https://github.com/ben-manes/gradle-versions-plugin
- build-time-tracker-plugin
	- build時間をトラックしてくれる
	- https://github.com/passy/build-time-tracker-plugin
- gradle-slack-plugin
	- タスクが終わったらSlackに通知してくれる
	- https://github.com/Mindera/gradle-slack-plugin
- gradle-android-command-plugin
	- gradleでpreference削除など色々出来る
	- https://github.com/novoda/gradle-android-command-plugin
- gradle-android-ribbonizer-plugin
	- https://github.com/gfx/gradle-android-ribbonizer-plugin
	- アイコンにdebugってラベルを入れてくれる

#### Android Studio Plugin
- AndroidWiFiADB
- ADB Idea
	- pbreault/adb-idea
- Android-DPI-Calculator
	- 各サイズの計算してくれる
- android-parcelable-intellij-plugin
- AdbCommander for Android
	- adbのコマンドをGUIで簡易に送れる
	- plugins.jetblains.com/plugin/7578
- Genymotion
- eventbus3-intellij-plugin
	- https://github.com/kgmyshin/eventbus-inttelij-plugin
- android-postfix-plugin
	- https://github.com/takahirom/android-potfix-plugin_
- Android File Grouping Plugin
- Google Developers color scheme
	- https://github.com/LouisCAD/GoogleDevelopersColorScheme

#### etc
- androidtool-mac
	- emulatorのscreenshotやrecording、optionつければgifも作ってくれる！
- vysor
	- Chrome plugin
- Android SDK Search
	- ad+[tab]ですぐ検索
- DPI Calculator
- Android Resource Navigator
- Material Terminal
	- アプリ。アプリ内でshell立ち上げて実行できる
- materialdoc.com
	- Material Design化するときに便利
- DesignOverlay
	- Material Design化するときに便利、神！
	- github.com/Manabu-GT/

### どこで情報集める？
- コードを読む
- Google+
- Twitter
- GitHub
- etc...

### まとめ
- 色々なツールを知って使って欲しい



## Dagger2とRealmを利用したモダンな開発 - 北村 涼(@experopero)

### フレームワークからロジックを切り離す
- Android SDKが提供する、アプリや画面のライフサイクル
- ロジックはどこに書くか
	- Activity, Fragmentに書くのはNG
	- ロジックを抽象化して切り出す
	- ~Controller, ~Mangerなど、ロジック担当クラスを作る
	- 利用する外部で生成、管理。依存させない。DI？
- RoboGuice?, Dagger?, Dagger2?
	- 速度にAdvantage
- Dagger2
	- コンパイル時に依存解決
	- 実行中のパフォーマンスに影響しない
	- デバッグでコードを追いやすい
	- Module, Component, 階層構造を持たせて役割を分担も可
	- Componentの分け方。ActivityやFragment毎に分ける？数が増えすぎ
	- 役割ごとに分ける。階層構造を作って細分化
	- SubComponent

### 永続化
- WebAPIからのレスポンスを永続化
	- オフライン用のキャッシュデータのため
	- ActivityやFragmentの再生成時に復帰するため
- SQLite, Realmを使う
- SQLite
	- 安心感
	- 自力で書くのはめんどくさい
	- ORM使う？使いやすさ、速さ、安定、将来性…
- Realm
	- 開発が活発
	- SQLiteのような面倒なことをしなくて良い
- Realmを使う
	- iOSアプリ共通のモデルを持ちたいため
	- 開発活発だから、何かあっても対処されるであろう
	- Activity生成時に引く
	- すぐさまRealmResultsを得る
	- 正しく復元するためにも使う
	- AdapterにRealmResultを渡す。変更があったら更新する。attach, detach時
	- Activity間のデータ受け渡し。RealmのIDを渡すことにしてしまう
	- RealmをDaggerでスレッド毎にinject
		- 他のスレッドで使えない。
		- しかしInjectはonCreate()で行いたい
		- 別スレッドが欲しい時にInjectする仕組みが必要
	- Dagger2のProviderを使う
		- Realmを提供するProviderをもらう

### サーバ再度と並行した開発
- APIが必ず先行するとは限らない
- ダミーデータをアプリで持つか？
	- ApIに変更あった時に面倒。iOS側も同時に変更する必要が出てくる
- Stub Server
	- ダミーのレスポンス返すサーバを作る
	- APISchema(バリデータとして利用)
- テストでもStubServerを使う
	- APIのサーバを直接叩く
	- ダミーデータ不要。変更にテストが気づく
- プロダクトチェック
	- 直接触らないと分からない（京都⇔東京）
	- BetaByCrashlytics + Jenkins + fastlane
	- jenkinsはmasterマージ時にBetaを飛ばす。スクリーンショットを取って簡易デザインチェック、Slack通知
	- fastlaneでGithub連携、Slack連携

### Q&A
- Realmに入れてるデータはメタデータくらい。大きいデータはファイルシステムなど別で管理。
- 先読みデータなどを保存したいためにActivityで生成されたRealmではなく、別Threadで管理されたinstanceを利用


## Androidの省電力について考える - 中西 良明(@chun_ryo)
- Android6.0の省電力についての理解
- Job Schedulerの良さ

### 電力使用量削減の歴史
#### 端末メーカによる独自対策
#### 通信キャリアによる指針
#### Googleの取り組み
- Fused Location Provider
	- アプリごとの位置情報取得が大きな影響を与えていたので、Google Play Servicesが仲介して抑制
- Sensor Batching(4.4以降)
	- できるだけCPUを動かさず、センサからの情報を取得
- JobSchedule (5.0以降)
	- 細かく条件設定が出来るジョブの遅延実行
	- e.g) 端末がアイドルモードなら実行しない。ネットワーク接続無し時は実行しない、など
- BatterySaver (5.0以降)
	- OS標準の省電力モード
	- 初期設定では、電池残量が少なくなると自動的に発動

### なぜ対応しない（出来ない）のか
- 旧OSバージョンも対応が必要
- 対応すると要求仕様を満たせない

### Android 6.0の省電力対策
- 省電力のために機能を提供
- 6.0からは強制的に電力消費を抑えよう。Doze, App Standby

#### Doze
- 画面OFF、静止状態、バッテリ動作が一定時間続いた時に、端末はDoze(居眠り)モードに入る
	- Doze中はアプリ動作に制限がかかる
	- Doze中 "maintenance window"という制限が解除されるタイミングがあり、その時には制限が解除される
- ネットワークアクセス停止
- Wake Lockを無視
- AlarmManagerの処理を遅延
- Wi-Fiスキャンなし
- 同期(sync adapter)の停止
- Job Schedulerの停止

#### Doze中のAlarm発火
- API Level 23の以下のAPIを利用することで、Doze中にもアラーム発火可能
	- setAndAllowWhileIdle()
	- setExactAndAllowWhileIdle()
	- 約10秒間、処理実行が許される
	- 15分毎にしか無理
- あまり推奨されることではないが、`setAlarmClock()`でセットされたアラームは通常どおりに発火する
	- そのアラーム発火の少し前にシステムはDozeを抜ける

#### Doze中のGCM
- Doze中通常のGCMはアプリには届かない
- 高優先度GCMはリアルタイム処理が要求される場合にのみ利用しなければならない
- 審査に影響するかは現時点では不明

#### Doze回避方法の影響まとめ
- AlarmManager.setAndAllowWhileIdle
- setExactAndAllowWhileIdle
- setAlarmClock - 影響が大きいので極力使用しない
- 高優先度GCM

#### App Standby
- アプリが一定期間明示的に利用されていない場合、そのアプリを"スタンバイ状態"に置く
	- 以下が無いと利用されてないと判定
		- 明示的にアプリ起動
		- アプリがフォアグラウンド状態になる
		- アプリが生成した通知をユーザが見る（開く）
- スタンバイ状態に置かれたアプリは、1日に1度しかネットワーク通信を実行できない

#### アプリをDoze / App Standbyの対象外にする方法
- ユーザに対して、ホワイトリスト登録を要求するシステムダイアログを出すことが出来る
- `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`のパーミッションを宣言
- 処理を呼び出す

#### ホワイトリスト登録が許可される条件
- インスタントメッセージ、チャット、呼び出し
	- GCM使用可。ホワイトリストNG
- 上記＋法人、VoIP
	- GCM使用不可。ホワイトリストOK
- タスク自動化アプリ

#### 潜在的Google Playリスク
- AlarManager#setAlarmClock()
	- 省電力強化のために利用チェックを行われる可能性
- 電力的に行儀の良いアプリ仕様を考える

#### AlarmManager or Job Scheduler
- Android 5.0以上限定なら基本的には`Job Scheduler`
	- バックグランド処理にリアルタイム性が必須のアプリはほぼ無い
	- 通信状態によるジョブの実行制御、端末再起動時にも設定したジョブを残すなどの豊富な設定が可能
	- PendingIntentを扱うよりも楽
- Android 5.0より前対応しないといけない場合
	- AlarmManagerを利用してもOK

#### JobService
- 実行するジョブはJobServiceを派生したクラスが行う

### まとめ
- Androidは諸湯電力のために改善を続けてきた
- 6.0で強制的な省電力を断行した
- アプリ開発者は今後省電力を強く意識したアプリ開発を求められる

### 補足
#### Dozeの動作確認方法
- adbを用いて端末を強制的にDozeモードにすることが可能  
	`adb shell dumpsys battery unplug`  
	`adb shell dumpsys deviceidle step`  
	何度かIDLEが表示されるまで呼び出す  
	以降、stepするごとにIDLE/IDLE_MAINTENANCEに変化させられるので、maintenance windowの動作確認も可能  
	`adb shell dumpsys battery reset` で、電源接続状態に戻す

#### App Standbyのテスト方法
- `adb shell am set-active <packageName> true`
- `adb shell am set-inactive <packageName> false`
- `adb shell dumpsys battery reset`


## 実践！Android Studio プラグイン開発 - @konifar
- Taptrip (250カ国 / 500万人が利用)
- android-material-icon-generator

### プラグイン開発の特徴
- Intellij
- 画面まわりがSwing。Java6

### 覚えておくべきクラスと役割
- AnActionEvent
	- Actionに関連する情報を取得できるクラス
- Project
	- プロジェクトの情報を取得出来る
- Editor
	- エディタ内の情報を取得出来る
- Document
	- エディタ内のテキスト取得、エディタ内の変更を検知、など
- PsiFile
	- Program Structure Interface File
	- ファイルの抽象クラス
	- プロジェクト内のファイルの情報取得

### UIの実装
- Dialog
- Editor Hint
- Notification
- File Chooser

### 悩んだ時の調べ方
- 公開されているコードを読むのが早い
- Android Studio Plugin Repository のサイトを参照
- intellij-sdk-docs
	- intellijがサンプルを用意
- android-parcelable-intellij-plugin
	- ダイアログ表示やコード生成、ファイル更新など実装方法が詰まっている
- android-drawable-importer-intellij-plugin
	- アイコンをプロジェクトのdpiディレクトリに簡単に配置
	- リソースファイルの読み込みや、Http通信などの実装が詰まっている
- adb-idea
	- adbコマンドをAndroid Studio上から簡単に実行できるようにするプラグイン
	- ダイアログ表示や、プラグインからターミナルコマンドを叩く方法が詰まっている
- Android Studio Code
	- Android Studio自体のコードを読む
	- コマンドやバージョン指定は、Android Tools Project SiteページのBuild Overviewを参考に
	- tools.android.com/build

### まとめ
- ProjectやEditorなどのクラスは覚える
- UIもDialogもNotificationも用意されている
- 似たコードを読む
- Intellij Plugin勉強会も開催中
