# Windows x64 版の対応ソース

この ZIP と同じ版の Qt、PySide6、Shiboken6 のソースとビルド情報は `Sources` に収録しています。アプリの使用にソースの展開や再ビルドは不要です。

| 6.12.1 のソース | 対象 |
|---|---|
| qtbase | QtCore、QtGui、QtNetwork、QtWidgets、Windows プラットフォーム、TLS、JPEG 等 |
| qtsvg | QtSvg、SVG 画像とアイコン |
| qtimageformats | TIFF、WebP、ICNS、TGA、WBMP |
| pyside-setup | PySide6、Shiboken6 |

取得元は [Qt](https://download.qt.io/official_releases/qt/6.12/6.12.1/submodules/) と [Qt for Python](https://download.qt.io/official_releases/QtForPython/pyside6/PySide6-6.12.1-src/) です。配布者によるソースの変更はありません。各アーカイブ内のライセンス、ビルドスクリプト、上流のパッチも収録しています。

## バイナリとビルド情報

`Sources/Binaries.tsv` には、アプリ内のファイル、対応するソースのディレクトリ、wheel 内のファイル、SHA-256 を記載しています。各ファイルは [PySide6-Essentials](https://pypi.org/project/PySide6-Essentials/6.12.1/#files) と [shiboken6](https://pypi.org/project/shiboken6/6.12.1/#files) の Windows x64 用 cp310-abi3 wheel にあるファイルとバイト単位で一致しました。アプリへの配置時にプラグインの格納先を変更しています。

QtCore は MSVC 2022、x64、共有ライブラリ、Release のビルドです。PySide6 と Shiboken6 の SPDX は Windows AMD64、Release、CMake 4.3.2、Ninja 1.10.2、MSVC 19.44.35227.0、CPython 3.14.3 を示します。アプリの実行環境には CPython 3.13.11 を同梱しています。

QtBase の `configure.bat` と `CMakeLists.txt` を使い、MSVC の x64 環境で Release の共有ライブラリをビルドします。同じ QtBase を使って QtSvg と QtImageFormats を構築します。PySide6 と Shiboken6 は pyside-setup の `setup.py`、`build_scripts/main.py`、`coin/instructions_utils.py` を参照してください。上流の CI は `setup.py build` に Qt の qtpaths、`--standalone`、`--unity`、`--limited-api=yes` などの設定を渡します。

QtBase、QtSvg のソースの .tag は wheel の SPDX のリビジョン接頭辞と一致します。QtImageFormats、pyside-setup は wheel からコミットを特定できませんでした。上流の追加パッチやビルドオプションの全容、同一バイナリの再現は未確認です。

## 照合

`Sources/SHA256SUMS` はソースアーカイブと対応表のハッシュです。PowerShell で `Get-FileHash -Algorithm SHA256 -LiteralPath "ファイルのパス"` を実行して比較できます。ライセンスと交換方法は [Qt.md](Licenses/Qt.md) を参照してください。
