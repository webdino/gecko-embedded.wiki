## 高速起動ツール Warp!!に関するメモ
### Warp!!とは？
Warp!!は[リネオソリューション](http://www.lineo.co.jp/)の開発するLinux高速化ソリューションです。スナップショットを保存することで、Linuxだけではなくブラウザも含めた状態に電源ONからすぐに遷移することができます。詳しくは[Warp!!の紹介](http://www.lineo.co.jp/modules/warp/features.html)を参照。

### Warp!!デモについて
現在、RZ/G1M開発ボード（[iWave  RZ/G1M Q7 開発キット / RainboW-G20D Q7](http://www.iwavejapan.co.jp/product/RENESASRZG1M_DEV.html)）上向けにリネオソリューションがWarp!!を移植しています。これをインストールし、スナップショットを作成することで、RZ/G1M開発ボード上で高速にGecko Embeddedを起動することができます

### Warp!!デモ環境の起動方法
1. G1M開発ボードに電源アダプタ、USBケーブルを挿入する
　（USBケーブルはmicroUSBと標準USBのケーブルで、microUSB側を開発ボードの「デバッグUSB」、標準USBをPC側に挿す）
2. macのターミナルを起動し、USBのシリアル変換デバイスの名前をチェック

- `$ ls /dev/tty.usb* `
- `/dev/tty.usbmodem1422 ` (これは一例）

3. `$ screen /dev/tty.usbmodem1422 115200`
　と入力する（115200はボーレートで、開発ボードによって変わる）
4. 開発ボードの電源を入れ、すぐにターミナルで何かのキーを押す（スペースなど）
5. SDカードからの起動が中断し、コマンド入力待ちになる
6. `$ warp`  と入力するとwarpで保管されたスナップショットから起動する

### Warp!!利用についての注意
Warp!!の利用については、リネオソリューションズとライセンス契約が必要です。詳細は[リネオソリューションズ](http://www.lineo.co.jp/modules/company/contact.html)にお問い合わせください