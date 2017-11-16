## サンプルコンテンツの詳細とテスト結果
実機(G1E)での評価結果

* **[Pure CSS Slides](http://ondras.zarovi.cz/demos/nojs/)**
  * 引用> :target 疑似クラス を使ってクリックすると #anchor が切り替わり適用対象のスタイルが変化し各要素 (ページ) の Transition が発生するようにしている (ついでに :hover とかも)
  * 800x480で30-40fps程度
  * ライセンスは不明
  * 特徴としては、JavaScriptを一切使っておらず、HTMLとCSSとCSSアニメーションのみで構成されている点
* **[Single Element CSS Spinners](https://projects.lukehaas.me/css-loaders/)**
  * 読み込み中などのアニメーションをCSS アニメーションで実現している例
  * 引用> 各ローダはピクセル単位のフォントサイズが与えられ、他のすべてのサイズはemで書かれているので、
  * ローダのサイズを変更するにはフォントサイズを調整するだけです。
  * 800x480で30-40fps程度
  * MITライセンスでGitHubで[公開中](https://github.com/lukehaas/css-loaders)