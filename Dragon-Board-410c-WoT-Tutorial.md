## Dragon Board による WoT チュートリアル

### このチュートリアルについて
Web 技術だけで Real (センサーやハードウェアの入出力) × Virtual (Web ブラウザによる画面出力) + Network (サーバとのネットワーク通信でサービス連携) の基礎を学びつつ Web of Things (あるいは単に IoT) 時代のハードウェアデバイスの体験やプロトタイピング開発を始めていただくためのチュートリアルです。

Web 開発者は勿論、学生などでも Web (HTML/CSS/JavaScrit) の基礎的な知識だけで簡単に WoT (Web of Things あるいは単に IoT) デバイスのプロトタイピングが出来るような環境とサンプルコードを用意しています。ハードウェア側についても半田ごてや回路設計の知識などが無いレベルから開始できるようにしています。

Project GEM (Gecko Embedded) のようなブラウザ技術だけで実現する組み込みデバイス開発に関心のある方は勿論、学校や専門学校での教育用の教材としてもご利用ください。


### 必要機材
* [Dragon Board 410c](http://www.96boards.org/product/dragonboard410c/)
  * [AC アダプタ](http://www.chip1stop.com/web/USA/en/dispDetail.do?partId=AIKO-0000007)
    * AC アダプタは仕様上は 12V/2A が要求されているが、このチュートリアルの範囲では [12V/1.5A のもの](https://www.switch-science.com/catalog/1410/) などでも動作します (接続デバイスが増えたりすると電力不足になる可能性があります)
  * [コネクタ変換ケーブル](http://www.chip1stop.com/web/USA/en/dispDetail.do?partId=SUEL-0000001)
* [Grove 96 Boards Sensors](https://www.switch-science.com/catalog/2852/)
* Grove GPIO 入力デバイス
  * [Button](https://www.switch-science.com/catalog/801/)
* Grove GPIO 出力デバイス
  * [LED](https://www.switch-science.com/catalog/1254/)
  * [Buzzer](https://www.switch-science.com/catalog/804/) (optional)
* Grove I2C 入力デバイス
  * [Gesture](https://www.switch-science.com/catalog/2645/)
* Grove I2C 出力デバイス
  * [OLCD](https://www.switch-science.com/catalog/829/)
* HDMI ディスプレイ (USB/WiFi 経由のリモート接続だけで開発する場合は不要)
  * HDMI ケーブル (Full サイズ)
  * USB マウス
  * USB キーボード
* micro USB 通信ケーブル (HDMI ディスプレイを使って開発する場合は不要)
  * 充電専用のケーブルと間違えないように注意

