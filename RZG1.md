## RZ/G1 シリーズメモ

このページは Renesas Electronics RZ/G1 シリーズに関するメモページです。ボードの使用や入手先などについては [開発ボードのページ](Developer-Boards) を参照してください。

### ビルド
BSP のビルドに必要なソースは github に公開されている (プロプライエタリドライバは別途ダウンロード)。それを使ったビルド手順については eLinux サイトに掲載されている。Gecko を含めたビルドを行う手順に関しては [meta-browser repo の wiki](https://github.com/webdino/meta-browser/wiki) を参照してください。各ボード毎、Gecko バージョン毎のビルド手順などが書かれています。

* [eLinux - RZ/G](http://elinux.org/RZ-G)
  * [RZ/G Yocto 1.6.1](http://elinux.org/RZ-G/Boards/Yocto)
  * [RZ/G Yocto 2.0](http://elinux.org/RZ-G/Boards/Yocto_2.0)
* [meta-browser wiki]((https://github.com/webdino/meta-browser/wiki))
  * [RZ/G1E (Yocto 1.6) 向けのビルド](https://github.com/webdino/meta-browser/wiki/Build-RZ-G1E)
  * [RZ/G1E (Yocto 2.0) 向けのビルド](https://github.com/webdino/meta-browser/wiki/Build-RZ-G1E-Yocto2.0)


### 開発の Tips
コンソールへのアクセスはボード上でのターミナルの他、DBG ポートに USB 接続して cu でコンソール接続するか、PC/Mac からネットワーク共有をして割り当てられている IP アドレスに対して ssh 接続する。

その他、meta-browser の wiki を参照:
https://github.com/webdino/meta-browser/wiki/Tips-RZ-G1E

