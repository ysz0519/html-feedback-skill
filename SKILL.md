---
name: html-feedback
description: "画像・テキスト・任意コンテンツに対するフィードバックをHTML形式で収集する汎用スキル。評価用HTMLを生成し、ブラウザで開いてユーザーがスコア・コメントをつけた結果をクリップボード経由で受け取る。"
---

# HTML Feedback Collector

任意のコンテンツに対するフィードバックをHTML形式で収集する汎用スキル。

## トリガー

- 「HTML形式でフィードバックしたい」「HTMLでフィードバック」
- 「HTML形式でレビューしたい」「HTMLレビュー」
- 「評価用HTMLを作って」
- コンテンツ（画像・テキスト・案など）に対してユーザーがHTML形式の評価を希望した場合

## 概要

1. 対象コンテンツ（画像 / テキスト / 比較案など）を受け取る
2. 評価用HTMLファイルを生成する
3. ブラウザで開く
4. ユーザーがスコア・コメントを入力
5. 「クリップボードにコピー」→ チャットに貼り付けで結果を受け取る

## 実行フロー

### Step 1: コンテンツ情報の整理

ユーザーから以下を確認・推定する:

| 項目 | 説明 | デフォルト |
|------|------|-----------|
| コンテンツ種別 | `image` / `text` / `comparison` | 自動判定 |
| アイテム一覧 | ファイルパス or テキスト内容 | 必須 |
| 評価軸 | スコア基準の説明（任意） | 総合評価（10点満点） |
| セクション分け | グループ名（任意） | なし（フラット表示） |
| 保存先 | HTMLの出力先ディレクトリ | `~/Downloads/` |

### Step 2: 評価用HTML生成

以下のテンプレートに従ってHTMLファイルを生成する。

**ファイル名:** `{テーマ}_評価用.html`
**保存先:** Step 1 で決定したディレクトリ

#### HTML必須機能

- 1〜10のスコアボタン（ワンクリック評価、色分け: 赤1-3 / 黄4-6 / 緑7-10）
- コメント欄（各アイテムに自由記述）
- 画像の場合: クリックで拡大表示（モーダル、Escで閉じる）
- localStorage自動保存（ブラウザを閉じても復元）
- 「クリップボードにコピー」ボタン（テキスト形式でエクスポート）
- 「JSON保存」ボタン（評価結果をJSONファイルとしてダウンロード）
- 進捗表示（「評価済: X / N」）
- リセットボタン
- sticky操作バー（上部固定）

