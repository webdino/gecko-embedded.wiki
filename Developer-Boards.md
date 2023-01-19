## 開発用の評価ボードとその入手先

現在このプロジェクトのメンバーで実際に使用しているか対象として検討している各 SoC (MPU, Application Processor) とその評価ボードと入手先をまとめています。各チップベンダーで提供するリファレンス評価ボードをメインに、入手性や価格も考慮してそれ以外のボードも含めています。

但し、Gecko を商用組み込み製品で採用しやすい形で提供することが目的であるため、高性能で低価格なボードであってもプロトタイプやホビー用途向けの SBC など、製品開発時に採用が難しい SoC を用いたボードや、Yocto Project (Open Embedded) の BSP が提供されていないボードは対象外とします。


--------------------------------------------------------------------------------
## NXP (Freescale) - i.MX
組み込み製品で幅広く採用されている NXP (Freescale) の i.MX アプリケーションプロセッサの情報をまとめます。

- [i.MX Applications Processors](http://www.nxp.com/ja/products/microcontrollers-and-processors/arm-processors/i.mx-applications-processors-based-on-arm-cores:IMX_HOME)
  - [i.MX 6 Series Applications Processors](http://www.nxp.com/ja/products/microcontrollers-and-processors/arm-processors/i.mx-applications-processors-based-on-arm-cores/i.mx-6-processors:IMX6X_SERIES?cof=0&am=0)
  - [i.MX 7 Series Applications Processors](http://www.nxp.com/ja/products/microcontrollers-and-processors/arm-processors/i.mx-applications-processors-based-on-arm-cores/i.mx-7-processors:IMX7-SERIES)
    - 低消費電力 IoT 向け。純粋な性能としては Coretex-A9 の i.MX6 シリーズの方が高い
  - [IMXLINUX: Embedded Linux for i.MX Applications Processors](http://www.nxp.com/ja/products/microcontrollers-and-processors/arm-processors/i.mx-applications-processors-based-on-arm-cores/i.mx53-processors/embedded-linux-for-i.mx-applications-processors:IMXLINUX)
  - [i.MX @ Wikipedia(en)](https://en.wikipedia.org/wiki/I.MX), [i.MX @ Wikipedia(ja)](https://ja.wikipedia.org/wiki/I.MX)

### NXP - i.MX6
- [i.MX6 UL (Ultra Light)](http://www.nxp.com/ja/products/microcontrollers-and-processors/arm-processors/i.mx-applications-processors-based-on-arm-cores/i.mx-6-processors/i.mx6qp/i.mx-6ultralite-processor-low-power-secure-arm-cortex-a7-core:i.MX6UL)
  - CPU: Cortex-A7 up to 528MHz
  - **GPU なし**
  - Parallel LCD Display up to WXGA (1366x768)
  - 評価ボード: [MCIMX6UL-EVK: i.MX6 UltraLite Evaluation Kit](http://www.nxp.com/products/sensors/gyroscopes/i.mx6ultralite-evaluation-kit:MCIMX6UL-EVK) - $150, 2万円弱くらい
    - Expansion port として Arduino header もある

- [i.MX6S: i.MX 6Solo](http://www.nxp.com/ja/products/microcontrollers-and-processors/arm-processors/i.mx-applications-processors-based-on-arm-cores/i.mx-6-processors/i.mx6qp/i.mx-6solo-processors-single-core-multimedia-3d-graphics-arm-cortex-a9-core:i.MX6S)
  - CPU: Coretex-A9 up to 1GHz
  - GPU 3D: Vivante GC880 - 35Mtri/s 266Mpxl/s Open GL ES 2.0
  - GPU 2D (Vector Graphics) Emulated on GPU 3D
  - GPU 2D (Composition) - Vivante GC320 - 600Mpxl/s, BLIT
  - 搭載ボード: [Wandboard (WBSOLO)](http://www.wandboard.org/) - [Wiki](http://wiki.wandboard.org) - $79
    - WandBoard (WBSOLO) 入手先: [Digi-Key](http://www.digikey.jp/product-detail/ja/wandboard-org/WBSOLO/1406-0001-ND/3900189)
    - RAM 512MB
    - GPIO/I2C などのピン配置は[ユーザガイド](http://wandboard.org/images/downloads/wandboard-user-guide-20130208.pdf) の P7 に記載。GPIO ピンの配置は [Wiki にも記載あり](http://wiki.wandboard.org/External_gpios)

- [**i.MX6DL: i.MX 6DualLite**](http://www.nxp.com/ja/products/microcontrollers-and-processors/arm-processors/i.mx-applications-processors/i.mx-6-processors/i.mx6qp/i.mx-6duallite-processors-dual-core-3d-graphics-hd-video-arm-cortex-a9-core:i.MX6DL)
  - CPU: 2x Cortex-A9 up to 1GHz
  - GPU 3D: Vivante GC880 - 35Mtri/s 266Mpxl/s Open GL ES 2.0
  - GPU 2D(Vector Graphics) - Emulated on GPU 3D
  - GPU 2D(Composition) - Vivante GC320 - 600Mpxl/s, BLIT
  - **公式評価ボード: [SABRE Platform for Smart Devices](http://www.nxp.com/ja/products/software-and-tools/hardware-development-tools/sabre-development-system/sabre-platform-for-smart-devices-based-on-the-i.mx-6-series:RDIMX6SABREPLAT?#MCIMX6Q-SDP)**
    - このプロジェクトの i.MX シリーズ対応開発のメインで使用しているボードです。
  - 搭載ボード: [Wandboard (WBDUAL)](http://www.wandboard.org/) - [Wiki](http://wiki.wandboard.org) - $99
    - WandBoard (WBDUAL) 入手先: [Digi-Key](http://www.digikey.jp/product-detail/ja/wandboard-org/WBDUAL/1406-0004-ND/3900192) - 本プロジェクトではまだ利用していません (貢献者募集中)
    - RAM 1GB
    - WiFi/Bluetooth にも対応しているが技適は通してないので注意 (技適通過ボードとしては [ConnectCore 6](http://www.digi-intl.co.jp/products/wireless-wired-embedded-solutions/solutions-on-module/connectcore/connectcore-imx6.html) などがあるが本プロジェクトでは未対応)

- [i.MX6D: i.MX 6Dual](http://www.nxp.com/ja/products/microcontrollers-and-processors/arm-processors/i.mx-applications-processors-based-on-arm-cores/i.mx-6-processors/i.mx6qp/i.mx-6dual-processors-dual-core-3d-graphics-hd-video-multimedia-arm-cortex-a9-core:i.MX6D)
  - CPU: 2x Cortex-A9 up to 1.2GHz
  - GPU 3D: Vivante GC2000 - 200Mtri/s 1000Mpxl/s, OpenGL ES 3.0 & Halti, CL EP
  - GPU 2D (Vector Graphics): Vivante GC355 - 300Mpxl/s, OpenVG 1.1
  - GPU 2D (Composition): Vivante GC320 - 600Mpxl/s, BLIT

- [i.MX6Q: i.MX 6Quad](http://www.nxp.com/ja/products/microcontrollers-and-processors/arm-processors/i.mx-applications-processors-based-on-arm-cores/i.mx-6-processors/i.mx6qp/i.mx-6quad-processors-high-performance-3d-graphics-hd-video-arm-cortex-a9-core:i.MX6Q)
  - CPU: 4x Cortex-A9 up to 1.2 GHz
  - GPU 3D: Vivante GC2000 - 200Mtri/s 1000Mpxl/s, OpenGL ES 3.0 & Halti, CL EP
  - GPU 2D(Vector Graphics): Vivante GC355 - 300Mpxl/s, OpenVG 1.1
  - GPU 2D(Composition): Vivante GC320 - 600Mpxl/s, BLIT
  - 搭載ボード: [Wandboard (WBQUAD)](http://www.wandboard.org/) - [Wiki](http://wiki.wandboard.org) - $129
    - WandBoard (WBQUAD) 入手先: [Digi-Key](http://www.digikey.jp/product-detail/ja/wandboard-org/WBQUAD/1406-0005-ND/4156518) - 本プロジェクトではまだ利用していません (貢献者募集中)
    - RAM 2GB
    - WiFi/Bluetooth にも対応しているが技適は通してないので注意 (技適通過ボードとしては [ConnectCore 6](http://www.digi-intl.co.jp/products/wireless-wired-embedded-solutions/solutions-on-module/connectcore/connectcore-imx6.html) などがあるが本プロジェクトでは未対応)
    - GPIO/I2C などのピン配置は[ユーザガイド (Quad 用)](http://www.wandboard.org/images/downloads/wbquad-revb1-userguide.pdf) の P7 に記載。GPIO ピンの配置は [Wiki にも記載あり](http://wiki.wandboard.org/External_gpios)
    - 使い方やビルドなどが書かれた記事も参照: [Wandboard Quad Unboxing, Getting Started with Android and Linux (via The Yocto Project)](http://www.cnx-software.com/2013/07/25/wandboard-quad-unboxing-getting-started-with-android-and-linux-via-the-yocto-project/) 

### NXP - i.MX7
- [i.MX7S: i.MX 7Solo](http://www.nxp.com/ja/products/microcontrollers-and-processors/arm-processors/i.mx-applications-processors-based-on-arm-cores/i.mx-7-processors/i.mx-7solo-processors-heterogeneous-processing-with-arm-cortex-a7-and-cortex-m4-cores:i.MX7S)
  - CPU: Cortex-A7 1GHz and Cortex-M4 266MHz
- [i.MX7D: i.MX 7Dual Processors](http://www.nxp.com/ja/products/microcontrollers-and-processors/arm-processors/i.mx-applications-processors-based-on-arm-cores/i.mx-7-processors/i.mx-7dual-processors-heterogeneous-processing-with-dual-arm-cortex-a7-cores-and-cortex-m4-core:i.MX7D)
  - CPU: Cortex-A7 1GHz dual and Cortex-M4 266MHz
  - 搭載ボード: [Armadillo-X1](http://armadillo.atmark-techno.com/armadillo-x1) - 製品向け量産ボード (開発中)
    - RAM 512MB
    - タッチパネル
  - 搭載ボード: [i.MX7 96Boards](https://www.youtube.com/watch?v=F2EsjiLxGds) - 発表済みだが 2016/09 現在で未発売

### NXP - i.MX8
- [i.MX8](http://www.nxp.com/products/microcontrollers-and-processors/arm-processors/i.mx-applications-processors/i.mx-8-processors/i.mx-8-family-arm-cortex-a53-cortex-a72-virtualization-vision-3d-graphics-4k-video:i.MX8)
  - CPU: ARM Cortex-A53 quad and ARM Cortex-A72 dual and Cortex-M4F dual


--------------------------------------------------------------------------------
## Qualcomm - Snapdragon
一般には Qualcomm の SoC はスマホやタブレット市場向けですが、[一部 IoT や Embedded 向けと謳われているものがあり](https://developer.qualcomm.com/get-started/embedded-computing)、ここではそれらの情報をまとめます。本プロジェクトは現時点では Snapdragon シリーズでの最適化・安定化などには注力しておりませんが、96Boards のみ [Project Onyx](Project-Onyx) として一部プロトタイピング環境や Node との組み合わせ部分の開発環境として利用しています。

- Snapdragon for Embedded
  - [Qualcomm Snapdragon Embedded Solutions (紹介スライド)](https://www.ioeday.com/sites/default/files/Breakout_Embedded_TiaCassett_English.pdf)
  - [Embedded Computing (組み込み採用事例など)](https://www.qualcomm.com/products/snapdragon/embedded-computing)
    - [LinkNYC (ニューヨークの WiFi キオスク端末のタブレット部分)](https://www.qualcomm.com/news/onq/2016/02/19/linknyc-officially-launches-free-gigabit-wi-fi-powered-qualcomm-solutions) や [Compulab Utilite 2 (ポータブルコンピュータ)](https://www.qualcomm.com/products/snapdragon/portable-computers/compulab-utilite2) など比較的小規模採用事例
  - 2014 年当初は Snapdragon 410/600 が [Amazon Fire TV (STB)](https://www.qualcomm.com/news/snapdragon/2014/04/02/new-amazon-fire-tv-powered-snapdragon-600-processor), [LyveHome (Media Storage)](https://www.qualcomm.com/news/snapdragon/2014/02/07/lyvehome-demo-store-more-videos-and-photos) など AOSP ベースのモノから採用
  - [2014 年 6 月に Linaro と QR-Linux による Linux サポートも開始](https://www.qualcomm.com/news/snapdragon/2014/06/04/linux-now-available-embedded-snapdragon-processors)

- [Snapdragon 410](https://developer.qualcomm.com/hardware/snapdragon-410)
  - CPU: Cortex-A53 1.2GHz quad core
  - GPU: Adreno 306 400MHz
  - 開発ボード: [Dragon Board 410c](https://developer.qualcomm.com/hardware/dragonboard-410c)
    - Qualcomm Snapdragon 400 シリーズで最初にリリースされた開発ボード。Linaro 96Boards の一つであり、詳細はそちらの項目を参照。
  - その他のボードは [Snapdragon 410 のページ](https://developer.qualcomm.com/hardware/snapdragon-410) を参照
- [Snapdragon 600 (APQ8064)](https://developer.qualcomm.com/hardware/snapdragon-600)
  - CPU: ~1.9GHz Krait 300 quad core (Cortex-A15 対抗のコア)
  - GPU: Adreno 320 
  - 開発ボードは [Snapdragon 600 のページ](https://developer.qualcomm.com/hardware/snapdragon-600) を参照
- Snapdragon 800
  - CPU: ~2.3GHz Krait 400 quad-core
  - GPU: Adreno330
  - 開発ボードは [Dragon Board 800 のページ](https://developer.qualcomm.com/hardware/dragonboard-800) を参照
- Snapdragon 810
  - CPU: octa-core
  - GPU: Adreno 430
  - 開発ボードは [Dragon Board 810 のページ](https://developer.qualcomm.com/hardware/dragonboard-810) を参照
- Snapdragon 810
  - CPU: 2.2GHz Kryo quad-core
  - GPU: Adreno 530
- [Additional Board](https://developer.qualcomm.com/hardware/additional-snapdragon)
  - Snapdragon 800, 810 以外にも 805, 820 などのボードがある。なお、Qualcomm の SoC は他のベンダーのものに比べて組み込みでも比較的ハイエンド向けの需要が高い (というかハイエンド向けの需要は Snapdragon に集中している)。


--------------------------------------------------------------------------------
## Renesas Electronics - RZ/G
Renesas Electronics がオープン OS や 3D グラフィックス、FullHD ビデオコーデックが必要な機器向けに設計した高機能プロセッサ RZ/G プロセッサの情報をまとめます。

- [RZ シリーズ (ファミリ)](https://www.renesas.com/ja-jp/products/microcontrollers-microprocessors/rz.html)
  - FullHD サポート
  - 画像表示 + 3D、動画対応
  - Linux BSP: http://elinux.org/RZ-G
  - U-Boot、Kernel、ルートファイルシステムはYocto Projectを利用して提供されます
  - Kernelバージョン：LTSI-3.10
- RZ/G1,2 各グループ内の製品は性能レンジの下から RZ/GxE (Economical), RZ/GxN, RZ/GxM (Mid-Range), RZ/GxH (Highest Performance) という命名規則になっている

### [Renesas Electronics - RZ/G1](https://www.renesas.com/jp/ja/products/microcontrollers-microprocessors/rz/rzg/rzg1.html)

- [RZ/G1C](https://www.renesas.com/ja-jp/products/microcontrollers-microprocessors/rz/rzg/rzg1c.html)
  - CPU: Cortex-A7 1.0GHz dual
  - GPU: [PowerVR](Power-VR) SGX531 260MHz
  - USB2.0, Gigabit Ethernet, CAN, GPIO, HDMI, LVDS
  - **開発キット**: [iWave RZ/G1C-PF 開発キット](http://www.iwavejapan.co.jp/product/embedded%20BSP%20G1C.html)
    - Renesas Marketplace: [iWave RZ/G1C-PF開発セット](https://mp.renesas.com/ja-jp/rzg/marketplace/board/RZGB000005.html)
    - Raspberry Pi と一部コネクタの配置や 40pin I/O 拡張コネクタが共通化されているカードサイズボード (85mm x 56mm)

- [**RZ/G1E**](https://www.renesas.com/ja-jp/products/microcontrollers-microprocessors/rz/rzg/rzg1e.html)
  - CPU: Cortex-A7 1.0GHz dual
  - GPU: [PowerVR](Power-VR) SGX540 260MHz
  - **公式評価ボード (Starter Kit): [RZ/G1E-SK = ISLAY](http://elinux.org/RZ-G/Boards/SK-RZG1E)**
    - Starter Kit 入手先: [Digi-Key](http://www.digikey.jp/product-detail/ja/renesas-electronics-america/YR8A77450S000BE/YR8A77450S000BE-ND/5956305) - [English Page](http://www.digikey.com/product-search/en?keywords=renesas%20rz%20G1E) - $300 程度
    - ドライバが評価版になっており 3 時間以上連続起動できないことに注意 (issue #11)
  - 外部タッチパネル: [LCD-KIT-B01](http://www.apnet.co.jp/product/xg/items/lcd_kit_b01.html) - 2.5 万円くらい
  - **開発キット: [iWave RZ/G1E-PF 開発キット (iW-RainboW-G22D-SODIMM)](http://www.iwavejapan.co.jp/product/renesas%20rz-g1e-dev-kit.html) - [English Page](http://www.iwavesystems.com/rz-g1m-qseven-development-kit.html)**
    - Renesas Marketplace: [iWave RZ/G1E 開発セット](https://mp.renesas.com/ja-jp/rzg/marketplace/board/RZGB000004.html)
    - Memory 512MB, 4.3 インチタッチパネルの解像度は 480x272
  - 廉価版ボード: [LCB SILK](http://elinux.org/R-Car/Boards/SILK) - 本プロジェクトではまだ利用していません (貢献者募集中)

- [RZ/G1N](https://www.renesas.com/ja-jp/products/microcontrollers-microprocessors/rz/rzg/rzg1n.html)
  - CPU: Cortex-A15 1.5GHz Dual
  - GPU: [PowerVR](Power-VR) SGX544MP2 dual 312MHz
  - NOTE: 発熱が大きめでヒートシンクを大きくするかファンが必要になることがある
  - **開発キット: [iWave RZ/G1N-PF 開発キット](http://www.iwavejapan.co.jp/product/RENESASRZPLATFORM.html)
    - Renesas Marketplace: [iWave RZ/G1N 開発セット](https://mp.renesas.com/ja-jp/rzg/marketplace/board/RZGB000003.html)

- [**RZ/G1M**](https://www.renesas.com/ja-jp/products/microcontrollers-microprocessors/rz/rzg/rzg1m.html)
  - CPU: Cortex-A15 1.5GHz dual
  - GPU: [PowerVR](Power-VR) SGX544MP2 dual 520MHz
  - NOTE: 発熱が大きめでヒートシンクを大きくするかファンが必要になることがある
  - **公式評価ボード (スターターキット): [RZ/G1M-SK = HIGHLAND](http://elinux.org/RZ-G/Boards/SK-RZG1M)**
    - ドライバが評価版になっており 3 時間以上連続起動できないことに注意 (issue #11)
    - Starter Kit 入手先: [Digi-Key](http://www.digikey.jp/product-detail/ja/renesas-electronics-america/YR8A77430S000BE/YR8A77430S000BE-ND/5956304) - [English Page](http://www.digikey.com/product-detail/en/renesas-electronics-america/YR8A77430S000BE/YR8A77430S000BE-ND/5956304) - $400 程度
  - 評価ボード: [Armadillo-EVA 1500](http://armadillo.atmark-techno.com/armadillo-eva-1500)
    - [Armadillo-EVA 1500 入手先リンク集](http://www.atmark-techno.com/purchase/onlineshop) - 10万円くらい
    - Armadillo シリーズは製品用の量産ボード、Armadillo-EVA シリーズは SoC の評価ボード
    - Yocto レシピは[別途 DVD を請求](http://armadillo.atmark-techno.com/news/20141212/yocto)する必要があるようです。
  - **開発キット: [iWave RZ/G1M Q7 開発キット (RainboW-G20D Q7)](http://www.iwavejapan.co.jp/product/renesas%20rz-g1m-dev2.html) - [English Page](http://www.iwavesystems.com/rz-g1m-qseven-development-kit.html)**
    - Renesas Marketplace: [iWave RZ/G1M 開発セット](https://mp.renesas.com/ja-jp/rzg/marketplace/board/RZGB000002.html)
    - このプロジェクトの RZ/G シリーズ対応開発のメインで使用しているボードです
    - Memory 1GB, 7' タッチパネルの解像度は 800x480 と低め
    - 展示会などでのデモを見せるためのボードとして利用

- [RZ/G1H](https://www.renesas.com/ja-jp/products/microcontrollers-microprocessors/rz/rzg/rzg1h.html)
  - CPU: Cortex-A15 1.4GHz quad + Cortex-A7 780MHz quad
  - GPU: [PowerVR](Power-VR) G6400 520MHz
  - **開発キット: [iWave RZ/G1H-PF Q7 開発キット](http://www.iwavejapan.co.jp/product/RENESASRZG1H_DEV.html)
    - Renesas Marketplace: [iWave RZ/G1H 開発セット](https://mp.renesas.com/ja-jp/rzg/marketplace/board/RZGB000001.html)


### [Renesas Electronics - RZ/G2](https://www.renesas.com/jp/ja/products/microcontrollers-microprocessors/rz/rzg/rzg2.html)

- (RZ/G2 64-BIT MPUs with VERIFIED LINUX PACKAGE (チラシ PDF)](https://www.renesas.com/jp/ja/doc/products/mpumcu/doc/rz/r01pf0174jj0100-rzg2.pdf)

- [RZ/G2E](https://www.renesas.com/jp/ja/products/microcontrollers-microprocessors/rz/rzg/rzg2e.html)
  - CPU: Cortex-A53 1.2GHz dual
    - CPU は Raspberry Pi 3B と同じコア (コア数は半分)
  - GPU: [PowerVR](Power-VR) [GE8300](https://www.imgtec.com/powervr-gpu/ge8300/) 600MHz
    - GPU は [Raspberry Pi 3B (VideoCore-IV) より高性能](https://www.notebookcheck.net/VideoCore-IV-vs-PowerVR-GE8300_4017_9838.247598.0.html)
    - 公式サポート解像度は 1280x720 までであることに注意
  - **開発キット: シリコンリナックス RZ/G2E Reference board (ek874)**
    - Renesas Marketplace: [シリコンリナックス RZ/G2E Reference board (ek874)](https://mp.renesas.com/ja-jp/rzg/marketplace/board/RZGB000011.html)
    - 2GB DDR3L
  - ek874 は開発ツール同梱キットで[量産品の型番は cat874](https://si-linux.co.jp/index.php?CAT%2FCAT874)

- [RZ/G2M](https://www.renesas.com/jp/ja/products/microcontrollers-microprocessors/rz/rzg/rzg2m.html)
  - CPU: Cortex-A57 1.5GHz dual + Cortex-A53 1.2GHz quad
  - GPU: [PowerVR](Power-VR) GX6250 600MHz
  - **開発キット: ホープラン RZ/G2M Reference board (hihope-rzg2m)** (公式サイトに情報無し？)
    - Renesas Marketplace: [ホープラン RZ/G2M Reference board](https://mp.renesas.com/ja-jp/rzg/marketplace/board/RZGB000012.html)
    - 4GB DDR4

### [Renesas Electronics - R-Car](https://www.renesas.com/jp/ja/solutions/automotive/soc.html)
- [R-Car E3](https://www.renesas.com/jp/ja/solutions/automotive/soc/r-car-e3.html)
  - CPU: Cortex-A53 dual + Cortex-R7
  - GPU: [PowerVR](Power-VR) GE8300
  - Renesas R-Car Gen3 evaluation boards の Standard 版が [Ebisu (Ebisu-4D) board](https://elinux.org/R-Car/Boards/Ebisu)


--------------------------------------------------------------------------------
## SOCIONEXT - Platform SoC (本プロジェクト対応検討中)
SOCIONEXT では [Platform SoC](http://www.socionext.com/jp/products/customsoc/platformsoc/) と呼んでいるシリーズが ARM コア搭載の汎用アプリケーションプロセッサとなっており、Linux BSP を提供している。

- [MB86S71](http://www.socionext.com/jp/products/customsoc/platformsoc/portable.html)
  - CPU: ~1.6GHz Cortex-A15 dual-core + ~1.2GHz Cortex-A7 dual-core
  - GPU: Mali-T624 single core 400MHz
  - 開発ボード: [富士通エレクトロニクス F-Cue](http://www.fujitsu.com/jp/group/fei/business/products/f-cue/) - [仕様表](http://www.fujitsu.com/jp/group/fei/business/products/f-cue/spec/) - 30000円程度
    - CPU: 1.2GHz Cortex-A15 dual-core + 0.8GHz Cortex-A7 dual-core
    - RAM: 2GB
    - 96Boards 仕様準拠 (Linaro としてのリリースではない)
    - Linux BSP 以外に各種のミドルウェアを富士通エレクトロニクスが提供している。当然技適も通している。


--------------------------------------------------------------------------------
## Texas Instruments - Sitara  (本プロジェクト対応検討中)
TI のチップのうち [Sitara シリーズ](http://www.tij.co.jp/lsds/ti_ja/processors/sitara/products.page) が堅牢な ARM アプリケーション・プロセッサ製品ラインアップを提供。BeagleBoard.org と協働で BeagleBoard シリーズも展開しており開発ボードの人気と入手性も高い。

- [Processor SDK Linux Software Developer’s Guide](http://processors.wiki.ti.com/index.php/Processor_SDK_Linux_Software_Developer%E2%80%99s_Guide)
  - [Processor SDK Linux Release Notes](http://processors.wiki.ti.com/index.php/Processor_SDK_Linux_Release_Notes)
    - Linux Kernel: 4.4.19+ (2016 LTS), U-Boot: 2016.05, Yocto: 2.1 (Krogoth), Linaro Toolchain (5.3), Wayland: 1.9
  - Yocto Linux, Ubuntu, Debian などに対応。Ubuntu 14.04, 16.04 もサポート

- TI E2E Support Community
  - [Sitara Processors](https://e2e.ti.com/support/arm/sitara_arm/)

- **[AM57x シリーズ](http://www.tij.co.jp/lsds/ti_ja/processors/sitara/arm_cortex-a15/am57x/overview.page)**
  - [シリーズの SoC 比較図](http://www.tij.co.jp/general/docs/datasheetdiagram.tsp?genericPartNumber=AM5728&diagramId=59008)
  - CPU: Cortex-A15 500MHz/1.5GHz single/dual core
  - GPU: [PowerVR](Power-VR) SGX544/SGX544MP2 532MHz single/dual core (AM5718, AM5728 が GPU 搭載)
  - [C66x DSP](http://www.tij.co.jp/lsds/ti_ja/processors/dsp/c6000_dsp/c66x/overview.page), Cortex-M4, RPU-ICSS なども搭載
  - [Processor SDK for AM57x Sitara Processors - Linux and TI-RTOS support](http://www.ti.com/tool/processor-sdk-am57x)

- AM5718
  - CPU: Cortex-A15 500MHz/1.5GHz single
  - GPU 3D: [PowerVR](Power-VR) SGX544 532MHz (?) single
  - GPU 2D: GC320 single

- **AM5728**
  - CPU: Cortex-A15 1.5GHz dual
  - GPU 3D: [PowerVR](Power-VR) SGX544MP2 532MHz (?) dual
  - GPU 2D: GC320 single
  - **公式評価ボード: [AM572x Evaluation Module](http://www.ti.com/tool/tmdsevm572x)**
    - AM572x Evaluation Module の入手先: [TI Store](https://store.ti.com/ProductAccessories.aspx?ProductId=49895), [Digi-Key](http://www.digikey.com/product-search/en?mpart=TMDSEVM572X) - $599
    - 7" WVGA Capacitive Touch Screen LCD
  - 開発ボード: [BeagleBoard X15](https://beagleboard.org/x15) [eLinux ページも参照](http://www.elinux.org/Beagleboard:BeagleBoard-X15) - $240 程度

- [AM335x シリーズ](http://www.tij.co.jp/lsds/ti_ja/processors/sitara/arm_cortex-a8/am335x/overview.page)
  - CPU: Cortex-A8 300MHz ~ 1GHz single core
  - GPU: [PowerVR](Power-VR) SGX530 200MHz (GPU 搭載しているのは AM3359, AM3358, AM3354)
  - 開発ボード: [BeagleBone Black](https://beagleboard.org/black) - [eLinux ページも参照](http://elinux.org/Beagleboard:BeagleBoneBlack)
    - CPU: AM3359 (Cortex-A8 1GHz) を搭載

- [AM437x シリーズ](http://www.tij.co.jp/lsds/ti_ja/processors/sitara/arm_cortex-a9/am437x/overview.page)
  - CPU: Cortex-A9 300MHz ~ 1GHz single core
  - GPU: [PowerVR](Power-VR) SGX530 200MHz (AM4379, AM4378 が GPU 搭載)

- [AM5K2Ex](http://www.tij.co.jp/lsds/ti_ja/processors/sitara/arm_cortex-a15/am5k2ex/overview.page) (対象外)
  - CPU: Cortex-A15 1.25GHz ~ 1.4GHz dual/quad core
  - **GPU: なし**
  - 航空、通信、テレコム、産業用制御、プロセス制御、ミリタリーなどの用途想定でかなり高価 ($85.0~) だが GPU を搭載しておらずブラウザエンジンを用いたプラットフォーム向けではない


--------------------------------------------------------------------------------
### Toshiba - ApP Lite  (本プロジェクト未対応)
Toshiba は ApP Lite シリーズというアプリケーションプロセッサを持っており、TZ3000, TZ5000 といった高性能なシリーズは (計画段階で？) クローズしてしまったが TZ2000 シリーズが使える可能性あり。

- [TZ2000 シリーズ](http://toshiba.semicon-storage.com/jp/product/assp/applite/tz2000.html)
  - 音声・画像データマイニング及び通信セキュリティを強化したアプリケーションプロセッサ  
- [TZ2102XBG](http://toshiba.semicon-storage.com/jp/product/assp/applite/detail.TZ2102XBG.html)
  - CPU: Cortex-A9 600MHz
  - **GPU なし**
  - LCD: 最大 WVGA (800×480) 60fps
  - 公式開発ボード: [RBTZ2100-1MA (スターターキット)](RBTZ2100-1MA)


--------------------------------------------------------------------------------
## MediaTek - xxx  (本プロジェクト未対応)
後日追記。


--------------------------------------------------------------------------------
## Linaro - 96Boards シリーズ
[Linaro](http://www.linaro.org/) がオープンな仕様に基づき各 ARM Cortex−A SoC を搭載した低コストでフットプリントの小さい[ボードとプラットフォームを提供](https://www.linaro.org/news/linaro-announces-96boards-initiative-accelerate-arm-software-development/)している [96Boards](http://www.96boards.org/about/) についてまとめます。Linaro が用意していて OpenEmbedded をサポートし、技適の工事設計認証も通しているボードがあったりする、スマホなどでも使われる比較的高性能の SoC を組み込み向けに使うための評価・開発ボードとして便利な Single Board Computer のシリーズです。

製品ラインとしてはエディションが 3 つに分かれており、Consumer Edition は IoT、モバイル、組み込み系、デジタルホームをターゲットに含むクレジットカードサイズ (55x85mm, Raspberry Pi とほぼ同じ) のボード、Enterprise Edition はネットワークやサーバ向けをターゲットにした mini ITX サイズのボード、2016 年に追加された [IoT Edition](https://www.96boards.org/products/ie/) は 30x60mm (Paspberry Pi Zero の 30x65 より小さい) サイズのボードがあります。

96Boards シリーズのボード向けの移植や WoT プラットフォーム開発などについては [Project Onyx](Project-Onyx) のページを参照。

- [96Boards プロジェクトのアナウンス](http://www.linaro.org/blog/96boards-open-source-hardware/)
- [96Boards についてのスイッチサイエンスの説明](https://trac.switch-science.com/wiki/96Boards)
- このシリーズは AC アダプタが別売りかつ日本ではあまり見かけない仕様のプラグ (EIAJ-3: 外径 4.75mm, 内径 1.7mm) なので [AC アダプタ](http://www.chip1stop.com/dispDetail.do?partId=AIKO-0000007) と[変換プラグ](http://www.chip1stop.com/dispDetail.do?partId=SUEL-0000001) もセットで購入が必要な点に注意。仕様上 AC アダプタは 12V/2A を要求しているが [Switch Science の 12V/1.5A 対応アダプタ](https://www.switch-science.com/catalog/1410/) などでも多くの場合は動作する。
- [96Boards mezzanine products](https://www.96boards.org/products/mezzanine/)
  - IoT などの用途向けにインターフェイスを拡張するドーターボードを Mezzanine 製品としてラインナップしている。
  - 手軽にシリアルコンソールを使いたいだけなら [96Boards UART Serial Adapter](https://www.switch-science.com/catalog/2578/) が安いし便利。このアダプタでは UART0,1 いずれかを USB Serial から接続と、GPIOB で制御可能な LED が搭載されている。
  - [Grove](Grove) のセンサー類と組み合わせて使う場合 [96Boards Sensors](https://www.switch-science.com/catalog/2852/) がシリアルコンソールにも使えるし便利。これに各種センサー類をセットにした [Starter Kit](https://www.amazon.co.jp/dp/B01EJHGVIY) もありだが、販売元が Seedstudio などだと国内在庫ではなく到着まで 2-3 週間かかることがあるので注意。

- **[DragonBoard 410c (Arrow)](http://www.96boards.org/product/dragonboard410c/) - with [Qualcomm Snapdragon 410e](https://www.qualcomm.com/products/snapdragon/processors/410e)** - [2015/03 発表](http://www.linaro.org/blog/dragonboard-410c/)
  - Dimension: 85x55mm (96Boards Consumer Edition)
  - CPU: Cortex-A53 1.2GHz 4 core
  - GPU: Adreno 306 400MHz
  - RAM: 1GB
  - WiFi: 802.11a/b/g/n 2.4GHz (技適通過)
  - Other: Bluetooth 4.1, GPS
  - Qualcomm Snapdragon 410 はミドルレンジスマホなどで採用されている SoC で Embedded 向けにも使えると謳われている ([代理店インタビュー記事](http://www.aps-web.jp/magazine/qualcomm/v12/)なども参照)。Qualcomm 初の 64bit SoC でもある。[Yocto のビルド手順は Linaro の該当リポジトリ](https://github.com/Linaro/documentation/blob/master/Reference-Platform/CECommon/OE.md)参照。
  - DragonBoard 410c の入手先: [チップワンストップ](http://www.chip1stop.com/dispDetail.do?partId=ARRD-0000033) が[日本独占販売中](http://sp.chip1stop.com/dragonboard410c/), [Switch Science のページはあるが入荷見込みなし](https://www.switch-science.com/catalog/2577/) - 11000 円で販売開始、9800 円に値下げされた (アメリカでは $75 とさらに安い)
  - 開発に関するメモは [Dragon Board 410c の個別ページ](Dragon-Board-410c)を参照してください

- **[DragonBoard 820c (Arrow)](https://www.96boards.org/product/dragonboard820c/) - with [Qualcomm Snapdragon 820E](https://www.qualcomm.com/products/snapdragon-820e-embedded-platform)** - [2018/03 発売](http://www.arrowjapan.com/blog/pickup/17570/)
  - Dimension: 85x55mm (96Boards Consumer Edition)
  - CPU: 64-bit Kryo Quad-core up to 2.15GHz
  - GPU: Adreno 530
  - RAM: 3GB
  - WiFi: 802.11ac
  - Other: Bluetooth 4.2, GPS
  - 発表から発売までかなり時間がかかったが、組み込み向けとしてはかなり高性能 (メモリが必要な用途だと HiKey 960, 970 等の方が良い)
  - DragonBoard 820c の入手先: [チップワンストップ - 未扱い？](http://sp.chip1stop.com/snapdragon/), [Arrow.com - $199](https://www.arrow.com/en/products/dragonboard820c/arrow-development-tools)
  - 技適に関する情報は不明

- [HiKey Board (LeMaker)](http://www.96boards.org/product/hikey/) - with HiSilicon Kirin 620
  - Dimension: 85x55mm (96Boards Consumer Edition)
  - CPU: Cortex-A53 1.2GHz 8 core
  - GPU: Mali 450MP4 500MHz
  - RAM: 1GB or 2GB
  - WiFi: 802.11b/g/n 2.4GHz (TI WL1835MOD, 技適通過)
  - HiSilicon Kirin 620 は Huawei P8lite などスマホやタブレットなどで使われている SoC で [Qualcomm Snapdragon 615 くらいの性能](http://laptopmedia.com/highlights/qualcomm-snapdragon-615-vs-huaweis-hisilicon-kirin-620-benchmark-performance-comparison/)
  - [Clear Key の Chromium CDM で EME サポートした最初のプラットフォーム](http://www.linaro.org/blog/engineering-update-16-04/)
  - HiKey 96Board 入手先: [Switch Science](https://www.switch-science.com/catalog/2569/) - 15000 円程度
  - [Open Embedded のビルドなどのドキュメント](http://www.96boards.org/documentation/ConsumerEdition/HiKey/Downloads/OpenEmbedded.md/) も参照

- **[HiKey 960](http://www.96boards.org/product/hikey960/) - with Huawei Kirin 960** - [2017/04 発表](http://www.96boards.org/blog/arm-aosp-developement-board-hikey960/)
  - Dimension: 85x55mm (96Boards Consumer Edition)
  - CPU: Cortex-A73 1.8GHz 4 core + Cortex-A53 2.4GHz 4 core (big.LITTLE)
  - GPU: Mali G71 MP8
  - RAM: 3GB or 4GB LPDDR4 SDRAM
  - ROM: 32GB UFS Flash, microSDHC
  - WiFi: 802.11b/g/n/ac 2.4/5.0GHz
  - Other: Bluetooth 4.1LE
  - HiSilicon Kirin 960 は Huawei Mate 9 などスマホやタブレットで使われている SoC で [Qualcomm Snapdragon 820/821 よりちょっと遅いくらいの性能 (Kirin 960 が CPU は高速で GPU は遅い)](https://reameizu.com/kirin960-vs-kirin850-and-snapdragon821-exynos-8890/)
  - HiKey 960 入手先: [Amazon.com](https://www.amazon.com/dp/B07CRN48K5/) - $250, [seeed](https://www.seeedstudio.com/HiKey-960-Development-Board-p-2839.html) - $239, [Switch Science (4GB モデル)](https://www.switch-science.com/catalog/3545/) - 32000 円程度
  - [AOSP の開発ボードとして Google らとともに発表](http://www.96boards.org/blog/arm-aosp-developement-board-hikey960/)され [Android Source にも掲載されている](https://source.android.com/source/devices#hikey960)が HiKey (620) と同様に Linux も対応する見込み
  - 技適については Switch Science によると「無線LANおよびBluetoothのコンボモジュールWL1837MODと、WL1837MODが工事設計認証番号201-140447として認証を通しているアンテナ、Pulse社のW3006を搭載しています。」とのこと

- **[HiKey 970](https://www.96boards.org/product/hikey970/)**
  - Dimension: 85x55mm (96Boards Consumer Edition)
  - CPU: Cortex-A73 MPCore4 2.36GHz, ARM Cortex-A53 MPCore4 1.8GHz
  - GPU: Mali-G72 MP12
  - RAM: 6GB LPDDR4X 1866MHz
  - ROM: 32GB UFS Flash, microSDHC
  - HiKey 970 入手先: [Amazon.com](https://www.amazon.com/dp/B07B6SD6WF/) - $299, [seed](https://www.seeedstudio.com/s/HiKey-970-Development-Board-p-3046.html) - $299, [Switch Science](https://www.switch-science.com/catalog/3775/) - 約4万円
  - 技適については [Switch Science](https://www.switch-science.com/catalog/3775/) によると「無線LANおよびBluetoothのコンボモジュールWL1837MODと、WL1837MODが工事設計認証番号201-140447として認証を通しているアンテナ、Pulse社のW3006を搭載しています。」とのこと。技適問題の無いボードとしてはかなり高性能かつメモリ容量が多くて使いやすい

- [MediaTek X20 Development Board](http://www.96boards.org/product/mediatek-x20/) - with MediaTek X20 (対象外)
  - Dimension: 85x54mm (96Boards Consumer Edition)
  - CPU: Cortex-A72 2.1GHz ~ 2.3GHz dual & Cortex-A53 1.85GHz quad & Cortex-A53 1.4GHz quad (合計10コア)
  - GPU: Mali-T880 ~800MHz
  - RAM: 2GB
  - MediaTek のボードとしては良いのだけど今のところ Android 6.0 のみサポートで Linux 対応していないので対象外
  - http://en.alpha-star.org/mediatek-x20-development-board

- [4IoT](https://www.96boards.org/product/4iot/) - 未発売
  - Dimension: 60x30mm (96Boards IoT Edition)
  - CPU: Cortex-A53 Quad 1.2 GHz
  - GPU: Adreno 306 400MHz
  - RAM: 2GB
  - DragonBoard 410c の IoT Edition 版のような小型高性能ボードになりそう

- [Orange Pi i96](https://www.96boards.org/product/orangepi-i96/) - with RDA8810PL (対象外)
  - Dimension: 60x30mm (96Boards IoT Edition)
  - CPU: Cortex-A5 1.0GHz
  - GPU: Vivante GC860 3D GPU
  - RAM: 256MB
  - Orange Pi i96 入手先: [Aliexpress](https://www.aliexpress.com/store/product/Orange-Pi-i96-RDA-ARM-Cortex-A5-32bit-WIFI-Bluetooth-Nand-Support-ubuntu-linux-and-android/1553371_32819068354.html?spm=2114.12010611.0.0.zW1SFc)

- [iMX7-96](https://www.96boards.org/product/imx7-96/) - with i.MX7
  - Dimension: 85x54mm (96Boards Consumer Edition)
  - CPU: Dual Cortex-A7 1.2 GHz / Cortex-M4 200 MHz
  - GPU: 
  - RAM: 512MB
  - iMX7-96 入手先: [Arrow.com](https://www.arrow.com/en/products/imx796board/arrow-development-tools) - $109
  - i.MX7 のお手軽ボードだが、GPU 非搭載でグラフィックス向けではない


--------------------------------------------------------------------------------
## Raspberry Pi (比較参考用)
OpenEmbedded のビルドは [meta-rasbperrypi](https://layers.openembedded.org/layerindex/branch/master/layer/meta-raspberrypi/) で可能

- [Raspberry Pi 4 Model B (BCM2711)](https://www.raspberrypi.org/products/raspberry-pi-4-model-b/)
  - [Dimension: 85x56mm](https://www.raspberrypi.org/documentation/hardware/raspberrypi/mechanical/README.md)
  - CPU: Cortex-A72 1.5GHz quad
  - GPU: VideocoreVI 500MHz dual - OpenGL ES 3.0 サポート
  - RAM: 1GB, 2GB or 4GB
  - 電源に 5V/2.5A 以上が必要となることに注意 (それ以下は起動しても速度低下などがある)
- [Raspberry Pi 3 Model B+ (BCM2837B0)](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/)
  - [Dimension: 85x56mm](https://www.raspberrypi.org/documentation/hardware/raspberrypi/mechanical/README.md)
  - CPU: Cortex-A53 1.4GHz quad
  - GPU: VideocoreIV 400MHz - OpenGL ES 2.0 サポート
  - RAM: 1GB
  - 3B との違いは CPU クロック、PoE 対応、WiFi/BT の強化など
  - 電源に 5V/2.5A 以上が必要となることに注意 (それ以下は起動しても速度低下などがある)
- [Raspberry Pi 3 Model B (BCM2837)](https://www.raspberrypi.org/products/raspberry-pi-3-model-b/)
  - [Dimension: 85x56mm](https://www.raspberrypi.org/documentation/hardware/raspberrypi/mechanical/README.md)
  - CPU: Cortex-A53 1.2GHz quad
  - GPU: VideocoreIV 400MHz - OpenGL ES 2.0 サポート
  - RAM: 1GB
  - 電源に 5V/2.5A 以上が必要となることに注意 (それ以下は起動しても速度低下などがある)
- [Raspberry Pi 2 Model B (BCM2836)](https://www.raspberrypi.org/products/raspberry-pi-2-model-b/)
  - [Dimension: 85x56mm](https://www.raspberrypi.org/documentation/hardware/raspberrypi/mechanical/README.md)
  - CPU: Cortex-A7 900MHz quad
  - GPU: VideoCore IV 250MHz
  - RAM: 1GB

--------------------------------------------------------------------------------
## NVIDIA (本プロジェクト未対応)
OpenEmbedded のビルドは [meta-tegra](https://github.com/madisongh/meta-tegra) で可能。

- [Jetson Nano](https://www.nvidia.com/ja-jp/autonomous-machines/embedded-systems/jetson-nano/)
  - CPU: Cortex-A57 1.43GHz quad
  - GPU: 128-core Maxwell
  - RAM: 4GB
  - 普通に Ubuntu で Firefox や Chromium のビルドが動作する。OpenEmbedded でのビルドは未確認

--------------------------------------------------------------------------------
## ASUS Tinker Board (参考)
組込製品向けのボードではないが OpenEmbedded のビルドもできるし比較参照用に。

- [Tinker Board (Rockchip RK3288)](https://www.asus.com/jp/Single-Board-Computer/Tinker-Board/)
  - Dimension: 85.6x56x21mm (ほぼ Raspberry Pi 互換)
  - CPU: Cortex-A17 1.8GHz quad
  - GPU: Mali T760 MP (16 core, 600MHz)
  - RAM: 
  - Tinker Board 入手先: [Physical Computing Lab](http://www.physical-computing.jp/product-list/302) - 8000 円程度
  - SD Card は READ 40+MB/s WRITE 30-MB/s 出るので UHS-1 可能なら A1 以上を推奨。
  - Open Embedded の BSP は [meta-tinker](https://github.com/jackmitch/meta-tinker) を使って [ビルドする](http://blog.tuxable.co.uk/post/tinker-building-oe-distro/)