## 開発用の評価ボードとその入手先です

現在このプロジェクトのメンバーで実際に使用している各 SoC とその評価ボードと入手先は以下の通りです。

### NXP (Freescale) - i.MX シリーズ
* [SABRE Board for Smart Devices](http://www.nxp.com/ja/products/software-and-tools/hardware-development-tools/sabre-development-system/sabre-board-for-smart-devices-based-on-the-i.mx-6quad-applications-processors:RD-IMX6Q-SABRE?fsrch=1&sr=5&pageNum=1%E6%AC%A1%E3%81%B8)
* [SABRE Platform for Smart Devices](http://www.nxp.com/ja/products/software-and-tools/hardware-development-tools/sabre-development-system/sabre-platform-for-smart-devices-based-on-the-i.mx-6-series:RDIMX6SABREPLAT)
* [Wandboard](http://www.digikey.jp/ja/product-highlight/w/wandboard/solo-dual-quad-development-boards)

### Renesas Electronics - RZ/G シリーズ
* [RZ シリーズ](http://japan.renesas.com/products/mpumcu/rz/rzg/)
  * FullHD サポート
  * 画像表示 + 3D、動画対応
  * Linux BSP: http://elinux.org/RZ-G
  * U-Boot、Kernel、ルートファイルシステムはYocto Projectを利用して提供されます
  * Kernelバージョン：LTSI-3.10

* [**RZ/G1E**](http://japan.renesas.com/products/mpumcu/rz/rzg/rzg1e/)
  * CPU: CortexA7 1.0GHz dual
  * GPU: PowerVR SGX540 260MHz
  * **公式評価ボード (Starter Kit): [RZ/G1E-SK = ISLAY](http://elinux.org/RZ-G/Boards/SK-RZG1E)**
    * Starter Kit 入手先: [Digi-Key](http://www.digikey.com/product-search/en?keywords=renesas%20rz%20G1E) - $300 程度
  * 外部タッチパネル: [LCD-KIT-B01](http://www.apnet.co.jp/product/xg/items/lcd_kit_b01.html) - 2.5 万円くらい
  * 廉価版ボード: [LCB SILK](http://elinux.org/R-Car/Boards/SILK) - 本プロジェクトではまだ評価していません (貢献者募集中)

* [RZ/G1N](http://japan.renesas.com/products/mpumcu/rz/rzg/rzg1n/)
  * CPU: CortexA15 1.5GHz Dual
  * GPU: PowerVR SGX544MP2 312MHz
  * NOTE: 発熱が大きめでヒートシンクを大きくするかファンが必要になることがある

* [RZ/G1M](http://japan.renesas.com/products/mpumcu/rz/rzg/rzg1m/)
  * CPU: CortexA15 1.5GHz dual
  * GPU: PowerVR SGX544MP2 520MHz
  * NOTE: 発熱が大きめでヒートシンクを大きくするかファンが必要になることがある
  * **公式評価ボード (スターターキット): [RZ/G1M-SK = HIGHLAND](http://elinux.org/RZ-G/Boards/SK-RZG1M)**
  * **評価ボード: [Armadillo-EVA 1500](http://armadillo.atmark-techno.com/armadillo-eva-1500)**
    * [Armadillo-EVA 1500 入手先リンク集](http://www.atmark-techno.com/purchase/onlineshop) - 10万円くらい
    * Yoctoレシピは[別途DVDを請求](http://armadillo.atmark-techno.com/news/20141212/yocto)する必要があるようです。
  * 評価ボード: [iWave RZ/G1M Q7 開発キット](http://www.iwavejapan.co.jp/product/renesas%20rz-g1m-dev2.html) - 本プロジェクトではまだ評価していません (貢献者募集中)