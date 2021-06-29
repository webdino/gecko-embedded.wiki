## ビルド成果物であるImageを焼くSDカードの書き込み速度に関して
Imageのコピーには数十秒の時間がかかるが、使用するSDカードの規格によって違いが出るかを検証した。


### SDカードのベンチマーク
使用したソフトはBlackmagic Disk Speed Test
| 対象のSDカード | Write(実測) | Read(実測) |
| ---- | ---- | ---- |
| SanDisk Extream Pro | 82.5MB/s | 88.6MB/s |
| SanDisk Extream | 59.0MB/s  | 89.6MB/s |
| SanDisk ultra   | 19.2MB/s | 88.9MB/s |


### Imageのコピー
コピーに使用したコマンド
`sudo tar -xjf "${WORK}/build/tmp/deploy/images/ek874/core-image-weston-es10-ek874.tar.bz2" -C /mnt/sd`

詳細なImageの書き込み手順はこちらを参照<br>
[SD カードへの書き込み](https://github.com/webdino/meta-browser/wiki/Build-RZ-G2#sd-%E3%82%AB%E3%83%BC%E3%83%89%E3%81%B8%E3%81%AE%E6%9B%B8%E3%81%8D%E8%BE%BC%E3%81%BF)

結果
| 対象のSDカード | Imageのコピーにかかった時間 |
| ---- | ---- |
| SanDisk Extream Pro | 11.89s |
| SanDisk Extream | 11.83s |
| SanDisk ultra   | 11.77s |

SDカードの規格によってImageのコピーにかかる時間に差が無いことがわかった。<br>