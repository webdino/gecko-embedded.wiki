## Firefox の Ipk に関するメモ

### firefox_52.4.1esr-r0_cortexa7hf-vfp-neon.ipk (iwg22m 向け)

パッケージ情報 (control に記載):
```
Package: firefox
Version: 52.4.1esr-r0
Description: firefox version 52.4.1esr-r0
 firefox version 52.4.1esr-r0.
Section: x11/utils
Priority: optional
Maintainer: Poky <poky@yoctoproject.org>
License: MPLv2 | GPLv2+ | LGPLv2.1+
Architecture: cortexa7hf-vfp-neon
OE: firefox
```

* Depends: libgcc1 (>= linaro-5.2), libxcb1 (>= 1.11), libxrender1 (>= 0.9.9), libpixman-1-0 (>= 0.32.6), libxext6 (>= 1.3.3), libz1 (>= 1.2.8), libfreetype6 (>= 2.6), libxcb-shm0 (>= 1.11), libasound2 (>= 1.0.29), libstartup-notification-1-0 (>= 0.12), libwayland-egl1 (>= 10.6.3), libx11-xcb1 (>= 1.6.3), libxdamage1 (>= 1.1.4), libffi6 (>= 3.2.1), wayland (>= 1.10.0), libgtk-2.0 (>= 2.24.28), libcairo2 (>= 1.14.2), libstdc++6 (>= linaro-5.2), libglib-2.0-0 (>= 2.46.2), libdbus-1-3 (>= 1.8.20), libgtk-3.0 (>= 3.20.9), libx11-6 (>= 1.6.3), libdbus-glib-1-2 (>= 0.104), libxfixes3 (>= 5.0.1), libxcomposite1 (>= 0.4.4), libatk-1.0-0 (>= 2.16.0), libevent (>= 2.0.22), pango (>= 1.40.3), libxt6 (>= 1.1.5), libc6 (>= 2.22), libcairo-gobject2 (>= 1.14.2), libgdk-pixbuf-2.0-0 (>= 2.30.8), libfontconfig1 (>= 2.11.94)

data.tar.gz を展開すると得られるファイルのディレクトリサイズとファイルリスト:

```
du -k
572	./usr/lib/firefox-52.4.1/dictionaries
56	./usr/lib/firefox-52.4.1/gmp-clearkey/0.1
60	./usr/lib/firefox-52.4.1/gmp-clearkey
36	./usr/lib/firefox-52.4.1/defaults/pref
40	./usr/lib/firefox-52.4.1/defaults
16	./usr/lib/firefox-52.4.1/gtk2
1204	./usr/lib/firefox-52.4.1/fonts
684	./usr/lib/firefox-52.4.1/browser/features
8	./usr/lib/firefox-52.4.1/browser/extensions
20	./usr/lib/firefox-52.4.1/browser/icons
16	./usr/lib/firefox-52.4.1/browser/chrome/icons/default
20	./usr/lib/firefox-52.4.1/browser/chrome/icons
24	./usr/lib/firefox-52.4.1/browser/chrome
13200	./usr/lib/firefox-52.4.1/browser
86464	./usr/lib/firefox-52.4.1
86468	./usr/lib
4	./usr/bin
12	./usr/share/pixmaps
8	./usr/share/applications
24	./usr/share
86500	./usr
```

