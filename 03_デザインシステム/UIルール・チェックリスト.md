---
type: A-knowledge
tower_layer: 2F
status: active
version: v1.0
date: 2026-03-08
primary_author: AI-CTO
knowledge_state: Codified
granularity: Procedure
concepts: [共通デザインシステム, UIルール, チェックリスト]
links:
  - type: derives_from
    target: "[[REDISH_SFA/docs/03_ルール・ガイドライン/デザインシステム]]"
    note: "SFAデザインシステムのチェックリストを共通化"
  - type: applies_to
    target: "[[REDISH開発プロトコル_企画書]]"
    note: "プロトコル §デザインシステム の正本"
---

# UIルール・チェックリスト

> **正本**: `00_CommonDocs/03_デザインシステム/UIルール・チェックリスト.md`
> 新しい UI を実装する前・実装後に必ず確認する。

---

## 実装前チェックリスト

### カラー

- [ ] `theme.css` の CSS 変数 or カスタムクラス（`btn-primary` 等）を使うことを確認した
- [ ] ハードコードされた色値（`#00a4c5` 等）を使っていない
- [ ] テキストにプライマリーカラーを使う場合、`--color-primary-700` 以上を使う（コントラスト比 6.5:1 確保）
- [ ] セマンティックカラー（success/warning/error/info）を用途に合った意味で使っている

### タイポグラフィ

- [ ] フォントは `Noto Sans JP` が適用される状態になっている
- [ ] 見出し階層が `text-2xl` → `text-lg` → `text-base` の順に使われている
- [ ] 補足テキストに `text-sm` 以下を使っている

### コンポーネント

- [ ] ボタンは `btn-primary` / `btn-secondary` / `btn-outline` / `btn-danger` の適切なクラスを使っている
- [ ] カードは `card` / `card-hover` クラスを使っている
- [ ] フォームの入力フィールドは `input` クラス、ラベルは `label` クラスを使っている
- [ ] バッジは `badge` + `badge-success` 等を使っている

### レスポンシブ

- [ ] モバイル（0px〜）でレイアウトが崩れない
- [ ] タブレット（`md:` 768px〜）で適切なグリッドに切り替わる
- [ ] デスクトップ（`lg:` 1024px〜）で最適化されている

### アクセシビリティ

- [ ] フォームの `<input>` に対応する `<label>` が紐付いている（`htmlFor` / `id`）
- [ ] ボタンに適切なラベル or `aria-label` がある
- [ ] 必須項目に `required` 属性 or 視覚的な必須マーク（`*`）がある
- [ ] キーボード操作でフォーカスが正しく当たる

---

## 実装後チェックリスト

### ビジュアル確認

- [ ] デザインカンプ（またはコンポーネント仕様）と見た目が一致している
- [ ] ホバー・フォーカス・無効状態のスタイルが適用されている
- [ ] 長いテキストでレイアウトが崩れない

### コード品質

- [ ] ハードコードされたカラーコードがない（Grep で `#00a4c5` 等を検索）
- [ ] インラインスタイル（`style={{}}` にカラー値）がない
- [ ] 未使用のカスタムクラスや `@apply` がない

---

## NG パターン集

### ❌ カラーのハードコード

```tsx
/* NG */
<button className="bg-[#00a4c5] text-white">送信</button>
<div style={{ backgroundColor: '#00a4c5' }}>...</div>

/* OK */
<button className="btn-primary">送信</button>
<div className="bg-[--color-primary-500]">...</div>
```

### ❌ theme.css を直接変更

```css
/* NG: 共通 theme.css を変更してシステム固有カラーを追加 */
@theme {
  --color-rank-a: #10b981;  /* SFA 固有なのに共通に追加 → NG */
}
```

```css
/* OK: 各システムの globals.css に追加 */
.badge-rank-a {
  background-color: #d1fae5;
  color: #065f46;
}
```

### ❌ コントラスト不足のテキスト

```tsx
/* NG: primary-500 は背景に使うと白テキストとのコントラストが不足する場合がある */
<p className="text-[--color-primary-500]">本文テキスト</p>

/* OK: テキストは primary-700 以上を使う */
<p className="text-[--color-primary-700]">本文テキスト</p>
```

---

## theme.css のインポート方法

```css
/* src/app/globals.css */
@import "../../../../00_CommonDocs/03_デザインシステム/theme.css";
@import "tailwindcss";

/* 以下にシステム固有の拡張を追記 */
```

パスは各システムの `globals.css` の位置に合わせて調整すること。

| システム | globals.css の位置 | インポートパス（相対） |
| --- | --- | --- |
| redish_sfa | `src/app/globals.css` | `../../../../00_CommonDocs/03_デザインシステム/theme.css` |
| redish_content_system | `src/app/globals.css` | `../../../../00_CommonDocs/03_デザインシステム/theme.css` |
| redish_csd | `src/app/globals.css` | `../../../../00_CommonDocs/03_デザインシステム/theme.css` |

---

## 更新ルール

- 共通部分を変更する場合は本フォルダ（`03_デザインシステム/`）を更新し、各システム担当者に周知する
- 2システム以上で同じ拡張スタイルが使われたら、共通昇格を検討する
- SFA 側のデザインシステムと四半期ごとに整合性を確認する
