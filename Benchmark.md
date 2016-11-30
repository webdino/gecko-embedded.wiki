## ベンチマーク
組込機器の動作環境として適切なベンチマークではないが、パソコンやスマホ向けのベンチマークなどを参考までに。

### JavaScript ベンチマーク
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
* [JetStream](http://browserbench.org/JetStream/)
  * Firefox 45 (aarch32) on Dragon Board 410c: 18.464
    * 参考: Firefox 38 for Android on Dragon Board 410c (デフォルトビルド):

### DOM ベンチマーク
* [Speedometer](http://browserbench.org/Speedometer/) 
  * Firefox 45 (aarch32) on Dragon Board 410c: 
    * 参考: Firefox 38 for Android on Dragon Board 410c (デフォルトビルド):

### Animation ベンチマーク
* [MotionMark](http://browserbench.org/MotionMark/)
  * Firefox 45 (aarch32) on Dragon Board 410c: 
    * 参考: Firefox 38 for Android on Dragon Board 410c (デフォルトビルド):

### asm.js ベンチマーク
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

### HTML5test (参考)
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