## IPK 形式のパッケージについて

Yocto で bitbake するとビルドイメージだけでなく build/tmp/deploy/ipk にソフトウェアの ipk ファイルができ、そのボード向けの (ターゲットアーキテクチャが一致するのであれば他のボードでも) 追加ソフトウェアとしてこちらを配付することも可能。勿論 conf/bblayers.conf と conf/local.conf などでビルド対象に含めておいてイメージに含めるのが良いが、後で追加したいときは `opkg install <ipk-file>` することがある。このページではよく使う追加パッケージに関するメモ

### node

```
# install nodejs_*.ipk
opkg install nodejs_6.10.3-r1.8_coretexa7hf-vfp-neon.ipk
```

### git

```
# install libcurl4_*.ipk
opkg install libcurl4_7.44.0-r0_coretexa7hf-vfp-neon.ipk
# install git_*.ipk
opkg install git_2.5.0-r0_coretexa7hf-vfp-neon.ipk
```

### nano

```
# install ncurses-teminfo_*.ipk
opkg install ncurses-teminfo_5.9-r15.1_coretexa7hf-vfp-neon.ipk
# install nano_*.ipk
opkg install nano_2.2.5-r3.0_coretexa7hf-vfp-neon.ipk
```
