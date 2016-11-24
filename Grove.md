## Grove システム
[Grove システム](http://wiki.seeed.cc/Grove_System/)はプロトタイピング向けにコネクタやボードサイズなどを標準化してセンサー、アクチュエーター、ディスプレイなどの機器をモジュール化したもので、Seeed によって提供されています。多くのモジュールは国内でも [Switch Science](https://www.switch-science.com/catalog/list/145/) などから手軽に入手できます。モジュールとの通信はデジタル (GPIO)、アナログ、UART、I2C がサポートされており、Dragon Board 410c などの 96Boards を使う場合には [96Boards Sensors](https://www.switch-science.com/catalog/2852/) Mezzanine ボードを使うことで非常に簡単にモジュールの接続が可能になります。

### Dragon Board 410c で動作確認済みのモジュール
[Dragon Board 410c](Dragon-Board-410c) に Reference Platform Build (OpenEmbedded/Yocto ベースの Linaro 公式の組み込み Linux) を搭載、Firefox と Node を動作させた状態で動作確認済み、動作に必要なコードを [スクリプト集のリポジトリ](https://github.com/mozilla-japan/gecko-embedded-scripts/) に入れているデバイスは以下の通りです:

* GPIO Input モジュール
  * ボタン - [Seeed](http://wiki.seeed.cc/Grove-Button/), [Switch Science](https://www.switch-science.com/catalog/801/)
  * 傾きスイッチ - [Seeed](http://wiki.seeed.cc/Grove-Tilt_Switch/), [Switch Science](https://www.switch-science.com/catalog/803/) - 角度ではなく転倒検出など
  * タッチセンサ - [Seeed](http://wiki.seeed.cc/Grove-Touch_Sensor/), [Switch Science](https://www.switch-science.com/catalog/811/)
  * 水センサ - [Seeed](http://wiki.seeed.cc/Grove-Water_Sensor/), [Switch Science](https://www.switch-science.com/catalog/817/) - 濡れ検出 (上手く動かないかも)
* GPIO Output モジュール
  * LED (赤) - [Seeed](http://wiki.seeed.cc/Grove-Red_LED/), [Switch Science](https://www.switch-science.com/catalog/1254/)
  * ブザー - [Seeed](http://wiki.seeed.cc/Grove-Buzzer/), [Switch Science](https://www.switch-science.com/catalog/804/)
* I2C 通信モジュール
  * ADC (Analog to Digital Converter) - [Seeed](http://wiki.seeed.cc/Grove-I2C_ADC/), [Switch Science](https://www.switch-science.com/catalog/1445/)
    * ADC 経由で様々なアナログセンサーを利用可能。複数同時に使う場合は [I2C ハブ](https://www.switch-science.com/catalog/796/) でコネクタを増やした上でそれぞれ異なるアドレスを設定した ADC モジュールを接続する。ADC モジュールのアドレス変更について詳しくは [Seeed の製品ページ](http://wiki.seeed.cc/Grove-I2C_ADC/) を参照
    * 温度センサ - [Seeed](http://wiki.seeed.cc/Grove-Temperature_Sensor_V1.2/), [Switch Science](https://www.switch-science.com/catalog/806/)
    * 水分センサ - [Seeed](http://wiki.seeed.cc/Grove-Moisture_Sensor/), [Switch Science](https://www.switch-science.com/catalog/814/) - 地中の水分や水深など
    * 光センサ - [Seeed](http://wiki.seeed.cc/Grove-Light_Sensor/), [Switch Science](https://www.switch-science.com/catalog/815/)
    * 赤外線反射型センサ - [Seeed](http://wiki.seeed.cc/Grove-Infrared_Reflective_Sensor/), [Switch Science](https://www.switch-science.com/catalog/1321/) - 黒い線の検出。ADC など使わずとも GPIO で使えそうなのだが AB 端子では上手く動かなかった。
  * ジェスチャーセンサー - [Seeed](http://wiki.seeed.cc/Grove-Gesture_v1.0/), [Switch Science](https://www.switch-science.com/catalog/2645/)
  * OLED (0.96 インチ) - [Seeed](http://wiki.seeed.cc/Grove-OLED_Display_0.96inch/), [Switch Science](https://www.switch-science.com/catalog/829/)

### その他の Grove モジュール
その他にも多数ある Grove モジュールについては Seeed のページをご覧ください:

* [センサーモジュールリスト](http://wiki.seeed.cc/Sensor/)
* [アクチュエーターモジュールリスト](http://wiki.seeed.cc/Actuator/)
* [表示モジュールリスト](http://wiki.seeed.cc/Display/)
* [通信モジュールリスト](http://wiki.seeed.cc/Communication/)
* [その他のモジュールリスト](http://wiki.seeed.cc/Others/)