```
./usr/
./usr/bin/
./usr/bin/firefox
./usr/share/
./usr/share/pixmaps/
./usr/share/pixmaps/mozilla-firefox.png
./usr/share/applications/
./usr/share/applications/mozilla-firefox.desktop
./usr/lib/
./usr/lib/firefox-52.4.1/
./usr/lib/firefox-52.4.1/libplc4.so
./usr/lib/firefox-52.4.1/libnssdbm3.so
./usr/lib/firefox-52.4.1/dependentlibs.list
./usr/lib/firefox-52.4.1/gmp-clearkey/
./usr/lib/firefox-52.4.1/gmp-clearkey/0.1/
./usr/lib/firefox-52.4.1/gmp-clearkey/0.1/libclearkey.so
./usr/lib/firefox-52.4.1/gmp-clearkey/0.1/clearkey.info
./usr/lib/firefox-52.4.1/run-mozilla.sh
./usr/lib/firefox-52.4.1/dictionaries/
./usr/lib/firefox-52.4.1/dictionaries/en-US.aff
./usr/lib/firefox-52.4.1/dictionaries/en-US.dic
./usr/lib/firefox-52.4.1/firefox
./usr/lib/firefox-52.4.1/omni.ja
./usr/lib/firefox-52.4.1/libmozgtk.so
./usr/lib/firefox-52.4.1/libplds4.so
./usr/lib/firefox-52.4.1/browser/
./usr/lib/firefox-52.4.1/browser/icons/
./usr/lib/firefox-52.4.1/browser/icons/mozicon128.png
./usr/lib/firefox-52.4.1/browser/omni.ja
./usr/lib/firefox-52.4.1/browser/blocklist.xml
./usr/lib/firefox-52.4.1/browser/extensions/
./usr/lib/firefox-52.4.1/browser/extensions/{972ce4c6-7e08-4474-a285-3208198ce6fd}.xpi
./usr/lib/firefox-52.4.1/browser/features/
./usr/lib/firefox-52.4.1/browser/features/aushelper@mozilla.org.xpi
./usr/lib/firefox-52.4.1/browser/features/e10srollout@mozilla.org.xpi
./usr/lib/firefox-52.4.1/browser/features/firefox@getpocket.com.xpi
./usr/lib/firefox-52.4.1/browser/features/webcompat@mozilla.org.xpi
./usr/lib/firefox-52.4.1/browser/chrome.manifest
./usr/lib/firefox-52.4.1/browser/chrome/
./usr/lib/firefox-52.4.1/browser/chrome/icons/
./usr/lib/firefox-52.4.1/browser/chrome/icons/default/
./usr/lib/firefox-52.4.1/browser/chrome/icons/default/default32.png
./usr/lib/firefox-52.4.1/browser/chrome/icons/default/default48.png
./usr/lib/firefox-52.4.1/browser/chrome/icons/default/default16.png
./usr/lib/firefox-52.4.1/libssl3.so
./usr/lib/firefox-52.4.1/libsoftokn3.so
./usr/lib/firefox-52.4.1/libfreeblpriv3.so
./usr/lib/firefox-52.4.1/application.ini
./usr/lib/firefox-52.4.1/platform.ini
./usr/lib/firefox-52.4.1/icudt58l.dat
./usr/lib/firefox-52.4.1/libnssutil3.so
./usr/lib/firefox-52.4.1/plugin-container
./usr/lib/firefox-52.4.1/chrome.manifest
./usr/lib/firefox-52.4.1/firefox-bin
./usr/lib/firefox-52.4.1/defaults/
./usr/lib/firefox-52.4.1/defaults/pref/
./usr/lib/firefox-52.4.1/defaults/pref/autoconfig.js
./usr/lib/firefox-52.4.1/defaults/pref/e10s.js
./usr/lib/firefox-52.4.1/defaults/pref/gpu.js
./usr/lib/firefox-52.4.1/defaults/pref/channel-prefs.js
./usr/lib/firefox-52.4.1/defaults/pref/openmax.js
./usr/lib/firefox-52.4.1/defaults/pref/canvas-gpu.js
./usr/lib/firefox-52.4.1/defaults/pref/vendor.js
./usr/lib/firefox-52.4.1/defaults/pref/webgl.js
./usr/lib/firefox-52.4.1/autoconfig.cfg
./usr/lib/firefox-52.4.1/libmozwayland.so
./usr/lib/firefox-52.4.1/libxul.so
./usr/lib/firefox-52.4.1/libsmime3.so
./usr/lib/firefox-52.4.1/libnssckbi.so
./usr/lib/firefox-52.4.1/liblgpllibs.so
./usr/lib/firefox-52.4.1/libnspr4.so
./usr/lib/firefox-52.4.1/gtk2/
./usr/lib/firefox-52.4.1/gtk2/libmozgtk.so
./usr/lib/firefox-52.4.1/removed-files
./usr/lib/firefox-52.4.1/fonts/
./usr/lib/firefox-52.4.1/fonts/EmojiOneMozilla.ttf
./usr/lib/firefox-52.4.1/libmozsqlite3.so
./usr/lib/firefox-52.4.1/libnss3.so
```

