# ベンチマーク
short url: http://urls.jp/gembench

パソコンやスマホ向けに作られていて組込機器の動作環境として適切ではないものが多いが、高速化の検証用に使えるベンチマークと実行結果のメモです。スコアとして比較したい場合、何を比較しているのか、影響する設定・解像度などの影響によく注意してください。

- [Gecko の内部設定](https://github.com/webdino/gecko-embedded/wiki/Preferences)
  - 重たいコードを実行すると [応答のないスクリプトの警告](https://support.mozilla.org/ja/kb/warning-unresponsive-script) が出るので `dom.max_script_run_time` (デフォルト 10 秒) を十分長くまたは 0 に設定
  - IonMonkey, Stylo, WebRender などの有効無効設定に注意

## JavaScript ベンチマーク
JavaScript 単体の速度はそんなに重要じゃないと思うが一応。

### [SunSpider (Smaller is Faster)](https://www2.webkit.org/perf/sunspider/sunspider.html)

Apple がメンテしていた古典的な JavaScript ベンチマーク。単に古くて今時の JavaScript の使い方と異なるだけでなく、IE を代表として一部ブラウザのベンチマーク最適化の対象となった経緯があるため知名度は高いが結果は参考程度。結果の内訳まで保存したい場合は実行後の URL を記録する。


| Board                | Browser     | Result   | Note                 |
| -------------------: | ----------: | -------: | -------------------: |
| Dragon Board 410c    | Firefox 45  | 1336.9ms | aarch32              |
| Dragon Board 410c    | Firefox 38  | 1239.0ms | Android default      |
| Dragon Board 410c    | Chromium 56 | 1716.1ms | Android (aarch64)    |
| Rock Pi 4B           | Firefox 60  | 1588.7ms | Debian (aarch64)     |
| SABRE                | Firefox 45  | 1873.9ms |                      |
| SABRE                | Chromium 40 | 2424.9ms |                      |
| iWave RZ/G1M         | Firefox 52  | 11754.5ms | 201711 build, BSP2.0, Baseline JIT 無効化 |
| iWave RZ/G1M         | Firefox 52  | 2611.6ms | 201711 build, BSP2.0, IonMonkey 無効化 |
| iWave RZ/G1M         | Firefox 52  | 1119.5ms | 201711 build, BSP2.0 |
| iWave RZ/G1M         | Firefox 60  | 1110.1ms |                      |
| Raspberry Pi 3       | Firefox 52  | 1733.7ms |                      |
| R-Car M3 Starter Kit | Firefox 60  | 1737.3ms | IonMonkey未対応 |
| R-Car M3 Starter Kit | Firefox 60  | 1088.3ms | 初期ビルド |
| RZ/G2E               | Firefox 60  | 4357.1ms | IonMonkey未対応 |
| RZ/G2E               | Firefox 68  | 3054.6ms ±2.7% | 初期ビルド |
| RZ/G2E               | Firefox 68  | 5157.9ms ±1.6% | 初期ビルド, javascript.options.ion = false |
| RZ/G2E               | Firefox 78  | 3096.5.ms ±2.4% | 2020-08-19 WIPビルド |
| RZ/G2M               | Firefox 68  | 1177.7ms ±1.5% | 2019-10-16 WIPビルド |

### [Octane 2.0 (Higher is better)](http://chromium.github.io/octane/) - ([Project Page](https://developers.google.com/octane/))

Chrome の JavaScript エンジン開発の指標として Google が開発・利用してきたベンチマークであり、Chrome ブラウザ間比較には不適であることに注意。他のブラウザにスコアが追いつかれてからはベンチマーク指標では開発しないと宣言し Google は開発を終了している。

| Board                | Browser     | Result | Note                 |
| -------------------: | ----------: | -----: | -------------------: |
| Dragon Board 410c    | Firefox 45  | 2830   | aarch32              |
| Dragon Board 410c    | Chromium 56 | 2672   | Android, aarch64     |
| Rock Pi 4B           | Firefox 60  | 936    | Debian, aarch64      |
| iWave RZ/G1M         | Firefox 52  | 3715   | 201711 build, BSP2.0 |
| iWave RZ/G1M         | Firefox 60  | 4680   |                      |
| Raspberry Pi 3       | Chromium 60 | 2510   |                      |
| Raspberry Pi 3       | Firefox 52  | 2700   |                      |
| R-Car M3 Starter Kit | Firefox 60  | 820    | IonMonkey未対応 |
| R-Car M3 Starter Kit | Firefox 68  | 3131   | 初期ビルド |
| RZ/G2E               | Firefox 60  | 312    | IonMonkey未対応 |
| RZ/G2E               | Firefox 68  | 1073   | 初期ビルド |
| RZ/G2E               | Firefox 68  | 281    | 初期ビルド, javascript.options.ion = false |
| RZ/G2E               | Firefox 78  | 1520   | 2020-08-19 WIPビルド |
| RZ/G2M               | Firefox 68  | 3638   | 2019-10-16 WIPビルド gfx.webrender.all = true, FullHD |

### [Octan (Higher is better, Obsolete)](http://octane-benchmark.googlecode.com/svn/latest/index.html)

| Board | Browser     | Result | Note |
| ----: | ----------: | -----: | ---: |
| SABRE | Firefox 45  | 2325   |      |
| SABRE | Chromium 40 | CRASH  |      |

### [Kraken (Smaller is Better)](http://krakenbenchmark.mozilla.org/)

| Board                | Browser     | Result    | Note |
| -------------------: | ----------: | --------: | ---: |
| Dragon Board 410c    | Firefox 45  | 13031.2ms |      |
| Rock Pi 4B           | Firefox 60  | 48350.1ms | Debian, aarch64       |
| Rock Pi 4B           | Firefox 60  | 49275.8ms ±2.9% | Debian, aarch64, max cpu/gpu |
| SABRE                | Firefox 45  | 16920.9ms |      |
| SABRE                | Chromium 40 | 17495.6ms |      |
| iWave RZ/G1M         | Firefox 52  | 7690.4ms  | 201711 build, BSP2.0 |
| iWave RZ/G1M         | Firefox 52  | 6988.0ms, 7213.3ms  | 201712 build, BSP2.0 |
| iWave RZ/G1M         | Firefox 60  | 7367.6ms  |      |
| Raspberry Pi 3       | Chromium 60 | 13840.4ms |      |
| Raspberry Pi 3       | Firefox 52  | 13302.4ms |      |
| R-Car M3 Starter Kit | Firefox 60  | 58018.3ms | IonMonkey未対応 |
| RZ/G2E               | Firefox 60  | 180670.2ms ±0.6% | IonMonkey未対応 |
| RZ/G2E               | Firefox 68  |  34038.2ms ±3.6% | 初期ビルド |
| RZ/G2M               | Firefox 68  |   6877.0ms ±0.9% | 2019-10-16 WIPビルド |

### [JetStream 1.1 (Higher is better)](https://browserbench.org/JetStream1.1/)

| Board                | Browser              | Result | Note |
| -------------------: | -------------------: | -----: | ---: |
| Dragon Board 410c    | Firefox 45 (aarch32) | 18.464 |      |
| iWave RZ/G1M         | Firefox 52           | 26.990 |      |
| iWave RZ/G1M         | Firefox 60           | 27.656 |      |
| Raspberry Pi 3       | Chromium 60          | 15.240 |      |
| Raspberry Pi 3       | Firefox 52           | 17.226 |      |
| R-Car M3 Starter Kit | Firefox 60           | 7.0776 | IonMonkey未対応 |
| RZ/G2E               | Firefox 60  |  ms | IonMonkey未対応 |
| RZ/G2E               | Firefox 68  | 8.5993 ± 0.52380 | 初期ビルド |

### [JetStream 2 (Higher is better)](https://browserbench.org/JetStream/)

| Board                | Browser              | Result | Note |
| -------------------: | -------------------: | -----: | ---: |
| RZ/G2E               | Firefox 60           |        | IonMonkey未対応 |
| RZ/G2E               | Firefox 68           |  4.810 | 初期ビルド |

## DOM ベンチマーク
### [Speedometer 2.0 (Higher is Better)](https://browserbench.org/Speedometer2.0/)

Apple がしっかりメンテしているアプリレベルの DOM ベンチ。但し結果の内訳が表示されないので Preact, Inferno, Svelte など組込で使いたいハイパフォーマンスフレームワークの処理時間だけを確認するような使い方ができない (Preact, Inferno, Svelte でちゃんと動くベンチ求む)。

note: [2.0 リリースの説明](https://webkit.org/blog/8063/speedometer-2-0-a-benchmark-for-modern-web-app-responsiveness/)

| Board  | Browser    | Result | Note |
| -----: | ---------: | -----: | ---: |
| RZ/G2E | Firefox 60 | 2.46 ±0.064 | IonMonkey未対応 |
| RZ/G2E | Firefox 68 | 3.09 ±0.064 | 初期ビルド, gfx.webrender.all = true |
| RZ/G2M | Firefox 68 | 8.56 ±0.095 | 2019-10-16 WIPビルド, gfx.webrender.all = true, FullHD |


### [Speedometer (Higher is Better, obsolete)](http://browserbench.org/Speedometer/)

解像度が 850x650px 以上ないと正確な値が出ないことに注意 (解像度が低いと起動画面にその旨表示される)。このベンチは明らかに Chrome の方が得意だが理由は未調査。

| Board                | Browser     | Result       | Note                |
| -------------------: | ----------: | -----------: | ------------------: |
| iWave RZ/G1M         | Firefox 52  | 4.082 ±0.029 | 画面解像度: 800x480, GPU Composition OFF |
| iWave RZ/G1M         | Firefox 52  | 6.985 ±0.056 | 画面解像度: 800x480 |
| iWave RZ/G1M         | Firefox 60  | 12.1 ±0.21   | 画面解像度: 800x480 |
| Raspberry Pi 3       | Chromium 60 | 15.26 ±0.10  | 画面解像度: 640x480 |
| Raspberry Pi 3       | Firefox XX  |              | 要計測 |
| R-Car M3 Starter Kit | Firefox 60  | 9.18 ±0.11   | 画面解像度: 1024x768 |
| RZ/G2E               | Firefox 60  | 2.89 ±0.031  | IonMonkey未対応 |
| RZ/G2E               | Firefox 68  | 4.462 ±0.039  | 初期ビルド |


### [dom-reconciler-bench (Higher is better)](https://somebee.github.io/dom-reconciler-bench/)

IMBA (Memoized DOM フレームワーク) 開発元の用意した TODO アプリを使った IMBA/React/Vue の DOM 操作ベンチマーク。[js-framework-benchmark](https://github.com/krausest/js-framework-benchmark) を簡単にオンライン自動実行できるならそれを使うのだが...

| Board  | Browser    | Result | Note |
| -----: | ---------: | -----: | ---: |
| RZ/G2E | Firefox 60 | IMBA: 1144, React: 45.61, Vue: 33.56 (ops/s) | 1280x720, IonMonkey未対応 |
| RZ/G2E | Firefox 68 | IMBA: 2825, React: 72.42, Vue: 23.70 (ops/s) | 初期ビルド, 1280x720, gfx.webrender.all = true |
| RZ/G2M | Firefox 68 | IMBA: 22912, React: 283 Vue: 166 (ops/s) | 2019-10-16 WIPビルド, gfx.webrender.all = true, FullHD |


### [ToDoMVC Benchmark (smaller is better, preact fork 1.0.0)](https://developit.github.io/preact-perf/)

各フレームワークによる ToDoMVC 簡易ベンチ (Preact チーム版)。わざわざ古く重いものなどは無視して Angular, React, Elm, Vue, Mithril, Preact, Vanilla だけテストする。このテストは最小値を取るもので残念ながら実行毎のバラツキが大きいので注意 (3 回以上実行して最小値を取るのが望ましい)。

| Board  | Browser    | Result | Note |
| -----: | ---------: | -----: | ---: |
| RZ/G2E | Firefox 60 | Mithril： 1352, Preact: 1614, Vue: 2412, Vanilla: 3639, Elm: 9521, React: 10204, Angular: 17840 | 1280x720, IonMonkey未対応 |
| RZ/G2E | Firefox 68 | Mithril： 1169, Preact: 1797, Vue: 2378, Vanilla: 4509, Elm: 3680, React: 7729, Angular: 12042 | 初期ビルド, 1280x720, gfx.webrender.all = true |
| RZ/G2E | Firefox 78 | Mithril： 2105, Preact: 2649, Vue: 3019, Vanilla: 5919, Elm: 5073, React: 9070, Angular: 14859 | 2020-08-19 WIPビルド, 1280x720, gfx.webrender.all = false |
| RZ/G2E | Firefox 78 | Mithril： 1908, Preact: 2171, Vue: 2751, Vanilla: 6205, Elm: 4827, React: 8334, Angular: 14492 | 2020-08-19 WIPビルド, 1280x720, gfx.webrender.all = true |
| RZ/G2M | Firefox 68 | Mithril: 510, Preact: 563, Vue: 792, Vanilla: 1880, Elm: 1919, React: 3165, Angular: 4340, Mercury: 710, Knockout: 1983, Om: 1974, Backbone: 2741, Reactive: 6832, Ember: 8032, choo: 52774 | 2019-10-16 WIPビルド, gfx.webrender.all = true, FullHD |


## Style/Layout ベンチマーク
### [StyleBench (Higher is better)](http://perftest.dynamis.jp/StyleBench/)

| Board                | Browser     | Result       | Note                |
| -------------------: | ----------: | -----------: | ------------------: |
| Rock Pi 4B           | Firefox 60  | 9.47 ±0.33   | FullHD+, Debian, aarch6) |
| Rock Pi 4B           | Firefox 60  | 13.6 ±0.19   | FullHD+, Debian, aarch64, max cpu/gpu |
| iWave RZ/G1M         | Firefox 52  | 3.77 ±0.061  | 800x480, 201711 build, BSP2.0 |
| iWave RZ/G1M         | Firefox 60  | 6.283 ±0.051 | 800x480  |
| R-Car M3 Starter Kit | Firefox 60  | 6.24 ±0.080  | 1024x768 |
| RZ/G2E               | Firefox 60  | 2.93 ±0.066  | FullHD, IonMonkey 無効 |
| RZ/G2E               | Firefox 68  | 2.75 ±0.046  | FullHD, WebRender 無効 |
| RZ/G2E               | Firefox 68  | 2.90 ±0.069  | FullHD, WebRender 有効 |
| RZ/G2M               | Firefox 68  | 11.8 ±0.069 | 2019-10-16 WIPビルド, FullHD, WebRender 有効 |

- 正確な測定には最低 800x650 の解像度が必要とされていることに注意 (低解像度のモノは要再測定)

## Graphics ベンチマーク
### [HTML5 Fish Bowl](https://testdrive-archive.azurewebsites.net/performance/fishbowl/)

多数の背景透過レイヤーを重ね合わせつつ移動させるアニメーションの FPS を測定する、伝統的な水槽デモのベンチ。

| Board        | Browser    | Result      | Note                |
| -----------: | ---------: | ----------: | ------------------: |
| iWave RZ/G1M | Firefox 52 | 13-14fps@1fish, 10-12fps@5fish, 8-11fps@10fish, 6fps@25fish, 4-5fps@50fish, 3-4fps@100fish | 画面解像度: 800x480, GPU Composition OFF |
| iWave RZ/G1M | Firefox 52 | 60fps@~5fish, 43-44fps@10fish, 13-14fps@25fish, 8fps@50fish | 画面解像度: 800x480, GPU Composition OFF, fish & FPS only |
| iWave RZ/G1M | Firefox 52 | 60fps@~25fish, 38-42fps@50fish, 19-21fps@100fish, 9-11fps@250fish, 5-6fps@500fish, 3-4fps@1000fish | 画面解像度: 800x480 |
| iWave RZ/G1M | Firefox 60 | 60fps@~25fish, 44-54fps@50fish, 32-35fps@100fish, 14-15fps@250fish, 8fps@500fish, 3-4fps@1000fish | 画面解像度: 800x480 |
| R-Car M3 Starter Kit | Firefox 60  | 60fps@~50fish, 55 - 60fps@100fish, 26fps@250fish, 13-14fps@500fish, 7fps@1000fish | 画面解像度: 800x600 |


### [Fish IE Tank](https://testdrive-archive.azurewebsites.net/Performance/FishIETank/)

| Board        | Browser    | Result      | Note                |
| -----------: | ---------: | ----------: | ------------------: |
| iWave RZ/G1M | Firefox 52 | 30-56fps@10, 34-46fps@20, 20-29fps@50, 19-27fps@100, 10-12fps@250, 6fps@500 | 画面解像度: 800x480, GPU Composition OFF |
| iWave RZ/G1M | Firefox 52 | 52-58fps@10, 53-59fps@20, 55-60fps@50, 41-46fps@100, 26-27fps@250, 15-16fps@500, 8-9fps@1000 | 画面解像度: 800x480 |
| iWave RZ/G1M | Firefox 60 | 59-60fps@20, 57-59@50, 49-51@100, 29-31fps@250, 18-19fps@500, 8-9fps@1000 | 画面解像度: 800x480 |
| R-Car M3 Starter Kit | Firefox 60  | 60fps@~20, 53-55fps@50, 49-50@100, 31-33@250, 20-21fps@500, 11fps@1000 | 画面解像度: 800x600 |

### [HTML5 Speed Reading (Shorter is Better)](https://testdrive-archive.azurewebsites.net/Performance/SpeedReading/Default.html)

| Board        | Browser    | Result      | Note                |
| -----------: | ---------: | ----------: | ------------------: |
| iWave RZ/G1M | Firefox 52 | 1348 sec (12fps, average draw 80ms) | 画面解像度: 800x480, GPU Composition OFF |
| iWave RZ/G1M | Firefox 52 | 873 sec (40fps, average draw 25ms) | 画面解像度: 800x480 |
| iWave RZ/G1M | Firefox 60 | 727 sec (55fps, average draw 18ms) | 画面解像度: 800x480 |
| R-Car M3 Starter Kit | Firefox 60  | 61 sec (52fps, average draw 19ms) | 画面解像度: 800x600 |
| RZ/G2E               | Firefox 68  | 3604 sec | 1280x720px, WebRender 有効 |
| RZ/G2M               | Firefox 68  | 2751 sec | FullHD, WebRender 有効 |

### [WebGL Samples](https://webglsamples.org/) - [WebGL Aquarium](https://webglsamples.org/aquarium/aquarium.html)

ベンチマークという感じではないが WebGL 初期からあるサンプルコンテンツとして用意された伝統の水槽デモ。

| Board        | Browser    | Result | Note |
| -----------: | ---------: | -----: | ---: |
| RZ/G2M       | Firefox 68 | 21fps@500fish, 17fps@1000fish, 8fps@5000fish, 5fps@10000fish | 2019-10-16 WIPビルド, gfx.webrender.all = true, FullHD |


### [WebGL Samples](https://webglsamples.org/) - [WebGL Dynamic Cubemap (not recommended)](http://webglsamples.org/dynamic-cubemap/dynamic-cubemap.html)

ベンチマークとしては推奨しないが WebGL 初期からあるサンプルコンテンツで比較的軽量な WebGL サンプル。

| Board        | Browser    | Result | Note |
| -----------: | ---------: | -----: | ---: |
| RZ/G2M       | Firefox 68 | (25-27 fps) | 2019-10-16 WIPビルド, gfx.webrender.all = true, FullHD, 画面解像度依存の頭打ち |


## Animation ベンチマーク
### [MotionMark (Higher is better, obsolete)](http://browserbench.org/MotionMark/) - [リリース時の説明](https://webkit.org/blog/6943/motionmark-a-new-graphics-benchmark/)

このベンチは一定以上の性能のある環境でしか意味が無い。スコアが小さいとき (結果のスコア内訳に 1.00 が並ぶ場合など) は正しく実行・計測出来ていないので要注意。

| Board                | Browser    | Result        | Note                |
| -------------------: | ---------: | ------------: | ------------------: |
| Raspberry Pi 3B      | Firefox 52 | 5.20 ±6.98%   | 1280x720px, 数値低すぎ無意味 |
| iWave RZ/G1M         | Firefox 52 | 1.04 ±8.95%   | 800x480px, 数値低すぎ無意味 |
| iWave RZ/G1M         | Firefox 60 | 16.45 ±10.26% | 800x480px |
| R-Car M3 Starter Kit | Firefox 60 | 16.65 ±16.43% | 800x480px |
| R-Car M3 Starter Kit | Firefox 60 | 16.65 ±16.43% | 800x480px |

画面サイズ依存に注意。また、[リリース記事](https://webkit.org/blog/6943/motionmark-a-new-graphics-benchmark/) や [about ページ](https://browserbench.org/MotionMark/about.html) に書かれているとおりターゲット解像度によって動作モードが変わるため、実行時のモードも記録しておきたい
- Small: 568 x 320, targeting mobile phones
- Medium: 900 x 600, targeting tablets and laptops
- Large: 1600 x 800, targeting desktops

### [MortionMark 1.1 (Higher is better)](https://browserbench.org/MotionMark1.1/)

[2018/10 に新しいバージョンをリリース](https://webkit.org/blog/8434/motionmark-1-1/)

| Board                | Browser    | Result        | Note                |
| -------------------: | ---------: | ------------: | ------------------: |
| RZ/G2E               | Firefox 60 |   2.29 ±6.39% | 1280x720px, 数値低すぎ無意味 |
| RZ/G2E               | Firefox 68 |   1.13 ±4.41% | 1280x720px, 数値低すぎ無意味 |

### [Chalkboard HTML5 Benchmark (Smaller is better)](https://testdrive-archive.azurewebsites.net/performance/chalkboard/)

| Board        | Browser    | Result      | Note                |
| -----------: | ---------: | ----------: | ------------------: |
| RZ/G2E       | Firefox 60 | 263.58 sec | 1280x720px,  IonMonkey未対応 |
| RZ/G2E       | Firefox 68 | 357.55 sec | 初期ビルド, 1920×1080, gfx.webrender.all = false (default) |
| RZ/G2E       | Firefox 68 |  45.20 sec | 初期ビルド, 1920×1080, gfx.webrender.all = true |
| RZ/G2M       | Firefox 68 |  14.47 sec | 2019-10-16 WIPビルド, gfx.webrender.all = true, FullHD |

### [OrangeMark v1.0.1 (Higher is better)](http://orange-opensource.github.com/orangemark/)

CSS3 によるアニメーションなどを要素を増やしつつ行い 30fps 以上を維持できるかテストするベンチマーク。2D, 3D, Canvas のアニメーション毎に 10 点満点。描画領域以上なら解像度は (メモリ使用量以外) 影響なし。一定時間アニメーションさせて確認するタイプで性能に依らず実行時間が長いことに注意。

| Board        | Browser    | Result      | Note                |
| -----------: | ---------: | ----------: | ------------------: |
| RZ/G2E       | Firefox 60 | 2D , 3D , Canvas  | IonMonkey未対応 |
| RZ/G2E       | Firefox 68 | 2D , 3D , Canvas  | 初期ビルド, gfx.webrender.all = false (default) |
| RZ/G2E       | Firefox 68 | 2D , 3D , Canvas  | 初期ビルド, gfx.webrender.all = true |
| RZ/G2M       | Firefox 68 | 2D 8.30, 3D 4.50, Canvas 5.75 | 2019-10-16 WIPビルド, gfx.webrender.all = false (default) |
| RZ/G2M       | Firefox 68 | 2D 8.61, 3D 6.70, Canvas 6.50 | 2019-10-16 WIPビルド, gfx.webrender.all = true |

### [WebVizBench (Higher is better)](http://webvizbench.com/Default.htm?skipdetect)

IE9 の GPU アクセラレーション対応をデモするために作られたベンチマーク。解像度依存が大きいので注意 (結果は解像度と共に記録すること)

| Board        | Browser    | Result      | Note                |
| -----------: | ---------: | ----------: | ------------------: |
| RZ/G2E       | Firefox 60 |  | IonMonkey未対応 |
| RZ/G2E       | Firefox 68 |  | 初期ビルド, gfx.webrender.all = false (default) |
| RZ/G2E       | Firefox 68 |  | 初期ビルド, gfx.webrender.all = true |
| RZ/G2M       | Firefox 68 | 2880 / 3.48fps @ 1920x1080 | 2019-10-16 WIPビルド, gfx.webrender.all = false (default) |
| RZ/G2M       | Firefox 68 | 3000 / 3.45fps @ 1920x1080 | 2019-10-16 WIPビルド, gfx.webrender.all = true | 

## asm.js / WebAssembly ベンチマーク
重たい数値演算も JS 側でやる場合はこのあたりのパフォーマンスも重要になる

### [MASSIVE (Higher is better)](http://kripken.github.io/Massive/)

| Board        | Browser    | Result | Note |
| -----------: | ---------: | -----: | ---: |
| iWave RZ/G1M | Firefox 52 | 1208   |      |
| iWave RZ/G1M | Firefox 60 | 1189   |      |

Firefox で WebAssemlby のサポートが入ったのは Firefox 52 から (ESR ではデフォルト無効化されているので注意)。

### [PSPDFKit WASM Benchmark (smaller is better)](https://pspdfkit.com/webassembly-benchmark/)

まだあまりない＆これが定番というのが確定していない、Wasm の実アプリケーションベースベンチマーク。

解説ページ: https://pspdfkit.com/blog/2018/a-real-world-webassembly-benchmark/

| Board  | Browser    | Result | Note |
| -----: | ---------: | -----: | ---: |
| RZ/G2E | Firefox 60 | 703564 | IonMonkey未対応, rendering: 243810, search: 78707, export: 196446, annotation: 113083, init: 71518 |
| RZ/G2E | Firefox 68 |  55584 | 初期ビルド,       rendering:  13482, search:  7910, export:  10043, annotation:   8857, init: 15292 |
| RZ/G2E | Firefox 68 | 172903 | 初期ビルド, javascript.options.ion = false, rendering: 46768, search: 30551, export: 46831, annotation: 32106, init: 16647 |
| RZ/G2M | Firefox 68 |  12431 | 2019-10-16 WIPビルド, gfx.webrender.all = true, FullHD, 3370 ms, 1913 ms, 2312 ms, 2099 ms, 2737 ms |

## [GUIMark3](http://www.craftymind.com/guimark3/) (Canvas 系ベンチマーク)
ゲーム的なコンテンツを作る場合じゃない限り重要性は高くないが、Canvas の描画安定性確認にも便利。
画面解像度がある程度大きくないと描画対象が一部だけになること、60fps で頭打ちになるので低性能ボード間の比較にしか使えないことに注意。

### [GUIMark3 HTML5 Bitmap](http://www.craftymind.com/factory/guimark3/bitmap/GM3_JS_Bitmap.html)

| Board                | Browser              | Result   | Note                |
| -------------------: | -------------------: | -------: | ------------------: |
| Dragon Board 410c    | Firefox 45 (aarch32) | 19.03fps |                     |
| Raspberry Pi 3       | Firefox 52           | 50.71fps | 画面解像度: 1280x72   |
| iWave RZ/G1M         | Firefox 52           | 42.49fps | 画面解像度: 800x480 |
| iWave RZ/G1M         | Firefox 60           | 59.15fps | 画面解像度: 800x480 |
| R-Car M3 Starter Kit | Firefox 60           | 60.09fps | 画面解像度: 800x600 |

### [GUIMark3 HTML5 Bitmap Cache](http://www.craftymind.com/factory/guimark3/bitmap/GM3_JS_Bitmap_cache.html)

| Board                | Browser              | Result   | Note                |
| -------------------: | -------------------: | -------: | ------------------: |
| Dragon Board 410c    | Firefox 45 (aarch32) | 20.05fps |                     |
| iWave RZ/G1M         | Firefox 52           | 39.17fps | 画面解像度: 800x480 |
| iWave RZ/G1M         | Firefox 60           | 59.22fps | 画面解像度: 800x480  |
| R-Car M3 Starter Kit | Firefox 60           | 59.89fps | 画面解像度: 800x600  |

### [GUIMark3 Vector](http://www.craftymind.com/factory/guimark3/vector/GM3_JS_Vector.html)

| Board                | Browser              | Result   | Note                |
| -------------------: | -------------------: | -------: | ------------------: |
| Dragon Board 410c    | Firefox 45 (aarch32) | 6.36fps  |                     |
| iWave RZ/G1M         | Firefox 52           | 46.27fps | 画面解像度: 800x480  |
| iWave RZ/G1M         | Firefox 60           | 59.16fps | 画面解像度: 800x480  |
| R-Car M3 Starter Kit | Firefox 60           | 57.93fps | 画面解像度: 800x600  |

### [GUIMark3 Compute (Canvas)](http://www.craftymind.com/factory/guimark3/compute/GM3_JS_Compute.html)

| Board                | Browser              | Result   | Note                |
| -------------------: | -------------------: | -------: | ------------------: |
| Dragon Board 410c    | Firefox 45 (aarch32) | 19.17fps |                     |
| iWave RZ/G1M         | Firefox 52           | 42.49fps | 画面解像度: 800x480  |
| iWave RZ/G1M         | Firefox 60           | 56.01fps | 画面解像度: 800x480  |
| R-Car M3 Starter Kit | Firefox 60           | 16.28fps | 画面解像度: 800x600  |

## 総合ベンチマーク
### [AnTuTu HTML5 Benchmark (Higher is better)](https://dynamis.github.io/AnTuTu-HTML5-Test/AnTuTu_HTML5_Test/)
SunSpider などのような JavaScript ベンチ (Octane のサブセット) からレイアウトテスト、SVG テストから GUIMark のような Canvas 系のベンチなどの組み合わせ。
元々スマホ向けで過度に重たくなく個別テスト毎のスコアも出してくれ知名度もある。但しトータルスコアが激減して何かと思ったら一部のテストの計測に失敗してスコアが 0 となっていたり、実行できてもバラツキのあるテストがあったりする点に注意。また、グラフィックス系テストも一部 JS エンジン速度依存が大きい点にも注意。最近はランキング表示のエラーで結果表示失敗するので [公式の URL](https://www.antutu.com/html5/) ではなく GitHub のコードをデプロイしたものを使う方が良さそう。

| Board                | Browser              | Result   | Note                |
| -------------------: | -------------------: | -------: | ------------------: |
| Raspberry Pi 3       | Firefox 52           | 7501 | JS 2369, Layout 167, SVG 115, Periodic 282, Tree 2130, Birds 542, Invaders 1122, Collision 774, 画面解像度 1280x720 |
| Raspberry Pi 3       | Firefox 52           | 7251 | JS 2453, Layout 155, SVG 109, Periodic 274, Tree 1986, Birds 515, Invaders 1083, Collision 676, 画面解像度 FullHD |
| Raspberry Pi 3       | Firefox 52 (no Ion)  | 4466 | JS 203, Layout 155, SVG 107, Periodic 265, Tree 1930, Birds 394, Invaders 918, Collision 494, 画面解像度 FullHD, IonMonkey 無効化したときのスコア。 |
| iWave RZ/G1M         | Firefox 60           | todo... |  |
| RZ/G2E               | Firefox 60 (no Ion)  | 3276 | 初期ビルド。 JS 246, Layout 217, SVG 182, Periodic 176, Tree 988, Birds 476, Invaders 553, Collision 438 |
| RZ/G2E               | Firefox 68           | 8132 | 初期ビルド, 1920×1080, gfx.webrender.all = true, JS 1162, Layout 512, SVG 4764, Periodic 235, Tree 0, Birds 403, Invaders 549, Collision 507 |
| RZ/G2E               | Firefox 68           | 4939 | 初期ビルド, 1920×1080, gfx.webrender.all = false (default), JS 980, Layout 303, SVG 350, Periodic 250, Tree 1455, Birds 439, Invaders 596, Collision 566 |
| RZ/G2M               | Firefox 68           | 17274 | 2019-10-16 WIPビルド gfx.webrender.all = true, FullHD, 3190,913,6872,607,2169,956,1511,1056 |

一部の環境では実行後の結果ランキング表示時にエラーがでて停止するコンソールのログから個別スコアが分かる。スコアが 0 になっているものが含まれる場合は該当テストが実施できておらずスコア比較にならないので注意。

## その他のベンチマーク (参考)

- [UI Benchmark](https://localvoid.github.io/uibench/)
  - 各種 UI フレームワークを使って (アプリレベルでなくプリミティブな) DOM 操作を行うベンチマーク。フレームワークの確認によく使われているようで Preact, Inferno あたりのテストに使いたいがどうもメンテ不足で動かなかったり Firefox では計測値が 1000 単位だったりで使えなさそう
- [Basemark Web 3.0](https://web.basemark.com/)
  - 老舗ベンチマーク企業の総合ベンチマークだが重すぎて組み込みテストには向かない
- [WebAudio Benchmark](https://github.com/padenot/webaudio-benchmark)
  - Mozilla が自動テストで監視しているが WebAudio の処理速度は用途的に重要度が低いので計測不要
- [GEM DOMBench](https://webdino.github.io/GEM-DOMBench/)
  - 単なる React のコンテンツ例なのだが実行時間確認も可能 https://github.com/webdino/GEM-DOMBench
  - Gecko 60 on RZ/G2E では Total 1294.74sec (chat: 182.40, photo: 659.41, bems: 245.17, graph: 207.76)
  - Gecko 68 on RZ/G2E (初期ビルド) では Total 1345.30sec (chat: 159.64, photo: 796.75, bems: 223.66, graph: 165.24) - 全体的に高速書いている中で photo だけが明らかに遅くなっている
  - Gecko 68 on RZ/G2E (初期ビルド, WebRender 有効) では Total 1344.76sec (chat: 158.96, photo: 782.05, bems: 233.23, graph: 170.52) - DOM 操作メインなので WebRender が関係するような処理ではない。
  - 低性能・低解像度環境向けパラメータでのビルド例: https://dombench-iwg22m.netlify.com/

## HTML5test (参考)
- [HTML5 test](http://html5test.com/)
  - 各項目の結果まで保存するときは `Save Results` で表示される QR コードを読み取るなどして結果 URL を記録する
  - 一般的な PC 版でのスコア例 (組み込みボードでは一部 API が動かなかったりするとスコアが低くなる):
  - Firefox 60 = 497
  - Firefox 52 = 474
  - Firefox 45 = 456
  - Firefox 40 = 429
  - Chromium 60 = 523
  - Chromium 50 = 489
  - Chromium 40 = 456
  - Edge 13 = 433
  - Edge 12 = 377
  - IE 11 = 312
  - Safari 9.1 = 370
  - Safari 9.0 = 360

| Board                | Browser     | Result   | Note                 |
| -------------------: | ----------: | -------: | -------------------: |
| iWave RZ/G1M         | Firefox 52  |          | 201711 build, BSP2.0 |
| iWave RZ/G1M         | Firefox 60  | 477      | 201810 build         |
| R-Car M3 Starter Kit | Firefox 60  | 477      |                      |
| RZ/G2E               | Firefox 60  | 489/555  |                      |
| RZ/G2E               | Firefox 68  | [484/555](http://html5test.com/s/7117f247c20de319.html) | 初期ビルド |

## 計測環境

測定環境についてのメモ

- OS について
  - Android などと明記されていないものはすべて Open Embedded の標準 BSP を利用
- CPU Arch について
  - aarch32 と aarch64 両方ある環境についてはいずれか明記する
  - RZ/G1 シリーズは aarch32、RZ/G2 シリーズは aarch64 など片方しかないものは割愛

- Dragon Board 410c
  - 購入時初期の Android には Firefox 38 が同梱されている
  - Chromium や Firefox のビルドをして動作可能
- Raspberry Pi 3
  - Raspbian 標準では Chromium が同梱されている
  - `apt-get install firefox-esr` で Firefox ESR をインストールしたもの
    - Firefox 52 時点では Compositing は Basic だし AzureCanvasAccelerated = 0, HW_COMPOSITING = blocked, OPENGL_COMPOSITING = unavailable となっているビルド (設定)
- [Rock Pi 4](https://wiki.radxa.com/Rockpi4)
  - RK3399 搭載で低価格高性能な Raspberry Pi 互換ボード
  - [Debian aarch64 4.4.154.c83 カスタムイメージ](https://github.com/SX-GitHub/Debian-ARM64-RockPi4/releases/tag/4.4.154.c83)
  - Firefox ESR 60.7 - apt install で導入可能
  - max cpu/gpu と書いているものは CPU/GPU governor を performance (動作周波数最大) に設定している状態での計測。GPU はすぐに最大周波数になる (特に 4core 側) が GPU 系のベンチは周波数が上がらないままのことがあり、governor 設定によってスコアが大きく変わる
- iWave RZ/G1M
  - Firefox 52 201711 build, BSP2.0
    - [Linux 4.4 の BSP 2.0 リリース](https://github.com/renesas-rz/meta-renesas/releases/tag/certified-linux-v2.0.0)向けの Firefox 52 をビルドしたモノ
    - egl, openmax, webgl, canvas-gpu を有効化したビルド
  - Firefox 52 201712 build, BSP2.0
    - [Linux 4.4 の BSP 2.0 リリース](https://github.com/renesas-rz/meta-renesas/releases/tag/certified-linux-v2.0.0)向けの Firefox 52 をビルドしたモノ
    - egl, openmax, webgl, canvas-gpu を有効化したビルド
  - Firefox 60 (201810 build)
    - [Firefox 60](https://github.com/webdino/meta-browser/tree/firefox-60esr) ([webdino/meta-browser:b4302ae403b7d6994a3ec1efab3728ffd462f9ef](https://github.com/webdino/meta-browser/commit/b4302ae403b7d6994a3ec1efab3728ffd462f9ef))をビルド
    - egl, openmax, webgl, canvas-gpu を有効化
- R-Car M3
  - Firefox 60
    - [Renesas-Yocto-v3.9.0](https://github.com/renesas-rcar/meta-renesas/releases/tag/Renesas-Yocto-v3.9.0)向けに[Firefox 60](https://github.com/webdino/meta-browser/tree/firefox-60esr) ([webdino/meta-browser:b4302ae403b7d6994a3ec1efab3728ffd462f9ef](https://github.com/webdino/meta-browser/commit/b4302ae403b7d6994a3ec1efab3728ffd462f9ef))をビルド
    - egl, openmax, webgl, canvas-gpu を有効化
    - Firefox 60時点では[IonMonkeyにaarch64対応が入っていない](https://bugzilla.mozilla.org/show_bug.cgi?id=1380129)ため、JavaScriptの実行は遅い
- [R-Car E3 (Ebisu-4D)](https://elinux.org/R-Car/Boards/Ebisu)
  - Firefox 60
    - Stylo 有効。R-Car M3 のもの同様 IonMonkey 有効化できていない
- RZ/G2E Reference board
  - Firefox 60
    - Stylo 有効。R-Car M3 のもの同様 IonMonkey 有効化できていない
  - Firefox 68
    - IonMonkey 有効。WebRender 有効。

## 関連リンク

- [AreWeFastYet](https://arewefastyet.com/)
  - Mozilla が日々開発版ビルドで自動テストして結果を公開しているサイト (主に JS テスト用)
  - 自動テスト用のツール Raptor: https://wiki.mozilla.org/Performance_sheriffing/Raptor
- [Talos テスト](https://github.com/mozilla/gecko-dev/tree/master/testing/talos/talos/tests)
  - Mozilla が自動テストしている
- [Blink Performance Tests](https://chromium.googlesource.com/chromium/src/+/master/docs/speed/benchmark/harnesses/blink_perf.md#Canvas-Tests)
  - Blink チームのマイクロベンチマーク集。Web アクセス用コピー (2020/01時点): https://blink-perf-tests.now.sh/
- [WebKit のパフォーマンステスト](https://svn.webkit.org/repository/webkit/trunk/PerformanceTests/)
  - WebKit のテスト集のうちパフォーマンスのもの。Web アクセス用コピー (2020/01時点):  https://webkit-performance-tests.now.sh
