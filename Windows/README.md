# 部分鮮明度比較 0.1.2 Windows 公開ベータ

Windows 11 24H2 以降の x64 PC と Lightroom Classic 16 系が対象です。インストール前に [利用許諾](EULA.md) と [プライバシー通知](PRIVACY.md) をお読みください。比較アプリは未署名です。起動をブロックされたら操作を中止してください。Windows 実機での Lightroom 連携は未確認です。

## 導入

1. [公式リリース](https://github.com/BemenTools/sharpness-compare/releases/tag/v0.1.2-windows-beta.1) から Windows x64 版 ZIP を取得し、PowerShell で `Get-FileHash -Algorithm SHA256 -LiteralPath "ZIPのパス"` を実行し、リリース本文の SHA-256と照合します。値が違う場合は中止してください。一致したら ZIP を展開し、SharpnessCompare フォルダ全体を「ドキュメント」などに保存します。保存先と一時フォルダのパスに `%` と `!` を含めないでください。
2. 最新の Microsoft Visual C++ v14 再頒布可能パッケージ（x64）が必要です。未導入の場合は [Microsoft の配布ページ](https://learn.microsoft.com/ja-jp/cpp/windows/latest-supported-vc-redist) から x64 版を取得し、インストールします。
3. Lightroom Classic の「ファイル」→「プラグインマネージャー」で「追加」を押し、`SharpnessCompare.lrplugin` を選びます。「部分鮮明度比較」が有効になったことを確認します。「比較アプリ」からプライバシー通知を開けます。

## Lightroom Classic で比較する

1. 初回は試験用のカタログを作成し、同梱の Samples にある JPEG 2 枚を読み込んでください。ライブラリで写真を 2 枚以上選択し、「ファイル」または「ライブラリ」→「プラグインエクストラ」→「選択写真の部分鮮明度を比較…」を選びます。
2. 現像設定を反映した一時 TIFF の書き出しが終わると比較画面が開きます。写真ごとに比較枠を調整し、拡大表示とランキング表を確認します。
3. 採用する写真を指定し、アプリで確認します。Lightroom Classic に戻ったら、表示された写真を確認して「設定する」を押します。採用フラグが付くのはこの操作の後です。取り消す場合は画面を閉じるか「キャンセル」を選びます。

## 単独で JPEG / TIFF を比較する

Windows では `SharpnessCompare.lrplugin\App\SharpnessCompare\SharpnessCompare.exe` を開きます。画像を画面にドラッグするか、ファイルメニューで選択してください。

## 更新と削除

比較アプリを終了し、プラグインマネージャーで旧版を選んで「削除」を押します。Lightroom Classic を終了して旧版の SharpnessCompare フォルダを削除します。更新時は新しい ZIP を使って導入手順を繰り返してください。設定済みの採用フラグはカタログに保存されます。

## 同梱ライブラリ

Qt、PySide6、Shiboken6 は LGPL v3 の条件で利用できます。変更、交換とそのデバッグに必要なリバースエンジニアリングを認めます。ZIP 内の第三者の許諾文書（Licenses/README.md） と [対応ソース](SOURCES.md) を参照してください。