### firefox_52.4.1esr-r0_cortexa15hf-vfp-neon.ipk (iwg20m 向け)
パッケージ情報:

```
Package: firefox
Version: 52.4.1esr-r0
Description: firefox version 52.4.1esr-r0
 firefox version 52.4.1esr-r0.
Section: x11/utils
Priority: optional
Maintainer: Poky <poky@yoctoproject.org>
License: MPLv2 | GPLv2+ | LGPLv2.1+
Architecture: cortexa15hf-vfp-neon
OE: firefox
```

* Depends: libgcc1 (>= linaro-5.2), libxcb1 (>= 1.11), libxrender1 (>= 0.9.9), libpixman-1-0 (>= 0.32.6), libxext6 (>= 1.3.3), libz1 (>= 1.2.8), libfreetype6 (>= 2.6), libxcb-shm0 (>= 1.11), libasound2 (>= 1.0.29), libstartup-notification-1-0 (>= 0.12), libwayland-egl1 (>= 10.6.3), libx11-xcb1 (>= 1.6.3), libxdamage1 (>= 1.1.4), libffi6 (>= 3.2.1), wayland (>= 1.10.0), libgtk-2.0 (>= 2.24.28), libcairo2 (>= 1.14.2), libstdc++6 (>= linaro-5.2), libglib-2.0-0 (>= 2.46.2), libdbus-1-3 (>= 1.8.20), libgtk-3.0 (>= 3.20.9), libx11-6 (>= 1.6.3), libdbus-glib-1-2 (>= 0.104), libxfixes3 (>= 5.0.1), libxcomposite1 (>= 0.4.4), libatk-1.0-0 (>= 2.16.0), libevent (>= 2.0.22), pango (>= 1.40.3), libxt6 (>= 1.1.5), libc6 (>= 2.22), libcairo-gobject2 (>= 1.14.2), libgdk-pixbuf-2.0-0 (>= 2.30.8), libfontconfig1 (>= 2.11.94)

data.tar.gz を展開すると得られるファイルのディレクトリサイズとファイルリスト:

```
du -k
572	./usr/lib/firefox-52.4.1/dictionaries
56	./usr/lib/firefox-52.4.1/gmp-clearkey/0.1
60	./usr/lib/firefox-52.4.1/gmp-clearkey
36	./usr/lib/firefox-52.4.1/defaults/pref
40	./usr/lib/firefox-52.4.1/defaults
16	./usr/lib/firefox-52.4.1/gtk2
1204	./usr/lib/firefox-52.4.1/fonts
684	./usr/lib/firefox-52.4.1/browser/features
8	./usr/lib/firefox-52.4.1/browser/extensions
20	./usr/lib/firefox-52.4.1/browser/icons
16	./usr/lib/firefox-52.4.1/browser/chrome/icons/default
20	./usr/lib/firefox-52.4.1/browser/chrome/icons
24	./usr/lib/firefox-52.4.1/browser/chrome
13200	./usr/lib/firefox-52.4.1/browser
86800	./usr/lib/firefox-52.4.1
86804	./usr/lib
4	./usr/bin
12	./usr/share/pixmaps
8	./usr/share/applications
24	./usr/share
86836	./usr
```

