---
type: A-knowledge
tower_layer: 2F
status: draft
version: v0.1
date: 2026-03-10
primary_author: AI-CTO
concepts: [FilterBar, フィルターボックス, 共通コンポーネント]
---
# FilterBar - フィルターボックスレイアウト

> **状態**: 実装済み  
> **優先度**: B（中）  
> **作成日**: 2026-03-10  
> **バージョン**: 1.0.0

---

## 概要

一覧画面のフィルターボックス用レイアウトコンポーネント。
**レイアウト・スタイルのみ**を共通化し、フィルタの中身（期間・カテゴリ・検索等）は各システムがスロットで差し込む。

**設計方針**: ドメイン差が大きいため、完全共通化は過剰。`FilterBar` は「flex 横並び + 件数表示 + カード」のレイアウトパターンのみ提供。

---

## 使用システム

| システム | ページ | 用途 | 実装状況 |
|----------|--------|------|---------|
| REDISH_SFA | リード管理 | 期間フィルタ・検索・ドロップダウン | 📋 移行予定 |
| redish_bpm_system | SOP台帳 | 業務カテゴリ・部署・品質評価・検索 | 📋 移行予定 |

---

## コンポーネント設計

### ディレクトリ構成

```
redish_shared_components/src/
├── FilterBar/
│   ├── index.ts        # エクスポート
│   └── FilterBar.tsx   # メインコンポーネント
```

### スロット構成

```
┌─────────────────────────────────────────────────────────────┐
│ [children: フィルタ要素を横並び]  flex-wrap gap-2            │
│ select, input, button 等                                     │
├─────────────────────────────────────────────────────────────┤
│ [resultCount: 件数表示]  text-xs text-gray-500               │
│ 例: "54件表示 / 全54件"                                      │
└─────────────────────────────────────────────────────────────┘
```

---

## 使用方法

### 基本例（BPM 台帳風）

```tsx
import { FilterBar } from 'redish_shared_components'

<FilterBar
  resultCount={items !== null ? `${rows.length}件表示 / 全${items.length}件` : undefined}
>
  <select value={selectedCategory} onChange={...}>...</select>
  <select value={selectedDepartment} onChange={...}>...</select>
  <input type="text" placeholder="タイトル、ID、部署、オーナー" ... />
  <button onClick={handleClear}>フィルタクリア</button>
</FilterBar>
```

### SFA リード管理風（DateRangeFilter 併用）

```tsx
import { FilterBar, DateRangeFilter } from 'redish_shared_components'

<FilterBar resultCount={`全 ${items.length} 件`}>
  <DateRangeFilter defaultPreset="thisMonth" onChange={setDateRange} />
  <input type="text" placeholder="会社名、担当者名、電話番号" ... />
  <select>...</select>
  <select>...</select>
</FilterBar>
```

---

## Props 定義

| Prop | 型 | 必須 | 説明 |
|------|-----|------|------|
| children | ReactNode | ○ | フィルタ要素（select, input, button 等） |
| resultCount | ReactNode | - | 件数表示 |
| card | boolean | - | カードスタイルでラップ（デフォルト: true） |

---

## 技術メモ

- **共通化範囲**: レイアウト（flex, gap, padding）とカード枠のみ
- **フィルタロジック**: 各システムが実装。URL パラメータ同期も各システム責任
- **DateRangeFilter**: 期間フィルタが必要な画面では `FilterBar` の children に配置
