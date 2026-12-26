---
title: "一覧・検索の絞り込みUI設計：Filter Chip・Segmented Control・Radio の使い分けとWAI-ARIA実装"
emoji: "🎛️"
type: "tech"
topics: ["ui", "ux", "frontend", "accessibility", "design"]
published: true
---

ECサイト・SaaSのダッシュボード・検索結果一覧などで絞り込み（フィルター）や表示切替を実装するとき、「ここは **Filter Chip（フィルターチップ）** なのか、**Segmented Control（セグメントコントロール）** なのか、それとも **Radio / Select** なのか？」と設計で迷う場面は少なくありません。

見た目はどれも「選択肢の並び」ですが、実際には **① 単一選択か複数選択か、② 適用タイミング（即時反映か確定ボタンか）、③ 選択肢の数とラベル長、④ WAI-ARIAロールとキーボード操作** の4点が明確に異なります。

この記事では、一覧・検索画面の絞り込みUIを破綻なく設計するための判断基準と、HTML/ARIA・React実装のベストプラクティスを整理します。

---

## 1. 一目でわかる使い分け比較表

まずは4つの代表的な選択・絞り込みUIの役割を整理します。

| UIコンポーネント | 選択方式 | 推奨オプション数 | 反映タイミング | 主な用途 | 適切なARIA / HTML |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Segmented Control** | 排他的な単一選択 | **2〜5個**（短いラベル） | 即時反映 | ビュー切替（一覧/地図）、期間切替（日/週/月）、単一ソート軸 | `role="radiogroup"` + `role="radio"` またはネイティブ `<input type="radio">` |
| **Filter Chip** | 複数選択（ON/OFFトグル）または解除可能な単一条件 | **3〜10個**（横スクロール可） | 即時反映 | 属性の掛け合わせ絞り込み（在庫あり・送料無料・タグ・カテゴリ） | `<button type="button" aria-pressed="true\|false">` |
| **Radio Button** | 排他的な単一選択 | 2〜6個（説明文あり可） | フォーム送信または即時 | 配送方法・プラン選択・絞り込みモーダル内の単一条件 | `<fieldset>` + `<legend>` + `<input type="radio">` |
| **Select / Dropdown** | 単一選択（多選択肢） | **6個以上** | 選択時または適用ボタン | 都道府県・並び替え条件（人気順/新着順/価格順）・カテゴリ多数 | ネイティブ `<select>` またはカスタム `listbox` |

---

## 2. よくある設計ミスと修正パターン

### ミス1：複数条件の絞り込みに Segmented Control を使う

**Segmented Control（セグメントコントロール）** は、iOS Human Interface Guidelines でも Material Design 3（Segmented Button）でも「**同一レベルで排他的な表示モード・ビュー切替**」を基本とするUIです。

- ❌ 悪い例：「送料無料」「セール中」「レビュー4以上」を Segmented Control のように繋げたボタンにする（複数同時にONにできるのか判別できない）
- ✅ 良い例：独立してON/OFFできる属性フィルターには **Filter Chip（フィルターチップ）** を使い、選択中チップにはチェックアイコンと強調色を付与する

