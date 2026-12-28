# 部分鮮明度比較の導入と使い方

**0.1.2 無償公開ベータ**　Apple Silicon 搭載 Mac（macOS 15 以降）と Lightroom Classic 16 系が対象です。Python と必要なライブラリを同梱しています。インストール前に [利用許諾](EULA.md) と [プライバシー通知](PRIVACY.md) をお読みください。

アプリはアドホック署名で、Apple の公証は受けていません。開発環境では macOS 26.7.1 と Lightroom Classic 16.1 で確認しました。別の Mac でのダウンロード後の初回起動と承認後の Lightroom 連携は未検証です。初回は試験用カタログに同梱の Samples の JPEG 2 枚を読み込んでお試しください。

## 導入

1. [公式リリース](https://github.com/BemenTools/sharpness-compare/releases)から macOS arm64 のアプリ ZIP をダウンロードします。ターミナルで `shasum -a 256` と半角スペースを入力し、ZIP をドラッグして Return を押します。表示された値がリリース本文の SHA-256 と一致することを確認してください。異なる場合は中止してください。
2. ZIP を展開し、SharpnessCompare フォルダ全体を「アプリケーション」などに移します。旧版には上書きせず、プラグインマネージャーで旧版の登録を解除します。
3. Lightroom Classic の「ファイル」→「プラグインマネージャー」→「追加」で `SharpnessCompare.lrplugin` を選びます。「部分鮮明度比較」が有効になっていることを確認してください。「比較アプリ」からプライバシー通知を開けます。

### Mac で初回起動が止まった場合

開発元や公証を確認できないという警告が出た場合は、[公式リリース](https://github.com/BemenTools/sharpness-compare/releases)から取得した ZIP であることと、掲載された SHA-256 との一致を確認してから進めてください。

1. Finder で `SharpnessCompare.lrplugin` を右クリックし、「パッケージの内容を表示」から `App/SharpnessCompare.app` を開きます。
2. macOS が起動を止めたら、「システム設定」→「プライバシーとセキュリティ」を開き、下にスクロールします。
3. 対象が SharpnessCompare であることを確認し、「このまま開く」→「開く」を押します。比較画面が開いたらアプリを終了し、Lightroom Classic から再度起動します。

「このまま開く」が表示されない場合や、破損・マルウェアの警告が出た場合は作業を中止してください。[Apple の手順](https://support.apple.com/ja-jp/102445)

## Lightroom Classic で比較する

1. ライブラリで写真を 2 枚以上選択し、「ファイル」または「ライブラリ」→「プラグインエクストラ」→「選択写真の部分鮮明度を比較…」を選びます。
2. 現像設定を反映した一時 TIFF の書き出しが終わると比較画面が開きます。写真ごとに比較枠を調整し、拡大表示とランキング表を確認します。
3. 採用する写真を指定し、アプリで確認します。Lightroom Classic に戻ったら、表示された写真を確認して「設定する」を押します。採用フラグが付くのはこの操作の後です。取り消す場合は画面を閉じるか「キャンセル」を選びます。

## 単独で JPEG / TIFF を比較する

Finder で `SharpnessCompare.lrplugin` を右クリックし、「パッケージの内容を表示」から `App/SharpnessCompare.app` を開きます。画像を画面にドラッグするか、ファイルメニューで選択してください。

## 更新と削除

比較アプリを終了し、プラグインマネージャーで旧版を選んで「削除」を押します。Lightroom Classic を終了して旧版の SharpnessCompare フォルダを削除します。更新時は新しい ZIP を使って導入手順を繰り返してください。設定済みの採用フラグはカタログに保存されます。

## 問い合わせ

[GitHub Issues](https://github.com/BemenTools/sharpness-compare/issues) に環境の版と症状を記載してください。投稿は公開されるため、写真や個人情報は含めないでください。

## 同梱ライブラリ

バージョンと利用許諾文書は `Licenses` フォルダにあります。Qt、PySide6、Shiboken6 は LGPL v3 を利用する構成です。これらのライブラリの変更、交換とそのデバッグに必要なリバースエンジニアリングは許可されます。対応ソースは[配布リリース](https://github.com/BemenTools/sharpness-compare/releases)の同じバージョン・OS 向けの `-sources.zip` から直接取得できます。通常の導入にはアプリの ZIP だけで足ります。[ソースの対応表](SOURCES.md) と交換方法は `Licenses/Qt.md` を参照してください。
