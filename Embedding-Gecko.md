## Mozilla の組み込みに関する歴史とか関連プロジェクトとか
本プロジェクトでは組み込み製品での Gecko 利用 (Gecko for Embedded Products) に向けて取り組んでいるが、Gecko の組み込みという意味ではもう一つ、アプリなどへの組み込みが古くから行われています。このページではそれに関してメモしています。

* [Graphene on Gecko (without B2G)](https://github.com/mykmelez/graphene-gecko)
  * 元々は HTML アプリや [browser.html](https://github.com/browserhtml) 向けの Servo 用デスクトップランタイム
  * [B2G をベースに Gecko 向けの実装を実験的に行うもの](https://github.com/browserhtml/browserhtml/wiki/Building-Graphene-%28Gecko-flavor%29) があったが B2G の機能は要らないので最小化して再実装したもの
  * [Myk によるアナウンスブログ記事](https://mykzilla.org/2016/08/30/graphene-on-gecko-without-b2g/)
  * ブラウザなしで GeckoView 的に Gecko を使う場合には一つの選択肢になる
* [SpiderNode](https://ehsanakhgari.org/blog/2016-04-20/project-spidernode)
  * SpiderMonkey (JavaScript エンジン) の Node 互換レイヤを開発している実験的プロジェクト
  * 開発が進んで実用レベルになったら本プロジェクトでも Node の代わりに利用可能にすることを検討します
* [Positoron](https://medium.com/@david_bryant/embed-everything-9aeff6911da0#.ux6mwzqyf)
  * Gecko (ブラウザエンジン) の Electron 互換レイヤを開発している実験的プロジェクト (終了)
  * 主にデスクトップアプリケーションへのブラウザエンジン組み込みシステムです。組み込み機器に於いても Gecko と Node を組み合わせて使う上で Electron/Positron のようなアーキテクチャを利用できる可能性はありますがまだ要検討です。
  * [2017/03 にプロジェクト終了](https://mykzilla.org/2017/03/08/positron-discontinued/)
* [MDN - Embedding Gecko](https://developer.mozilla.org/en-US/docs/Gecko/Embedding_Mozilla)
  * Gecko エンジンを (組み込み製品対応ではなく) アプリなどに組み込んで使うための技術情報 (古い)
  * 今でも使われることはありますが、比較的古い API であり今後の開発に使われることは限定的かも知れません。
* [Mozilla Wiki](https://wiki.mozilla.org/Embedding)
  * Embedding API 更新検討時のプロジェクトページ (古い)
* [The future of binary embedding](https://groups.google.com/forum/#!topic/mozilla.dev.embedding/c_NMcO-N8wo/discussion)
  * ちゃんとした組み込み API を用意して組み込む場合に関する議論