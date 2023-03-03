## Gecko 利用時のパフォーマンスについて

Web 開発一般の知識通りであるが、組込 Web においては特にパフォーマンスに注意が必要であるので、要点だけでも簡単なチェックリストを書く。

- recommend svelte.js or similar performant frameworks
  - jQuery is pure overhead
  - Virtual DOM is pure overhead
- Pre build
  - SSG (with Hydration) or SSR, not CSR
  - wasm
- Cannot become faster than light speed
  - Cache and lazy load (PRPL)
  - Consider HTTP protocol versions and config
- Play with profiler

これらの対応が難しい場合、単純によりパフォーマンスの高い SoC を採用するか、コンサルティングやアドバイスを受けつつ開発する事を推奨。