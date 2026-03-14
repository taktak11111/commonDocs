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
knowledge_state: Codified
granularity: Pattern
concepts: [DateRangeFilter, 期間フィルター, 共通コンポーネント]
links:
  - type: applies_to
    target: "[[REDISH開発プロトコル]]"
    note: "§4共通コンポーネントの期間フィルター"
---
# DateRangeFilter - 期間フィルターコンポーネント

> **状態**: 実装済み  
> **優先度**: A（高）  
> **作成日**: 2025-01-08  
> **実装日**: 2026-01-10  
> **バージョン**: 1.0.0

---

## 概要

分析ページや一覧ページで使用する期間フィルターの共通コンポーネント。
プリセット期間（本日/今週/今月/前月/今年度）とカスタム期間選択を提供する。

---

## 使用システム

| システム | ページ | 用途 | 実装状況 |
|----------|--------|------|---------|
| REDISH_SFA | リード連携分析 | 連携期間フィルタ | ✅ 実装済み |
| REDISH_SFA | 売上・成約分析 | 分析期間フィルタ | ✅ 実装済み |
| REDISH_SFA | 架電分析 | 分析期間フィルタ | ✅ 実装済み |
| REDISH_SFA | 商談分析 | 分析期間フィルタ | ✅ 実装済み |
| REDISH_SFA | 架電プロセス分析 | 分析期間フィルタ | ✅ 実装済み |
| REDISH_SFA | 商談プロセス分析 | 分析期間フィルタ | ✅ 実装済み |
| REDISH_SFA | リード管理 | 一覧フィルタ | ✅ 実装済み |
| REDISH_SFA | 架電管理 | 一覧フィルタ | ✅ 実装済み |
| REDISH_SFA | 商談管理 | 一覧フィルタ | ✅ 実装済み |
| REDISH_SFA | 契約管理 | 一覧フィルタ | ✅ 実装済み |
| REDISH_SFA | フィールド分析 | 分析期間フィルタ | ✅ 実装済み |
| redish_billing_system | 請求一覧 | 期間フィルタ | 📋 予定 |

---

## コンポーネント設計

### ディレクトリ構成

共通コンポーネントは `redish_shared_components` パッケージとして管理されています。

```
develop/
├── redish_shared_components/          # 共通コンポーネントパッケージ
│   ├── package.json
│   ├── tsconfig.json
│   ├── src/
│   │   ├── DateRangeFilter/
│   │   │   ├── index.ts              # エクスポート
│   │   │   ├── DateRangeFilter.tsx   # メインコンポーネント
│   │   │   ├── presets.ts            # プリセット定義・計算ロジック
│   │   │   └── types.ts              # 型定義
│   │   └── index.ts                  # パッケージエントリーポイント
│   └── dist/                         # ビルド成果物（型定義用）
│
└── [各システム]/
    └── frontend/
        └── package.json              # redish_shared_components を依存に追加
```

### インストール方法

#### 1. package.json に依存を追加

各システムの `frontend/package.json` に以下を追加：

```json
{
  "dependencies": {
    "redish_shared_components": "file:../../redish_shared_components"
  }
}
```

**注意**: npm workspace を使用する場合は `"workspace:*"` も使用可能ですが、現在は相対パス方式（`file:../../redish_shared_components`）を使用しています。

#### 2. npm install を実行

```bash
cd [システム名]/frontend
npm install
```

#### 3. Next.js での設定（Next.js を使用する場合）

`next.config.js` に以下を追加：

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  transpilePackages: ['redish_shared_components'],
  // ... その他の設定
}

module.exports = nextConfig
```

**重要**: `transpilePackages` を設定することで、Next.js が TypeScript ソースファイルを直接トランスパイルします。

### Props定義

```typescript
interface DateRangeFilterProps {
  /** デフォルトで選択されるプリセット */
  defaultPreset?: PresetKey
  
  /** 表示するプリセット（省略時は全て表示） */
  presets?: PresetKey[]
  
  /** カスタム期間入力を表示するか */
  showCustomRange?: boolean
  
  /** 会計年度の開始月（1-12、日本は4） */
  fiscalYearStart?: number
  
  /** 期間変更時のコールバック */
  onChange: (range: DateRange) => void
  
  /** ローディング状態（外部から制御） */
  disabled?: boolean
}

type PresetKey = 'today' | 'thisWeek' | 'thisMonth' | 'lastMonth' | 'fiscalYear'

interface DateRange {
  start: Date
  end: Date
  preset: PresetKey | 'custom'
}
```

### 使用方法

#### 基本的な使用例

```tsx
'use client'

import { useState } from 'react'
import { DateRangeFilter, DateRange } from 'redish_shared_components'

export default function AnalysisPage() {
  const [dateRange, setDateRange] = useState<DateRange | null>(null)

  return (
    <div>
      <DateRangeFilter
        defaultPreset="thisMonth"
        presets={['today', 'thisWeek', 'thisMonth', 'lastMonth', 'fiscalYear']}
        showCustomRange={true}
        fiscalYearStart={4}
        onChange={setDateRange}
      />
      
      {/* dateRange を使用してデータ取得 */}
      {dateRange && (
        <div>
          <p>開始日: {dateRange.start.toLocaleDateString()}</p>
          <p>終了日: {dateRange.end.toLocaleDateString()}</p>
        </div>
      )}
    </div>
  )
}
```

#### React Query との組み合わせ例

```tsx
'use client'

import { useState } from 'react'
import { useQuery } from '@tanstack/react-query'
import { format } from 'date-fns'
import { DateRangeFilter, DateRange } from 'redish_shared_components'

