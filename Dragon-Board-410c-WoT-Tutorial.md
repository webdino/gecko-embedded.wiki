# Dragon Board による WoT チュートリアル

## このチュートリアルについて
Web 技術だけで Real (センサーやハードウェアの入出力) × Virtual (Web ブラウザによる画面出力) + Network (サーバとのネットワーク通信でサービス連携) の基礎を学びつつ Web of Things (あるいは単に IoT) 時代のハードウェアデバイスの体験やプロトタイピング開発を始めていただくためのチュートリアルです。

Web 開発者は勿論、学生などでも Web (HTML/CSS/JavaScrit) の基礎的な知識だけで簡単に WoT (Web of Things あるいは単に IoT) デバイスのプロトタイピングが出来るような環境とサンプルコードを用意しています。ハードウェア側についても半田ごてや回路設計の知識などがないレベルから開始できるようにしています。

Project GEM (Gecko Embedded) で対象としている、ブラウザ技術だけで実現する組み込み製品開発に関心のある方は勿論、学校や専門学校での教育用の教材としてもご利用ください。


## 必要機材
* [Dragon Board 410c](http://www.96boards.org/product/dragonboard410c/)
  * [AC アダプタ](http://www.chip1stop.com/web/USA/en/dispDetail.do?partId=AIKO-0000007)
    * AC アダプタは仕様上は 12V/2A が要求されているが、このチュートリアルの範囲では [12V/1.5A のもの](https://www.switch-science.com/catalog/1410/) などでも動作します (接続デバイスが増えたりすると電力不足になる可能性があります)
  * [コネクタ変換ケーブル](http://www.chip1stop.com/web/USA/en/dispDetail.do?partId=SUEL-0000001)
* [Grove 拡張ボード (96 Boards Sensors)](https://www.switch-science.com/catalog/2852/)
* Grove GPIO 入力モジュール
  * [Button](https://www.switch-science.com/catalog/801/)
* Grove GPIO 出力モジュール (いずれか)
  * [LED](https://www.switch-science.com/catalog/1254/)
  * [Buzzer](https://www.switch-science.com/catalog/804/)
    * 本チュートリアルでは LED を使う場合で説明します。ブザーを使う場合は LED が点灯するところをブザーが鳴ると読み替えてください。
* Grove I2C 入力モジュール
  * [Gesture](https://www.switch-science.com/catalog/2645/)
* Grove I2C 出力モジュール
  * [OLCD](https://www.switch-science.com/catalog/829/)
* KVM デバイスセット (USB/WiFi 経由のリモート接続で開発する場合は不要)
  * HDMI ディスプレイ、HDMI ケーブル (Full サイズ)
  * USB キーボード、USB マウス
* micro USB 通信ケーブル (OS イメージ書き換えと HDMI ディスプレイ利用時以外は不要)
  * 充電専用のケーブルと間違えないように注意してください

このチュートリアルでは組み込み製品で実際に使える SoC を使った Linux が動作するの開発ボードとしては手ごろな価格で容易に入手可能で、技適も通過して国内でも安心して使える Dragon Board を利用します。Dragon Board について詳しくは [開発ボードのページ](Developer-Boards) を参照してください。

周辺ハードウェアには [Grove システム](http://wiki.seeed.cc/Grove_System/) のモジュールを使います。Low Speed 拡張コネクタの GPIO/I2C 端子に各種センサーやデバイスを直接繋ぐことも出来ますが、Grove ではコネクタ、ケーブル、ボードのサイズを統一してデジタル信号、アナログ信号、UART、I2C で通信するデバイスを簡単に接続出来るようになっています。Arduino や Raspberry Pi でプロトタイピングを行う際にも便利です。


## 事前準備 
Dragon Board は出荷時に Android OS が搭載されていますが、本チュートリアルでは Yocto Linux のビルドに書き換えたものを使用します。[Dragon Board 410c のメモ](https://github.com/mozilla-japan/gecko-embedded/wiki/Dragon-Board-410c) ページ記載の [OS イメージ書き換え手順](https://github.com/mozilla-japan/gecko-embedded/wiki/Dragon-Board-410c#dragon-board-%E3%81%AE-os-%E3%82%A4%E3%83%A1%E3%83%BC%E3%82%B8%E6%9B%B8%E3%81%8D%E6%8F%9B%E3%81%88) に従って事前に書き換えます。


## 基本操作

### 共通
* 電源のオンオフについて
  * ボードの起動には AC アダプタの接続が必要です。micro USB ケーブルなどからの電源供給では起動しません。
    * 通常の AC アダプタは系の大きさが異なるため、変換ケーブルを使って接続してください。
  * 電源オンにするには、AC アダプタの電源ケーブルを刺してください。Firefox on Yocto Project (Linux) のイメージではケーブルを挿したら自動的に起動します。
  * 電源オフにするには、AC アダプタの電源ケーブルを抜いてください。終了させても自動再起動するので、Firefox や Node を終了させて RAM/SD への書き込みが行われない状態でケーブルを抜いてください。

### シリアルコンソールや WiFi 経由でリモートログインする場合
* ログインプロンプトでは root ユーザを指定して起動してください。簡単のため全て root で動作させます。

### ディスプレイ、キーボード、マウスを繋いで使用する場合
* 電源をオンにすると root ユーザでログインした Linux のデスクトップが表示されます。
* アプリケーションの起動
  * アプリケーションはデスクトップの右クリックメニューから起動します。Firefox は Internet ⇒ Firefox、ターミナルは Terminals ⇒ Xterm を起動してください。メニューには他にも多くのアプリケーション名が表示されますが、今回のビルドイメージには最小限のアプリケーションしか含めておらず起動できません。
* Workspace の切り替え
  * デスクトップ (マウスポインタがウィンドウ上に無い状態) で縦スクロールをすると 4 つのワークスペースが切り変わります。ホイール操作などで意図せず切り変わることがあるので注意してください。


## Grove 拡張ボードとモジュールを接続
Dragon Board に Grove の拡張ボードを載せ、使いたいモジュールを接続します。Grove コネクタは形が同じでも電圧 (5V もしくは 3.3V) や通信方式 (デジタル、アナログ、UART、I2C) が異なるので適切な端子に繋ぐよう注意してください。

### Grove 拡張ボード (96 Boards Sensors) を接続

* 96 Boards Sensors (拡張ボード) に付属のスペーサー 4 セットを取り付けます
  * 拡張ボードの表面 (コネクタが多数生えている方) からネジを穴に通し、裏面から六角形のスペーサーを取り付けます
* Dragon Board の J8 コネクタ (低速拡張コネクタ、2x20 ピンが刺さる黒いコネクタ) に合わせて 96 Boards Sensors を上から重ねて 2 階建てにします

### Grove モジュールを接続

* Grove ボタンは同梱のケーブルで 96 Boards Sensors の G3 端子 (白色、垂直、中央付近 USB ポートより) に接続します
  * Grove ボタンは端子にカバーが付いていることがあります。そのままではケーブルが刺さらないので外してください
  * ボタン以外にも任意の GPIO デジタル入力デバイスを使うことができます。
* Grove LED は同梱のケーブルで 96 Boards Sensors の G2 (EF) 端子 (ベージュ、水平、中央側の USB ポート上) に接続します
  * Grove LED は基盤と LED が分離した状態で出荷されていますので、向きに注意して指し込んでください。基板に書かれている円は完全な正円ではなくケーブルを挿すコネクタ側が一部欠けて弦になっている部分があります。LED 側も同様に欠けている部分があるので両者の方向を揃えてください。
  * LED 以外にもブザーなど任意の GPIO Output デバイスを使うこともできます。
* 接続する GPIO 端子の位置は JavaScript 側で指定するポート番号次第です。I2C デバイス用のポートに接続しないこと、GROVE コネクタで供給されている電圧値 (5V or 3.3V) などには注意が必要ですが、JavaScript 側を書き換えれば他の GPIO ポートでも使用可能です。


## 開発マシン側の準備
シリアルコンソールのクライアントと ssh/scp コマンドが使えるように準備します。

* macOS
  * OS 標準の cu コマンド、ssh/scp コマンドを使用します。インストールが必要なものはありません
  * ドライバなどのインストールも不要です

* Windows
  * ターミナルエミュレータ [Tera Term](https://ja.osdn.net/projects/ttssh2/) をインストールしてください
  * シリアルコンソールのドライバをインストールしてください
    * [ドライバ配布ページ](http://www.ftdichip.com/Drivers/VCP.htm) から [Windows 用のデバイスドライバ](http://www.ftdichip.com/Drivers/CDM/CDM%20v2.12.24%20WHQL%20Certified.zip) をダウンロードしてください
    * Dragon Board に 96 Boards Sensors を搭載して電源を入れてください
    * 96 Boards Sensors の micro USB 端子とパソコンを接続してください
    * 新しいデバイスが検出しドライバをインストールするウィザードが表示されたら、コンピュータ上のドライバを選択してインストールする方を選択し、先ほどの ZIP ファイルを展開したディレクトリを選択してください
      * ウィザードが表示されない場合や閉じてしまった場合、デバイスマネージャ (コントロールパネル ⇒ ハードウェアとサウンドから開けます) で FT230X 96Boards Console を右クリックしてドライバーソフトウェアの更新、コンピュータ上のドライバを選択から先ほどの ZIP ファイルを展開したディレクトリを選択してください。
    * USB Serial Converter として認識され、同時に新しく USB Serial Port が発見されます。それを右クリックし、同様にドライバーソフトウェアの更新をしてください。
    * USB Serial Port が認識されポート番号 (COM3 など) が割り当てられればドライバのインストールは完了です。


## Dragon Board のターミナルに接続
まずはターミナルに接続してコマンドラインでボードの操作ができるようにします。

### ディスプレイがある場合
右クリックメニューから Terminals ⇒ Xterm を起動します。以上、終わり。

### ディスプレイがない場合
96 Boards Sensors の micro USB コネクタとパソコンを繋ぐと USB シリアルコンソールとして使用できます。

* 96 Boards Sensors の Micro USB コネクタとパソコンを接続してください
  * 拡張ボード側です。Dragon Board 側の micro USB はシリアルコンソールとしては利用できません
* Windows でターミナルエミュレータ [Tera Term](https://ja.osdn.net/projects/ttssh2/) を使用する場合:
  * ttermpro.exe を起動し Serial で Port に `COM3: USB Serial Port (COM3)` などとなっているものを選択します。
  * Setup メニューの Serial port... を開き Baud Rate を 115200 に変更します。
  * `dragonboard-410c-32 login:` のように表示されるのでログインするユーザ名を `root` と入力します
    * 表示されない場合は USB ケーブルを挿したままで Dragon Board を再起動 (電源ケーブル抜き差し) してください。Linux 起動プロセスのログメッセージが表示された後、ログインプロンプトが表示されます (プロセスが表示されるがプロンプトが出ない場合は一度エンターキーを押してください)。
  * `root@dragonboard-410c-32:~#` のようにシェルが表示されログイン完了です。
* Mac の場合:
  * `ls /dev/tty.*` で tty デバイスのリストを確認 (Mac では `/dev/tty.usbserial-DACRG7O` がリストに出てくる)
  * `sudo cu -s 115200 -l /dev/tty.usbserial-DACRG7O` でシリアルコンソールに接続します
    * -s オプションで通信速度を指定しないと一見繋がってるように見えても正しく通信できません
  * `dragonboard-410c-32 login:` のように表示されるのでログインするユーザ名を `root` と入力します
  * `root@dragonboard-410c-32:~#` のようにシェルが表示されログイン完了です。


## Dragon Board の初期設定

### WiFi に接続する

### IP アドレスを確認する


## WiFi 経由で Dragon Board に接続する

### SSH で Dragon Board に接続する

## サンプルスクリプトを転送する

### WiFi 経由で scp を使って転送する場合

### USB ケーブルのシリアルコンソールで転送する場合


## Dragon Board 上で Node を動かす

### node module のインストール

### 



