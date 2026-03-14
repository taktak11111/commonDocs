---
type: A-knowledge
tower_layer: 2F
status: active
version: v1.0
date: 2026-03-08
primary_author: AI-CTO
knowledge_state: Codified
granularity: Procedure
concepts: [共通デザインシステム, デザイントークン, theme.css]
links:
  - type: derives_from
    target: "[[REDISH_SFA/docs/03_ルール・ガイドライン/デザインシステム]]"
    note: "SFAデザインシステムから共通部分を昇格"
  - type: applies_to
    target: "[[REDISH開発プロトコル_企画書]]"
    note: "プロトコル §デザインシステム の正本"
---

# REDISH 共通デザインシステム

> **正本**: `00_CommonDocs/03_デザインシステム/`
> SFA デザインシステムをベースに、全システム共通の部分を昇格させたもの。

---

## このフォルダの目的

全システムで一貫したブランド表現を維持するための **共通デザイン定義** を格納する。

| ファイル | 内容 |
|---------|------|
| `theme.css` | Tailwind CSS v4 用 CSS 変数定義（全システムでインポートする） |
| `カラーシステム.md` | 共通カラーの一覧・用途・使用ルール |
| `タイポグラフィ.md` | フォント・サイズ定義 |
| `コンポーネント.md` | 共通コンポーネントのクラス定義 |
| `UIルール・チェックリスト.md` | 実装前チェックリスト |

---

## 各システムでの使い方

### Step 1: theme.css をインポート

```css
/* src/app/globals.css */
@import "../../../../00_CommonDocs/03_デザインシステム/theme.css";
@import "tailwindcss";
```

パスは各システムの `src/app/globals.css` からの相対パスに合わせて調整すること。

### Step 2: CSS 変数で色を指定

```tsx
/* ✅ CSS 変数を使う（Tailwind v4 形式） */
<button className="bg-[--color-primary-600] text-white">送信</button>

/* ✅ カスタムクラスを使う（theme.css で定義済み） */
<button className="btn-primary">送信</button>

/* ❌ ハードコード禁止 */
<button className="bg-[#00a4c5] text-white">送信</button>
```

### Step 3: システム固有の拡張

共通定義で足りない場合は、各システムの `tailwind.config.ts` または `globals.css` に差分を追記する。
**共通 theme.css は上書きしない。**

---

## 共通 vs システム固有 の境界

| 区分 | 内容 | 定義場所 |
|------|------|---------|
| **共通** | ブランドカラー（primary）・ニュートラル・セマンティック・タイポグラフィ・基本コンポーネント | 本フォルダ |
| **システム固有** | 業務固有カラー（SFA確度ランク等）・ドメイン特有コンポーネント | 各システム |

---

## 更新ルール

- 共通部分を変更する場合は本フォルダを更新し、各システムに周知する
- 「2システム以上で同じ拡張カラーが使われた」時点で共通昇格を検討する
- SFA 側のデザインシステムと定期的に整合性を確認する（四半期）
