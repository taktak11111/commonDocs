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
concepts: [DataTable, 共通コンポーネント, テーブル設計]
links:
  - type: applies_to
    target: "[[REDISH開発プロトコル]]"
    note: "§4共通コンポーネントのDataTable実装"
---
# DataTable 共通コンポーネント化 - 実装手順

> **作成日**: 2026-01-10  
> **優先度**: A（高）  
> **状態**: 計画中

---

## 📋 実装手順概要

DataTable の共通コンポーネント化は、以下の段階で進めます：

1. **Phase 1: 設計・仕様確定**
2. **Phase 2: 基本実装（最小限の機能）**
3. **Phase 3: 既存ページへの段階的適用**
4. **Phase 4: 機能拡張（カラムリサイズ・合計行・フィルタ等）**

---

## Phase 1: 設計・仕様確定

### 1.1 既存実装の分析

#### 表の使用状況（2026-01-10時点）

**REDISH_SFA システム**:
- **ファイル数**: 12ファイル
- **表の数**: 17個
  - `analysis/leads/page.tsx`: 2個（ソース別分析テーブル、最新連携リード一覧）
  - `settings/page.tsx`: 5個（複数の設定テーブル）
  - `analysis/field/page.tsx`: 1個
  - `leads/page.tsx`: 1個（リード一覧）
  - `calls/page.tsx`: 1個（架電一覧）
  - `deals/page.tsx`: 1個（商談一覧）
  - `contracts/page.tsx`: 1個（契約一覧）
  - `analysis/calls-process/page.tsx`: 1個
  - `analysis/sales/page.tsx`: 1個
  - `analysis/deals-process/page.tsx`: 1個
  - `analysis/calls/page.tsx`: 1個
  - `manual/page.tsx`: 1個

**redish_billing_system（請求システム）**:
- **ファイル数**: 25ファイル
- **表の数**: 33個
  - `settings/page.tsx`: 3個
  - `billing/corporate/page.tsx`: 3個
  - `customers/[customer_id]/page.tsx`: 4個
  - `gmo/page.tsx`: 2個
  - その他各ページ: 1個ずつ（請求、入金、消込、返金、特殊支払い等）

**redish_bpm_system（BPMシステム）**:
- **ファイル数**: 1ファイル
- **表の数**: 1個
  - `manuals/page.tsx`: 1個

**全システム合計**:
- **ファイル数**: 38ファイル
- **表の数**: 51個
  - REDISH_SFA: 17個（33%）
  - redish_billing_system: 33個（65%）
  - redish_bpm_system: 1個（2%）

#### 確認すべきポイント

- [ ] 既存の表構造を確認（SFA: 12ファイル、17個の表）
- [ ] 共通パターンの抽出（ヘッダー、セル、スタイル）
- [ ] バリエーションの把握（固定ヘッダー、ローディング、空データ等）
- [ ] 他のシステム（請求システム、BPMシステム等）での使用状況確認

#### 既存実装の共通パターン

```tsx
// 共通パターン1: 基本テーブル
<table className="min-w-full divide-y divide-gray-200">
  <thead className="bg-gray-50">
    <tr>
      <th className="px-6 py-3 text-center text-xs font-medium text-gray-500 uppercase">
        ヘッダー
      </th>
    </tr>
  </thead>
  <tbody className="bg-white divide-y divide-gray-200">
    <tr>
      <td className="px-6 py-4 whitespace-nowrap text-sm text-gray-900">
        データ
      </td>
    </tr>
  </tbody>
</table>

// 共通パターン2: 固定ヘッダー（スクロール可能）
<table className="min-w-full divide-y divide-gray-200">
  <thead className="bg-gray-50 sticky top-0">
    {/* ... */}
  </thead>
</table>

// 共通パターン3: ローディング状態
{isLoading ? (
  <tr><td colSpan={6} className="px-6 py-4 animate-pulse">
    <div className="h-4 bg-gray-100 rounded"></div>
  </td></tr>
) : (
  // データ行
)}

// 共通パターン4: 空データ状態
{data.length === 0 ? (
  <tr>
    <td colSpan={6} className="px-6 py-12 text-center text-sm text-gray-500">
      該当するデータがありません
    </td>
  </tr>
) : (
  // データ行
)}
```

### 1.2 リード管理・架電管理・商談管理・契約管理の表の比較分析

#### 4つの一覧ページの表の比較（2026-01-10時点）

