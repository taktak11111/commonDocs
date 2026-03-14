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
concepts: [UI状態永続化, usePersistedState, 共通コンポーネント]
links:
  - type: applies_to
    target: "[[REDISH開発プロトコル]]"
    note: "§4共通コンポーネントのUI状態管理パターン"
---
# UI状態永続化パターン（usePersistedState）

## 目的

- 画面のフィルター/並び順/折りたたみ等の「UI状態」を、ページ移動後も維持する
- 永続化ロジックをページごとに散らさず、共通の仕組みに集約する

## 背景（なぜ必要か）

- Next.js（App Router）ではSSRがあるため、`localStorage` は**サーバー側では参照できない**
- よくある事故：
  - **復元前に保存が走り、デフォルト値で上書き**される
  - 子コンポーネントがマウント時に `onChange(null)` などを呼び、**復元値を上書き**する
  - 候補データ（options）が一時的に空になり、選択状態の「自動補正」が走って**選択が消える**

## 標準方針（SSOT）

- UI状態の永続化は `redish_shared_components` の `usePersistedState` を使う
- **restore完了 → save開始** の順序を強制する（保存は復元完了まで無効）

## 共通Hook（実装）

- 実装場所：`develop/redish_shared_components/src/hooks/usePersistedState.ts`
- export：`redish_shared_components` のルートから import 可能

## 使い方（基本）

```tsx
import { usePersistedState } from 'redish_shared_components'

const { state, setState, isRestored } = usePersistedState(
  'calls.filterStatus',
  'all'
)
```

- `isRestored` が `true` になるまで、Hook内部は保存しません
- `setState` で更新すると、復元完了後に自動保存されます

## 使い方（Dateなどのシリアライズが必要なケース）

```tsx
import { usePersistedState } from 'redish_shared_components'

type DateRangeValue = {
  start: string | null
  end: string | null
  preset: string
} | null

const { state: persisted, setState: setPersisted } = usePersistedState<DateRangeValue>(
  'calls.dateRange',
  null
)
```

- `Date` は JSON にそのまま入れない（文字列化して保存し、復元時に `new Date()` で戻す）

## 実装時チェックリスト（短時間復旧用）

- `key` は画面/機能単位で命名（例：`calls.uiState`）
- 復元完了フラグが無い永続化実装は作らない（Hookに寄せる）
- 候補データが非同期ロードされる場合、候補が空の間に選択を消さない

## 更新履歴

| 日付       | 内容     |
| ---------- | -------- |
| 2026-01-12 | 初版作成 |
