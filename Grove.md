## Grove
[Grove システム](http://wiki.seeed.cc/Grove_System/)はプロトタイピング向けにコネクタやボードサイズなどを標準化してセンサー、アクチュエーター、ディスプレイなどの機器をモジュール化したもので、Seeed によって提供されています。多くのモジュールは国内でも [Switch Science](https://www.switch-science.com/catalog/list/145/) などから手軽に入手できます。モジュールとの通信はデジタル (GPIO)、アナログ、UART、I2C がサポートされており、Dragon Board 410c などの 96Boards を使う場合には [96Boards Sensors](https://www.switch-science.com/catalog/2852/) Mezzanine ボードを使うことで非常に簡単にモジュールの接続が可能になります。

### Dragon Board 410c で動作確認済みのモジュール
[Dragon Board 410c](Dragon-Board-410c) に Reference Platform Build (OpenEmbedded/Yocto ベースの Linaro 公式の組み込み Linux) を搭載、Firefox と Node を動作させた状態で動作確認済み、動作に必要なコードを [スクリプト集のリポジトリ](https://github.com/mozilla-japan/gecko-embedded-scripts/) に入れているデバイスは以下の通りです:

* GPIO Input モジュール
  * [Button](https://www.switch-science.com/catalog/801/)
  * [傾きセンサ](https://www.switch-science.com/catalog/803/) - 角度ではなく転倒検出など
  * [タッチセンサ](https://www.switch-science.com/catalog/811/)
  * [水センサ](https://www.switch-science.com/catalog/817/) - 濡れ検出 (上手く動かないかも)
* GPIO Output モジュール
  * [Buzzer](https://www.switch-science.com/catalog/804/)
  * [LED](https://www.switch-science.com/catalog/1254/)
* I2C 通信モジュール
  * [ADC](https://www.switch-science.com/catalog/1445/)
    * ADC 経由で様々なアナログセンサーを利用可能。複数同時に使う場合は [I2C ハブ](https://www.switch-science.com/catalog/796/) でコネクタを増やした上でそれぞれ異なるアドレスを設定した ADC モジュールを接続する。ADC モジュールのアドレス変更について詳しくは [Seeed の製品ページ](http://wiki.seeed.cc/Grove-I2C_ADC/) を参照
    * [温度センサ](https://www.switch-science.com/catalog/806/)
    * [水分センサ](https://www.switch-science.com/catalog/814/) - 水深など
    * [光センサ](https://www.switch-science.com/catalog/815/)
    * [赤外線反射型センサ](https://www.switch-science.com/catalog/1321/) - 黒い線の検出。ADC など使わずとも GPIO で使えそうなのだが AB 端子では上手く動かなかった。
  * [Gesture](https://www.switch-science.com/catalog/2645/)
  * [OLCD](https://www.switch-science.com/catalog/829/)
