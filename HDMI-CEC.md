## HDMI CEC に関するメモ

組み込み機器や PC などから TV や HDD レコーダーなどの HDMI 接続機器を制御する場合、HDMI CEC (Consumer Electronics Control) が利用可能。但し、殆どの PC では HDMI CEC 信号の読み書きが出来ないため、USB アダプタを介して CEC 信号を扱う必要がある。

* USB CEC アダプタ
  * [USB - CEC Adapter by Pulse Eight](https://www.pulse-eight.com/p/104/usb-hdmi-cec-adapter)
    * [libcec](https://github.com/Pulse-Eight/libcec) ライブラリも公開されている
  * [k1-101 by Kwikwai](http://www.kwikwai.com/k1-10x.html)
    * USB 以外にも Ethernet や Serial にも対応
  * [k1-092 by Kwakwai](http://www.kwikwai.com/k1-09x.html)
  * [HDMI-CEC to USB and RS-232 bridge by RainShadowTech](http://rainshadowtech.com/HdmiCecUsb.html)
* [Ubuntu Manual - cec-client](http://manpages.ubuntu.com/manpages/precise/man1/cec-client.1.html)
  * Ubuntu でのコマンド
* [CEC (Consumer Electronics Control) over HDMI](http://elinux.org/CEC_(Consumer_Electronics_Control)_over_HDMI)
  * Raspberry Pi で HDMI CEC 使う説明 (RPI は CEC 対応ドライバが用意されているのでアダプタ不要)
* [HDMI CEC Framework Finally Queued For Linux 4.8](http://www.phoronix.com/scan.php?page=news_item&px=HDMI-CEC-Linux-4.8)
