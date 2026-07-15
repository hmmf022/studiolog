# StudioLog

Google **AI Studio** のチャットエクスポート（JSON ログ）を読み込み、AI Studio の画面のように再現して表示する、単一 HTML のログビューアです。会話・モデルの思考プロセス・Markdown 応答に加え、トークン量や所要時間も一目で把握できます。

- **単一ファイル / 依存ゼロ** — `index.html` だけ。CDN もビルドも不要、完全オフライン動作。
- **ローカル完結** — ログはブラウザ内で読み込むだけ。どこにも送信しません。

## 特徴

- **AI Studio 風の2パネル表示**
  - 左: 会話（User / モデル応答、Markdown レンダリング）
  - 思考の折りたたみ（`Thoughts` — 生成に掛かった時間とトークン数付き）
  - 右: **Run settings** パネル（System instructions / Model / Temperature・Top P・Top K・Max output tokens・Thinking level 等 / Tools / Safety settings）— 「設定」ボタンで開閉
- **統計バー** — User / Thinking / Output / 合計トークン、会話全体の所要時間（＋思考時間の合計）
- **プロンプトジャンプ** — 画面下中央のページネーションバー（縦棒セグメント＋`‹ ›`）で各 user 発話へジャンプ。マウスが画面下半分にある時だけはっきり表示
- **任意ログ対応** — ファイル選択、またはウィンドウへドラッグ&ドロップ
- **ダーク / ライト切替**（「夜 / 昼」トグル、`localStorage` に保存）
- 依存ライブラリなしの軽量 **Markdown レンダラ**内蔵（HTML エスケープで XSS 対策済み）

## 使い方

1. `index.html` をブラウザで開く（ダブルクリック、または任意の静的ホスティングに配置）。
2. 「ログを開く」からファイルを選ぶか、ウィンドウにログ JSON をドラッグ&ドロップ。

> 静的サーバーで見たい場合は、フォルダ内で `python3 -m http.server` を実行し `http://localhost:8000/` を開く、でもOKです（サーバーは必須ではありません）。

### AI Studio ログの入手方法

Google AI Studio でチャットを開き、メニューから会話を**エクスポート / ダウンロード**すると JSON が得られます。それをこのビューアで読み込んでください。

## 対応ログ形式

Google AI Studio のエクスポート JSON を想定しています（主なフィールド）:

- `runSettings` — `model` / `temperature` / `topP` / `topK` / `maxOutputTokens` / `thinkingLevel` / `enableSearchAsATool` などの生成設定
- `systemInstruction` — システム指示（`{text}` または `{parts:[{text}]}`）。あれば右パネルに表示
- `chunkedPrompt.chunks[]` — 会話本体
  - user: `{ role:"user", text, tokenCount, createTime }`
  - モデルの思考: `{ role:"model", isThought:true, parts:[{text, thought:true}], ... }`
  - モデルの応答: `{ role:"model", finishReason, parts:[{text}], ... }`

想定外の形式（`chunkedPrompt.chunks` が無い等）の場合はエラーを表示します。

## 技術メモ

- 純粋な HTML / CSS / JavaScript のみ。フレームワーク・外部リクエストなし。
- 思考時間は、思考チャンクと直後の応答チャンクの `createTime` 差分から算出。
- テーマは `:root[data-theme="dark"|"light"]` の CSS 変数で切替。

## ライセンス

[MIT License](./LICENSE)
