# RZ/G シリーズメモ
このページは Renesas Electronics RZ/G シリーズ (RZ/G1x, RZ/G2x) に関するメモページです。ボードの使用や入手先などについては [開発ボードのページ](Developer-Boards) を参照してください。

## RZ/G ファミリ

> Renesas では独自コア搭載の RL78, RX, RH850 などの後継として [2013 年から出している](https://www.renesas.com/ja-jp/about/web-magazine/edge/solution/16-rz.html) ARM コア搭載プロセッサの [RZ ファミリ](https://www.renesas.com/ja-jp/products/microcontrollers-microprocessors/rz.html) のうち、ハイエンド製品として RZ/G ファミリを展開している。シリーズとしては Cortex-A9 搭載で内蔵メモリが大きい (10MB の SRAM を搭載) RZ/A シリーズが最初にリリースされ、その後リアルタイム性能重視の RZ/T シリーズに次いで 3 番目のシリーズで Open OS (Yocto Linux) 環境向けのハイエンド製品としてリリースされたのが RZ/G シリーズです。

![RZ ファミリの位置づけ (出典: Renesas)](https://www.renesas.com/ja-jp/media/about/web-magazine/edge/solution/15-rz/img_01.jpg)
![Linux 採用の背景 (出典: APS)](https://www.aps-web.jp/magazine/renesas/v14/images/fig1.jpg)

また「RZ/G Linuxプラットフォーム」という場合 SoC 単体やボード単体ではなく「①RZ/Gプロセッサ」、「②Linuxパッケージ」、「③クラウド開発環境」、「④ミドルウェア」、「⑤量産可能な開発ボード」の 5 つの要素をまとめたものを指す。逆に、それらをまとめて提供していること、開発環境やミドルウェアなどまでの検証を行っているという特徴がある。

そのうち Linux パッケージに関しては Linuxカーネルやデバイスドライバ、H.264 CODEC、GStreamer、OpenGL、セキュリティ、GUIフレームワークなどをパッケージ化しており、GUI フレームワーク部分は Ver.1 では Qt のみだったが 2017/10 リリース予定の Ver.2 で HTML5 にも対応する。

![検証済み Linux パッケージ (出典: APS)](https://www.aps-web.jp/magazine/renesas/v14/images/fig2.jpg)

## [RZ/G1 グループ](https://www.renesas.com/jp/ja/products/microcontrollers-microprocessors/rz/rzg/rzg1.html)
RZ/G ファミリ最初の世代。

> 高性能32ビットRZ/G1プロセッサは、1GHz以上のArm®Cortex®-Aコア、3Dグラフィックスエンジン、フルハイビジョン（HD）ビデオエンジン、セキュアIP、およびPCIe、SATA、SATA、Gbit Etherなどの高速インターフェイス、および産業分野の組み込み機器に必要なその他の周辺機能が搭載されています。


### ビルド
BSP のビルドに必要なソースは github に公開されている (プロプライエタリドライバは別途ダウンロード)。それを使ったビルド手順については eLinux サイトに掲載されている。Gecko を含めたビルドを行う手順に関しては [meta-browser repo の wiki](https://github.com/webdino/meta-browser/wiki) を参照してください。各ボード毎、Gecko バージョン毎のビルド手順などが書かれています。

* [eLinux - RZ/G](http://elinux.org/RZ-G)
  * [RZ/G Yocto 1.6.1](http://elinux.org/RZ-G/Boards/Yocto)
  * [RZ/G Yocto 2.0](http://elinux.org/RZ-G/Boards/Yocto_2.0)
  * [R-Car Gen3 Yocto 2.1](https://elinux.org/R-Car/Boards/Yocto-Gen3)
* [meta-browser wiki]((https://github.com/webdino/meta-browser/wiki))
  * [RZ/G1E (Yocto 1.6) 向けのビルド](https://github.com/webdino/meta-browser/wiki/Build-RZ-G1E)
  * [RZ/G1E (Yocto 2.0) 向けのビルド](https://github.com/webdino/meta-browser/wiki/Build-RZ-G1E-Yocto2.0)
  * [R-Car Gen3 (Yocto 2.1) 向けのビルド](https://github.com/webdino/meta-browser/wiki/Build-RCar-Gen3-Yocto2.1)


### 開発の Tips
コンソールへのアクセスはボード上でのターミナルの他、DBG ポートに USB 接続して cu でコンソール接続するか、PC/Mac からネットワーク共有をして割り当てられている IP アドレスに対して ssh 接続する。

その他、meta-browser の wiki を参照:
https://github.com/webdino/meta-browser/wiki/Tips-RZ-G1E

### プレスリリース

* プレスリリース
  * 2015/04 [複数の動画処理や3Dグラフィックスに対応したHMIソリューション 「RZ/Gシリーズ」を製品化](https://www.renesas.com/ja-jp/about/press-center/news/2015/news20150428.html)
    * サンプル価格はRZ/G1Eが4,000円（税別）となっております。量産は、2016年7月より開始し、2017年7月には合計で月産10万個を計画しております。


### 解説記事、掲載記事

* APS マガジン
  * 2017/03 [ARM＋Linux＋クラウド＋ミドルウェア＋量産ボード。一括供給で産業分野に攻勢をかけるルネサスの底力。](https://www.aps-web.jp/magazine/renesas/v14/)
* [Renesas Edge](https://www.renesas.com/ja-jp/about/web-magazine/edge.html)
  * [ARMコア採用ルネサスマイクロコンピュータがデビュー](https://www.renesas.com/ja-jp/about/web-magazine/edge/solution/15-rz.html)
* 2013/08 APS -ARM PARTNERS SUCCESS - Volume.7
  * [生まれ変わるルネサス、その素顔に迫る。RZ誕生までの秘話とその狙い。](https://www.renesas.com/ja-jp/about/web-magazine/edge/solution/16-rz.html)


## [RZ/G2 グループ](https://www.renesas.com/jp/ja/products/microcontrollers-microprocessors/rz/rzg/rzg2.html)
RZ/G ファミリ 2 世代目。RZ/G1 は 32bit だったがこちらは 64bit (Cortex-A53,57) になっており、BSP も 64bit 限定でのサポートになっていることに注意。

