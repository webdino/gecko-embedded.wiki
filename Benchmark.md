## ベンチマーク
パソコンやスマホ向けに作られていて組込機器の動作環境として適切ではないものもあるが、比較検討用に使えるベンチマークと実行結果のメモです。

### JavaScript ベンチマーク
JavaScript 単体の速度はそんなに重要じゃないと思うが一応。レシピが公開されている Chromium 40 の結果との比較も参考までに。応答のないスクリプトのダイアログが出てしまう場合は dom.max_script_run_time の設定を変更しておく。

* [SunSpider (Smaller is Faster)](https://www2.webkit.org/perf/sunspider/sunspider.html)

|             ボード |                           ブラウザ |                結果 | 備考
|------------------:|----------------------------------:|-------------------:|----:|
| Dragon Board 410c |              Firefox 45 (aarch32) |           1336.9ms | |
| Dragon Board 410c |            Firefox 38 for Android |           1239.0ms | デフォルトビルド |
| Dragon Board 410c | Chromium 56 for Android (aarch64) |           1716.1ms | |
|             SABRE |                        Firefox 45 |           1873.9ms | |
|             SABRE |                       Chromium 40 |           2424.9ms | |
|      iWave RZ/G1M |                        Firefox 52 |           1119.5ms | |

* [Octan 2.0 (Higher is better)](http://chromium.github.io/octane/) - ([Project Page](https://developers.google.com/octane/))

|             ボード |                           ブラウザ |            結果 | 備考
|------------------:|----------------------------------:|---------------:|----:|
| Dragon Board 410c |              Firefox 45 (aarch32) |           2830 | |
| Dragon Board 410c | Chromium 56 for Android (aarch64) |           2672 | |
|      iWave RZ/G1M |                        Firefox 52 |           3715 | |

* [Octan (Higher is better, Obsolete)](http://octane-benchmark.googlecode.com/svn/latest/index.html)

|             ボード |                 ブラウザ |                結果 | 備考
|------------------:|------------------------:|-------------------:|----:|
|             SABRE |              Firefox 45 |               2325 | |
|             SABRE |             Chromium 40 |              CRASH | |

* [Kraken (Smaller is Better)](http://krakenbenchmark.mozilla.org/)

|             ボード |                 ブラウザ |                結果 | 備考
|------------------:|------------------------:|-------------------:|----:|
| Dragon Board 410c |              Firefox 45 |          13031.2ms | |
|             SABRE |              Firefox 45 |          16920.9ms | |
|             SABRE |             Chromium 40 |          17495.6ms | |
|      iWave RZ/G1M |              Firefox 52 |           7690.4ms | |

* [JetStream](http://browserbench.org/JetStream/)

|             ボード |                 ブラウザ |                結果 | 備考
|------------------:|------------------------:|-------------------:|----:|
| Dragon Board 410c |    Firefox 45 (aarch32) |             18.464 | |
|      iWave RZ/G1M |              Firefox 52 |             26.990 | |

### DOM ベンチマーク
* [Speedometer](http://browserbench.org/Speedometer/) 

|             ボード |                 ブラウザ |                結果 | 備考
|------------------:|------------------------:|-------------------:|------------------:|
|      iWave RZ/G1M |               Firefox 52|       6.985 ±0.056 | 画面解像度: 800x480 |

  * Firefox 45 (aarch32) on Dragon Board 410c: 
    * 参考: Firefox 38 for Android on Dragon Board 410c (デフォルトビルド):

### Animation ベンチマーク
* [MotionMark](http://browserbench.org/MotionMark/)

|             ボード |                 ブラウザ |                結果 | 備考
|------------------:|------------------------:|-------------------:|------------------:|
|      iWave RZ/G1M |               Firefox 52|        1.04 ±8.95% | 画面解像度: 800x480 |

### asm.js / WebAssembly ベンチマーク
重たい数値演算も JS 側でやる場合はこのあたりのパフォーマンスも重要になる

* [MASSIVE (Higher is better)](http://kripken.github.io/Massive/)

|             ボード |                 ブラウザ |                結果 | 備考
|------------------:|------------------------:|-------------------:|------------------:|
|      iWave RZ/G1M |               Firefox 52|               1208 | |

Firefox で WebAssemlby のサポートが入ったのは Firefox 52 から (ESR ではデフォルト無効化されているので注意)。

### GUIMark3 (Canvas 系ベンチマーク)
ゲーム的なコンテンツを作る場合じゃない限り重要性は高くないが、Canvas の描画安定性確認にも便利。

* [GUIMark3](http://www.craftymind.com/guimark3/)
  * [GUIMark3 HTML5 Bitmap](http://www.craftymind.com/factory/guimark3/bitmap/GM3_JS_Bitmap.html)
  
  |             ボード |                 ブラウザ |                結果 | 備考
  |------------------:|------------------------:|-------------------:|------------------:|
  | Dragon Board 410c |    Firefox 45 (aarch32) |           19.03fps | |
  |      iWave RZ/G1M |              Firefox 52 |           42.49fps | 画面解像度: 800x480 |

  * [GUIMark3 HTML5 Bitmap Cache](http://www.craftymind.com/factory/guimark3/bitmap/GM3_JS_Bitmap_cache.html)

  |             ボード |                 ブラウザ |                結果 | 備考
  |------------------:|------------------------:|-------------------:|------------------:|
  | Dragon Board 410c |    Firefox 45 (aarch32) |           20.05fps | |
  |      iWave RZ/G1M |              Firefox 52 |           39.17fps | 画面解像度: 800x480 |

  * [GUIMark3 Vector](http://www.craftymind.com/factory/guimark3/vector/GM3_JS_Vector.html)

  |             ボード |                 ブラウザ |                結果 | 備考
  |------------------:|------------------------:|-------------------:|------------------:|
  | Dragon Board 410c |    Firefox 45 (aarch32) |            6.36fps | |
  |      iWave RZ/G1M |              Firefox 52 |           46.27fps | 画面解像度: 800x480 |

  * [GUIMark3 Compute (Canvas)](http://www.craftymind.com/factory/guimark3/compute/GM3_JS_Compute.html)

  |             ボード |                 ブラウザ |                結果 | 備考
  |------------------:|------------------------:|-------------------:|------------------:|
  | Dragon Board 410c |    Firefox 45 (aarch32) |           19.17fps | |
  |      iWave RZ/G1M |              Firefox 52 |           42.49fps | 画面解像度: 800x480 |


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