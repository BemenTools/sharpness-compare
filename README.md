# 部分鮮明度比較 ｜ [無償公開ベータ 0.1.2](https://github.com/BemenTools/sharpness-compare/releases/tag/v0.1.2-beta.1)

Lightroom Classic 16 系で連写した写真の同じ部分を拡大し、ピントの合った一枚を選べます。

## ダウンロード

お使いの OS の利用許諾とプライバシー通知を確認し、アプリの ZIP をダウンロードしてください。

| 対応環境 | アプリ | 導入と利用条件 |
| --- | --- | --- |
| Windows 11 24H2 以降（x64） | [Windows 版 ZIP](https://github.com/BemenTools/sharpness-compare/releases/download/v0.1.2-beta.1/SharpnessCompare-0.1.2-Windows-x64-public-beta.zip) | [導入手順](Windows/README.md) ・ [利用許諾](Windows/EULA.md) ・ [プライバシー通知](Windows/PRIVACY.md) |
| macOS 15 以降（Apple Silicon） | [Mac 版 ZIP](https://github.com/BemenTools/sharpness-compare/releases/download/v0.1.2-beta.1/SharpnessCompare-0.1.2-macOS-arm64-public-beta.zip) | [導入手順](Mac/README.md) ・ [利用許諾](Mac/EULA.md) ・ [プライバシー通知](Mac/PRIVACY.md) |

- **Windows**　Microsoft Visual C++ v14（x64）が必要です。アプリは未署名です。起動がブロックされた場合は操作を中止してください。Windows 11 実機での Lightroom 連携は未確認です。
- **Mac**　アドホック署名で、Apple の公証は受けていません。初回起動時の警告については導入手順をご覧ください。

初回は試験用カタログと同梱の JPEG 2 枚でお試しください。Lightroom 側で「設定する」を押すと採用フラグが変更されます。

## SHA-256

導入手順に沿って ZIP の照合値を確認してください。一致しない場合は使用を中止してください。

```
ca5252a5ac211d4df1dc0ad1cee100ab64db7940791ef47c44bea25ec7de2dc4  SharpnessCompare-0.1.2-Windows-x64-public-beta.zip
f3800a54ad1f2046273e8545ff4316512f42152c8ac48a5a210e34a212a35d4a  SharpnessCompare-0.1.2-macOS-arm64-public-beta-sources.zip
ae953bb3eb50c665161c724e47d427af6224795dcfe2aea49342b39b44d561a7  SharpnessCompare-0.1.2-macOS-arm64-public-beta.zip
```

## Qt 系ライブラリの対応ソース

Windows 版はアプリの ZIP に同梱しています。Mac 版は[対応ソース ZIP](https://github.com/BemenTools/sharpness-compare/releases/download/v0.1.2-beta.1/SharpnessCompare-0.1.2-macOS-arm64-public-beta-sources.zip) を別途取得できます。通常の導入には不要です。

[不具合の報告](https://github.com/BemenTools/sharpness-compare/issues) は公開されます。写真、カタログ、パス、ログ全文、個人情報は投稿しないでください。
