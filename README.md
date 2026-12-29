# 部分鮮明度比較 ｜ 無償公開ベータ 0.1.2

Lightroom Classic 16 系で写真の同じ部分を拡大し、ピントの違いを比較できます。

| 対応環境 | ダウンロード | 使い方 |
| --- | --- | --- |
| Windows 11 24H2 以降（x64） | [Windows 版](https://github.com/BemenTools/sharpness-compare/releases/tag/v0.1.2-windows-beta.1) | [Windows 導入手順](Windows/README.md) |
| macOS 15 以降（Apple Silicon） | [Mac 版](https://github.com/BemenTools/sharpness-compare/releases/tag/v0.1.2-beta.1) | 以下の手順 |

## Mac 版の導入と使い方

**0.1.2 無償公開ベータ**　Apple Silicon 搭載 Mac（macOS 15 以降）と Lightroom Classic 16 系が対象です。Python と必要なライブラリを同梱しています。インストール前に [利用許諾](EULA.md) と [プライバシー通知](PRIVACY.md) をお読みください。

アプリはアドホック署名で、Apple の公証は受けていません。開発環境では macOS 26.7.1 と Lightroom Classic 16.1 で確認しました。別の Mac でのダウンロード後の初回起動と承認後の Lightroom 連携は未検証です。初回は試験用カタログに同梱の Samples の JPEG 2 枚を読み込んでお試しください。

## 導入

1. [公式リリース](https://github.com/BemenTools/sharpness-compare/releases/tag/v0.1.2-beta.1)から macOS arm64 のアプリ ZIP をダウンロードします。ターミナルで `shasum -a 256` と半角スペースを入力し、ZIP をドラッグして Return を押します。表示された値がリリース本文の SHA-256 と一致することを確認してください。異なる場合は中止してください。
2. ZIP を展開し、SharpnessCompare フォルダ全体を「アプリケーション」などに移します。すでにインストール済みの場合は「更新と削除」の手順に従ってください。
3. Lightroom Classic の「ファイル」→「プラグインマネージャー」→「追加」で `SharpnessCompare.lrplugin` を選びます。「部分鮮明度比較」が有効になっていることを確認してください。「比較アプリ」からプライバシー通知を開けます。

### Mac で初回起動が止まった場合

Lightroom Classic から比較を始めたときに、macOS が開発元や安全性を確認できないと表示した場合は、**警告を閉じてからシステム設定を開きます。** [公式リリース](https://github.com/BemenTools/sharpness-compare/releases/tag/v0.1.2-beta.1)から取得した ZIP の SHA-256 が掲載値と一致していることを確認してください。

1. macOS の警告で「完了」または「OK」を押して閉じます。Lightroom Classic に「比較アプリの起動または実行に失敗しました」と表示された場合も「OK」で閉じます。
2. 画面左上の Apple メニューから「システム設定」→「プライバシーとセキュリティ」を開き、下にスクロールします。
3. 「セキュリティ」に表示された対象が `SharpnessCompare` であることを確認し、「このまま開く」を押します。本人確認を求められたら Mac のパスワードまたは Touch ID で認証し、再度表示される警告で「開く」を押します。
4. 比較画面が開いたらアプリを終了します。Lightroom Classic で写真を選び、もう一度「選択写真の部分鮮明度を比較…」を実行します。

**「このまま開く」が見当たらない場合**は、Finder で `SharpnessCompare.lrplugin` を右クリックし、「パッケージの内容を表示」→ `App` → `SharpnessCompare.app` をダブルクリックします。警告が出たら手順1からやり直してください。それでもボタンが表示されない場合は作業を中止してください。

破損・マルウェアの警告が出た場合は作業を中止してください。[Apple の手順](https://support.apple.com/ja-jp/102445)

## Lightroom Classic で比較する

1. ライブラリで写真を 2 枚以上選択し、「ファイル」または「ライブラリ」→「プラグインエクストラ」→「選択写真の部分鮮明度を比較…」を選びます。
2. 現像設定を反映した一時 TIFF の書き出しが終わると比較画面が開きます。写真ごとに比較枠を調整し、拡大表示とランキング表を確認します。
3. 採用する写真を指定し、アプリで確認します。Lightroom Classic に戻ったら、表示された写真を確認して「設定する」を押します。採用フラグが付くのはこの操作の後です。取り消す場合は画面を閉じるか「キャンセル」を選びます。

## 単独で JPEG / TIFF を比較する

Finder で `SharpnessCompare.lrplugin` を右クリックし、「パッケージの内容を表示」から `App/SharpnessCompare.app` を開きます。画像を画面にドラッグするか、ファイルメニューで選択してください。

## 更新と削除

### 同じ場所に上書きして更新する

1. [公式リリース](https://github.com/BemenTools/sharpness-compare/releases/tag/v0.1.2-beta.1)から新版のアプリ ZIP をダウンロードし、導入手順に沿って SHA-256 を確認します。現在の版の ZIP も、元に戻せるよう別の場所に保管しておきます。
2. 比較アプリと Lightroom Classic を終了し、新版の ZIP を「ダウンロード」などインストール先とは別の場所に展開します。
3. Finder で展開した `SharpnessCompare` フォルダを、旧版のフォルダがある場所に移します。同名フォルダの確認画面で **「置き換える」** を選び、フォルダ全体を上書きします。「結合」を選ぶと旧版のファイルが残ることがあります。
4. Lightroom Classic を起動し、写真を2枚選んで比較画面が開くことを確認します。保存場所とフォルダ名が同じなら、通常は再登録不要です。プラグインが見つからない場合は、プラグインマネージャーの「追加」で `SharpnessCompare.lrplugin` を選び直してください。

### 新版が起動しない場合に旧版に戻す

比較アプリと Lightroom Classic を終了します。保管しておいた旧版のアプリ ZIP を展開し、上記の手順で新版のフォルダを旧版に置き換えます。ZIP が手元にない場合は、[公式リリース一覧](https://github.com/BemenTools/sharpness-compare/releases/tag/v0.1.2-beta.1)から以前使っていた版のアプリ ZIP を再ダウンロードし、その版の SHA-256 を確認してください。Lightroom Classic を起動して比較画面が開くことを確認します。

### 削除する

比較アプリを終了し、プラグインマネージャーで「部分鮮明度比較」を選んで「削除」を押します。Lightroom Classic を終了してから Finder で `SharpnessCompare` フォルダを削除します。更新・旧版への復元・削除を行っても、設定済みの採用フラグはカタログに残ります。

## 問い合わせ

[GitHub Issues](https://github.com/BemenTools/sharpness-compare/issues) に環境の版と症状を記載してください。投稿は公開されるため、写真や個人情報は含めないでください。

## 同梱ライブラリ

バージョンと利用許諾文書は `Licenses` フォルダにあります。Qt、PySide6、Shiboken6 は LGPL v3 を利用する構成です。これらのライブラリの変更、交換とそのデバッグに必要なリバースエンジニアリングは許可されます。対応ソースは[配布リリース](https://github.com/BemenTools/sharpness-compare/releases/tag/v0.1.2-beta.1)の同じバージョン・OS 向けの `-sources.zip` から直接取得できます。通常の導入にはアプリの ZIP だけで足ります。[ソースの対応表](SOURCES.md) と交換方法は `Licenses/Qt.md` を参照してください。
