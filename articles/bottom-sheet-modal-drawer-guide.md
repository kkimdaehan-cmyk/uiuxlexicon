---
title: "Bottom Sheet・Modal・Drawerの使い分け実務ガイド＆AIプロンプト"
emoji: "🧭"
type: "tech"
topics: ["ui", "ux", "webdev", "accessibility", "ai"]
published: true
---

Webアプリやスマホアプリの画面設計・AIコーディング（Cursor・v0・Claude・ChatGPT）で、「画面の上に重ねて出すUI」を曖昧に指示すると、モバイルで操作しにくいモーダルやフォーカストラップが抜けたドロワーが生成されがちです。

実務で最も迷いやすい3つのオーバーレイUI（**Bottom Sheet・Modal Dialog・Drawer / Side Sheet**）の明確な選定基準、Material Design 3・Apple HIG・WAI-ARIA の仕様差、そのまま使えるAIプロンプトをまとめました。

## 3つのオーバーレイUI 使い分け比較表

| UIコンポーネント | 主な利用環境 | 画面占有・位置 | 主な役割 | 片手操作性（スマホ） |
| :--- | :--- | :--- | :--- | :---: |
| **Bottom Sheet（ボトムシート）** | モバイル中心 | 画面下端からスライドアップ | フィルター・共有メニュー・短い確認や詳細プレビュー | 非常に高い |
| **Modal Dialog（モーダル）** | PC・モバイル共通 | 画面中央（背景にスクリム） | 集中が必要な入力・破壊的操作の確認・重要通知 | 中（上部タップが遠い） |
| **Drawer / Side Sheet（ドロワー）** | PC・タブレット中心 | 画面左端または右端からスライドイン | ナビゲーション、詳細編集パネル、カート、フィルター一覧 | 左端・右端スワイプ依存 |

## 実務での選定基準（迷ったらこれで決める）

1. **モバイルで片手操作させたい短いメニュー・フィルター・アクション一覧**
   → Modal ではなく **Bottom Sheet** を選ぶ（親指の届く範囲にアクションが収まる）。
2. **背景の操作を完全に止めて、重要な意思決定や短いフォーム入力に集中させたい**
   → **Modal Dialog** を選ぶ（例：削除確認、ログイン、決済確認）。
3. **一覧画面やダッシュボードを見比べながら、詳細編集・フィルター・サブタスクを行いたい**
   → Modal ではなく **Side Sheet（右ドロワー）** を選ぶ（左側のコンテキストを視認できる）。

## Material 3 / Apple HIG / WAI-ARIA 実装チェックポイント

- **Material Design 3:** Bottom Sheet は背景操作を止める *Modal Bottom Sheet* と、地図アプリのように常駐する *Standard Bottom Sheet* を明確に区別する。
- **Apple HIG:** iOS の *Sheet* は上部ドラッグハンドル（Grabber）とスワイプダウンでの閉じ操作を標準サポートし、破壊的な未保存変更がある場合はスワイプ閉じを抑止する。
- **WAI-ARIA（Modal / Modal Bottom Sheet / Modal Drawer 共通）:**
  - `role="dialog"` および `aria-modal="true"` を付与
  - 表示中はキーボードフォーカスをパネル内に閉じ込める（フォーカストラップ）
  - `Escape` キーで閉じ、閉じた直後はトリガー元のボタンへフォーカスを戻す
  - 背景ページのスクロール（Body Scroll）をロックする

## そのまま使える AI 実装プロンプト

### Bottom Sheet（モバイル向け）
> モバイルファーストのモーダルBottom Sheetコンポーネントを実装してください。上部角丸とドラッグハンドルを配置し、背景スクリムのタップ・Escapeキー・下スワイプで閉じられるようにしてください。`role="dialog"`、`aria-modal="true"`、フォーカストラップ、背景スクロールロック、iOSセーフエリア（`env(safe-area-inset-bottom)`）対応を含めてください。

### Side Sheet / Drawer（PC詳細パネル向け）
> 画面右端からスライドインする幅420pxのSide Sheet（Drawer）を実装してください。モバイル幅では全幅表示に切り替え、ヘッダー固定＋本文スクロール構成にし、`role="dialog"`・`aria-modal="true"`・フォーカストラップ・トリガー要素へのフォーカス復帰を実装してください。

---

### 無料のUI/UX視覚辞典（306用語・動くプレビュー付き）

AIへのUI指示出しで正確なパーツ名が出てこない悩みを解決するため、**見た目や動きから検索してAIプロンプトをワンクリックコピーできる無料のUI/UX辞典**を公開しています（登録不要・日英韓対応・40件の詳細実務ガイド付き）。

- 日本語トップページ: [無料UI/UX辞典｜Web・アプリUIパーツ名称一覧306選](https://uiuxlexicon.com/ja/)
- Bottom Sheet詳細ガイド: [ボトムシート(Bottom Sheet)とモーダル・ドロワーの違い＆AIプロンプト](https://uiuxlexicon.com/ja/terms/bottom-sheet/)
- Drawer詳細ガイド: [サイドシート・ドロワーの実務ガイド＆AIプロンプト](https://uiuxlexicon.com/ja/terms/side-sheet/)