| 項目 | リード管理 | 架電管理 | 商談管理 | 契約管理 |
|------|:---------|:---------|:---------|:---------|
| **カラム数** | 14カラム | 10カラム | 9カラム | 8カラム |
| **カラムリサイズ** | ✅ あり | ✅ あり | ✅ あり | ✅ あり |
| **カラム間の区切り線** | ✅ あり | ✅ あり | ✅ あり | ✅ あり |
| **行クリック** | ✅ あり | ✅ あり | ✅ あり | ✅ あり |
| **カスタムレンダリング** | バッジ（リードソース、ステータス） | バッジ（リードソース） | バッジ（リードソース、ランク） | バッジ（リードソース） |
| **スタイル（ヘッダー）** | `bg-gray-100`, `px-4 py-3` | `bg-gray-100`, `px-4 py-3` | `bg-gray-100`, `px-4 py-3` | `bg-gray-100`, `px-4 py-3` |
| **スタイル（セル）** | `px-4 py-4` | `px-4 py-4` | `px-4 py-4` | `px-4 py-4` |
| **固定幅管理** | ✅ あり | ✅ あり | ✅ あり | ✅ あり |

#### カラム定義の違い

**リード管理（14カラム）**:
1. リードID
2. 連携日
3. リードソース（バッジ）
4. 会社名
5. 氏名
6. ふりがな
7. 業種
8. 電話番号
9. メール
10. 住所/エリア
11. 開業時期
12. 連絡希望日時
13. 連携元備考
14. ステータス（バッジ）

**架電管理（10カラム）**:
1. 連携日
2. リードソース（バッジ）
3. 会社名
4. 氏名
5. ふりがな
6. 業種
7. 電話番号
8. 開業時期
9. 連絡希望日時
10. 連携元備考

**商談管理（9カラム）**:
1. 商談ID
2. サービス
3. リードソース（バッジ）
4. 連携日
5. 氏名
6. 担当IS
7. アポイント獲得日
8. 商談セットアップ日
9. 商談時間

**契約管理（8カラム）**:
1. 商談ID
2. サービス
3. リードソース（バッジ）
4. 会社名
5. 氏名
6. 担当
7. 契約実行日
8. 結果日

#### 共通点

**✅ 全ページで共通**:
1. **カラムリサイズ機能**: すべてのページで実装済み
2. **カラム間の区切り線**: `border-r border-gray-400` がすべてのカラム間に適用
3. **固定幅管理**: `columnWidths` stateで各カラムの幅を管理
4. **スタイル**: `bg-gray-100`（ヘッダー）、`px-4 py-3`（ヘッダー）、`px-4 py-4`（セル）
5. **行クリック機能**: すべてのページで詳細パネルを開く
6. **カスタムレンダリング**: バッジ表示（リードソース、ステータス等）

#### 違い

**カラム数の違い**:
- リード管理: 14カラム（最多）
- 架電管理: 10カラム
- 商談管理: 9カラム
- 契約管理: 8カラム（最少）

**カラム内容の違い**:
- リード管理: リード固有の情報（リードID、メール、住所等）
- 架電管理: リード管理から一部カラムを削除（リードID、メール、住所、ステータスなし）
- 商談管理: 商談固有の情報（商談ID、サービス、アポイント獲得日、商談セットアップ日等）
- 契約管理: 契約固有の情報（商談ID、契約実行日、結果日等）

**カスタムレンダリングの違い**:
- リード管理: リードソースバッジ、ステータスバッジ
- 架電管理: リードソースバッジのみ
- 商談管理: リードソースバッジ、ランクバッジ
- 契約管理: リードソースバッジのみ

#### 結論

**✅ 4つのページの表はほぼ同じ構造**:
- カラムリサイズ、カラム間の区切り線、固定幅管理、スタイルがすべて共通
- 違いは**カラム数とカラム内容のみ**

**✅ リード管理ページをベースにする根拠**:
- 最も多くのカラム（14カラム）を持つため、柔軟性が高い
- 他のページはリード管理のカラムの一部を使用している
- すべての機能（カラムリサイズ、カラム間の区切り線等）が実装済み

**⚠️ 注意点**:
- カラムリサイズ機能は4つのページすべてで必要（Phase 4で実装する根拠が強い）
- カラム間の区切り線も4つのページすべてで必要（Phase 4で実装する根拠が強い）

#### ベース化の可否とデメリット分析

**✅ 可能**: リード管理ページの表をベースにすることは可能です。

