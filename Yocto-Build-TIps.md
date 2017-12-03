## Yocto (Open Embedded) で Gecko などをビルドするときのメモ

### Gecko を追加したい
ビルドするためのレシピは [meta-browser](https://github.com/webdino/meta-browser/) リポジトリに入っている。
そちらの [Wiki](https://github.com/webdino/meta-browser/wiki) の説明を参照

### Node.js を追加したい
meta-nodejs リポジトリをクローン:
```
git clone https://github.com/imyller/meta-nodejs.git
```

build/conf/bblayers.conf に先ほど clone した meta-nodejs を追加する:
```

```

build/conf/local.conf に nodejs を追加しその設定も指定する:
```


```

### curl, git などのコマンドを追加したい
build/conf/local.conf に追加するだけで良い:
```

```

### ビルドする
bblayers.conf や local.conf を書き換えたらビルドする:
```
# シェル環境をセットアップしてビルドディレクトリに移動:
source poky/oe-init-build-env
# ビルド開始
bitbake core-image-webton
```
