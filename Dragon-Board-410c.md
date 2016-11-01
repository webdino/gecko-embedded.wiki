## Dragon Board 410c での利用について

このページは Dragon Board 410c を Firefox 搭載の Yocto Linux で使う場合のメモです。ボードの使用や入手先などについては [開発ボードのページ](Developer-Boards) を参照してください。


### 事前準備、初期設定、基本操作
Dragon Board を Yocto Project の Linux に Firefox を搭載した環境で使用するための基本です。

* 開発に必要な機材
  * [Dragon Board 410c](http://www.96boards.org/product/dragonboard410c/)、AC アダプタ、コネクタ変換ケーブル
  * HDMI ディスプレイ、HDMI ケーブル、USB マウス、USB キーボード (開発時にはリモート接続すればこれらは不要)
  * 任意の周辺デバイス (Grove 向けには拡張ボード [96 Boards Sensors](https://www.switch-science.com/catalog/2852/) があると便利)

* 開発マシン側のセットアップ
  * ビルドイメージの書き換え: fastboot コマンドが必須、adb もあると便利です。
  * HDMI ディスプレイでの開発: Firefox Developer Edition やエディタの他に ssh/scp コマンドなどが使えるようにしてください。
  * リモート接続での開発: シリアルコンソールのクライアントや ssh/scp コマンドが使えるようにしてください。X11 があると便利なこともあるかも知れません。

* ビルド済みイメージの取得と書き換え
  * [@naobsd さんがビルドしたイメージ](https://github.com/naobsd/oe-rpb-manifest/releases) が公開されています。
    * - ボタンを押しながら電源ボタンで Fastboot モードで起動させます。
      * Android が起動してしまう場合には `adb reboot bootloader` で Fastboot モードに再起動させます
    * `fastboot devices` コマンドで Fastboot モードでの起動と接続を確認します。
    * `./flashall` コマンドで bootloader を書き換えます。
    * `fastboot flash ...` コマンドで boot と rootfs のイメージを書き換えます。
    * 詳しい手順は[イメージ配布ページ](https://github.com/naobsd/oe-rpb-manifest/releases) を参照してください。

* 電源のオンオフについて
  * 電源オンにするには、電源ケーブルを刺してください。Firefox on Yocto Project (Linux) のイメージは電源ケーブルを挿したら自動的に起動します。
  * 電源オフにするには、電源ケーブルを抜いてください。終了させても自動再起動するので、Firefox や Node を終了させて RAM/SD への書き込みが行われない状態で電源ケーブルを抜いてください。

* HDMI ディスプレイとマウス、キーボードを繋いで使用する
  * 電源をオンにすると root ユーザでログインした Linux のデスクトップが表示されます。
  * アプリケ-本はデスクトップの右クリックメニューから起動します。Firefox は Internet ⇒ Firefox、ターミナルは Terninals ⇒ Xterm を起動してください。他のアプリケーションの殆どは実際にはビルドがなくて起動できません。

* Workspace の切り替え
  * デスクトップ (マウスポインタがウィンドウ上に無い状態) で縦スクロールをすると 4 つのワークスペースが切り変わります。ホイール操作などで意図せず切り変わることがあるので注意してください。

* WiFi の設定
  * `nmtui` コマンドを実行します。
    * `Activate a connection` を選択、接続したい SSID を選択、パスワードを入力、Quit を選択します。
    * ローカルネットワーク内で mdns により `dragonboard-410c-32.local` などで認識できるようになるホスト名を変更したい場合は `Set system hostname` を選択、ホスト名を書き換えて OK を選択してください。
  * `ip addr` コマンドで割り当てられたアドレスを確認できます (wlan0 の inet 行に出力されます)。
  * `ping github.com` コマンドや Firefox を起動するなどしてインターネットへの接続を確認してください。

* root パスワードの設定
  * `passwd` コマンドで root ユーザのパスワードを設定すれば (初期値はパスワードなし) 他の人が勝手にログインできないようにできます。もちろん SSH 公開鍵をインストールして公開鍵認証にしても構いません。


### デバイスへのリモート接続、ログイン
HDMI ディスプレイ、マウス、キーボードを用意できない時などは USB や WiFi 経由でログインして操作することもできます。

* USB ケーブルを使ってシリアルコンソールでログインする
  * [96 Boards Sensors](https://www.switch-science.com/catalog/2852/) を使用している場合、拡張ボード上の Micro USB コネクタを USB シリアルコンソールとして使用できます。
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
      * -s オプション指定しないと一見繋がってるけどログインプロンプトが出ません
    * `dragonboard-410c-32 login:` のように表示されるのでログインするユーザ名を `root` と入力します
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


### Grove デバイスを使ってみる
Grove システムの拡張ボードやセンサーを使うことで、簡単に各種ハードウェアの制御が可能です。まずは Dragon Board に 96 Boards Sensors を連結し、必要なセンサーを接続し、あとは JavaScript から自由に制御してブラウザの HTML で書く GUI と組み合わせてください。

* はじめに
  * サンプルスクリプト集は [gecko-embedded-scripts](https://github.com/mozilla-japan/gecko-embedded-scripts/) リポジトリの [grove-samples ディレクトリ](https://github.com/mozilla-japan/gecko-embedded-scripts/tree/master/grove-samples) に入っています。
  * git clone などするか、[リポジトリをまとめて ZIP としてダウンロード](https://github.com/mozilla-japan/gecko-embedded-scripts/archive/master.zip)してください。
  * ZIP ファイルを scp などでボードに転送、ボード上で unzip するか、scp で grove-samples ディレクトリをボードに転送してください。
  * あとはボード上で grove-samples のディレクトリに移動し、Grove デバイスを接続した上で `node index.js` や `node test/gpio-input.js` などとテスト用のスクリプトを起動します。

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
  * Grove の LED を G2 (EF) 端子 (垂直、中央付近 USB ポート上)に、ボタンを G3 端子 (垂直、中央付近 USB ポートより) に接続します
  * Grove のジェスチャーセンサーを P8 端子 (水平、HDMI ボートの上)、OLED を P11 端子 (垂直、P8 端子の隣) に接続します
  * Node (Express) サーバ側のソースコードを scp でボードにコピー、unzip で展開します
  * Dragon Board 上で `node index.js` コマンドを実行してサーバを起動します
  * パソコン側から http://10.11.12.123:3000/ に接続して各ページで動作を確認します
    * ボードでは avahi-daemon も動作しており mdns での名前解決も可能です。同一ネットワーク上に複数のボードがない環境であれば http://dragonboard-410c-32.local:3000/ などで接続することも可能瀬宇。




### そのほか

* 96 Boards Sensors について
  * Low Speed 端子に直接ジャンパピンで各種センサーを繋ぐことも出来るが、Grove シリーズのセンサーと 96 Boards Sensors というドーターボードを買うと非常に簡単に配線できるようになります (勿論直接繋ぐ方がコストもサイズも小さいですが)
  * 回路図は [GitHub で公開されている PDF](https://github.com/96boards/96boards-sensors/blob/master/Sensors.pdf) を参照
  * PDF 1 ページ目が 96 Boards 側に接続している端子の配線、2 ページ目が Ardunio 互換部分の配線

* 既知の問題
  * 現時点でのビルドでは WebGL, WebRTC は使用できません
  * node モジュールの追加インストールは出来ないことがあります (ボード上でコンパイルできない)

* 動作確認＆サンプルコードのある Grove デバイス
  * GPIO
    * [Button](https://www.switch-science.com/catalog/801/)
    * [LED](https://www.switch-science.com/catalog/1254/)
    * [Buzzer](https://www.switch-science.com/catalog/804/)
  * I2C
    * [Gesture](https://www.switch-science.com/catalog/2645/)
    * [OLCD](https://www.switch-science.com/catalog/829/)
    * ...