---
type: A-knowledge
tower_layer: 2F
status: draft
version: v0.1
date: 2026-03-01
primary_author: AI-CTO
review_cycle:
  revision: 四半期
  reference: 実装前
knowledge_state: Validated
granularity: Pattern
concepts: [Server-Driven UI, 定義駆動, 共通コンポーネント]
links:
  - type: applies_to
    target: "[[REDISH開発プロトコル]]"
    note: "§4共通コンポーネントの詳細画面パターン"
---
# Server-Driven UI - 詳細画面の定義駆動

> **状態**: 設計完了・実装待ち  
> **優先度**: A（高）  
> **作成日**: 2025-01-08

---

## 概要

詳細画面（詳細パネル）が増え続ける問題に対し、「定義駆動」で構造的に解消する設計パターン。

### 解決する課題

- 詳細画面が増えるたびに、同じUI構造を毎回手作業で実装して工数が増える
- 実装者ごとに構造・用語・入力部品・権限制御の実装が揺れる
- フィールド追加/変更の影響範囲が広く、修正コストが高い

### 核心コンセプト

```
DetailDefinition（定義）→ 汎用レンダラー → 詳細画面
```

- **定義**: セクション/フィールド/順序/表示名/型/権限
- **実装者の責務**: 「定義を描画する」だけに限定
- **メリット**: フィールド追加/変更が「定義変更→動く」に

---

## 適用対象

| システム | 対象画面 | 状態 |
|----------|---------|------|
| REDISH_SFA | DealDetailPanel | 計画中 |
| REDISH_SFA | CallDetailPanel | 計画中 |
| REDISH_SFA | ContractDetailPanel | 計画中 |
| redish_billing_system | 顧客詳細 | 将来検討 |

---

## データ構造

### DetailDefinition（定義）

```typescript
interface DetailDefinition {
  entityKey: string        // 対象エンティティの識別子（deals / calls / contracts）
  title: string            // 画面タイトル
  sections: SectionDefinition[]
}
```

### SectionDefinition（セクション定義）

```typescript
interface SectionDefinition {
  sectionKey: string       // セクション識別子（固定キー）
  title: string            // 表示名
  displayOrder: number     // 並び順
  collapsible: boolean     // 折りたたみ可否
  fields: FieldDefinition[]
}
```

### FieldDefinition（フィールド定義）

```typescript
interface FieldDefinition {
  fieldKey: string         // フィールド識別子（固定キー）
  label: string            // 表示名
  valueType: ValueType     // 表示/入力タイプ
  required: boolean        // 必須
  readonly: boolean        // 編集可否
  displayOrder: number     // 並び順
  dataPath: string         // 値の取得元（データ参照）
  optionsRef?: string      // 選択肢参照
  visibilityRule?: string  // 表示条件（任意）
  permission?: Permission  // 権限制御（任意）
}

type ValueType = 
  | 'TEXT'           // 文字列
  | 'MULTILINE_TEXT' // 長文（メモ等）
  | 'NUMBER'         // 数値
  | 'DATE'           // 日付
  | 'DATETIME'       // 日時
  | 'SELECT'         // 単一選択
  | 'BADGE'          // ステータス表示
  | 'LINK'           // 外部/内部リンク
```

---

## 実装イメージ

### 定義ファイル（例: deals.definition.ts）

```typescript
export const dealDetailDefinition: DetailDefinition = {
  entityKey: 'deals',
  title: '商談詳細',
  sections: [
    {
      sectionKey: 'basicInfo',
      title: '基本情報',
      displayOrder: 1,
      collapsible: false,
      fields: [
        { fieldKey: 'company', label: '会社名', valueType: 'TEXT', ... },
        { fieldKey: 'dealDate', label: '商談日', valueType: 'DATE', ... },
        { fieldKey: 'staff', label: '担当者', valueType: 'SELECT', optionsRef: 'staffOptions', ... },
      ]
    },
    {
      sectionKey: 'status',
      title: 'ステータス',
      displayOrder: 2,
      collapsible: true,
      fields: [
        { fieldKey: 'phase', label: 'フェーズ', valueType: 'BADGE', ... },
        { fieldKey: 'rank', label: '確度', valueType: 'SELECT', ... },
      ]
    }
  ]
}
```

### 汎用レンダラー（DetailPanelRenderer.tsx）

```tsx
interface DetailPanelRendererProps {
  definition: DetailDefinition
  data: Record<string, any>
  mode: 'view' | 'edit'
  onSave?: (data: Record<string, any>) => void
}

export function DetailPanelRenderer({ definition, data, mode, onSave }: DetailPanelRendererProps) {
  return (
    <div className="detail-panel">
      <h2>{definition.title}</h2>
      {definition.sections.map(section => (
        <Section key={section.sectionKey} definition={section} data={data} mode={mode} />
      ))}
    </div>
  )
}
```

---

## 導入手順

1. **対象画面を1つだけ決める**（まずはSFAで最も増えそうな詳細画面）
2. その画面の「セクション」と「フィールド」を棚卸しし、sectionKey / fieldKeyを固定する
3. 定義（DetailDefinition）を作り、画面側は「定義を描画する」責務に寄せる
4. フィールド追加/変更のフローを「定義変更→動く」に揃える

---

## 実装TODO

- [ ] 型定義（types.ts）
- [ ] 汎用セクションコンポーネント
- [ ] 汎用フィールドコンポーネント（valueType別）
- [ ] DetailPanelRenderer
- [ ] 最初の適用（DealDetailPanel推奨）
- [ ] 既存詳細パネルのマイグレーション

---

## 参照

- 正本: [REDISH_SFA 詳細設計書](../../REDISH_SFA/docs/02_詳細設計書/詳細設計書_Server-Driven%20UI_詳細画面の定義駆動.md)
- 背景資料: `vaults sync/Clippings/★★★非常に重要　今後システム開発が増えるにつれて詳細画面を多く作る必要がある。　画面が増え続けるプロダクトの Server-Driven UI という選択.md`
