## HTML のサンプルコンテンツリンク集
組込機器で動かすことを想定した書き方と内容のサンプルで公開されているものは見つからないので作ります。

* [デモコンテンツ検討開始時のスライド](http://www.slideshare.net/dynamis/demo-for-gecko-embedded)
* [デモコンテンツ作成関連 Issues](https://github.com/mozilla-japan/gecko-embedded/milestone/1)

それができるまでは以下のサンプルコンテンツや要素技術の動作確認ができるコンテンツを参考までに。

### サンプルコンテンツ

* [Flux Slider](http://www.joelambert.co.uk/flux/)
  * 2D/3D Transform でスライドをめくる処理のサンプル
* **[HTML5 Video Effect](http://www.adobe.com/inspire-apps/video_effects_part2_examples-1113/examples_part2.html)**
  * HTML5 動画の再生＋Transform などを行うビデオデモ
* [**HackerNews7**](http://guillaumebiton.github.io/HackerNews7/)
  * Framework7 を利用したニュースビューア。シンプルな UI 遷移例
* [**Topeka - Quiz App**](https://polymer-topeka.appspot.com/)
  * Polymer を利用したサンプルアプリ。ズームインアウトの UI 遷移例。キー入力必須なので注意
* [Material Interaction](http://material.cmiscm.com/)
  * Polymer を利用したサンプル。

* [HMI Project](http://www.hmi-project.com/) by [HMI Logic](http://www.hmi-logic.com/?lang=de)
  * ドイツの組込機器向けデザイン会社で HTML5 によるユーザインターフェイスで [iF DESIGN AWARD 2015](http://ifworlddesignguide.com/search?q=hmi#/pages/page/entry/177271-kamcos-20) などを授賞しているもののサンプルデモが公開されている。コントローラの拡大時にはかなり広範囲にリペイントするため重たいなど、低スペック組込機器向けの実装ではない。
  * [**HMI System Showcase Demo**](http://demo.hmi-project.com/system/) - [Video-Screencast](https://player.vimeo.com/video/122581864)

* [Home Assistant](https://home-assistant.io/)
  * Python 3 で書かれた OSS のホームオートメーションプラットフォーム。読み込みが重たい。
  * [**Home Assistant Demo**](https://home-assistant.io/demo/)

* [OAS (Open Automation Software) Web HMI](https://www.openautomationsoftware.com/products/hmi-scada-for-web/web-hmi/)
  * [Live Demo](http://www.opcweb.com/)
  * デザイン的には結構古典的な組み込みデバイス向けなので参考程度

* [20 Things I learned About Browser and the Web](http://www.20thingsilearned.com/ja-JP/home)
  * 絵本的なコンテンツサンプル
  * ページめくり効果は CSS Transitions/Animations ではなく Canvas で描いている。

### 単体技術デモ
#### CSS Transitions & Animations
組込機器で使われるアニメーション処理で一番大事になる技術。GPU アクセラレーション (特に Composition) の効果が特に大きく表れる。

* **[Pure CSS Slides](http://ondras.zarovi.cz/demos/nojs/)**
  * 回転や平行移動を見やすい形で使っているので比較用に便利
  * [:target 疑似クラス](https://developer.mozilla.org/ja/docs/Web/CSS/:target) を使ってクリックすると #anchor が切り替わり適用対象のスタイルが変化し各要素 (ページ) の Transition が発生するようにしている (ついでに :hover とかも)
* [WWDC 2015 Logo](https://cssanimation.rocks/demo/wwdc15/)
* [Pure CSS transition effects for off-canvas views](http://mac81.github.io/pure-drawer/)
* [Animation on Compositor thread demo](http://dbaron.org/log/20150916-compositor-animations-smoothness-demo)
  * 裏で重たい JS を動かしつつ試すサンプル
  * ref: http://dbaron.org/log/20150916-compositor-animations
* [Dozing Bird](http://codepen.io/pmk/full/ByXOOq)
* [Swiper](http://idangero.us/swiper/demos/)
* [Star Wars: The Force Awakens in CSS](http://codepen.io/donovanh/full/pJzwEw/)

#### CSS 3D Transform
* [Carousel](https://desandro.github.io/3dtransforms/examples/carousel-02-dynamic.html)
* [Flux Slider](http://www.joelambert.co.uk/flux/)
* [A sphere built with CSS 3D transforms](http://paulrhayes.com/experiments/sphere/)
* [Webflow - 3D Transform](http://3d-transforms.webflow.com/)
* [CSS 3D Earth](http://www.edankwan.com/lab/css3dEarth)
* [CSS 3D Clouds](https://www.clicktorelease.com/code/css3dclouds/)
* [CSS scroll effects](http://lab.hakim.se/scroll-effects/)
  * サンプルをスクロールするためには、各サンプルをクリックしてから上下キーで操作

#### Multimedia

* GUIMark3 - ビデオコーデックテスト用
  * http://www.craftymind.com/factory/guimark3/video/
  * http://www.craftymind.com/factory/guimark3/video/html5_360p_base.html
  * http://www.craftymind.com/factory/guimark3/video/html5_480p_base.html
  * http://www.craftymind.com/factory/guimark3/video/html5_720p_base.html
  * http://www.craftymind.com/factory/guimark3/video/html5_720p_high.html

* **[HTML5 Video Destruction (Video x Canvas)](http://craftymind.com/factory/html5video/CanvasVideo.html)**
  * 640x360 Ogg Video を Canvas でタイル状に分割表示、クリックでタイルを散らすことが出来るデモ

* **[HTML5 Video Effect](http://www.adobe.com/inspire-apps/video_effects_part2_examples-1113/examples_part2.html)**
  * ビデオを動かしたり変形させたり、CSS の効果と組み合わせられるデモ。あと CSS Filter があればなお良いが…

* JavaScript Piano - Audio 再生の反応性テストに
  * http://mrcoles.com/piano/

#### Web フォント
... フォントのデモも ...

#### WebRTC


#### WebGL
以下、ほぼ PC 向けのでもばかりで重たいが参考になりそうなモノを取捨選択していく

* MDN - [Web GL テクノロジーデモ](https://developer.mozilla.org/ja/docs/Web/Demos_of_open_web_technologies)
  * 
* [WebGL Samples](http://webglsamples.org/)
  * [WebGL Aauarium](http://webglsamples.org/aquarium/aquarium.html) - Web 伝統の水槽デモ
  * [Dynamic Cubemap](http://webglsamples.org/dynamic-cubemap/dynamic-cubemap.html)
  * [WebGL field](http://webglsamples.org/field/field.html)
* [PlayCanvas](https://playcanvas.com/explore) - スマホゲームなどで使われること多く mozilla も支援・採用してるフレームワーク
  * [TANK](https://tanx.playcanvas.com/?u=AiJQRoUJImhbENDP)
  * [SWOOP](https://playcanv.as/p/JtL2iqIH/)
* [Philo GL](http://www.senchalabs.org/philogl/demos.html) - WebGL のビジュアライゼーションフレームワーク
  * [WebGL Globe](https://www.chromeexperiments.com/globe)
    * [World Population](http://globe.chromeexperiments.com/) - これくらいが動くと格好いい
  * [GitHub リポジトリ](https://github.com/senchalabs/philogl)
* [Reflective Ball](http://lab.aerotwist.com/webgl/reactive-ball/)
* [Bookcase](http://bookcase.chromeexperiments.com/)
* [Jenga](http://chandlerprall.github.io/Physijs/examples/jenga.html)
* [Mother Earth](http://oos.moxiecode.com/js_webgl/world/)

### UI フレームワーク
多くは PC やスマホ向けのフレームワークで組み込み系には重たすぎることが点には注意

#### [Polymer](https://www.polymer-project.org/)
「スマホのような動作」を再現したい場合には Material Design の Polymer が便利

* デモコンテンツ
  * [**Topeka - Quiz App**](https://polymer-topeka.appspot.com/) - [GitHub](https://github.com/Polymer/topeka)
    * シンプルで非常に分かりやすい。
  * [**Polymer Shop Demo**](https://shop.polymer-project.org/)

* [Build with Polymer - Polymer 採用コンテンツ集](https://builtwithpolymer.org/)
  * [Daily Stock Forecast](http://1.daily-stock-forecast.appspot.com/)
  * [Polymer Mail (need Gmail sign-in)](https://poly-mail.appspot.com/)
  * [Polymer Element Cagalog](https://elements.polymer-project.org/)

#### Material Design Samples
* [Inbox by Gmail](https://www.google.com/inbox/)
  * Material Design で作られたサイトの例として

* [Material Interaction](http://material.cmiscm.com/)
  * Material Design のフルページデモ
  * コンテンツ感の遷移は CSS Transitions/Animations で、個別のコンテンツは Canvas で描いている。

* デバイスフォームファクタ別の Material Design について
  * [Android Phone & Tablets](https://developer.android.com/design/handhelds/)
  * [Android Wear](https://developer.android.com/design/wear/)
  * [Android TV](https://developer.android.com/design/tv/)
  * [Android Auto](https://developer.android.com/design/auto/)

#### [Ionic](http://ionicframework.com)
Angular JS ベースのフレームワーク。Cordova のように Android/iOS 向けアプリ作成が主用途のようだが Web アプリ作成も対象。

* サンプルアプリ
  * [Pocket Guide](http://ashpocketguides.hematology.org/#/app/home)
  * [Qiita の新着投稿表示デモ](http://hkusu.github.io/ionic-website-demo/dist/#/main/top)
    * [ionic でリッチなモバイルWEBサイトを実現する](http://qiita.com/hkusu/items/528b906320305b1f5be4)

#### [Framework7](http://framework7.io/)
Android/iOS のハイブリッドモバイルアプリ向けフレームワーク

* [Demo Apps](http://framework7.io/apps/)
  * [HackerNews7](http://guillaumebiton.github.io/HackerNews7/)
  * [Contacts7-MVC](http://framework7.io/apps/Framework7-Contacts7-MVC/)
  * [Bug Reporter7](http://framework7.io/apps/Bug-Reporter7/)

#### [Onsen UI](https://ja.onsen.io/)
Monaca チームによるハイブリッドアプリ向けフレームワーク

* サンプル
  * [花王 カタログ](http://hkusu.github.io/gp-kao-catalog/)

#### ...
ほかにもいろいろあるフレームワーク...

ダメ絶対: アニメーションを JavaScript の setTimeout とかでやってしまう古典的フレームワークやライブラリ

### グラフィックスライブラリ
#### Processing.js
* Circle 
  * http://haptic-data.com/toxiclibsjs/examples/circle3-points
* Polar Unravel
  * http://haptic-data.com/toxiclibsjs/examples/polar-unravel
* my life aquatic (NOTE: 音楽あり)
  * http://mylifeaquatic.herokuapp.com/

#### D3.js
* Collision Detection
  * http://bl.ocks.org/mbostock/3231298
* The Wealth & Health of Nations
  * https://bost.ocks.org/mike/nations/
* Chord Diagram
  * http://bl.ocks.org/mbostock/1046712

#### Raphaël (SVG)
* Image Rotation
  * http://dmitrybaranovskiy.github.io/raphael/image-rotation.html
* Chart
  * http://dmitrybaranovskiy.github.io/raphael/chart.html
* Clock
  * http://dmitrybaranovskiy.github.io/raphael/polar-clock.html
* Gear
  * http://dmitrybaranovskiy.github.io/raphael/gear.html

#### Vis.js
* Group 2D
  * http://visjs.org/examples/graph2d/03_groups.html
* Graph 2D
  * http://visjs.org/examples/graph2d/08_performance.html
* Network Groups
  * http://visjs.org/examples/network/nodeStyles/groups.html

### ベンチマーク
#### JavaScript ベンチマーク
JavaScript 単体の速度はそんなに重要じゃないと思うが一応。レシピが公開されている Chromium 40 の結果との比較も参考までに。応答のないスクリプトのダイアログが出てしまう場合は dom.max_script_run_time の設定を変更しておく。

* [SunSpider (Smaller is Faster)](https://www2.webkit.org/perf/sunspider/sunspider.html)
  * Firefox 45 (aarch32) on Dragon Board 410c: 1336.9ms
    * 参考: Firefox 38 for Android on Dragon Board 410c (デフォルトビルド): 1239.0ms
    * 参考: Chromium 56 for Android (aarch64) on Dragon Board 410c: 1716.1ms
  * Firefox 45 on SABRE: 1873.9ms
  * Chromium 40 on SABRE: 2424.9ms
* [Octan 2.0 (Higher is better)](http://chromium.github.io/octane/) - ([Project Page](https://developers.google.com/octane/))
  * Firefox 45 (aarch32) on Dragon Board 410c: 2830
    * 参考: Chromium 56 for Android (aarch64) on Dragon Board 410c: 2672
* [Octan (Higher is better, Obsolete)](http://octane-benchmark.googlecode.com/svn/latest/index.html)
  * Firefox 45 on SABRE: 2325
  * Chromium 40 on SABRE: CRASH
* [Kraken (Smaller is Better)](http://krakenbenchmark.mozilla.org/)
  * Firefox 45 (aarch32) on Dragon Board 410c: 13031.2ms
  * Firefox 45 on SABRE: 16920.9ms
  * Chromium 40 on SABRE: 17495.6ms
* [MotionMark](http://browserbench.org/MotionMark/)
  * Firefox 45 (aarch32) on Dragon Board 410c: 
    * 参考: Firefox 38 for Android on Dragon Board 410c (デフォルトビルド):
* [Speedometer](http://browserbench.org/Speedometer/)
  * Firefox 45 (aarch32) on Dragon Board 410c: 
    * 参考: Firefox 38 for Android on Dragon Board 410c (デフォルトビルド):
* [JetStream](http://browserbench.org/JetStream/)
  * Firefox 45 (aarch32) on Dragon Board 410c: 18.464
    * 参考: Firefox 38 for Android on Dragon Board 410c (デフォルトビルド):

#### asm.js ベンチマーク
重たい数値演算も JS 側でやる場合はこのあたりのパフォーマンスも重要になる

* MASSIVE
  * http://kripken.github.io/Massive/

### GUIMark3 (Canvas 系ベンチマーク)
ゲーム的なコンテンツを作る場合じゃない限り重要性は高くないが、Canvas の描画安定性確認にも便利。

* [GUIMark3](http://www.craftymind.com/guimark3/)
  * [GUIMark3 HTML5 Bitmap](http://www.craftymind.com/factory/guimark3/bitmap/GM3_JS_Bitmap.html)
    * Firefox 45 (aarch32) on Dragon Board 410c: 19.03fps
  * [GUIMark3 HTML5 Bitmap Cache](http://www.craftymind.com/factory/guimark3/bitmap/GM3_JS_Bitmap_cache.html)
    * Firefox 45 (aarch32) on Dragon Board 410c: 20.05fps
  * [GUIMark3 Vector](http://www.craftymind.com/factory/guimark3/vector/GM3_JS_Vector.html)
    * Firefox 45 (aarch32) on Dragon Board 410c: 6.36fps
  * [GUIMark3 Compute (Canvas)](http://www.craftymind.com/factory/guimark3/compute/GM3_JS_Compute.html)
    * Firefox 45 (aarch32) on Dragon Board 410c: 19.17fps

#### HTML5test (参考)
* [HTML5 test](http://html5test.com/)
  * 一般的な PC 版でのスコア例 (組み込みボードでは一部 API が動かなかったりするとスコアが低くなる):
  * Firefox 45 = 456
  * Firefox 40 = 429
  * Chromium 50 = 489
  * Chromium 40 = 456
  * Edge 13 = 433
  * Edge 12 = 377
  * IE 11 = 312
  * Safari 9.1 = 370
  * Safari 9.0 = 360

### B2G について
Firefox ブラウザではなく B2G OS のビルドとすればスマホやテレビのホーム画面や設定画面 (Gaia) をデモに使うことも可能。その場合には以下の点に注意。B2G OS 自体がアーキテクチャや UI 変更の過渡期にあたるバージョンをベースにしているため製品として安定した UI を使ってのデモにはならない。

* ホームボタン
  * Gaia は画面下からのスクロールでホームボタンの代わり
  * ホームボタン無しでは長押しできず、アプリ切り替え画面に遷移できない
* ウィンドウ管理
  * 画面端から左右スワイプでウィンドウの切替が正常動作しない？