**⚠️ デメリット・支障**:

1. **過剰な機能のリスク**
   - **カラムリサイズ**: 51個の表のうち、必要なのは一部のみ（リード管理、架電管理等の一覧ページ、約10-15個）
   - **複雑性の増加**: カラムリサイズ機能は実装が複雑（state管理、イベントハンドリング、グローバルイベントリスナー）
   - **パフォーマンス**: 不要な表でもオーバーヘッドが発生する可能性

2. **スタイルの不統一**
   - リード管理: `bg-gray-100`, `px-4`
   - 分析ページ: `bg-gray-50`, `px-6`
   - 統一が必要だが、どちらをデフォルトにするか判断が必要

3. **合計行の対応**
   - 分析ページには合計行があるが、リード管理にはない
   - 合計行をオプション機能として実装する必要がある

4. **カラム数の違い**
   - リード管理: 14カラム（非常に多い）
   - 分析ページ: 3-6カラム（少ない）
   - シンプルな表でも複雑な実装を引きずる可能性

#### 推奨アプローチ

**段階的実装（Phase 2 → Phase 4）**:

1. **Phase 2（基本実装）**: リード管理ページの**基本構造**をベースにする
   - ✅ カラム定義による柔軟な表示
   - ✅ カスタムレンダリング（render関数）
   - ✅ 行クリック機能
   - ✅ ローディング・空データ状態
   - ❌ カラムリサイズは含めない（Phase 4でオプション機能として追加）

2. **Phase 4（機能拡張）**: カラムリサイズをオプション機能として追加
   - `resizable?: boolean` プロップで有効化
   - 必要な表のみで使用

3. **スタイルの統一**:
   - デフォルト: `bg-gray-50`, `px-6`（分析ページのスタイルをベース）
   - オプション: `headerBgColor`, `cellPadding` 等でカスタマイズ可能に

#### リード管理ページをベースにする場合の設計方針

**採用する要素**:
- ✅ カラム定義の柔軟性（key, label, align, render, width）
- ✅ カスタムレンダリング（バッジ、リンク等）
- ✅ 行クリック機能
- ✅ 固定幅管理（width プロップ）

**Phase 4で追加する要素**:
- ⏳ カラムリサイズ（オプション）
- ⏳ 合計行（オプション）
- ⏳ カラム間の区切り線（オプション）

**スタイルの統一**:
- デフォルト: 分析ページのスタイル（`bg-gray-50`, `px-6`）
- カスタマイズ: Propsで変更可能

### 1.3 設計書の作成

`00_CommonDocs/01_共通コンポーネント設計/DataTable.md` を作成し、以下を定義：

- [ ] Props定義（カラム定義、データ、状態管理等）
- [ ] 型定義（Column, DataTableProps等）
- [ ] 使用例（基本、カスタムレンダリング、行クリック）
- [ ] スタイルガイド（デフォルトスタイル、カスタマイズ方法）
- [ ] Phase 4で追加予定の機能（カラムリサイズ、合計行等）

---

## Phase 2: 基本実装（最小限の機能）

### 2.1 ディレクトリ構成の作成

```bash
cd develop/redish_shared_components/src
mkdir DataTable
cd DataTable
```

作成するファイル：
- `types.ts` - 型定義
- `DataTable.tsx` - メインコンポーネント
- `index.ts` - エクスポート

### 2.2 型定義の実装

`types.ts` に以下を定義：

```typescript
export type ColumnAlign = 'left' | 'center' | 'right'

export interface Column<T = any> {
  /** カラムキー（データのプロパティ名） */
  key: string
  
  /** ヘッダー表示名 */
  label: string
  
  /** 配置（left/center/right） */
  align?: ColumnAlign
  
  /** カスタムレンダリング関数 */
  render?: (value: any, row: T, index: number) => React.ReactNode
  
  /** 幅（CSS値、例: "200px"） */
  width?: string
  
  /** ソート可能か */
  sortable?: boolean
}

export interface DataTableProps<T = any> {
  /** カラム定義 */
  columns: Column<T>[]
  
  /** データ配列 */
  data: T[]
  
  /** ローディング状態 */
  isLoading?: boolean
  
  /** 空データ時のメッセージ */
  emptyMessage?: string
  
  /** 固定ヘッダー（スクロール可能なテーブル） */
  stickyHeader?: boolean
  
  /** 行クリック時のハンドラ */
  onRowClick?: (row: T, index: number) => void
  
  /** カスタムクラス名 */
  className?: string
}
```