export default function AnalysisPage() {
  const [dateRange, setDateRange] = useState<DateRange | null>(null)

  const { data, isLoading } = useQuery({
    queryKey: ['analysis', dateRange?.start, dateRange?.end],
    queryFn: async () => {
      if (!dateRange) return null
      
      const params = new URLSearchParams()
      params.set('start', format(dateRange.start, 'yyyy-MM-dd'))
      params.set('end', format(dateRange.end, 'yyyy-MM-dd'))
      
      const response = await fetch(`/api/analysis?${params}`)
      if (!response.ok) throw new Error('Failed to fetch')
      return response.json()
    },
    enabled: !!dateRange
  })

  return (
    <div>
      <DateRangeFilter
        defaultPreset="thisMonth"
        onChange={setDateRange}
        disabled={isLoading}
      />
      
      {isLoading && <p>読み込み中...</p>}
      {data && <div>{/* データ表示 */}</div>}
    </div>
  )
}
```

#### カスタム期間を無効にする例

```tsx
<DateRangeFilter
  defaultPreset="thisMonth"
  presets={['thisMonth', 'lastMonth', 'fiscalYear']}
  showCustomRange={false}  // カスタム期間を非表示
  fiscalYearStart={4}
  onChange={setDateRange}
/>
```

---

## プリセット定義

| キー | 表示名 | 期間計算 |
|------|--------|---------|
| `today` | 本日 | 当日 00:00:00 〜 23:59:59 |
| `thisWeek` | 今週 | 今週月曜 〜 今週日曜 |
| `thisMonth` | 今月 | 当月1日 〜 当月末日 |
| `lastMonth` | 前月 | 前月1日 〜 前月末日 |
| `fiscalYear` | 今年度 | fiscalYearStart月1日 〜 翌年(fiscalYearStart-1)月末日 |

---

## UI仕様

### デスクトップ表示

```
[本日] [今週] [今月●] [前月] [今年度]   📅 2025/01/01 〜 2025/01/07
                  ↑ アクティブ                    ↑ カスタム期間（クリックで展開）
```

### カスタム期間展開時

```
┌─────────────────────────────────────────┐
│ 📅 カスタム期間                         │
│ ┌───────────────┐  ┌───────────────┐   │
│ │ 開始日        │  │ 終了日        │   │
│ │ 2024/12/01   │  │ 2025/01/07   │   │
│ └───────────────┘  └───────────────┘   │
│                           [適用]       │
└─────────────────────────────────────────┘
```

---

## スタイルガイド

### アクティブ状態
```css
bg-[#0083a0] text-white shadow-sm
```

### 非アクティブ状態
```css
bg-white text-gray-600 border border-gray-200 hover:bg-gray-50
```

### ブランドカラー
- プライマリ: `#0083a0`（REDISHターコイズブルー）

---

## 実装状況

- [x] 型定義（types.ts）
- [x] プリセット計算ロジック（presets.ts）
- [x] UIコンポーネント（DateRangeFilter.tsx）
- [x] 共通コンポーネントパッケージ化（redish_shared_components）
- [x] SFA全ページへの適用（10ページ）
- [x] Next.js 設定（transpilePackages）

## 開発・メンテナンス

### 開発環境でのビルド

共通コンポーネントパッケージを変更した場合、ビルドは不要です（Next.js が自動的にトランスパイルします）。ただし、型定義を確認する場合は以下を実行：

```bash
cd develop/redish_shared_components
npm run build
```

### 新規システムへの追加手順

1. 対象システムの `frontend/package.json` に依存を追加
2. `npm install` を実行
3. Next.js を使用する場合、`next.config.js` に `transpilePackages` を追加
4. コンポーネントを import して使用

### トラブルシューティング

#### エラー: `Cannot find module 'redish_shared_components'`

- `npm install` が実行されているか確認
- `package.json` の依存関係が正しいか確認
- `node_modules` を削除して再インストール: `rm -rf node_modules && npm install`

#### エラー: `Module not found` または型エラー

- Next.js を使用する場合、`next.config.js` に `transpilePackages: ['redish_shared_components']` が設定されているか確認
- 開発サーバーを再起動

---

## 技術詳細

### 依存関係

- **React**: ^18.3.1（peer dependency）
- **date-fns**: ^4.1.0（日付フォーマット用）

### パッケージ情報

- **パッケージ名**: `redish_shared_components`
- **バージョン**: 1.0.0
- **エントリーポイント**: `./src/index.ts`
- **型定義**: `./src/index.ts`（TypeScript ソースファイル）

### ファイル構成の詳細

| ファイル | 役割 |
|---------|------|
| `DateRangeFilter.tsx` | メインコンポーネント（UI実装） |
| `types.ts` | TypeScript 型定義（Props、DateRange、PresetKey等） |
| `presets.ts` | プリセット期間の計算ロジック（本日、今週、今月等） |
| `index.ts` | コンポーネントと型のエクスポート |

## 参照

- **実装場所**: `develop/redish_shared_components/src/DateRangeFilter/`
- **使用例**: `develop/REDISH_SFA/frontend/src/app/(auth)/analysis/leads/page.tsx`
- **共通コンポーネント管理**: `develop/00_CommonDocs/README.md`
- **デザインシステム**: `REDISH_SFA/docs/04_ルール・ガイドライン/デザインシステム.md`

## 更新履歴

- **2026-01-10**: 共通コンポーネントパッケージ化、SFA全ページへの適用完了
- **2025-01-08**: 設計書作成