> 参考：各コンポーネントの動くプレビューや Apple HIG / Material Design 3 での定義の違いは [Segmented Control（セグメントコントロール）のUIガイド](https://uiuxlexicon.com/ja/terms/segmented-control/) と [Chip（チップ）のUIガイド](https://uiuxlexicon.com/ja/terms/chip/) で確認できます。

### ミス2：選択肢が7個以上あるのに Segmented Control を横並びにする

Segmented Control は全セグメントの幅を均等またはコンパクトに揃えて視認性を保つ前提のため、**6個以上になるとモバイル画面でラベルが改行・省略され、タップ領域（最小 44×44px / WCAG 2.2 推奨）も破綻**します。

- 2〜4個かつラベルが4〜6文字以内 → **Segmented Control**
- 5〜10個で横スクロールや折り返しを許容できる → **Filter Chip**
- 6個以上で省スペースに収めたい → **Select（ドロップダウン）** または **ボトムシート内のフィルター一覧**

### ミス3：絞り込み状態がURLに反映されない（共有・戻る操作で消える）

検索・一覧画面で Segmented Control や Filter Chip の状態を `useState` だけで管理すると、詳細ページに遷移してブラウザの「戻る」を押した瞬間に絞り込み条件がリセットされ、ユーザー体験が大きく損なわれます。

- **原則**：一覧の表示切替（`view=grid|list`）やフィルター条件（`tag=aria&tag=mobile`）は `URLSearchParams` と同期させる
- **履歴管理**：フィルター変更は `history.replaceState` を使い、「戻る」ボタンがフィルター履歴で埋め尽くされないようにする

---

## 3. WAI-ARIA とキーボード操作の実装例

### パターンA：Segmented Control（排他的なビュー・期間切替）

タブ（`role="tablist"`）と混同されがちですが、ページ内の独立したパネル切替ではなく**同一一覧の表示モードや絞り込み軸を切り替える Segmented Control** は、ネイティブ `<input type="radio">` を視覚的にセグメント化すると最も堅牢です。

```html
<fieldset class="segmented-control">
  <legend class="sr-only">表示期間の切り替え</legend>

  <input type="radio" id="range-7d" name="range" value="7d" checked />
  <label for="range-7d">7日間</label>

  <input type="radio" id="range-28d" name="range" value="28d" />
  <label for="range-28d">28日間</label>

  <input type="radio" id="range-90d" name="range" value="90d" />
  <label for="range-90d">90日間</label>
</fieldset>
```

ネイティブ `radio` を使うメリット：
1. **矢印キー（← / →）での選択移動**と **Tab でのグループ一括移動**がブラウザ標準で動作する
2. スクリーンリーダーが「28日間、ラジオボタン、選択済み、3個中2番目」と正確に読み上げる
3. CSS の `:has(:focus-visible)` や `input:checked + label` だけで選択インジケーターとフォーカスリングを装飾できる

```css
.segmented-control {
  display: inline-grid;
  grid-auto-flow: column;
  grid-auto-columns: 1fr;
  gap: 2px;
  padding: 3px;
  border: 1px solid #e2e8f0;
  border-radius: 10px;
  background: #f1f5f9;
}

.segmented-control input {
  position: absolute;
  opacity: 0;
  pointer-events: none;
}

.segmented-control label {
  min-height: 38px;
  padding: 0 14px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  border-radius: 8px;
  font-size: 14px;
  font-weight: 600;
  color: #475569;
  cursor: pointer;
  transition: background-color 150ms ease, color 150ms ease;
}

.segmented-control input:checked + label {
  background: #ffffff;
  color: #0f172a;
  box-shadow: 0 1px 2px rgba(15, 23, 42, 0.08);
}

.segmented-control input:focus-visible + label {
  outline: 2px solid #2563eb;
  outline-offset: 2px;
}
```

### パターンB：Filter Chip（複数条件のトグル絞り込み）

複数選択できるフィルターチップには `<button type="button">` と `aria-pressed` を組み合わせます。色だけでなくチェックマーク等のアイコンでも選択状態を表現し、色覚特性に依存しない設計にします。

```tsx
type FilterOption = { id: string; label: string };

export function FilterChipBar({
  options,
  selected,
  onToggle,
  onReset,
}: {
  options: FilterOption[];
  selected: Set<string>;
  onToggle: (id: string) => void;
  onReset: () => void;
}) {
  return (
    <div role="group" aria-label="絞り込み条件" className="chip-bar">
      {options.map((opt) => {
        const active = selected.has(opt.id);
        return (
          <button
            key={opt.id}
            type="button"
            className={active ? "filter-chip active" : "filter-chip"}
            aria-pressed={active}
            onClick={() => onToggle(opt.id)}
          >
            {active && <span aria-hidden="true">✓ </span>}
            {opt.label}
          </button>
        );
      })}

      {selected.size > 0 && (
        <button type="button" className="chip-reset" onClick={onReset}>
          条件をクリア ({selected.size})
        </button>
      )}
    </div>
  );
}
```

### 検索結果の件数変化をスクリーンリーダーに伝える

Filter Chip や Segmented Control を切り替えて一覧が即時更新されたとき、画面を見ないユーザーには結果が変わったことが伝わりません。検索結果件数のテキストに `role="status" aria-live="polite"` を付けるだけで、過度な割り込みを防ぎつつ変化を通知できます。

```html
<p role="status" aria-live="polite" class="result-count">
  42件のアイテムが見つかりました
</p>
```

---

## 4. モバイル画面での絞り込みUIレイアウト指針

モバイル（幅 360px〜430px）でフィルターバーを設計する際は、次の3つを守ると操作ミスが激減します。

1. **Segmented Control と Filter Chip を同じ行に詰め込まない**
   - 1段目：表示切替や大分類（Segmented Control、幅100%で均等分割）
   - 2段目：詳細条件（横スクロール可能な Filter Chip 行 + 右端にグラデーションフェード）
2. **「条件をクリア」ボタンは選択数が1件以上のときだけ表示する**
   - 常時表示にするとスペースを圧迫しますが、非表示のままでは解除が面倒になります。選択件数バッジと一緒に表示するのが最も親切です。
3. **0件ヒット時のエンプティステートに「条件をリセット」CTAを置く**
   - Filter Chip を掛け合わせすぎて結果が0件になったとき、「条件に一致する項目がありません」だけで終わらせず、ワンタップで初期一覧に戻せるボタンを必ず配置します。

---

## まとめ

- **Segmented Control** は「2〜5個の排他的な単一選択・ビュー切替」に限定し、ネイティブ `radio` ベースで矢印キー操作と読み上げを担保する
- **Filter Chip** は「複数同時ON/OFFできる属性の絞り込み」に使い、`aria-pressed` と非色覚インジケーター（チェックアイコン）をセットで実装する
- 選択肢が6個以上・階層が深い場合は **Select** やボトムシートへ逃がし、選択状態は `URLSearchParams` と同期する

チェックボックス・トグルスイッチ・ラジオボタンを含む選択コントロール全体の設計判断フローは、[選択コントロール設計ガイド（UI/UX Lexicon）](https://uiuxlexicon.com/ja/guides/selection-controls-decision-guide/) にも詳しくまとめています。設計レビューのチェックリストとして活用してみてください。
