## Gecko 利用時のパフォーマンスについて

Web 開発一般の知識通りであるが、組込業界の SI 企業向けのチェックリスト的なものを簡単に書きたい。

書き残したいことメモ:

- jQuery is pure overhead
- Virtual DOM is pure overhead
- SSG (with Hydration) or SSR, not CSR
- Cache and lazy load (PRPL)
- Consider HTTP protocol versions and config