#### HTMLテンプレート構造

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>{テーマ} - 評価</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; background: #f5f5f5; padding: 20px; padding-top: 80px; }

    /* Sticky操作バー */
    .toolbar {
      position: fixed; top: 0; left: 0; right: 0; z-index: 100;
      background: #fff; border-bottom: 2px solid #e0e0e0; padding: 12px 20px;
      display: flex; align-items: center; gap: 12px; flex-wrap: wrap;
    }
    .toolbar h1 { font-size: 18px; margin-right: auto; }
    .toolbar .progress { font-size: 14px; color: #666; }
    .toolbar button {
      padding: 8px 16px; border: none; border-radius: 6px; cursor: pointer;
      font-size: 13px; font-weight: 600;
    }
    .btn-copy { background: #2196F3; color: #fff; }
    .btn-json { background: #4CAF50; color: #fff; }
    .btn-reset { background: #f44336; color: #fff; }
    .toolbar button:hover { opacity: 0.85; }

    /* セクション */
    .section-title { font-size: 20px; font-weight: 700; margin: 24px 0 12px; padding-bottom: 8px; border-bottom: 2px solid #333; }

    /* カード */
    .card {
      background: #fff; border-radius: 12px; padding: 16px; margin-bottom: 16px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.08);
    }
    .card-header { font-weight: 700; font-size: 16px; margin-bottom: 8px; }
    .card-desc { font-size: 13px; color: #666; margin-bottom: 12px; }

    /* 画像 */
    .card img {
      max-width: 100%; max-height: 400px; border-radius: 8px; cursor: pointer;
      object-fit: contain; display: block; margin-bottom: 12px;
    }

    /* テキストコンテンツ */
    .card .text-content {
      background: #fafafa; border: 1px solid #e0e0e0; border-radius: 8px;
      padding: 12px; margin-bottom: 12px; white-space: pre-wrap; font-size: 14px; line-height: 1.6;
    }

    /* スコアボタン */
    .scores { display: flex; gap: 6px; margin-bottom: 10px; flex-wrap: wrap; }
    .scores button {
      width: 36px; height: 36px; border: 2px solid #ddd; border-radius: 8px;
      font-weight: 700; font-size: 14px; cursor: pointer; background: #fff;
      transition: all 0.15s;
    }
    .scores button:hover { transform: scale(1.1); }
    .scores button.selected { color: #fff; border-color: transparent; transform: scale(1.15); }
    .scores button.s-low { background: #ef5350; }
    .scores button.s-mid { background: #FFC107; }
    .scores button.s-high { background: #4CAF50; }

    /* コメント */
    .card textarea {
      width: 100%; height: 60px; border: 1px solid #ddd; border-radius: 8px;
      padding: 8px; font-size: 13px; resize: vertical;
    }

    /* モーダル */
    .modal {
      display: none; position: fixed; top: 0; left: 0; width: 100%; height: 100%;
      background: rgba(0,0,0,0.85); z-index: 200; justify-content: center; align-items: center; cursor: pointer;
    }
    .modal.active { display: flex; }
    .modal img { max-width: 95%; max-height: 95%; object-fit: contain; }

    /* Toast */
    .toast {
      position: fixed; bottom: 30px; left: 50%; transform: translateX(-50%);
      background: #333; color: #fff; padding: 12px 24px; border-radius: 8px;
      font-size: 14px; opacity: 0; transition: opacity 0.3s; z-index: 300;
    }
    .toast.show { opacity: 1; }
  </style>
</head>
<body>

<div class="toolbar">
  <h1>{テーマ}</h1>
  <span class="progress">評価済: <span id="done">0</span> / <span id="total">0</span></span>
  <button class="btn-copy" onclick="copyToClipboard()">クリップボードにコピー</button>
  <button class="btn-json" onclick="downloadJSON()">JSON保存</button>
  <button class="btn-reset" onclick="resetAll()">リセット</button>
</div>

<!-- セクションとカードはここに動的に生成 -->
<!-- 以下はカード1枚分のテンプレート例 -->
<!--
<h2 class="section-title">{セクション名}</h2>
<div class="card" data-id="{アイテムID}">
  <div class="card-header">{アイテム名}</div>
  <div class="card-desc">{説明}</div>

  画像の場合:
  <img src="{画像パス}" alt="{アイテム名}" onclick="openModal(this.src)">

  テキストの場合:
  <div class="text-content">{テキスト内容}</div>

  <div class="scores">
    <button onclick="setScore('{アイテムID}', 1)">1</button>
    ... 2〜10 ...
  </div>
  <textarea placeholder="コメント（任意）" oninput="setComment('{アイテムID}', this.value)"></textarea>
</div>
-->

<div class="modal" id="modal" onclick="closeModal()">
  <img id="modalImg" src="" alt="拡大表示">
</div>
<div class="toast" id="toast"></div>

<script>
const STORAGE_KEY = 'html-feedback-{テーマスラッグ}';
let data = loadData();

function loadData() {
  const saved = localStorage.getItem(STORAGE_KEY);
  return saved ? JSON.parse(saved) : {};
}

function saveData() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify(data));
  updateProgress();
}

function setScore(id, score) {
  if (!data[id]) data[id] = {};
  data[id].score = score;
  const card = document.querySelector(`[data-id="${id}"]`);
  card.querySelectorAll('.scores button').forEach((btn, i) => {
    btn.classList.remove('selected', 's-low', 's-mid', 's-high');
    if (i + 1 === score) {
      btn.classList.add('selected');
      if (score <= 3) btn.classList.add('s-low');
      else if (score <= 6) btn.classList.add('s-mid');
      else btn.classList.add('s-high');
    }
  });
  saveData();
}

function setComment(id, comment) {
  if (!data[id]) data[id] = {};
  data[id].comment = comment;
  saveData();
}

function updateProgress() {
  const cards = document.querySelectorAll('.card[data-id]');
  const total = cards.length;
  let done = 0;
  cards.forEach(card => {
    const id = card.dataset.id;
    if (data[id] && data[id].score) done++;
  });
  document.getElementById('done').textContent = done;
  document.getElementById('total').textContent = total;
}

function copyToClipboard() {
  const cards = document.querySelectorAll('.card[data-id]');
  let text = `# 評価結果\n\n`;
  cards.forEach(card => {
    const id = card.dataset.id;
    const name = card.querySelector('.card-header').textContent;
    const entry = data[id] || {};
    text += `## ${name}\n`;
    text += `- スコア: ${entry.score || '未評価'}\n`;
    if (entry.comment) text += `- コメント: ${entry.comment}\n`;
    text += '\n';
  });
  navigator.clipboard.writeText(text).then(() => showToast('クリップボードにコピーしました'));
}

function downloadJSON() {
  const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' });
  const a = document.createElement('a');
  a.href = URL.createObjectURL(blob);
  a.download = `feedback-{テーマスラッグ}.json`;
  a.click();
  showToast('JSONをダウンロードしました');
}

function resetAll() {
  if (!confirm('全評価をリセットしますか？')) return;
  data = {};
  localStorage.removeItem(STORAGE_KEY);
  document.querySelectorAll('.scores button').forEach(b => b.classList.remove('selected', 's-low', 's-mid', 's-high'));
  document.querySelectorAll('.card textarea').forEach(t => t.value = '');
  updateProgress();
  showToast('リセットしました');
}

function openModal(src) {
  document.getElementById('modalImg').src = src;
  document.getElementById('modal').classList.add('active');
}

function closeModal() {
  document.getElementById('modal').classList.remove('active');
}

document.addEventListener('keydown', e => { if (e.key === 'Escape') closeModal(); });

function showToast(msg) {
  const t = document.getElementById('toast');
  t.textContent = msg;
  t.classList.add('show');
  setTimeout(() => t.classList.remove('show'), 2000);
}

// 初期復元
window.addEventListener('DOMContentLoaded', () => {
  Object.entries(data).forEach(([id, entry]) => {
    const card = document.querySelector(`[data-id="${id}"]`);
    if (!card) return;
    if (entry.score) setScore(id, entry.score);
    if (entry.comment) card.querySelector('textarea').value = entry.comment;
  });
  updateProgress();
});
</script>

</body>
</html>
```

### Step 3: HTMLファイルを生成して開く

上記テンプレートの `{テーマ}` `{テーマスラッグ}` `{セクション名}` `{アイテムID}` `{アイテム名}` `{説明}` を実際の値に置換し、アイテム分のカードHTMLを生成する。

```bash
# HTMLファイルを生成（Write ツールで書き出し）
# ブラウザで開く
open "{保存先}/{テーマ}_評価用.html"
```

### Step 4: 評価結果の受け取り

1. ユーザーに「ブラウザで評価してください。完了したら『クリップボードにコピー』ボタンを押してチャットに貼り付けてください」と案内する
2. ユーザーが貼り付けたテキストを解析し、後続処理に活用する

## コンテンツ種別ごとの対応

### 画像（`image`）

- `<img>` タグでファイルパスを参照
- クリックで拡大モーダル表示
- ファイルパスは絶対パスまたは相対パスで指定

### テキスト（`text`）

- `<div class="text-content">` でテキストを表示
- コピー文案、キャッチコピー、メール文面などの比較評価に使用

### 比較（`comparison`）

- 2つ以上の案を横並びまたは上下に配置
- どちらが良いかの選択 + スコア評価

## 注意事項

- 画像パスはローカルファイルを直接参照する（`file://` プロトコル）
- HTMLは単一ファイルで完結させる（外部CSS/JS依存なし）
- テーマスラッグはファイル名に使える形式（英数字・ハイフン）に変換する
- localStorageのキーはテーマごとに分離する
