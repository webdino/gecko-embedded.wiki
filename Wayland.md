# Wayland/Weston関連メモ

* [Using Linux Media Controller 
for Wayland/Weston Renderer](http://events.linuxfoundation.org/sites/events/files/slides/als2015_wayland_weston_v2.pdf): Renesas R-CarでのWeston拡張部分に関する発表資料


## Weston の設定 (weston.ini)

https://www.mankier.com/5/weston.ini

launcher への追加はこんな感じ:

```
[launcher]
icon=/path/to/browser/icon.png
path=/path/to/browser
```