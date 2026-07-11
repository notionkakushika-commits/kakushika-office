# KAKUSHIKA OFFICE 学習ハブサイト — 引き継ぎ仕様書

このファイルは Claude Code に作業を引き継ぐための仕様書です。
このリポジトリ（フォルダ）を開いた状態で、この内容を前提に作業してください。

---

## 0. まず確認してほしいこと（作業開始時）

- このフォルダ構成は以下です。まず `index.html` と `assets/` の中身を確認してから作業を始めてください。

```
site/
├── index.html          … トップページ本体（単一HTML＋CSS＋最小JS）
├── HANDOFF.md          … このファイル
└── assets/
    ├── logo.png              … KAKUSHIKA OFFICE ロゴ（ヘッダー・フッターで使用中）
    ├── rubber-plant-2.png    … ★ヒーロー使用中（ゴムの木・濃い艶葉・右寄り）
    ├── rubber-plant-1.png    … 差し替え候補（＝monstera.png と同じモンステラ画像）
    ├── rubber-plant-3.png    … 差し替え候補（ゴムの木・中央直立）
    ├── rubber-plant-4.png    … 差し替え候補（ゴムの木・ボリューム）
    ├── bird-of-paradise.png  … 差し替え候補（ストレリチア）
    └── monstera.png          … 差し替え候補（モンステラ）
```

---

## 1. このサイトの目的

Notion と AI を使って、教養と学習を効率よく行う方法を伝えるハブサイト。
訪問者に「Notion × AI でこんな学習ができる」と見せ、教材販売・個別指導予約へ導く。

- 公開先: **GitHub Pages**（静的ホスティング前提）
- 制約: 単一 HTML ＋ CSS ＋ 最小限の JS。外部ライブラリは Google Fonts のみ。
- 更新者: 非エンジニアではなく Claude Code で直接 HTML を編集する運用。

---

## 2. デザインの決定事項（変更しないこと）

- 配色: **白 × 濃い緑** を基調。ロゴ由来の **スレートグレー(#4f626e)** を差し色。
  - `--green-deep:#14342a` / `--green:#1f4a38` / `--green-soft:#3c6b54` / `--slate:#4f626e`
- フォント: 見出し・本文 = **Shippori Mincho**、英字ディスプレイ = **Cormorant Garamond**、極小ラベル = システムサンセリフ。
- 署名モチーフ: ロゴの **ダイヤモンド（菱形）**。ステップ番号の下やラベルの頭に反復使用。
- トーン: 高級感・大きめのタイポグラフィ・余白多め。
- モーション: ヒーローのフェードイン、スクロール表示（IntersectionObserver）。`prefers-reduced-motion` 尊重済み。

---

## 3. ページ構成（上から）

1. ヘッダー（固定・ロゴ＋ナビ：できること／教材／問い合わせ、スマホはハンバーガー）
2. ヒーロー（左にコピー、右にゴムの木の写真、ボタン2つ）
3. できること（3ステップ）
   1. Notion を使う（動画で基本を教える）
   2. AI との活用事例（Notion×AI の学習・教養の実例）
   3. 自分でアプリを作る／アプリで学ぶ（中高生向け）
      - この中に **「個別指導を予約する」ボタン（予約枠）** を設置
4. 教材（濃い緑背景・参考書＋対応教材の中古販売への導線）
5. フッター（ロゴ・ナビ・問い合わせ・コピーライト）

---

## 4. 未確定・後で差し替える箇所（重要）

以下は現在すべて仮リンク `href="#"` または仮アドレスです。確定したら差し替えてください。

| 箇所 | 現在の目印 | 差し替える内容 |
|---|---|---|
| 個別指導の予約ボタン（ステップ3内） | `id="booking-link"` | 予約システムのURL |
| 予約ボタン（フッター） | `id="booking-link-foot"` | 同上 |
| 教材ページボタン | `id="shop-link"` | 販売ページ（Mercari等）のURL |
| 問い合わせ | `contact@example.com` | 実際のメールアドレス |
| ヒーローの植物写真 | `<img src="assets/rubber-plant-2.png">` | 別の植物にするなら `assets/` 内の別ファイル名に変更 |

---

## 5. 今後の企画変更・依頼の出し方（斯然→ Claude Code）

企画を変更・追加する場合、次の粒度で指示すると手戻りが少ないです。

1. **どのセクションか**（例: ヒーロー／できること／教材／新規セクション）
2. **上から何番目に置くか**（並び順）
3. **中身**（表示テキスト・要素・ボタンの遷移先）
4. **既存デザインを踏襲するか**（基本は「第2章の決定事項を守る」でOK）

例:
> 「教材セクションの下に『よくある質問』を新規追加。
>  Q&Aを3つ。デザインは既存の白背景セクションに合わせて。」

---

## 6. 公開手順（GitHub Pages）

- **リポジトリ名: `kakushika-office`**（別事業。医療系 `rinsho-tools` とは別リポジトリ）
- **作業場所: `~/Documents/Claude/Projects/kakushika-office`**（先生の定位置。git初期化済み・branch `main`）
  - ※ このフォルダはクラウド同期される場合があるが、公開後は push 済みの GitHub が真の保管場所。`.git` の同期競合が起きたら、GitHub から clone し直すのが安全。
- 公開URL（予定）: `<ユーザー名>.github.io/kakushika-office/`

手順:
1. `index.html` と `assets/` はリポジトリ直下に配置済み（`_original.html` 等の比較用一時ファイルは `.gitignore` で除外）。
2. GitHub で Public リポジトリ `kakushika-office` を作成 → `git remote add origin <URL>` → `git push -u origin main`
3. GitHub の Settings → Pages で `main / (root)` を公開指定。
4. 以降は「編集 → `git commit` → `git push`」で数十秒後に自動反映。
5. 予約・購入などの実処理は静的サイトで動かせないため、外部サービスのURLへ `href` で橋渡し（ボタンの `id`: `booking-link` / `booking-link-foot` / `booking-link-nav` / `shop-link` / `method-link` を差し替え）。
6. 独自ドメインを当てる場合は `CNAME` ファイルを追加し DNS 設定。

---

## 7. 技術メモ（Claude Code 向け）

- CSS は `index.html` 内の `<style>` に集約。外部CSSファイルなし。
- セクション間の余白は `section{padding:...}` と個別 `#id` の指定が競合しやすいので、
  余白を触るときは詳細度（specificity）に注意。
- スマホ対応は `@media(max-width:820px)` に集約。
- 画像は白背景の写真を前提にヒーローの左フェードを設計している。
  背景が白でない写真に差し替える場合は `.hero-botanical::after` のグラデーションを再調整すること。
