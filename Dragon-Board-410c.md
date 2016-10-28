## Dragon Board 410c での利用について

このページは Dragon Board 410c を Firefox 搭載の Yocto Linux で使う場合のメモです。ボードの使用や入手先などについては [開発ボードのページ](Developer-Boards) を参照。

* 開発に必要な機材
  * Dragon Board 410c、AC アダプタ、コネクタ変換ケーブル
  * HDMI ディスプレイ、HDMI ケーブル
  * USB マウス、USB キーボード
  * 任意周辺デバイス (Grove 向けには 96 Boards Sensors があると便利)

* 電源オンオフ
  * 電源オンにするには、電源ケーブルを刺してください。Firefox on Yocto Project (Linux) のイメージは電源ケーブルを挿したら自動的に起動します。
  * 電源オフにするには、電源ケーブルを抜いてください。終了させても自動再起動するので、Firefox や Node を終了させて RAM/SD への書き込みが行われない状態で電源ケーブルを抜いてください。

* ビルド済みイメージの取得と書き換え
  * [@naobsd さんがビルドしたイメージ](https://github.com/naobsd/oe-rpb-manifest/releases) が公開されています。
    * - ボタンを押しながら電源ボタンで Fastboot モードで起動させる
    * bootloader を ./flashall で書き換え
    * fastboot flash で boot と rootfs のイメージを書き換え
    * 詳しい手順は[イメージ配布ページ](https://github.com/naobsd/oe-rpb-manifest/releases) を参照。

* アプリケーションの起動
  * デスクトップの右クリックメニューから起動する。Firefox は Internet ⇒ Firefox、ターミナルは Terninals ⇒ Xterm を起動。他のアプリケーションの殆どは実際にはビルドがなくて起動できないことに注意。

* WiFi の設定
  * デスクトップ右クリック ⇒ Teriminals ⇒ Xterm を起動し、nmtui コマンドを実行
    * Activate a connection を選択、接続したい SSID を選択、パスワードを入力、Quit を選択
  * デスクトップ右クリック ⇒ Internet ⇒ Firefox を起動して外部への接続を確認
  * 割り当てられたアドレスは ip addr コマンドで確認できる (wlan0 の inet 行に出力される)

* Workspace の切り替え
  * デスクトップ (マウスポインタがウィンドウ上に無い状態) で縦スクロールをすると 4 つのワークスペースが切り変わります。ホイール操作などに注意。

* SSH 接続
  * デスクトップ右クリック ⇒ Teriminals ⇒ Xterm を起動し、passwd コマンドで root パスワードを設定
  * パソコン側から ssh root@10.11.12.123 コマンドで接続 (ボードの IP アドレスはボード側で ip addr コマンドで確認)
  * 先ほど設定した root パスワードを入力して接続完了

* ファイルの転送
  * SSH 接続が出来るようになったら scp コマンドで送受信可能
  * 例えば scp filetocopy.zip root@10.11.12.146:~ とすることで Dragon Board の root ユーザホームディレクトリ (/home/root) にコピーされる

* 96 Boards Sensors について
  * Low Speed 端子に直接ジャンパピンで各種センサーを繋ぐことも出来るが、Grove シリーズのセンサーと 96 Boards Sensors というドーターボードを買うと非常に簡単に配線できるようになります (勿論直接繋ぐ方がコストもサイズも小さいですが)
  * 回路図は [GitHub で公開されている PDF](https://github.com/96boards/96boards-sensors/blob/master/Sensors.pdf) を参照
  * PDF 1 ページ目が 96 Boards 側に接続している端子の配線、2 ページ目が Ardunio 互換部分の配線

* Hello Sensors World
  * Dragon Board に 96 Boards Sensors を連結
  * Grove のボタンを G1 (AB) 端子に、LED を G3 端子 (垂直、中央付近 USB ポートより) に接続
  * Grove のジェスチャーセンサーを P8 端子 (水平、HDMI ボートの上)、OLED を P11 端子 (垂直、P8 端子の隣) に接続
  * Node (Express) サーバ側のソースコードを scp でボードにコピー、unzip で展開
  * Dragon Board 上で node index.js してサーバを起動
  * パソコン側から http://10.11.12.123:3000/ に接続して各ページで動作を確認

* Node サーバの起動
  * 
  * 

* Web ページからハードを制御
  * 
  * 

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