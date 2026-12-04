# TinkerDesk

## [English README](README.md)

<p align="center">
  <img src="Resources/TinkerDeskIcon.png" alt="TinkerDeskのアイコン" width="160">
</p>

TinkerDeskは、ローカルのLaravelプロジェクトでPHPコードを試せるmacOSアプリです。
プロジェクトを開いてクエリやアプリ内のコードを実行し、その場で結果を確認できます。

## インストール

1. [リリースページ](https://github.com/askdkc/tinkerdesk/releases)からアプリのZIPファイルをダウンロードして展開します。
2. `TinkerDesk.app` を「アプリケーション」フォルダに移して開きます。
3. 初回起動時にmacOSにブロックされた場合は、「システム設定」→「プライバシーとセキュリティ」でTinkerDeskの「このまま開く」をクリックし、確認しま���。

## ローカルビルド

### 必要な環境

- macOS 14以降
- Xcode 16以降（Swift 6ツールチェーンを含む）

### ビルドと起動

```sh
git clone https://github.com/askdkc/tinkerdesk.git
cd tinkerdesk
swift build
swift run
```

テストを実行するには、次のコマンドを使います。

```sh
swift test
```

`dist/TinkerDesk.app` にmacOSアプリのバンドルを作成するには、次を実行します。

```sh
./Scripts/package-app.sh
```

作成したアプリを起動するには、次を実行します。

```sh
open dist/TinkerDesk.app
```

## キーボードショートカット

| ショートカット | 操作 |
| --- | --- |
| `⌘O` | Laravelプロジェクトを開く |
| `⌘R` または `⌘Enter` | 現在のスニペットを実行 |
| `Esc` | 実行中のスニペットを強制終了 |
| `⌘/` | 現在の行または選択した行のコメント化・解除 |
