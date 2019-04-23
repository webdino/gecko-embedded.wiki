# テスト・検証について

ビルドした Gecko の QA テストは [Mozilla が実行しているテスト](https://developer.mozilla.org/en-US/docs/Mozilla/QA) を参考にする。Renesas RZ/G シリーズでは [Web Platform Test (WPT)](https://developer.mozilla.org/en-US/docs/Mozilla/QA/web-platform-tests) を実行している。

WPT は [W3C の WPT リポジトリ](https://github.com/web-platform-tests/wpt)に各ブラウザベンダーなどが Contribute する形でメンテされているテストスイートだが、 Gecko のソースには各バージョン毎に [その時点の WPT が含まれている](https://dxr.mozilla.org/mozilla-central/source/testing/web-platform) のでそちらを使うのでもよい (日々テストセットが変わるのが嫌なら Gecko ソースのものを使う)。

WPT には主に TestHarness.js test と RefTest のテストがあり (他にも [Visual Test](https://web-platform-tests.org/writing-tests/visual.html) と [Manual Test](https://web-platform-tests.org/writing-tests/manual.html)がある)、それぞれ詳しくは以下のページを参照。

- [TestHarness.js test](https://web-platform-tests.org/writing-tests/testharness.html)
- [Reftest](https://web-platform-tests.org/writing-tests/reftests.html)
  - [TEST THE WEB FORWARD HOW TO WRITE A REFTEST](http://opensource.adobe.com/web-platform/presentations/testtwf-how-to-write-a-reftest/) - [japanese ver.](http://opensource.adobe.com/web-platform/presentations/testtwf-how-to-write-a-reftest-jp/)

