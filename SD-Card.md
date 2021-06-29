## ビルド成果物であるImageを焼くSDカードの書き込み速度に関して
Imageのコピーには数十秒の時間がかかるが、使用するSDカードの規格によって違いが出るかを検証した。


### ベンチマークに使用したソフト
- Blackmagic Disk Speed Test

### Imageのコピーに使用したコマンド
`sudo tar -xjf "${WORK}/build/tmp/deploy/images/ek874/core-image-weston-es10-ek874.tar.bz2" -C /mnt/sd`

詳細なImageの書き込み手順はこちらを参照<br>
[SD カードへの書き込み](https://github.com/webdino/meta-browser/wiki/Build-RZ-G2#sd-%E3%82%AB%E3%83%BC%E3%83%89%E3%81%B8%E3%81%AE%E6%9B%B8%E3%81%8D%E8%BE%BC%E3%81%BF)


### 測定結果
| 対象のSDカード | Write(実測) | Read(実測) | Imageのコピーにかかった時間 |
| ---- | ---- | ---- | ---- |
| SanDisk Extream Pro | 82.5MB/s | 88.6MB/s | 11.89s |
| SanDisk Extream | 59.0MB/s  | 89.6MB/s | 11.83s |
| SanDisk ultra   | 19.2MB/s | 88.9MB/s | 11.77s |

今回の測定に使用したSDカードではImageのコピーにかかる時間に差が無いことがわかった。<br>
カードよりもtar展開の処理速度(CPU処理)にボトルネックがあると思われる(未検証)。