# Project Gecko Embedded
Gecko Embedded プロジェクトは、実際の商用組込製品で使い易いよう Gecko (Firefox ブラウザのエンジン) を組み込みプラットフォームへと移植するプロジェクトです。 具体的には組み込み Linux のデファクトとなっている Yocto (OpenEmbedded) で組み込み SoC と標準的な開発ボードへの移植とパフォーマンスチューニングを行っていいます。

* [プロジェクト発表時に使用したスライド](http://www.slideshare.net/dynamis/project-gecko-embedded)

## プロジェクトの目的と背景
TODO: プロジェクトの目的と背景を書く。

## ターゲットプラットフォーム
現在このプロジェクトでは次の SoC への移植を行っています (Alphabetical Order)

* NXP (Freescale) - [i.MX シリーズ](http://www.nxp.com/ja/products/microcontrollers-and-processors/arm-processors/i.mx-applications-processors:IMX_HOME)
  * 開発ボード: [SABRE Platform](http://www.nxp.com/ja/products/software-and-tools/hardware-development-tools/sabre-development-system/sabre-platform-for-smart-devices-based-on-the-i.mx-6-series:RDIMX6SABREPLAT?#MCIMX6Q-SDP), [Wandboard](http://www.wandboard.org/) など
* Renesas Electronics - [RZ/G シリーズ](http://elinux.org/RZ-G)
  * 開発ボード: [RZ/G1E Starter Kit (ISLAY)](http://elinux.org/RZ-G/Boards/SK-RZG1E), [Armadillo 1500 (RZ/G1M)]
(http://armadillo.atmark-techno.com/armadillo-eva-1500) など

それぞれのボードの入手方法については[評価ボードのページ](Developer-Boards)を参照して下さい。

## プロジェクトのリポジトリ
* [meta-browser](https://github.com/mozilla-japan/meta-browser)
  * Firefox の Yocto/OpenEmbedded 用レシピを開発するリポジトリです
  * Upstream 先は [OSSystems/meta-browser](https://github.com/OSSystems/meta-browser) です
* [gecko-dev](https://github.com/mozilla-japan/gecko-dev)
  * Gecko (mozilla-central) のプロジェクト用フォークです
  * Upstream 先は [mozilla-central](http://hg.mozilla.org/mozilla-central) です

## ビルド手順、設定手順、開発 Tips など
こちらの Wiki ではプロジェクト全体のメモを中心にしています。各ボード向けのビルド手順などは [meta-browser リポジトリの Wiki](https://github.com/mozilla-japan/meta-browser/wiki) を参照してください。

## 最新情報＆参加するには
* Blog @ dev.mozilla.jp
  * https://dev.mozilla.jp/project/gecko-embedded/
* Gecko Embedded ML (Google Group)
  * https://groups.google.com/d/forum/gecko-embedded