### 2.3 基本コンポーネントの実装

**設計方針**: リード管理ページの基本構造をベースに、シンプルな表にも対応できる柔軟な実装

#### 2.3.x ソート機能（必須条件）

**要件（共通コンポーネントの条件）**:
- すべてのカラムに **ソートアイコン（上下矢印）** を表示
- どのカラムでも **昇順 / 降順** の切り替えが可能

**実装方針**:
- デフォルトはクライアントサイドソート（`data`配列を並び替え）
- 表示がバッジ等の場合でも対応できるよう、カラム定義に `sortValue`（並び替え用の値取得）を用意
- 将来、APIでのサーバーソートが必要になった場合に備え、`sort` / `onSortChange` の制御も可能にする

`DataTable.tsx` に以下を実装：

```tsx
'use client'

import { Column, DataTableProps } from './types'

export function DataTable<T = any>({
  columns,
  data,
  isLoading = false,
  emptyMessage = '該当するデータがありません',
  stickyHeader = false,
  onRowClick,
  className = ''
}: DataTableProps<T>) {
  return (
    <div className={`overflow-x-auto ${className}`}>
      <table className="min-w-full divide-y divide-gray-200">
        <thead className={`bg-gray-50 ${stickyHeader ? 'sticky top-0' : ''}`}>
          <tr>
            {columns.map((column) => (
              <th
                key={column.key}
                className={`px-6 py-3 text-${column.align || 'center'} text-xs font-medium text-gray-500 uppercase tracking-wider`}
                style={column.width ? { width: column.width, minWidth: column.width } : undefined}
              >
                {column.label}
              </th>
            ))}
          </tr>
        </thead>
        <tbody className="bg-white divide-y divide-gray-200">
          {isLoading ? (
            <tr>
              <td colSpan={columns.length} className="px-6 py-4">
                <div className="h-4 bg-gray-100 rounded animate-pulse"></div>
              </td>
            </tr>
          ) : data.length === 0 ? (
            <tr>
              <td colSpan={columns.length} className="px-6 py-12 text-center text-sm text-gray-500">
                {emptyMessage}
              </td>
            </tr>
          ) : (
            data.map((row, rowIndex) => (
              <tr
                key={rowIndex}
                onClick={() => onRowClick?.(row, rowIndex)}
                className={onRowClick ? 'hover:bg-gray-50 cursor-pointer transition-colors' : ''}
              >
                {columns.map((column) => (
                  <td
                    key={column.key}
                    className={`px-6 py-4 whitespace-nowrap text-sm text-${column.align || 'left'} text-gray-900`}
                    style={column.width ? { width: column.width, minWidth: column.width } : undefined}
                  >
                    {column.render
                      ? column.render(row[column.key], row, rowIndex)
                      : String(row[column.key] ?? '-')}
                  </td>
                ))}
              </tr>
            ))
          )}
        </tbody>
      </table>
    </div>
  )
}
```

**リード管理・架電管理・商談管理・契約管理との違い**:
- デフォルトスタイル: `bg-gray-50`, `px-6`（分析ページのスタイルを採用）
  - **注意**: 一覧ページ（リード/架電/商談/契約管理）は `bg-gray-100`, `px-4` を使用
  - **解決策**: Phase 4で `variant` プロップを追加し、「compact」（`px-4`, `bg-gray-100`）を選択可能に
- カラムリサイズ: Phase 2では含めない（Phase 4でオプション機能として追加）
  - **根拠**: 4つの一覧ページすべてで必要だが、分析ページでは不要
- カラム間の区切り線: Phase 2では含めない（Phase 4でオプション機能として追加）
  - **根拠**: 4つの一覧ページすべてで必要だが、分析ページでは不要

### 2.4 エクスポートの追加

`index.ts`:
```typescript
export { DataTable } from './DataTable'
export type { Column, DataTableProps, ColumnAlign } from './types'
```

`redish_shared_components/src/index.ts` に追加:
```typescript
export { DataTable } from './DataTable'
export type { Column, DataTableProps, ColumnAlign } from './DataTable'
```

### 2.5 ビルド確認

```bash
cd develop/redish_shared_components
npm run build
```

---

## Phase 3: 既存ページへの段階的適用

### 3.1 適用対象の優先順位

**REDISH_SFA システム（17個の表）**:

1. **優先度1**: シンプルな表（分析ページのソース別分析テーブル等）
   - `analysis/leads/page.tsx`: ソース別分析テーブル（1個目）
   - `analysis/sales/page.tsx`: 分析テーブル
   - `analysis/calls/page.tsx`: 分析テーブル
   - `analysis/deals-process/page.tsx`: 分析テーブル
   - `analysis/calls-process/page.tsx`: 分析テーブル
   - `analysis/field/page.tsx`: 分析テーブル
   - **合計**: 約6個

2. **優先度2**: 一覧ページ（リード管理、架電管理等）
   - `leads/page.tsx`: リード一覧（1個）
   - `calls/page.tsx`: 架電一覧（1個）
   - `deals/page.tsx`: 商談一覧（1個）
   - `contracts/page.tsx`: 契約一覧（1個）
   - `analysis/leads/page.tsx`: 最新連携リード一覧（2個目）
   - **合計**: 約5個

3. **優先度3**: 複雑な表（カスタムレンダリングが多い表、設定ページ等）
   - `settings/page.tsx`: 設定テーブル（5個）
   - `manual/page.tsx`: マニュアルテーブル（1個）
   - **合計**: 約6個

**redish_billing_system（請求システム）**: 33個の表
- 優先度1: 分析・一覧テーブル（約15個）
- 優先度2: 詳細・設定テーブル（約18個）

**redish_bpm_system（BPMシステム）**: 1個の表
- `manuals/page.tsx`: マニュアルテーブル（1個）

**全システム合計**: 51個の表

### 3.2 適用手順（1ページずつ）

#### ステップ1: import の追加

```typescript
import { DataTable, Column } from 'redish_shared_components'
```

#### ステップ2: カラム定義の作成

```typescript
const columns: Column<Lead>[] = [
  {
    key: 'lead_id',
    label: 'リードID',
    align: 'center'
  },
  {
    key: 'company_name',
    label: '会社名',
    align: 'left'
  },
  {
    key: 'status',
    label: '状態',
    align: 'center',
    render: (value) => (
      <span className="inline-flex items-center px-2 py-0.5 rounded text-xs font-medium bg-gray-100 text-gray-800">
        {value}
      </span>
    )
  }
]
```

#### ステップ3: 既存の表を置き換え

```tsx
// 置き換え前
<table className="min-w-full divide-y divide-gray-200">
  <thead className="bg-gray-50">
    {/* ... */}
  </thead>
  <tbody>
    {/* ... */}
  </tbody>
</table>

// 置き換え後
<DataTable
  columns={columns}
  data={leads}
  isLoading={isLoading}
  emptyMessage="リードがありません"
/>
```

#### ステップ4: 動作確認

- [ ] 表示が正しいか
- [ ] ローディング状態が正しく表示されるか
- [ ] 空データ時のメッセージが表示されるか
- [ ] スタイルが統一されているか

### 3.3 適用チェックリスト（ページごと）

- [ ] import を追加
- [ ] カラム定義を作成
- [ ] 既存の表を DataTable に置き換え
- [ ] 型チェック: `npx tsc --noEmit`
- [ ] ブラウザで動作確認
- [ ] ローディング・空データ状態を確認
- [ ] Git commit

---

## Phase 4: 機能拡張（オプション）

### 4.1 カラムリサイズ機能（リード管理ページの機能を追加）

**使用場面**: 一覧ページ（リード管理、架電管理等）で、ユーザーがカラム幅を調整したい場合

```typescript
interface DataTableProps {
  // ... 既存のProps
  /** カラムリサイズを有効にするか */
  resizable?: boolean
  
  /** カラム幅の初期値（resizable=trueの場合） */
  defaultColumnWidths?: Record<string, number>
  
  /** カラム幅変更時のコールバック */
  onColumnWidthChange?: (widths: Record<string, number>) => void
}
```

**実装のポイント**:
- `useState` でカラム幅を管理
- `onMouseDown`, `onMouseMove`, `onMouseUp` でリサイズ処理
- グローバルイベントリスナーを使用（`window.addEventListener`）
- リサイズ中は `document.body.style.cursor = 'col-resize'` を設定

**使用例**:
```tsx
<DataTable
  columns={columns}
  data={leads}
  resizable={true}
  defaultColumnWidths={{
    leadId: 100,
    companyName: 200,
    // ...
  }}
  onColumnWidthChange={(widths) => {
    // ローカルストレージに保存等
  }}
/>
```

### 4.2 合計行機能（分析ページの機能を追加）

**使用場面**: 分析ページで合計行を表示する場合

