# Dragon Board 410c メモ

このページは Dragon Board 410c を Firefox 搭載の Yocto Linux で使うためのメモです。ボードの使用や入手先などについては [開発ボードのページ](Developer-Boards) を参照してください。基本操作については [WoT チュートリアル](Dragon-Board-410c-WoT-Tutorial) も参考にしてください。


## Dragon Board の OS イメージ書き換え
出荷時に Dragon Board には Android OS が搭載されていますが、これを OpenEmbedded/Yocto の Linux 環境 (Reference Platform Build) に書き換えます。 [@naobsd さんがビルドしたイメージ](https://github.com/naobsd/oe-rpb-manifest/releases) をダウンロードして、次の手順で OS イメージを書き換えます (イメージ配布ページの記載で理解できる人はそちらを読んでこのセクションでの詳細説明はスキップしてください)。Linaro から 96 Boards 向けに提供されている[リファレンス](https://github.com/96boards/oe-rpb-manifest)との違いは [Firefox のビルドの入れ替え](https://github.com/naobsd/oe-rpb-manifest/commit/5d0ff83f97fd7c47faa367fd808a9a8a879e57fb) と [Node や最小限のビルドツールの追加](https://github.com/naobsd/oe-rpb-manifest/commit/741ea277e09716538370c885c87f0bd5a11abc49) を行ったものです。

この作業を行う場合 fastboot コマンドが使える環境、一般的には Android SDK がインストールされているマシンと micro USB ケーブルが必要です。

### Fastboot モードで起動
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


## 初期設定
右クリックメニューから Terminals ⇒ Xterm を起動するか USB シリアルコンソールや SSH 経由のリモート接続したターミナルで初期設定を行います。

* WiFi の設定と確認
  * `nmtui` コマンドを実行します。
    * `Activate a connection` を選択、接続したい SSID を選択、パスワードを入力、Quit を選択します。
    * ローカルネットワーク内で mdns により `dragonboard-410c-32.local` などで認識できるようになるホスト名を変更したい場合は `Set system hostname` を選択、ホスト名を書き換えて OK を選択してください。
  * `ip addr` コマンドで割り当てられたアドレスを確認できます (wlan0 の inet 行に出力されます)。

* root パスワードの設定
  * `passwd` コマンドで root ユーザのパスワードを設定すれば (初期値はパスワードなし) 他の人が勝手にログインできないようにできます。もちろん SSH 公開鍵を用いて公開鍵認証で接続すればより強固なセキュリティが確保されます。


## デバイスへのリモート接続
HDMI ディスプレイ、マウス、キーボードを用意できない時などは USB や WiFi 経由でログインして操作することもできます。

* USB ケーブルを使ってシリアルコンソールでログインする
  * [96 Boards Sensors](https://www.switch-science.com/catalog/2852/) を使用している場合、拡張ボード上の Micro USB コネクタを USB シリアルコンソールとして使用できます。Grove モジュールは使わないがシリアルコンソールだけ手軽に使いたい場合は [96Boards UART Adapter Board](https://www.switch-science.com/catalog/2578/) の方が安くて便利です。
  * 拡張ボード上の Micro USB コネクタとパソコンを接続してください
  * Windows でターミナルエミュレータ [Tera Term](https://ja.osdn.net/projects/ttssh2/) を使用する場合:
    * まずはドライバのインストールが必要です。
      * [ドライバ配布ページ](http://www.ftdichip.com/Drivers/VCP.htm) から [Windows 用のデバイスドライバ](http://www.ftdichip.com/Drivers/CDM/CDM%20v2.12.24%20WHQL%20Certified.zip) をダウンロードしてください
      * デバイスマネージャ (コントロールパネル ⇒ ハードウェアとサウンドから開けます) で FT230X 96Boards Console を右クリックしてドライバーソフトウェアの更新、コンピュータ上のドライバを選択から先ほどの ZIP ファイルを展開したディレクトリを選択してください。
      * USB Serial Converter として認識され、同時に新しく USB Serial Port が発見されているのでそれを右クリックして同様にドライバーソフトウェアの更新をしてください。
      * USB Serial Port が認識されポート番号 (COM3 など) が割り当てられればドライバのインストールは完了です。
    * ttermpro.exe を起動し Serial で Port に `COM3: USB Serial Port (COM3)` などとなっているものを選択します。
    * Setup メニューの Serial port... を開き Baud Rate を 115200 に変更します。
    * `dragonboard-410c-32 login:` のように表示されるのでログインするユーザ名を `root` と入力します
      * 表示されない場合は USB ケーブルを挿したままで Dragon Board を再起動 (電源ケーブル抜き差し) してください。Linux 起動プロセスのログメッセージが表示された後、ログインプロンプトが表示されます (プロセスが表示されるがプロンプトが出ない場合は一度エンターキーを押してください)。
    * `root@dragonboard-410c-32:~#` のようにシェルが表示されログイン完了です。
  * Mac の場合:
    * `ls /dev/tty.*` で tty デバイスのリストを確認 (Mac では `/dev/tty.usbserial-DACRG7O` がリストに出てくる)
    * `sudo cu -s 115200 -l /dev/tty.usbserial-DACRG7O` でシリアルコンソールに接続します
      * -s オプションで通信速度の指定が必須です。コマンド実行時の `Connected.` はボード側との通信確立を表すのではなく USB ポートでの通信待ち受け開始を表しているだけなので注意してください。
    * `dragonboard-410c-32 login:` のように表示されるのでログインするユーザ名を `root` と入力します。何も表示されない場合はエンターキーを押すこと。
      * root パスワードを設定している場合はパスワードが聞かれるので入力します
    * `root@dragonboard-410c-32:~#` のようにシェルが表示されログイン完了です。

* WiFi を使って SSH でログインする
  * WiFi 接続設定完了後であれば、同じ WiFi ネットワークから ssh でログインできます。
  * コマンドラインを使用する場合 (Windows で MSYS や Cygwin を使っていたり Mac/Linux の場合)
    * `ssh root@10.11.12.123` のように root ユーザでボードの IP アドレスに ssh 接続します。
      * ボードの IP アドレスは事前にボード上で `ip addr` コマンドを使って確認しておいてください
      * root パスワードを設定している場合はパスワードが聞かれるので入力します
    * パソコン側に X11 をインストールしていれば `ssh -X root@10.11.12.123` のようにして X11 フォワーディングが可能です。
      * xterm などはしっかり動きますが、現状のビルドでは firefox は非常に重たいなど実用的ではありません
      * localhost のファイルを Firefox で読み込んだ場合の表示結果確認程度なら `firefox http://localhost:3000/` のように URL を指定して起動することで表示結果を確認できます (かなり時間がかかります)。
  * Windows でターミナルエミュレータ [Tera Term](https://ja.osdn.net/projects/ttssh2/) を使用する場合:
    * ttermpro.exe を起動し TCP/IP の Host にボードの IP アドレスを入力します。
      * Service が SSH になっていることを確認してください
    * 初回は SECURITY WARNING としてサーバホストのフィンガープリントが表示されますので Continue してください
    * ユーザ名とパスワード (設定している場合) を入力して OK をクリックします。
    * `root@dragonboard-410c-32:~#` のようにシェルが表示されログイン完了です

### ファイルの送受信とサーバの起動
開発中に頻繁に行うことになる基本操作についての説明です。

* シリアルコンソールでファイルを送受信する
  * see http://d.hatena.ne.jp/hirose31/20060910/1157901142 etc.

* scp コマンドでファイルを送受信する
  * SSH 接続が出来るようになったら scp コマンドで cp コマンド同様に簡単にファイルを転送可能です
  * 例えば `scp filetocopy.zip root@10.11.12.146:~` コマンドで root ユーザのホームディレクトリ (/home/root) にファイルがコピーされます。

* Node の起動
  * 端末上の Xterm、シリアルコンソール、SSH いずれであっても `node index.js` のように動作させたいスクリプトやサーバプログラムの js ファイルを引数に実行するだけです。


## Grove モジュールを使ってみる
Grove システムの拡張ボードやセンサーを使うことで、簡単に各種ハードウェアの制御が可能です。まずは Dragon Board に 96 Boards Sensors を連結し、必要なセンサーを接続し、あとは JavaScript から自由に制御してブラウザの HTML で書く GUI と組み合わせてください。

* はじめに
  * サンプルスクリプト集は [gecko-embedded-scripts](https://github.com/mozilla-japan/gecko-embedded-scripts/) リポジトリの [grove-samples ディレクトリ](https://github.com/mozilla-japan/gecko-embedded-scripts/tree/master/grove-samples) に入っています。
  * git clone などするか、[リポジトリをまとめて ZIP としてダウンロード](https://github.com/mozilla-japan/gecko-embedded-scripts/archive/master.zip)してください。
  * ZIP ファイルを scp などでボードに転送、ボード上で unzip するか、scp で grove-samples ディレクトリをボードに転送してください。
  * あとはボード上で grove-samples のディレクトリに移動し、Grove モジュールを接続した上で `node index.js` や `node test/gpio-input.js` などとテスト用のスクリプトを起動します。

* デバイステスト
  * test/button-led.js
    * GPIO 端子のボタンを押すと GPIO 端子の LED が光るテストコードです
  * gesture-oled.js
    * I2C 端子のジェスチャーセンサーに応じて GPIO 端子の LED が光るテストコードです
  * test/gpio-input.js
    * GPIO 端子の入力値をループ出力するテストコードです
  * test/gpio-output.js
    * GPIO 端子の出力をオンオフ繰り返すテストコードです

* Hello Sensors World
  * Grove の LED を G2 (EF) 端子 (水平、中央付近 USB ポート上)に、ボタンを G3 端子 (垂直、中央付近 USB ポートより) に接続します
  * Grove のジェスチャーセンサーを P8 端子 (水平、HDMI ボートの上)、OLED を P11 端子 (垂直、P8 端子の隣) に接続します
  * Node (Express) サーバ側のソースコードを scp でボードにコピー、unzip で展開します
  * Dragon Board 上で `node index.js` コマンドを実行してサーバを起動します
  * パソコン側から http://10.11.12.123:3000/ に接続して各ページで動作を確認します
    * ボードでは avahi-daemon も動作しており mdns での名前解決も可能です。同一ネットワーク上に複数のボードがない環境であれば http://dragonboard-410c-32.local:3000/ などで接続することも可能です。


## そのほか

* 96 Boards Sensors について
  * 回路図は [GitHub で公開されている PDF](https://github.com/96boards/96boards-sensors/blob/master/Sensors.pdf) を参照
  * PDF 1 ページ目が 96 Boards 側に接続している端子の配線、2 ページ目が Arduino 互換部分の配線

* 既知の問題
  * 現時点での Firefox のビルドでは WebGL, WebRTC は使用できません
  * wget コマンドは BusyBox のビルドが入っているが HTTPS (SSL/TLS) に対応していない
  * node モジュールの追加インストールは出来ないことがあります (ボード上でコンパイルが通らないことがある)

* 動作確認＆サンプルコードのある Grove モジュール
  * GPIO
    * Input
      * [Button](https://www.switch-science.com/catalog/801/)
      * [傾きセンサ](https://www.switch-science.com/catalog/803/) - 角度ではなく転倒検出など
      * [タッチセンサ](https://www.switch-science.com/catalog/811/)
      * [水センサ](https://www.switch-science.com/catalog/817/) - 濡れ検出 (上手く動かないかも)
    * Output
      * [Buzzer](https://www.switch-science.com/catalog/804/)
      * [LED](https://www.switch-science.com/catalog/1254/)
  * I2C
    * [ADC](https://www.switch-science.com/catalog/1445/)
      * ADC 経由で様々なアナログセンサーを利用可能。複数同時に使う場合は [I2C ハブ](https://www.switch-science.com/catalog/796/) でコネクタを増やした上でそれぞれ異なるアドレスを設定した ADC モジュールを接続する。ADC モジュールのアドレス変更について詳しくは [Seeed の製品ページ](http://wiki.seeed.cc/Grove-I2C_ADC/) を参照
      * [温度センサ](https://www.switch-science.com/catalog/806/)
      * [水分センサ](https://www.switch-science.com/catalog/814/) - 水深など
      * [光センサ](https://www.switch-science.com/catalog/815/)
      * [赤外線反射型センサ](https://www.switch-science.com/catalog/1321/) - 黒い線の検出。ADC など使わずとも GPIO で使えそうなのだが AB 端子では上手く動かなかった。
    * [Gesture](https://www.switch-science.com/catalog/2645/)
    * [OLCD](https://www.switch-science.com/catalog/829/)
    * ...
* 動作確認済みの非 Grove 周辺機器
  * GPIO
    * [人体感知センサーモジュール HC-SR501](http://www.marutsu.co.jp/pc/i/238993/) - 駆動電圧は 4.5-20V だが出力電圧が 3.3V であるため、電源は 5V の端子に、信号は 3.3V の端子に繋ぐ必要が靇ことに注意 [モジュール解説の参考ページ](http://www.kayaba.org/pd/hc-sr501/)