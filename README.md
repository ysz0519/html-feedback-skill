# HTML Feedback Collector — Claude Code Skill

任意のコンテンツ（画像・テキスト・比較案など）に対するフィードバックを、ブラウザ上のHTML UIで収集する [Claude Code](https://docs.anthropic.com/en/docs/claude-code) スキルです。

![score-demo](https://img.shields.io/badge/score-1--10-blue) ![zero-deps](https://img.shields.io/badge/dependencies-zero-green) ![license](https://img.shields.io/badge/license-MIT-lightgrey)

## Features

- 画像・テキスト・比較案を並べて、**10段階スコア + コメント**で評価できるHTMLを自動生成
- ブラウザで開いて評価 → 「クリップボードにコピー」でClaude Codeに結果を戻す
- **localStorage自動保存**で、ブラウザを閉じても評価が消えない
- 外部ライブラリ不要。**単一HTMLファイル**で完結

## Use Cases

| ユースケース | コンテンツ種別 |
|-------------|--------------|
| 広告バナー案の比較評価 | `image` |
| キャッチコピー・メール文面のA/Bテスト | `text` |
| デザイン案のレビュー収集 | `image` / `comparison` |
| LLM出力の品質評価 | `text` |

## Quick Start

### 1. スキルファイルを配置

```bash
# プロジェクトルートで実行
mkdir -p .claude/skills/html-feedback
cp SKILL.md .claude/skills/html-feedback/SKILL.md
```

### 2. Claude Code で呼び出す

```
HTMLフィードバックで評価したい
```

```
この5枚のバナー画像をHTML形式でレビューしたい
```

Claude Code がHTMLを自動生成し、ブラウザで開きます。

## How It Works

```
ユーザー                Claude Code               ブラウザ
  |                        |                        |
  |-- "HTMLで評価したい" -->|                        |
  |                        |-- HTML生成 ----------->|
  |                        |-- open コマンド ------->|
  |                        |                        |
  |<-- "評価してください" --|                        |
  |                        |                        |
  |----------------------- スコア・コメント入力 ---->|
  |<--- クリップボードにコピー --------------------- |
  |                        |                        |
  |-- 結果を貼り付け ----->|                        |
  |                        |-- 結果を解析・活用      |
  |<-- 分析結果 -----------|                        |
```

## HTML UI Features

生成されるHTMLには以下の機能が含まれます:

- **スコアボタン (1-10)** — ワンクリック評価、色分け表示（赤1-3 / 黄4-6 / 緑7-10）
- **コメント欄** — 各アイテムに自由記述
- **画像拡大モーダル** — クリックで拡大、Escで閉じる
- **localStorage自動保存** — ブラウザを閉じても復元
- **クリップボードにコピー** — Markdown形式でエクスポート
- **JSON保存** — 評価結果をJSONファイルとしてダウンロード
- **進捗表示** — 「評価済: X / N」
- **リセットボタン**
- **sticky操作バー** — 上部固定で常にアクセス可能

## Content Types

### 画像 (`image`)

- `<img>` タグでローカルファイルを参照
- クリックで拡大モーダル表示

### テキスト (`text`)

- コピー文案、キャッチコピー、メール文面などの比較評価に最適

### 比較 (`comparison`)

- 2つ以上の案を横並びまたは上下に配置
- どちらが良いかの選択 + スコア評価

## Customization

| やりたいこと | 変更箇所 |
|-------------|---------|
| スコアを5段階にしたい | `.scores` 内のボタン数を変更、閾値を調整 |
| 評価軸を複数にしたい | カードにスコア行を追加（例: デザイン / コピー / 訴求力） |
| ダークモード対応 | `<style>` 内の背景色・テキスト色を変更 |
| チーム共有したい | HTMLファイルをSlack等で共有。JSON保存→集約で結果をマージ |

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code)（CLI）
- ブラウザ（Chrome推奨）
- ローカルファイルシステムへのアクセス

## License

MIT License — See [LICENSE](LICENSE) for details.