```typescript
interface DataTableProps {
  // ... 既存のProps
  /** 合計行のデータ */
  summaryRow?: T
  
  /** 合計行のカスタムレンダリング */
  renderSummaryCell?: (column: Column<T>, summaryRow: T) => React.ReactNode
}
```

**実装例**:
```tsx
<DataTable
  columns={columns}
  data={sourcePerformance}
  summaryRow={{
    name: '合計',
    total: summary.totalLinked,
    deals: summary.totalDeals,
    // ...
  }}
  renderSummaryCell={(column, summaryRow) => {
    // 合計行の特別なスタイルを適用
    return <span className="font-semibold">{summaryRow[column.key]}</span>
  }}
/>
```

### 4.3 カラム間の区切り線（4つの一覧ページ共通の機能を追加）

**使用場面**: 一覧ページ（リード管理、架電管理、商談管理、契約管理）で、カラム間の区切り線を表示する場合

```typescript
interface DataTableProps {
  // ... 既存のProps
  /** カラム間に区切り線を表示するか */
  showColumnBorders?: boolean
}
```

**実装のポイント**:
- 各 `<th>` と `<td>` に `border-r border-gray-400` クラスを追加
- 最後のカラムには区切り線を表示しない

**使用例**:
```tsx
<DataTable
  columns={columns}
  data={leads}
  showColumnBorders={true}  // カラム間の区切り線を表示
/>
```

### 4.4 スタイルバリアント（一覧ページ用のコンパクトスタイル）

**使用場面**: 一覧ページ（リード管理、架電管理、商談管理、契約管理）で、コンパクトなスタイルを使用する場合

```typescript
interface DataTableProps {
  // ... 既存のProps
  /** スタイルバリアント */
  variant?: 'default' | 'compact'
}
```

**バリアントの違い**:
- `default`: `bg-gray-50`（ヘッダー）、`px-6 py-3`（ヘッダー）、`px-6 py-4`（セル） - 分析ページ用
- `compact`: `bg-gray-100`（ヘッダー）、`px-4 py-3`（ヘッダー）、`px-4 py-4`（セル） - 一覧ページ用

**使用例**:
```tsx
<DataTable
  columns={columns}
  data={leads}
  variant="compact"  // 一覧ページ用のコンパクトスタイル
  showColumnBorders={true}
  resizable={true}
/>
```

### 4.5 ソート機能（必須機能としてPhase 2で実装）

```typescript
interface DataTableProps {
  // ... 既存のProps
  sortable?: boolean
  defaultSort?: { key: string; direction: 'asc' | 'desc' }
  onSort?: (key: string, direction: 'asc' | 'desc') => void
}
```

#### ソートとカラムリサイズの干渉防止（必須）

- ソートのクリック領域は **列名テキスト（button）に限定**する（`th` 全体に `onClick` を付けない）
- カラムリサイズ用のハンドル領域（右端のドラッグ）は、ソートのクリック領域と **重ならない配置**にする
- これにより「幅調整しようとして誤ソート」のストレスを防げる（特にタッチパッド環境）

#### 列の表示/非表示（個人カスタマイズ）

- 目的: 架電時など、担当者ごとに「必要な列だけ」表示できるようにする
- 例: **列名をダブルクリックで非表示**にし、「列リセット」ボタンで初期状態（全表示）に戻す
- 実装上の注意:
  - 列の表示/非表示は、`thead` と `tbody` の両方で **同じ条件**で出し分ける（列ズレ防止）
  - `colSpan` やローディングのプレースホルダ列数も、**表示中の列数に追従**させる
  - 任意: `localStorage` 等で列状態を保存し、個人の見え方を保持する

### 4.6 選択機能

```typescript
interface DataTableProps {
  // ... 既存のProps
  selectable?: boolean
  selectedRows?: string[] // row.id の配列
  onSelectionChange?: (selectedIds: string[]) => void
}
```

### 4.7 ページネーション

```typescript
interface DataTableProps {
  // ... 既存のProps
  pagination?: {
    currentPage: number
    totalPages: number
    onPageChange: (page: number) => void
  }
}
```

---

## 📝 実装時の注意事項

### リード管理ページをベースにする場合の注意点

#### 1. カスタムレンダリング（リード管理ページの実装パターン）

リード管理ページでは、バッジやステータス表示にカスタムレンダリングを使用：