```
./usr/
./usr/bin/
./usr/bin/firefox
./usr/share/
./usr/share/pixmaps/
./usr/share/pixmaps/mozilla-firefox.png
./usr/share/applications/
./usr/share/applications/mozilla-firefox.desktop
./usr/lib/
./usr/lib/firefox-52.4.1/
./usr/lib/firefox-52.4.1/libplc4.so
./usr/lib/firefox-52.4.1/libnssdbm3.so
./usr/lib/firefox-52.4.1/dependentlibs.list
./usr/lib/firefox-52.4.1/gmp-clearkey/
./usr/lib/firefox-52.4.1/gmp-clearkey/0.1/
./usr/lib/firefox-52.4.1/gmp-clearkey/0.1/libclearkey.so
./usr/lib/firefox-52.4.1/gmp-clearkey/0.1/clearkey.info
./usr/lib/firefox-52.4.1/run-mozilla.sh
./usr/lib/firefox-52.4.1/dictionaries/
./usr/lib/firefox-52.4.1/dictionaries/en-US.aff
./usr/lib/firefox-52.4.1/dictionaries/en-US.dic
./usr/lib/firefox-52.4.1/firefox
./usr/lib/firefox-52.4.1/omni.ja
./usr/lib/firefox-52.4.1/libmozgtk.so
./usr/lib/firefox-52.4.1/libplds4.so
./usr/lib/firefox-52.4.1/browser/
./usr/lib/firefox-52.4.1/browser/icons/
./usr/lib/firefox-52.4.1/browser/icons/mozicon128.png
./usr/lib/firefox-52.4.1/browser/omni.ja
./usr/lib/firefox-52.4.1/browser/blocklist.xml
./usr/lib/firefox-52.4.1/browser/extensions/
./usr/lib/firefox-52.4.1/browser/extensions/{972ce4c6-7e08-4474-a285-3208198ce6fd}.xpi
./usr/lib/firefox-52.4.1/browser/features/
./usr/lib/firefox-52.4.1/browser/features/aushelper@mozilla.org.xpi
./usr/lib/firefox-52.4.1/browser/features/e10srollout@mozilla.org.xpi
./usr/lib/firefox-52.4.1/browser/features/firefox@getpocket.com.xpi
./usr/lib/firefox-52.4.1/browser/features/webcompat@mozilla.org.xpi
./usr/lib/firefox-52.4.1/browser/chrome.manifest
./usr/lib/firefox-52.4.1/browser/chrome/
./usr/lib/firefox-52.4.1/browser/chrome/icons/
./usr/lib/firefox-52.4.1/browser/chrome/icons/default/
./usr/lib/firefox-52.4.1/browser/chrome/icons/default/default32.png
./usr/lib/firefox-52.4.1/browser/chrome/icons/default/default48.png
./usr/lib/firefox-52.4.1/browser/chrome/icons/default/default16.png
./usr/lib/firefox-52.4.1/libssl3.so
./usr/lib/firefox-52.4.1/libsoftokn3.so
./usr/lib/firefox-52.4.1/libfreeblpriv3.so
./usr/lib/firefox-52.4.1/application.ini
./usr/lib/firefox-52.4.1/platform.ini
./usr/lib/firefox-52.4.1/icudt58l.dat
./usr/lib/firefox-52.4.1/libnssutil3.so
./usr/lib/firefox-52.4.1/plugin-container
./usr/lib/firefox-52.4.1/chrome.manifest
./usr/lib/firefox-52.4.1/firefox-bin
./usr/lib/firefox-52.4.1/defaults/
./usr/lib/firefox-52.4.1/defaults/pref/
./usr/lib/firefox-52.4.1/defaults/pref/autoconfig.js
./usr/lib/firefox-52.4.1/defaults/pref/e10s.js
./usr/lib/firefox-52.4.1/defaults/pref/gpu.js
./usr/lib/firefox-52.4.1/defaults/pref/channel-prefs.js
./usr/lib/firefox-52.4.1/defaults/pref/openmax.js
./usr/lib/firefox-52.4.1/defaults/pref/canvas-gpu.js
./usr/lib/firefox-52.4.1/defaults/pref/vendor.js
./usr/lib/firefox-52.4.1/defaults/pref/webgl.js
./usr/lib/firefox-52.4.1/autoconfig.cfg
./usr/lib/firefox-52.4.1/libmozwayland.so
./usr/lib/firefox-52.4.1/libxul.so
./usr/lib/firefox-52.4.1/libsmime3.so
./usr/lib/firefox-52.4.1/libnssckbi.so
./usr/lib/firefox-52.4.1/liblgpllibs.so
./usr/lib/firefox-52.4.1/libnspr4.so
./usr/lib/firefox-52.4.1/gtk2/
./usr/lib/firefox-52.4.1/gtk2/libmozgtk.so
./usr/lib/firefox-52.4.1/removed-files
./usr/lib/firefox-52.4.1/fonts/
./usr/lib/firefox-52.4.1/fonts/EmojiOneMozilla.ttf
./usr/lib/firefox-52.4.1/libmozsqlite3.so
./usr/lib/firefox-52.4.1/libnss3.so
```