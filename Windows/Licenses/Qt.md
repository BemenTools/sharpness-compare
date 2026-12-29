# Qt と Qt for Python

本アプリは Qt、PySide6、Shiboken6 を動的に読み込みます。Copyright © The Qt Company Ltd. and other contributors. LGPL v3 の本文は [lgpl-3.0.txt](lgpl-3.0.txt)、参照される GPL v3 の本文は [gpl-3.0.txt](gpl-3.0.txt) にあります。ライブラリの変更、交換および変更のデバッグに必要なリバースエンジニアリングを認めます。

対応ソースとビルド情報は [SOURCES.md](../SOURCES.md) にあります。Qt-attributions.txt は上流の第三者表示をまとめたもので、他の OS やオプション機能の項目も含みます。SPDX は PySide6-Essentials と shiboken6 の各 sboms フォルダにあります。

## ライブラリの交換

1. Lightroom Classic と比較アプリを終了し、SharpnessCompare フォルダをコピーします。以後はコピーで作業します。
2. `SharpnessCompare.lrplugin\App\SharpnessCompare` を開きます。Windows x64、MSVC、Release、Qt 6.12.1 と互換性のあるビルドを使います。Qt の DLL はこのフォルダに、プラグインは `PySide6\qt-plugins` 以下の同じ種類のフォルダに置きます。
3. PySide6 や Shiboken6 を変更する場合は `pyside6.abi3.dll`、`shiboken6.abi3.dll` と各パッケージ内の .pyd を対応するファイルで交換します。ファイル名と配置は `Sources/Binaries.tsv` に合わせてください。
4. コピーの `SharpnessCompare.exe` を開き、Samples の JPEG 2 枚を比較します。交換したライブラリを使う場合は Lightroom Classic のプラグインマネージャーでコピーを登録します。

同梱のチェックサムは入手時の照合に使います。交換後にハッシュが変わっても、アプリによる起動制限はありません。
