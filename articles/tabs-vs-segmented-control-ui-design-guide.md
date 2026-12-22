---
title: "Tabs と Segmented Control の正しい使い分け：情報構造・状態保持・WAI-ARIA実装ガイド"
emoji: "🧭"
type: "tech"
topics: ["ui", "ux", "frontend", "accessibility", "design"]
published: true
---

画面上部に並ぶ切り替えUIを設計するとき、「ここは **Tabs（タブ）** にすべきか、それとも **Segmented Control（セグメントコントロール）** にすべきか？」と迷う場面はよくあります。

見た目が似ているため混同されがちですが、両者は **「切り替えている対象（情報構造か、表示ビュー・状態か）」** と **「URL・アクセシビリティの振る舞い」** が明確に異なります。

この記事では、実務で迷わないための判断基準、WAI-ARIA の正しい実装パターン、AIコーディングツールへそのまま渡せるプロンプトを整理します。

---

## 1. ひと目でわかる比較表

| 観点 | Tabs（タブ） | Segmented Control（セグメントコントロール） |
|---|---|---|
| **主な役割** | 同じ階層にある**別々のコンテンツ領域**を切り替える | **同じデータセット**の表示形式・フィルタ・モードを切り替える |
| **具体例** | プロフィール詳細（概要 / 投稿 / いいね）、設定画面（一般 / 通知 / 請求） | 地図 / リスト切替、日 / 週 / 月グラフ切替、ライト / ダーク切替 |
| **項目の適正数** | 2〜5個（増える場合は横スクロールやサイドナビを検討） | **2〜4個（最大5個）**。全項目が折り返さず1行に収まること |
| **URL・履歴連動** | クエリやパスに同期させることが多い（共有・戻る操作向け） | 基本はローカル状態。URL同期は必須ではない |
| **WAI-ARIA ロール** | `role="tablist"` / `role="tab"` / `role="tabpanel"` | `role="radiogroup"` + `role="radio"` または `button` + `aria-pressed` |
| **視覚スタイル** | 下線インジケーター（Underline）やピル型タブバー | 共通コンテナ内でアクティブ項目がスライドするカプセル型 |

---

## 2. 現場で迷ったときの3つの判断ルール

### ルール1：「中身のデータは同じか？」を問う
- **同じデータを見せ方だけ変える**なら `Segmented Control`（例：同じ物件一覧を「リスト / 地図」で切替）。
- **別のテーマ・別のセクションに移動する**なら `Tabs`（例：商品ページの「詳細 / レビュー / Q&A」）。

### ルール2：ラベルの文字数と多言語展開を見る
`Segmented Control` は均等幅（またはコンパクトな横並び）が前提のため、日本語やドイツ語のように文字数が長くなるとボタン内で折り返して崩れやすくなります。ラベルが **1〜2語（目安6文字以内）** に収まらない場合は `Tabs` や `Chip` フィルタを選ぶほうが安全です。

### ルール3：「ページ遷移」を混ぜない
`Tabs` の1つを押したときだけ別URLのフルページ遷移になり、他のタブはその場切り替え、という混在パターンはユーザーのメンタルモデルを壊します。グローバルなページ遷移が目的であれば `Tabs` ではなく `<nav>` ベースのナビゲーションバーを使います。

---

## 3. WAI-ARIA・キーボード操作の実装例

### Tabs（WAI-ARIA APG 準拠）
タブは `Tab` キーでタブリスト自体にフォーカス移動し、タブ間の移動は **`ArrowLeft` / `ArrowRight`** で行うのが標準です（roving tabindex）。

```html
<div role="tablist" aria-label="商品詳細セクション">
  <button
    role="tab"
    id="tab-spec"
    aria-selected="true"
    aria-controls="panel-spec"
    tabindex="0"
  >
    仕様
  </button>
  <button
    role="tab"
    id="tab-reviews"
    aria-selected="false"
    aria-controls="panel-reviews"
    tabindex="-1"
  >
    レビュー
  </button>
</div>

<section id="panel-spec" role="tabpanel" aria-labelledby="tab-spec">
  <!-- 仕様コンテンツ -->
</section>
<section id="panel-reviews" role="tabpanel" aria-labelledby="tab-reviews" hidden>
  <!-- レビューコンテンツ -->
</section>
```

### Segmented Control（単一選択のビュー切替）
排他的な単一選択であることをスクリーンリーダーに伝えるには、`role="radiogroup"`（またはネイティブの `<input type="radio">` を視覚的にセグメント化）を使うと、キーボード操作・フォーム連携ともに最も堅牢になります。

```html
<fieldset class="segmented-control">
  <legend class="sr-only">表示期間の切り替え</legend>
  <label>
    <input type="radio" name="range" value="day" checked />
    <span>日</span>
  </label>
  <label>
    <input type="radio" name="range" value="week" />
    <span>週</span>
  </label>
  <label>
    <input type="radio" name="range" value="month" />
    <span>月</span>
  </label>
</fieldset>
```

:::message
**よくある落とし穴**: Segmented Control に誤って `role="tablist"` を付けてしまうと、`aria-controls` の参照先パネルが存在しない不完全な ARIA 構造になり、支援技術で「タブ 1/3」と読み上げられても対応コンテンツが追えなくなります。
:::

---

## 4. AIコーディングで正確に指示するプロンプト例

AIに「切り替えボタンを作って」と曖昧に頼むと、Tabs と Segmented Control が混ざった実装が出がちです。次のようにコンポーネント名と ARIA 仕様を明示すると1回で意図通りに仕上がります。

```text
同じ売上データを「日・週・月」で切り替える Segmented Control を実装してください。
- Tabs（role="tablist"）ではなく、ネイティブの radio input（fieldset + legend）でアクセシブルに実装
- 選択中インジケーターは prefers-reduced-motion を尊重した 180ms のスライドアニメーション
- モバイル幅 360px でも折り返さず、タップ領域は高さ 44px 以上を確保
```

---

## まとめ・インタラクティブ比較

- **別セクションの切り替え** → `Tabs`（`tablist` / `tab` / `tabpanel`）
- **同一データの表示モード・期間切り替え** → `Segmented Control`（`radiogroup` / `radio`）

実際に画面上で動かしながら違いを確認したい場合は、以下のインタラクティブ比較ラボと解説ページも参考にしてください。

- [Tabs vs Segmented Control インタラクティブ比較ラボ](https://uiuxlexicon.com/ja/compare/tabs-vs-segmented-control/)
- [Segmented Control の詳細ガイド・AIプロンプト](https://uiuxlexicon.com/ja/terms/segmented-control/)
