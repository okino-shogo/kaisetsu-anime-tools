# 解説アニメ作成ツール

教材から、テロップ・効果音付きの解説アニメーション（ブラウザで再生する HTML）を作るためのツールです。読み上げ音声を付けたいときは、拡張機能も入れます。

## 1. プラグイン（スキル）を入れる

1. Claude の「カスタマイズ → プラグイン」で「追加 → マーケットプレイスを追加 → リポジトリから追加」を選ぶ
2. このリポジトリの URL を入れる
3. 一覧に出た「kaisetsu-anime」をインストールする

Claude Code なら次の2行です。

```
/plugin marketplace add okino-shogo/kaisetsu-anime-tools
/plugin install kaisetsu-anime@kaisetsu-anime-tools
```

## 2. 読み上げ音声を付けたいとき（拡張機能）

1. `extension/curriculum-voice.mcpb` をダウンロード
2. Claude Desktop の「設定 → 拡張機能」にドラッグして「インストール」
3. 「設定」を押し、Gemini API キーを貼って保存

API キーはパソコンの鍵の保管庫（Mac はキーチェーン、Windows は資格情報マネージャー）に保存されます。チャットには貼らないでください。

## 3. 使う

新しいチャットで材料を渡して「解説動画を作って」と頼みます。
