# 同梱ライブラリのソースと照合

[公式リリース](https://github.com/BemenTools/sharpness-compare/releases)でアプリと同じ版の `SharpnessCompare-0.1.2-macOS-arm64-public-beta-sources.zip` を取得できます。通常の導入にはアプリ ZIP だけで足ります。ソース ZIP の展開先で `shasum -a 256 -c SHA256SUMS` を実行すると収録ファイルを照合できます。

| 6.12.1 のアーカイブ | 対象 |
|---|---|
| qtbase | QtCore、QtDBus、QtGui、QtNetwork、QtWidgets、Cocoa 等 |
| qtsvg | SVG の表示・アイコン |
| qtimageformats | TIFF、WebP 等の画像形式 |
| pyside-setup | PySide6、Shiboken6 |

取得元は [Qt](https://download.qt.io/official_releases/qt/6.12/6.12.1/submodules/) と [Qt for Python](https://download.qt.io/official_releases/QtForPython/pyside6/PySide6-6.12.1-src/) です。Licenses/Qt-attributions.txt は上流ソースの第三者表示をまとめたもので、他の OS やオプション機能の項目も含みます。LGPL v3 と GPL v3 の本文、SPDX 資料は Licenses にあります。

Mac 版は PySide6-Essentials と shiboken6 の wheel を使用しています。Qt は arm64 の共有ライブラリで、Qt のビルド情報は Apple LLVM 17.0.0、PySide6 の SPDX は Darwin arm64、CMake 4.3.2、Release を示します。配布時には Nuitka でライブラリをアプリ内に配置し、参照先と署名を調整しています。交換は Licenses/Qt.md を参照してください。同梱の Licenses/Qt-arm64.txt は配布したファイルと wheel 内の対応ファイル、および arm64 の実行コード領域の SHA-256 を示します。配布者による Qt 系ソースの改変はありません。公式ソースからの完全なビルド再現は未検証です。