```typescript
// リード管理ページの実装例
const columns: Column<Lead>[] = [
  {
    key: 'leadSource',
    label: 'リードソース',
    align: 'center',
    render: (value) => (
      <span className="badge badge-info">{value}</span>
    )
  },
  {
    key: 'status',
    label: 'ステータス',
    align: 'center',
    render: (value, row) => {
      // ステータスに応じた色を返す（リード管理ページの getStatusBadge 関数を参考）
      const statusConfig = STATUS_CONFIGS.find(s => s.value === value)
      const colorClass = statusConfig?.color || 'badge-gray'
      return <span className={`badge ${colorClass}`}>{statusConfig?.label || value}</span>
    }
  }
]
```

#### 2. カラム幅の指定

リード管理ページでは、各カラムに固定幅を指定：

```typescript
const columns: Column<Lead>[] = [
  {
    key: 'leadId',
    label: 'リードID',
    width: '100px'  // 固定幅を指定
  },
  {
    key: 'companyName',
    label: '会社名',
    width: '200px'
  }
]
```

**注意**: Phase 2では固定幅のみ対応。カラムリサイズはPhase 4で追加。

#### 3. 行クリック機能

リード管理ページでは、行クリックで詳細パネルを開く：

```typescript
<DataTable
  columns={columns}
  data={leads}
  onRowClick={(row, index) => {
    setSelectedRecord(row)
    setIsPanelOpen(true)
  }}
/>
```

### カスタムレンダリング

複雑なセル内容（バッジ、ボタン、リンク等）は `render` 関数で対応：

```typescript
{
  key: 'status',
  label: '状態',
  render: (value, row) => (
    <span className={`px-2 py-1 rounded text-xs ${
      value === '成約' ? 'bg-green-100 text-green-800' : 'bg-gray-100 text-gray-800'
    }`}>
      {value}
    </span>
  )
}
```

### 型安全性

ジェネリクスを使用して型安全性を確保：

```typescript
interface Lead {
  lead_id: string
  company_name: string
  status: string
}

const columns: Column<Lead>[] = [
  // ...
]

<DataTable<Lead> columns={columns} data={leads} />
```

### パフォーマンス

大量データの場合は、仮想スクロール（react-window等）の検討を検討。

---

## 🔄 移行戦略

### 段階的移行

**REDISH_SFA システム（17個の表）**:
1. **Week 1**: 設計・基本実装
2. **Week 2**: 優先度1のページに適用（約6個の表）
3. **Week 3**: 優先度2のページに適用（約5個の表）
4. **Week 4**: 優先度3のページに適用（約6個の表）

**redish_billing_system（33個の表）**:
- SFA完了後、同様の手順で段階的適用

**redish_bpm_system（1個の表）**:
- SFA完了後、適用

**全システム完了目標**: 約8-10週間（SFA: 4週間、請求システム: 4-5週間、BPM: 1週間）

### 後方互換性

既存のスタイルクラスをサポートし、段階的に移行：

```typescript
// 既存のスタイルを維持しつつ、新コンポーネントを使用
<DataTable
  columns={columns}
  data={data}
  className="custom-table-class" // 既存のスタイルを適用可能
/>
```

---

## ✅ 完了チェックリスト

### Phase 1: 設計
- [ ] 既存実装の分析完了
- [ ] 設計書作成完了
- [ ] Props定義確定

### Phase 2: 実装
- [ ] ディレクトリ構成作成
- [ ] 型定義実装
- [ ] 基本コンポーネント実装
- [ ] エクスポート追加
- [ ] ビルド確認

### Phase 3: 適用

**REDISH_SFA システム（17個の表）**:
- [ ] 優先度1のページに適用（約6個の表）
- [ ] 優先度2のページに適用（約5個の表）
- [ ] 優先度3のページに適用（約6個の表）
- [ ] 全ページの動作確認

**redish_billing_system（33個の表）**:
- [ ] 優先度1のページに適用（約15個の表）
- [ ] 優先度2のページに適用（約18個の表）
- [ ] 全ページの動作確認

**redish_bpm_system（1個の表）**:
- [ ] マニュアルテーブルに適用（1個）
- [ ] 動作確認

**全システム**:
- [ ] 全51個の表の動作確認完了

### Phase 4: 拡張（オプション）
- [ ] カラムリサイズ機能実装（4つの一覧ページ共通）
- [ ] 合計行機能実装（分析ページ用）
- [ ] カラム間の区切り線機能実装（4つの一覧ページ共通）
- [ ] スタイルバリアント実装（default/compact）
- [ ] ソート機能実装（必須のためPhase 2へ前倒し）
- [ ] 選択機能実装
- [ ] ページネーション実装

