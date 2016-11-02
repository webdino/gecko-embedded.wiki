# Dragon Board による WoT チュートリアル

## このチュートリアルについて
Web 技術だけで Real (センサーやハードウェアの入出力) × Virtual (Web ブラウザによる画面出力) + Network (サーバとのネットワーク通信でサービス連携) の基礎を学びつつ Web of Things (あるいは単に IoT) 時代のハードウェアデバイスの体験やプロトタイピング開発を始めていただくためのチュートリアルです。

Web 開発者は勿論、学生などでも Web (HTML/CSS/JavaScrit) の基礎的な知識だけで簡単に WoT (Web of Things あるいは単に IoT) デバイスのプロトタイピングが出来るような環境とサンプルコードを用意しています。ハードウェア側についても半田ごてや回路設計の知識などが無いレベルから開始できるようにしています。

Project GEM (Gecko Embedded) で対象としている、ブラウザ技術だけで実現する組み込み製品開発に関心のある方は勿論、学校や専門学校での教育用の教材としてもご利用ください。


## 必要機材
* [Dragon Board 410c](http://www.96boards.org/product/dragonboard410c/)
  * [AC アダプタ](http://www.chip1stop.com/web/USA/en/dispDetail.do?partId=AIKO-0000007)
    * AC アダプタは仕様上は 12V/2A が要求されているが、このチュートリアルの範囲では [12V/1.5A のもの](https://www.switch-science.com/catalog/1410/) などでも動作します (接続デバイスが増えたりすると電力不足になる可能性があります)
  * [コネクタ変換ケーブル](http://www.chip1stop.com/web/USA/en/dispDetail.do?partId=SUEL-0000001)
* [Grove 96 Boards Sensors](https://www.switch-science.com/catalog/2852/)
* Grove GPIO 入力デバイス
  * [Button](https://www.switch-science.com/catalog/801/)
* Grove GPIO 出力デバイス (いずれか)
  * [LED](https://www.switch-science.com/catalog/1254/)
  * [Buzzer](https://www.switch-science.com/catalog/804/)
    * 本チュートリアルでは LED を使う場合で説明します。ブザーを使う場合は LED が点灯するところをブザーが鳴ると読み替えてください。
* Grove I2C 入力デバイス
  * [Gesture](https://www.switch-science.com/catalog/2645/)
* Grove I2C 出力デバイス
  * [OLCD](https://www.switch-science.com/catalog/829/)
* KVM デバイスセット (USB/WiFi 経由のリモート接続で開発する場合は不要)
  * HDMI ディスプレイ、HDMI ケーブル (Full サイズ)
  * USB キーボード、USB マウス
* micro USB 通信ケーブル (OS イメージ書き換えと HDMI ディスプレイ利用時以外は不要)
  * 充電専用のケーブルと間違えないように注意してください


## Dragon Board の OS イメージ書き換え (講師側での事前準備)
出荷時に Dragon Board には Android OS が搭載されていますが、これを Yocto の Linux 環境に書き換えます。 [@naobsd さんがビルドしたイメージ](https://github.com/naobsd/oe-rpb-manifest/releases) をダウンロードして、次の手順で OS イメージを書き換えます (イメージ配布ページの記載で理解できる人はそちらに従ってこのセクションの詳細説明はスキップしてください)。

この作業を行う場合 fastboot コマンドが使える環境、一般的には Android SDK がインストールされているマシンと micro USB ケーブルが必要です。

### Fastboot モードで起動する
OS イメージを書き換えるにはまず Dragon Board を Fastboot モードで起動させます。

* Dragon Board の micro USB 端子をパソコンに繋ぎます
* Dragon Board の HDMI 端子を HDMI ディスプレイに繋ぎます
* - ボタンを押しながら電源ボタンを押し、Dragon Board を Fastboot モードで起動させます
  * HDMI ディスプレイに Android の起動画面が出てしまう場合、Fastboot ではなく通常モードで起動されています。その場合は `adb reboot bootloader` コマンドで Fastboot モードに切り替えて再起動させます
* `fastboot devices` コマンドで Fastboot モードでの起動と接続を確認します
  * 次のように認識したデバイスが表示されれば問題ありません

    ```
    bbd22d18	fastboot
    ```
  * 何も出力されない場合、通常モードで Android が起動していないか `adb devices` コマンドで確認できます
    * Android が起動している場合、次のようにデバイス一覧に表示されます。その場合は `adb reboot bootloader` コマンドで Fastboot モードに切り替えて再起動させます

      ```
      List of devices attached
      bbd22d18	device
      ```
    * List of devices attached の行しか表示されない場合、Dragon Board を認識できていません。micro USB ケーブルが充電専用 (通信できないもの) ではないか確認してください。

### OS イメージを書き換え
[@naobsd さんがビルドしたイメージ](https://github.com/naobsd/oe-rpb-manifest/releases) をダウンロードし、同梱されているスクリプトと fastboot コマンドを使用して OS イメージを書き換えます

* rpb-desktop-image-dragonboard-410c-32.zip を展開

  ```
  unzip rpb-desktop-image-dragonboard-410c-32.zip
  cd rpb-desktop-image-dragonboard-410c-32
  ```
* dragonboard410c_bootloader_emmc_linux-72.zip を展開

  ```
  unzip dragonboard410c_bootloader_emmc_linux-72.zip
  cd dragonboard410c_bootloader_emmc_linux-72
  ```
* 同梱されているスクリプトで OS イメージを書き換え

  ```
  ./flashall
  cd ..
  ```
* fastboot コマンドで boot と rootfs のイメージを書き換え

  ```
  fastboot flash boot boot-Image--4.4-r0-dragonboard-410c-20160920202827-22-22.img
  fastboot flash rootfs rpb-desktop-image-dragonboard-410c-32.img
  ```


## 基本操作

### 共通
* 電源のオンオフについて
  * 電源オンにするには、電源ケーブルを刺してください。Firefox on Yocto Project (Linux) のイメージは電源ケーブルを挿したら自動的に起動します。
  * 電源オフにするには、電源ケーブルを抜いてください。終了させても自動再起動するので、Firefox や Node を終了させて RAM/SD への書き込みが行われない状態で電源ケーブルを抜いてください。

### シリアルコンソールや WiFi 経由でリモートログインする場合
* ログインプロンプトでは root ユーザを指定して起動してください。簡単のため全て root で動作させます。

### ディスプレイ、キーボード、マウスを繋いで使用する場合
* 電源をオンにすると root ユーザでログインした Linux のデスクトップが表示されます。
* アプリケーションの起動
  * アプリケーションはデスクトップの右クリックメニューから起動します。Firefox は Internet ⇒ Firefox、ターミナルは Terminals ⇒ Xterm を起動してください。メニューには他にも多くのアプリケーション名が表示されますが、今回のビルドイメージには最小限のアプリケーションしか含めておらず起動できません。
* Workspace の切り替え
  * デスクトップ (マウスポインタがウィンドウ上に無い状態) で縦スクロールをすると 4 つのワークスペースが切り変わります。ホイール操作などで意図せず切り変わることがあるので注意してください。


## 開発マシン側の準備
* 開発マシン側のセットアップ
  * ビルドイメージの書き換え: fastboot コマンドが必須、adb もあると便利です。
  * HDMI ディスプレイでの開発: ssh/scp コマンドが使えるようにしてください。
  * リモート接続での開発: シリアルコンソールのクライアントや ssh/scp コマンドが使えるようにしてください。





## Grove 


