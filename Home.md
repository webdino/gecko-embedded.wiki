# Project Gecko Embedded
Gecko Embedded プロジェクトは、実際の商用組込製品で使い易いよう Gecko (Firefox ブラウザのエンジン) を組み込みプラットフォームへと移植するプロジェクトです。 具体的には、組み込み製品で使われる標準的な SoC や開発ボードへの移植、安定化、高速化を行い、誰でもそれを簡単に利用できるよう組み込み Linux のデファクトである Yocto (OpenEmbedded) 向けのレシピ (レイヤー) 作成していきます。

* [プロジェクト発表時に使用したスライド](http://www.slideshare.net/dynamis/project-gecko-embedded)

## プロジェクトの目的と背景
Gecko Embedded プロジェクトでは、誰もが簡単に組み込み製品の中で Web ブラウザエンジンを利用可能にすることを目指しています。特定の製品カテゴリ、特定のハードウェアに特化してしまったり、商用製品では使われない SoC などを用いたプロトタイピング向けのボードではなく、幅広い業界の実製品で利用しやすい形でブラウザエンジンを提供します。そうすることでオープンソース本来の、作者の許諾を得たり、ビジネス的な制限を受けることなく、自由に製品化に利用できることが活かされ、このプロジェクトに直接参加する企業による製品化はもちろん、参加していない企業による製品化も促進され、Web プラットフォームの適用範囲が広がることを期待しています。

Mozilla はもちろん、企業、大学、研究者、個人の貢献者が集まるコミュニティ全体で協力していくことで、品質や開発速度を向上し、デザインやサービスも含めた幅広いアイデアや知見を集め、共通のベースラインとしてのブラウザエンジンを使い、製品開発はそれぞれの差別化要素に注力していくことでより魅力的な製品を世界に送り届けましょう。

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
* [meta-mozwayland](https://github.com/ashie/meta-mozwayland)
  * ルネサスRZ/Gシリーズ上のWaylandやGTK+等のライブラリを更新するためのYoctoレシピです。
  * 標準で提供されているWaylandやGTK+はバージョンが古く、FirefoxのUIが正常に機能しないため、できる限り最新のライブラリをこのレシピで提供しています。

## ビルド手順、設定手順、開発 Tips など
こちらの Wiki ではプロジェクト全体のメモを中心にしています。各ボード向けのビルド手順などは [meta-browser リポジトリの Wiki](https://github.com/mozilla-japan/meta-browser/wiki) を参照してください。

## 最新情報＆参加するには
* Blog @ dev.mozilla.jp
  * https://dev.mozilla.jp/project/gecko-embedded/
* Gecko Embedded ML (Google Group)
  * https://groups.google.com/d/forum/gecko-embedded
* コミットメール: mozilla-japan@ml.commit-email.info
  * 参加方法: http://www.commit-email.info/ を参考に、mozilla-japan@ml.commit-email.info にsubscribeメールを投げてください。
