# テスト・検証について

## Web Platform Test
ビルドした Gecko の QA テストは [Mozilla が実行しているテスト](https://developer.mozilla.org/en-US/docs/Mozilla/QA) を参考にする。Renesas RZ/G シリーズではサブセットとして W3C がホストしているテストケース集 [WPT (Web Platform Test)](https://developer.mozilla.org/en-US/docs/Mozilla/QA/web-platform-tests) を実行している。

WPT は [W3C の WPT リポジトリ](https://github.com/web-platform-tests/wpt)に各ブラウザベンダーなどが Contribute する形でメンテされているテストスイートだが、 Gecko のソースには各バージョン毎に [その時点の WPT が含まれている](https://dxr.mozilla.org/mozilla-central/source/testing/web-platform) のでそちらを使うのでもよい (日々テストセットが変わるのが嫌なら Gecko ソースのものを使う)。

WPT には主に TestHarness.js test と RefTest のテストがあり (他にも [Visual Test](https://web-platform-tests.org/writing-tests/visual.html) と [Manual Test](https://web-platform-tests.org/writing-tests/manual.html)がある)、それぞれ詳しくは以下のページを参照。

- [TestHarness.js test](https://web-platform-tests.org/writing-tests/testharness.html)
- [Reftest](https://web-platform-tests.org/writing-tests/reftests.html)
  - [TEST THE WEB FORWARD HOW TO WRITE A REFTEST](http://opensource.adobe.com/web-platform/presentations/testtwf-how-to-write-a-reftest/) - [japanese ver.](http://opensource.adobe.com/web-platform/presentations/testtwf-how-to-write-a-reftest-jp/)

## サンプルコンテンツ

- CSS Transform/Animations
  - [ ] Flux Slider http://www.joelambert.co.uk/flux/
    - 2D Transitions, 3D Transitions の各ボタンを押して画像の切替が滑らかに行われるか確認する
  - 
- Web Fonts
  - [ ] https://pankajladhar.github.io/GFontsSpace/
    - 複数のフォントで任意テキストを表示して比較確認できるサンプル React アプリ。`Write Something ...` と書かれているところに何か入力したら右の PROPETIES でフォントファミリー名を指定し、`+ Compare` ボタンで入力欄を追加してフォントの違いを確認する。
- フレームワークの利用例
  - React
    - [ ] Pokedex https://alik0211.github.io/pokedex/
      - ポケモン一覧の表示と文字入力に対するリアルタイム絞り込み検索。多数の画像の読み込みと絞り込みの動作を確認
    - Emoji Search https://ahfarmer.github.io/emoji-search/
      - 絵文字リストのと文字入力に対するリアルタイム絞り込み検索
    - [ ] Github Battle https://react-course-project.netlify.com/
      - GitHub 検索結果を表に出力する
    - [ ] Hacker News Clone React/GraphQL http://www.hnclone.win/
      - React 実装の HackerNews クローンサイト。テキストコンテンツ例
  - Angular
    - [ ] Material Dashboard https://demos.creative-tim.com/material-dashboard-pro-angular2/dashboard
      - Material Design のダッシュボードデザインサンプル。グラフや Google Map 埋め込みなどもアリ
    - [ ] ngx admin http://akveo.com/ngx-admin/pages/dashboard
      - Material Dashboard とほぼ同様で違うデザインのサンプル
  - Vue
    - 
  - Oncen UI
    - [ ] 花王カタログ http://hkusu.github.io/gp-kao-catalog/

## 負荷テスト
重たいページで警告を出して JS 実行を中断させてしまう `dom.max_script_run_time` pref を変更してから実行すること。
折角実行したらスコアは [ベンチマークページ](https://github.com/webdino/gecko-embedded/wiki/Benchmark) に記録しておく。

- JS ベンチマーク
  - [ ] Octane 2.0 http://octane-benchmark.googlecode.com/svn/latest/index.html
  - [ ] Kraken http://krakenbenchmark.mozilla.org/
  - [ ] JetStream http://browserbench.org/JetStream/
- Graphics ベンチマーク
  - [ ] Fish Bowl https://testdrive-archive.azurewebsites.net/performance/fishbowl/
- Style/Layout ベンチマーク
  - [ ] Style Bench http://perftest.dynamis.jp/StyleBench/
- Animation ベンチマーク
  - [ ] MotionMark https://browserbench.org/MotionMark/