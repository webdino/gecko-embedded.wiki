This is translated version of [original tutorial in Japanese](Dragon-Board-410c-WoT-Tutorial) ([based on revision 6268848](https://github.com/mozilla-japan/gecko-embedded/wiki/Dragon-Board-410c-WoT-Tutorial/6268848625ce6ca99ee6f868eeeeaf1c54dc7141))

## WoT Tutorial using the Dragon Board


## About This Tutorial
This tutorial allows readers to experience development using hardware devices in the age of Web or Things (or IoT). The walkthrough should give readers an idea of what it means to connect the Reality (input/output using sensors and hardwares) with the Virtual (displaying objects on the browser screen) added with the spice of Networks (linking with servers to connect with internet services).

With the provided environment and sample codes, not only Web developers, but even students with basic knowledge on the Web (HTML/CSS/JavaScript) can easily prototype WoT devices. The tutorial also provides sufficient knowledge on the hardware side so that even those without prior knowledge on soldering or circuit design can start.

This tutorial is perfect for those interested developing embedded devices using browser technology covered by Project GEM (Gecko Embedded). Use as classroom material in schools is also welcome. 


## Materials Needed
* [Dragon Board 410c](http://www.96boards.org/product/dragonboard410c/) - [Chip1Stop](http://sp.chip1stop.com/dragonboard410c/)
  * [AC Adaptor](http://www.chip1stop.com/web/USA/en/dispDetail.do?partId=AIKO-0000007)
    * Specifications require for 12V/2A AC adaptors, but for the contents of this tutorial, [12V/1.5A adaptors](https://www.switch-science.com/catalog/1410/) also work. (Power might become insufficient when more devices become connected)
  * [Connector Conversion Cables](http://www.chip1stop.com/web/USA/en/dispDetail.do?partId=SUEL-0000001)
* [Grove Mezzanine Board (96 Boards Sensors)](http://www.96boards.org/product/sensors-mezzanine/) - [Switch Science](https://www.switch-science.com/catalog/2852/)
* Grove GPIO Input Module (Any of the following)
  * Digital ON/OFF input module. In the tutorial we will use a button module. Whenever the tutorial requires for the button to be pressed, please perform the corresponding action for your choice of input module (light, motion, touch, etc.)
  * Buttons - [Seeed](http://wiki.seeed.cc/Grove-Button/), [Switch Science](https://www.switch-science.com/catalog/801/)
  * Tilt Switch - [Seeed](http://wiki.seeed.cc/Grove-Tilt_Switch/), [Switch Science](https://www.switch-science.com/catalog/803/)  - one for flip, turn, etc. instead of tilt.
  * Touch sensors - [Seeed](http://wiki.seeed.cc/Grove-Touch_Sensor/), [Switch Science](https://www.switch-science.com/catalog/811/)
* Grove GPIO Output Module (Any of the following)
  * Modules capable of digital output of ON/OFF signals. The tutorial will use ab LED bulb. Whenever the tutorial indicates the on/off of the LED, please look for the output corresponding to the module of your choice.
  * LED (red) - [Seeed](http://wiki.seeed.cc/Grove-Red_LED/), [Switch Science](https://www.switch-science.com/catalog/1254/)
  * Buszzer - [Seeed](http://wiki.seeed.cc/Grove-Buzzer/), [Switch Science](https://www.switch-science.com/catalog/804/)
* Grove ADC Module
  * An I2C module for reading values from analog sensors. We will connect analog sensors via an ADC module.
  * ADC (Analog to Digital Converter) - [Seeed](http://wiki.seeed.cc/Grove-I2C_ADC/), [Switch Science](https://www.switch-science.com/catalog/1445/)
* Grove Analog Sensor (any of the following)
  * The tutorial will use a light sensor - please provide the corresponding sensation whenever we talk about shining light on the sensor.
  * Light Sensor - [Seeed](http://wiki.seeed.cc/Grove-Light_Sensor/), [Switch Science](https://www.switch-science.com/catalog/815/)
  * Temperature Sensor- [Seeed](http://wiki.seeed.cc/Grove-Temperature_Sensor_V1.2/), [Switch Science](https://www.switch-science.com/catalog/806/)
  * Moisture Sensor - [Seeed](http://wiki.seeed.cc/Grove-Moisture_Sensor/), [Switch Science](https://www.switch-science.com/catalog/814/) - for reading soil moisture, water depth, etc.
* Grove I2C Input Module
  * Gesture Sensor - [Seeed](http://wiki.seeed.cc/Grove-Gesture_v1.0/), [Switch Science](https://www.switch-science.com/catalog/2645/)
* Grove I2C Output Module
  * OLED (0.96 in) - [Seeed](http://wiki.seeed.cc/Grove-OLED_Display_0.96inch/), [Switch Science](https://www.switch-science.com/catalog/829/)
* KVM Device Set (Unneeded if developing using remote connections via USB/WiFi)
  * HDMI Display, HDMI cable (full size)
  * USB Keyboard, USB Mouse
* micro USB connector cable (Needed only for rewriting OS images and when using HDMI displays)
  * Not to be mixed with cables capable of charging only.


For this tutorial we will use the Dragon Board, which is an embedded that can run Linux using SoC purchasable at a relatively low price. It can be used safely since it meets Japanese national standards . For more on the Dragon Board, please visit the [developing board’s pag](Developer-Boards).

For peripherals we will use modules by [Grove Systems](Grove) or the sake of simplicity. Sensors and devices can be plugged in directly to the low speed expansion connector GPIO/I2C port, but the Grove can easily connect devices that communicate with both digital and analog signals, UART, and I2C by standardizing the size of the connectors, cables, and the board. The board is also useful for when prototyping with Arduino or Raspberry Pi.


## Preparation
The Dragon Board ships with the Android OS preinstalled, but for this tutorial we will be using the board with the Yocto Linux build overwritten. Please look through the [Notes on the Dragon Board 410c page](https://github.com/mozilla-japan/gecko-embedded/wiki/Dragon-Board-410c) especially the section on  [Steps for overwritng OS Image](https://github.com/mozilla-japan/gecko-embedded/wiki/Dragon-Board-410c#dragon-board-%E3%81%AE-os-%E3%82%A4%E3%83%A1%E3%83%BC%E3%82%B8%E6%9B%B8%E3%81%8D%E6%8F%9B%E3%81%88) to prepare for the tutorial.


## Basic Controls

### Global Operations
* Power on/off
  * To turn on the board, you must connect it to power with the AC adaptor. The board will not work with electric power via the micro USB cable port.
    * The board has a different size port than normal AC adaptors, so a connector conversion cable may be needed.
  * To power on, insert the AC adaptor cable to the board. The Firefox on Yocto Project (Linux) image will turn on automatically when the cable is connected. The LED for PWR and RESET should turn on once connected. If no LED turns on, you should check if the power is connected correctly. 
  * To power off, disconnect the AC adaptor cable from the board. Since the board will reboot automatically, close Firefox and Node and check that no saving process to the RAM/SD is happening before you unplug the cable.


### To log in remotely via SSH or serial console
* To log in using a serial console via micro USB, or to log in using SSH via WI-Fi, login as root user when asked to login with prompts such as`dragonboard-410c-32 login:` . This is usually not recommended due to security reasons, but for the tutorial’s sake we will use the easier method.

### To use a display, mouse, or keyboard
* When you turn on the board, you should see the Linux desktop logged in with the root user.
* To launch an application:
  * Applications can be launched via the right-click menu on the desktop. Firefox can be located on the menu “Internet” → “Firefox.” To launch Terminal, select “Terminals” → “Xterm.” The menu contains other applications, but they will not launch since this build only contains minimal contents.
* To switch workplaces:
  * When you scroll vertically on the desktop (when the mouse pointer is not over a window), you can switch between 4 workplaces. Caution you may accidentally switch workplaces with an unintended scroll using the mouse wheel. 


## Connecting the Grove D mezzanine board and modules
Dragon Board に [Grove](Grove) の拡張ボードを載せ、使いたいモジュールを接続します。Grove コネクタは形が同じでも電圧 (5V もしくは 3.3V) や通信方式 (デジタル、アナログ、UART、I2C) が異なるので適切な端子に繋ぐよう注意してください。

### Attaching the Grove mezzanine board(96 Boards Sensors)

* Attach the 4-set spacers onto the 96 Boards Sensors (the mezzanine board):
  * Insert screws through the holes on the mezzanine board from the front side (the side with connectors), and hold screw on the hexagon spacers from the back side.
* using the J8 connector (the low-speed mezzanine connector: the black connector with holes for 2 rows of 20 pins)

### Connecting Grove modules

* Connect the Grove button to the G3 port (the white, perpendicular USB port near the center) on the 96 Boards Sensors using the included cable. 
  * The Grove button may have a cover on the cable, this must be removed before connecting.
  * Any GPIO digital input device of your choice can be used instead of the button.
* Connect the Grove LED to the G2 (EF) port (the beige, horizontal port above the center USB port) using the included cable.
  * The Grove LED is packaged with the board and LED disconnected: make sure you connect it in the correct direction. The circle on the board is not a perfect circle, but has an opening on the side that the cable goes in. You can find the same semicircle on the LED too, so match the openings to connect correctly.
  * Any GPIO output device of your choice can be used instead of the LED.
* The position of the GPIO port to connect to depends on the port number you specify on the JavaScript code. You can use any other GPIO port as long as it is not the port for I2C devices and has the correct voltage (5V or 3.3V).


## 開発マシン側の準備
micro USB ケーブルや WiFi 経由で Dragon Board のシェルにログインできるようにするため、シリアルコンソールのクライアントと ssh/scp コマンドが使えるように準備します。[ssh コマンド](http://www.atmarkit.co.jp/ait/articles/1503/23/news004.html) は安全に端末のシェル (ターミナル) にログインするために使い、[scp コマンド](http://www.atmarkit.co.jp/ait/articles/1505/13/news006.html) は SSH を利用して cp コマンドのように端末間でのファイル転送を行うために使うコマンドです。

* macOS
  * OS 標準の cu コマンド、ssh/scp コマンドを使用します。インストールが必要なものはありません
  * ドライバなどのインストールも不要です

* Windows
  * ターミナルエミュレータ [Tera Term](https://ja.osdn.net/projects/ttssh2/) をインストールしてください
  * シリアルコンソールのドライバをインストールしてください
    * [ドライバ配布ページ](http://www.ftdichip.com/Drivers/VCP.htm) から [Windows 用のデバイスドライバ](http://www.ftdichip.com/Drivers/CDM/CDM%20v2.12.24%20WHQL%20Certified.zip) をダウンロードしてください
    * Dragon Board に 96 Boards Sensors を搭載して電源を入れてください
    * 96 Boards Sensors の micro USB 端子 (拡張ボードの方) とパソコンを接続してください
    * 新しいデバイスが検出しドライバをインストールするウィザードが表示されたら、コンピュータ上のドライバを選択してインストールする方を選択し、先ほどの ZIP ファイルを展開したディレクトリを選択してください
      * ウィザードが表示されない場合や閉じてしまった場合、デバイスマネージャ (コントロールパネル ⇒ ハードウェアとサウンドから開けます) で FT230X 96Boards Console を右クリックしてドライバーソフトウェアの更新、コンピュータ上のドライバを選択から先ほどの ZIP ファイルを展開したディレクトリを選択してください。
    * USB Serial Converter として認識され、同時に新しく USB Serial Port が発見されます。それを右クリックし、同様にドライバーソフトウェアの更新をしてください。
    * USB Serial Port が認識されポート番号 (COM3 など) が割り当てられればドライバのインストールは完了です。


## Dragon Board のターミナルに接続
まずはターミナルに接続してコマンドラインシェルでボードの操作をできるようにします。

### ボード単体でターミナルに接続 (ディスプレイがある場合)
HDMI ディスプレイを繋いでいる場合、タスクバーなどが無いシンプルなデスクトップですが通常の Linux にログインしている状態と同じです (電源を入れると自動的に root ユーザとしてログインします)。マウスの右クリックメニューから Terminals ⇒ Xterm を起動します。

### USB シリアルコンソールでターミナルに接続 (ディスプレイがない場合)
96 Boards Sensors の micro USB コネクタとパソコンを繋ぐと USB シリアルコンソールとして使用できます。Dragon Board 本体の micro USB 端子はシリアルコンソールとして使用できません。96 Boards Sensors が無い場合は既に WiFi 設定が完了していて SSH 接続出来るか HDMI ディスプレイを使って直接操作できる必要があります。

* 96 Boards Sensors の Micro USB コネクタとパソコンを接続してください
  * 拡張ボード側です。Dragon Board 側の micro USB はシリアルコンソールとしては利用できません
* Windows でターミナルエミュレータ [Tera Term](https://ja.osdn.net/projects/ttssh2/) を使用する場合:
  * ttermpro.exe を起動し Serial で Port に `COM3: USB Serial Port (COM3)` などとなっているものを選択します。
  * Setup メニューの Serial port... を開き Baud Rate を 115200 に変更します。
  * `dragonboard-410c-32 login:` のように表示されるのでログインするユーザ名を `root` と入力します
    * 表示されない場合は USB ケーブルを挿したままで Dragon Board を再起動 (電源ケーブル抜き差し) してください。Linux 起動プロセスのログメッセージが表示された後、ログインプロンプトが表示されます (プロセスが表示されるがプロンプトが出ない場合は一度エンターキーを押すと表示されることがあります)。
  * `root@dragonboard-410c-32:~#` のようにシェルが表示されログイン完了です。
* Mac の場合:
  * `ls /dev/tty.*` で tty デバイスのリストを確認
    * Mac では `/dev/tty.usbserial-DACRG7O` などがリストに出てきますが、この値はマシンによって異なります。各自の端末で実際に表示された tty デバイス名を使用してください。
  * `sudo cu -s 115200 -l /dev/tty.usbserial-DACRG7O` のように通信速度を 115200 ボー、デバイス名を先ほどのパスで指定してシリアルコンソールに接続します
    * -s オプションで通信速度を指定しないと正しく通信できません
    * `Connected.` と表示されますがこれは USB ケーブルの先に端末があるかどうかに関わらず通信ポートとして準備が出来たという意味です。電源が入っていなかったりボードのシェルにログインできていない状態でもそのように表示されます。
  * `Password:` というプロンプトが表示されるため Mac のログイン時に使用しているパスワードを入力してください。
    * このコマンドの実行には Mac の管理者権限が必要であり `sudo` コマンドを使用するため Mac の管理権限を持つユーザのパスワード入力が求められます。
  * `dragonboard-410c-32 login:` のように表示されるのでログインするユーザ名を `root` と入力します
    * 表示されない場合はエンターキーを押してください。エンターキーを押すまで `Connected.` の表示で停止したままになることがあります。
  * `root@dragonboard-410c-32:~#` のようにシェルが表示されログイン完了です。


## Dragon Board の初期設定
まずは WiFi に接続して IP アドレスを確認します。

### WiFi に接続する
nmtui コマンドを使って WiFi に接続します。WiFi ネットワークは SSID が公開されており、接続している端末間での通信のフィルタリングがされていないものを用意してください。スマートフォンでテザリングしてそのネットワークに接続しても構いません。

* (上記手順で Dragon Board のターミナルに接続します)
* `nmtui` コマンドを実行します。テキストベースの GUI で簡単に WiFi に接続できます。
* `Activate a connection` を選択、接続したい SSID を選択します。
* `Authentication required by wireless network` ダイアログで WiFi ネットワークのパスワードを入力、Quit を選択します。
* `nmcli device status` コマンドで接続しているネットワーク一覧を確認できます。wlan0 の STATE が connected になっていれば接続完了です。

  ```
  root@dragonboard-410c-32:~# nmcli device status
  DEVICE  TYPE      STATE      CONNECTION
  wlan0   wifi      connected  mozilla1
  lo      loopback  unmanaged  --
  sit0    sit       unmanaged  --
  ```

* 実際に外部ネットワークへの接続を確認したい場合は `ping github.com` などのコマンドで疎通確認してください。


### IP アドレスを確認する
* `ip addr` コマンドを実行してください。次のように IP ネットワーク情報が表示されるので、WiFi ネットワーク (wlan0) の IPv4 アドレス (inet の値) を読み取ります。以下の出力例の場合では `192.168.11.3` の部分です。それに続く `/24` などの部分はサブネットマスク、`brd 192.168.11.255` などはブロードキャストアドレスです。

   ```
  root@dragonboard-410c-32:~# ip addr
  1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue qlen 1
      link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
      inet 127.0.0.1/8 scope host lo
         valid_lft forever preferred_lft forever
      inet6 ::1/128 scope host
         valid_lft forever preferred_lft forever
  2: sit0@NONE: <NOARP> mtu 1480 qdisc noop qlen 1
      link/sit 0.0.0.0 brd 0.0.0.0
  3: wlan0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc mq qlen 1000
      link/ether 02:00:27:ed:2d:20 brd ff:ff:ff:ff:ff:ff
      inet 192.168.11.3/24 brd 192.168.11.255 scope global dynamic wlan0
         valid_lft 172295sec preferred_lft 172295sec
      inet6 fe80::27ff:feed:2d20/64 scope link
         valid_lft forever preferred_lft forever
  ```

### root ユーザのパスワードを設定する (optional)
Dragon Board を他の人と同じネットワーク (WiFi) に接続する場合、他の人が勝手に (もしくは誤って) 接続しないよう、自分のボードの root ユーザにパスワードを設定します。設定後はシリアルコンソールや SSH で接続するときにそのパスワードが求められるので注意してください。

* `passwd` コマンドを実行します
* 新しく設定するパスワードの入力が 2 回求められるため、同じパスワードを入力します。
  ```
  root@dragonboard-410c-32:~# passwd
  Enter new UNIX password:
  Retype new UNIX password:
  passwd: password updated successfully
  ```


## SSH (WiFi 経由)で Dragon Board に接続する
パソコンから SSH コマンドを使って WiFi 経由で Dragon Board のターミナルに接続できます。両方の端末が同じネットワークに接続している必要があるので注意してください。

### Dragon Board と Mac を同じネットワークに接続する
* 上記手順で Dragon Board を WiFi に接続します。
* パソコン側も同じ WiFi ネットワークに接続します。

### SSH で Dragon Board に接続する (コマンドライン接続する場合)
Windows で MSYS や Cygwin を使っていたり Mac/Linux 環境でコマンドラインの ssh を使用する場合です。

* パソコンで新しいターミナルウィンドウまたはタブを起動してください。Dragon Board のシェルに接続しているターミナルではありません。
* `ssh root@192.168.11.3` のように @ の前後に Dragon Board のユーザ名と IP アドレスを指定して接続します。
  * ボードのユーザ名は `root` です。ボードの IP アドレスは上記のように事前に Dragon Board 上で `ip addr` コマンドを使って確認します。
* SSH 初回接続時はサーバ (ボード) 側のフィンガープリントが表示されるので `yes` と入力します。IP アドレスが変わる毎に同じ確認が表示されますが、同じ IP アドレスで 2 度目以降の接続をするときには表示されません。

  ```
  $ ssh root@192.168.11.3
  The authenticity of host '192.168.11.3 (192.168.11.3)' can't be established.
  ECDSA key fingerprint is SHA256:VIHbNtrjqWmp3iC27tZtqhAvC3ZSLQ/8GXiKuRZYnJ0.
  Are you sure you want to continue connecting (yes/no)? yes
  Warning: Permanently added '192.168.11.3' (ECDSA) to the list of known hosts.
  Last login: Tue Nov  8 02:17:52 2016 from 192.168.11.2
  root@dragonboard-410c-32:~#
  ```

  * Dragon Board の root ユーザにパスワードを設定している場合はパスワードを聞かれるので入力します
  * `root@dragonboard-410c-32:~#` のようにシェルが表示されログイン完了です。

### SSH で Dragon Board に接続する (Tera Term を使う場合)
Windows でターミナルエミュレータ [Tera Term](https://ja.osdn.net/projects/ttssh2/) を使用する場合です。

* ターミナルエミュレータ [Tera Term](https://ja.osdn.net/projects/ttssh2/) をインストールしてください。
* エクスプローラなどから ttermpro.exe を起動し TCP/IP の Host に上記で調べた Dragon Board の IP アドレスを入力します。
* Service が SSH になっていることを確認してください
  * 初回は SECURITY WARNING としてサーバホストのフィンガープリントが表示されますので Continue してください
* Dragon Board 上のユーザ名 (root) とパスワード (初期設定では空。自分で設定した場合はそれ) を入力して `OK` をクリックします。
* `root@dragonboard-410c-32:~#` のようにシェルが表示されログイン完了です。


## サンプルスクリプトを転送する
パソコンから SSH (WiFi) やシリアルコンソール (USB) を使ってファイルを転送できます。

### WiFi 経由で scp を使って転送する場合 (推奨)

* サンプルスクリプト集は [gecko-embedded-scripts](https://github.com/mozilla-japan/gecko-embedded-scripts/) リポジトリの [grove-samples ディレクトリ](https://github.com/mozilla-japan/gecko-embedded-scripts/tree/master/grove-samples) に入っています。
* [リポジトリをまとめて ZIP としてダウンロード](https://github.com/mozilla-japan/gecko-embedded-scripts/archive/master.zip)してください。(git clone する場合、ZIP にまとめるか以下のファイル転送を単一ファイルではなくディレクトリ全体のコピーとしてください)
* パソコンで新しいターミナルウィンドウまたはタブを起動してください。Dragon Board のシェルにシリアルコンソールや SSH で接続しているターミナルではありません。
* `scp gecko-embedded-scripts-master.zip root@192.168.11.3:~` コマンドで ZIP ファイルをパソコンから Dragon Board のホームディレクトリに転送します。
  * scp コマンドは cp コマンド同様にコピー元とコピー先を引数に取りますが、ファイルパスの前に `root@192.168.11.3:` のように、リモートサーバのユーザ名と IP アドレスと `:` を付けることで、ローカルマシンでは無くリモートサーバ上のファイルやディレクトリを指定できます。この例の場合コピー先のディレクトリは `~` つまりホームディレクトリを指定しています。
  * ZIP ファイル単体では無く ZIP 展開済みもしくは git clone したフォルダをコピーしたい場合は `scp -r gecko-embedded-scripts-master/grove-samples root@192.168.11.3:~/gecko-embedded-scripts-master` のようにコピー元のファイルを含むディレクトリとコピー先のディレクトリを -r オプション付きで指定します。

  ```
  $ scp gecko-embedded-scripts-master.zip root@192.168.11.3:~
  gecko-embedded-scripts-master.zip          100% 9802     9.6KB/s   00:00
  ```


### USB ケーブルのシリアルコンソールで転送する場合
micro USB ケーブルでのシリアルコンソール接続でもファイルの転送は可能です。但しここでは説明を省略します。WiFi 接続が使えない場合などは例えば http://d.hatena.ne.jp/hirose31/20060910/1157901142 などの説明を参考にしてください。

## Dragon Board 上で Node を動かす

### サンプルスクリプトを展開する

* 前述の手順でスクリプトの ZIP ファイルが転送できたら Dragon Board のターミナルにログインします (すでに SSH もしくはシリアルコンソールでログイン済みであればそのターミナルを開きます
* `unzip gecko-embedded-scripts-master.zip` で [gecko-embedded-scripts](https://github.com/mozilla-japan/gecko-embedded-scripts/) リポジトリのファイルを展開します。
* `cd gecko-embedded-scripts-master/grove-samples` で Grove を使ったサンプルスクリプトのディレクトリに移動します

[サンプルスクリプトのディレクトリ](https://github.com/mozilla-japan/gecko-embedded-scripts/tree/master/grove-samples) には以下のファイルが含まれています

* index.js
  * ボタン、LED、ジェスチャーセンサー、OLCD パネルを使ったサンプルコードを動かすサーバスクリプトです。
* package.json
  * express など依存ライブラリを管理するためのパッケージ情報ファイルです。
* lib/
  * ライブラリの JavaScript ファイルを収めたディレクトリです。
* public/
  * index.js でホストする、localhost サーバの静的コンテンツを収めたディレクトリです。
* test/
  * 各デバイスのテストコードが収められたディレクトリです。
  * test/adc.js
    * I2C 端子に ADC とアナログセンサーを繋いで入力値をループ出力するコードです。
  * test/button-led.js
    * GPIO 端子のボタンを押すと GPIO 端子の LED が光るテストコードです。
  * test/gesture-oled.js
    * I2C 端子のジェスチャーセンサーに応じて GPIO 端子の LED が光るテストコードです。
  * test/gpio-input.js
    * GPIO 端子の入力値をループ出力するテストコードです。
  * test/gpio-output.js
    * GPIO 端子の出力をオンオフ繰り返すテストコードです。


### node module のインストール

* (上記手順で Dragon Board のターミナルに接続して grove-samples ディレクトリに移動します)
* `npm install` コマンドを package.json ファイルの存在する grove-samples ディレクトリで実行すると、必要となる依存ライブラリが自動的にインストールされます。

### node サーバの起動 (index.js)

* (上記手順で Dragon Board のターミナルに接続して grove-samples ディレクトリに移動します)
* `node index.js` コマンドを実行すると Node サーバが起動します
* HDMI ディスプレイを接続している場合は Dragon Board のデスクトップを右クリックして Internet ⇒ Firefox を起動して http://localhost:3000/ にアクセスすることでサーバにアクセスできます。
* 同一ネットワークのパソコンからは http://192.168.11.3:3000/ でアクセスできるようになります。
* ボードでは avahi-daemon も動作しており mdns での名前解決も可能です。同一ネットワーク上に複数のボードがない環境であれば http://dragonboard-410c-32.local:3000/ などで接続することも可能です。
* ブラウザに public ディレクトの中身が表示されることを確認してください
* Ctrl+C キーで node サーバを終了させます


## Grove モジュールを使ってみる
[Grove システム](Grove) のモジュールを利用するサンプルスクリプトを動かしてみましょう。

* Hello Sensors World
  * Grove のボタン (GPIO Input) モジュールを G3 (G pin) 端子 (垂直、中央付近 USB ポートより) に接続します。
  * Grove の LED (GPIO Output) モジュールを G2 (E pin) 端子 (水平、中央付近 USB ポート上) に接続します。
  * 前述の通り Dragon Board 上の grove-samples ディレクトリで `node test/button-led.js` を実行し node スクリプトを起動させます。
  * Grove ボタンを押したら LED が点灯することを確認します。
  * Dragon Board 上で Ctrl+C キーを押して node を停止させます。

* ADC とアナログセンサーを使ってみる
  * Grove の ADC (I2C) モジュールを P8 端子 (水平、HDMI ボートの上) に接続します。
    * ADC モジュールのコネクタのうち、裏面に SCL, SDA, VCC, GND と書かれている方が I2C 端子で、ボードの P8 端子に接続する側です。
  * Grove の光センサー (アナログセンサー) モジュールを ADC モジュールに接続します。
    * ADC モジュールのコネクタのうち、裏面に GND, VCC, NC, SIG と書かれている方にアナログセンサーを接続します。
  * 前述の通り Dragon Board 上の grove-samples ディレクトリで `node test/adc.js` を実行し node スクリプトを起動させます。
  * 1 秒毎にセンサーの電圧値を取得して表示されます。センサーを手で覆ったりして暗くすると値が変わることを確認します。
  * Dragon Board 上で Ctrl+C キーを押して node を停止させます。

* Express を使った Node サーバを使ってみる
  * Grove のボタン (GPIO Input) モジュールを G3 (G pin) 端子 (垂直、中央付近 USB ポートより) に接続します。
  * Grove の LED (GPIO Output) モジュールを G2 (E pin) 端子 (水平、中央付近 USB ポート上) に接続します。
  * Grove のジェスチャーセンサーモジュールを P8 端子 (水平、HDMI ボートの上) に接続します。
  * Grove の OLED モジュールを P11 端子 (垂直、P8 端子の隣) に接続します。
  * 前述の通り Dragon Board 上の grove-samples ディレクトリで `node index.js` を実行し、node サーバを起動させます。
  * パソコン側から http://192.168.11.3:3000/ に接続して各ページで動作を確認します (URL の IP アドレスは各自のボードのもので読み替えます) 
  * Dragon Board 上で Ctrl+C キーを押して node を停止させます。