### ドキュメント
- [ ] `DataTable.md` 設計書作成
- [ ] `README.md` 更新（実装済み一覧に追加）
- [ ] `00_CommonDocs/README.md` 更新

---

## 🔗 関連ドキュメント

- [共通コンポーネント設計書 README](./README.md)
- [DateRangeFilter 実装例](./DateRangeFilter.md)
- [共通コンポーネント管理ルール](../README.md)

---

## 📋 リード管理ページをベースにする場合のまとめ

### 結論

**✅ 可能**: リード管理ページの表をベースにすることは可能です。

**推奨アプローチ**: **段階的実装**

1. **Phase 2（基本実装）**: リード管理ページの**基本構造**をベースにする
   - カラム定義、カスタムレンダリング、行クリック等の基本機能
   - **カラムリサイズは含めない**（Phase 4でオプション機能として追加）

2. **Phase 4（機能拡張）**: リード管理ページの**高度な機能**を追加
   - カラムリサイズ（オプション）
   - 合計行（分析ページの機能）
   - カラム間の区切り線（オプション）

### メリット

1. **実装済みの機能が多い**: カラム定義、カスタムレンダリング、行クリック等が既に実装済み
2. **複雑な要件に対応可能**: 14カラムの複雑な表にも対応できる設計
3. **柔軟性が高い**: `render` 関数によるカスタムレンダリングで様々な表示に対応

### デメリット・支障

1. **過剰な機能のリスク**
   - カラムリサイズは51個の表のうち約8-10%のみで必要（一覧ページ4ページ）
   - Phase 2で含めると、不要な表（分析ページ等）でもオーバーヘッドが発生
   - **ただし**: 一覧ページ4ページすべてで必要であるため、Phase 4での実装優先度は高い

2. **スタイルの不統一**
   - リード管理: `bg-gray-100`, `px-4`
   - 分析ページ: `bg-gray-50`, `px-6`
   - **解決策**: デフォルトは分析ページのスタイル（`bg-gray-50`, `px-6`）を採用し、必要に応じてカスタマイズ可能に

3. **実装の複雑性**
   - カラムリサイズ機能は実装が複雑（state管理、イベントハンドリング）
   - Phase 2で含めると、基本実装が複雑になりすぎる

4. **合計行の対応**
   - 分析ページには合計行があるが、一覧ページ（リード/架電/商談/契約管理）にはない
   - **解決策**: Phase 4でオプション機能として追加

5. **スタイルの違い**
   - 一覧ページ（4ページ）: `bg-gray-100`, `px-4`（コンパクト）
   - 分析ページ: `bg-gray-50`, `px-6`（デフォルト）
   - **解決策**: Phase 4で `variant` プロップを追加し、「compact」と「default」を選択可能に

### 推奨される実装方針

| 要素 | Phase 2 | Phase 4 | 理由 |
|------|:---------|:--------|------|
| カラム定義 | ✅ 含める | - | 基本機能 |
| カスタムレンダリング | ✅ 含める | - | 基本機能 |
| 行クリック | ✅ 含める | - | 基本機能 |
| 固定幅指定 | ✅ 含める | - | 基本機能 |
| カラムリサイズ | ❌ 含めない | ✅ 追加 | 一覧ページ（4ページ）で必要、分析ページでは不要 |
| 合計行 | ❌ 含めない | ✅ 追加 | 分析ページのみで必要 |
| カラム間の区切り線 | ❌ 含めない | ✅ 追加 | 一覧ページ（4ページ）で必要、分析ページでは不要 |
| スタイルバリアント | ❌ 含めない | ✅ 追加 | 一覧ページ（compact）と分析ページ（default）で異なる |

### スタイルの統一方針

**デフォルトスタイル**（分析ページをベース）:
- ヘッダー: `bg-gray-50`, `px-6 py-3`
- セル: `px-6 py-4`
- テーブル: `min-w-full divide-y divide-gray-200`

**カスタマイズ方法**（将来の拡張）:
- `headerClassName`, `cellClassName` 等のPropsでカスタマイズ可能に
- または、`variant` プロップで「compact」（`px-4`）や「default」（`px-6`）を選択可能に

---

## 📅 更新履歴

- **2026-01-10**: 実装手順書作成、リード管理ページをベースにする場合の検討事項追加
