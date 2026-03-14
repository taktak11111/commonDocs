# 共通コンポーネント設計書

> **目的**: REDISHシステム全体で共有するUIコンポーネントの設計書・仕様書を管理する

---

## 📁 ディレクトリ構成

```
develop/
├── 00_CommonDocs/
│   └── 01_共通コンポーネント設計/     # このフォルダー
│       ├── README.md                  # このファイル
│       ├── DateRangeFilter.md         # 期間フィルターコンポーネント
│       ├── DataTable.md               # データテーブルコンポーネント（計画中）
│       └── ...
│
└── redish_shared_components/          # 実装コード
    ├── package.json
    ├── tsconfig.json
    ├── src/
    │   ├── DateRangeFilter/
    │   ├── DataTable/                 # 計画中
    │   └── index.ts
    └── README.md
```

**重要**: 
- **設計書・ドキュメント**: `00_CommonDocs/01_共通コンポーネント設計/` に管理
- **実装コード**: `redish_shared_components/` に管理

---

## 📌 コンポーネント一覧

### 実装済み

| コンポーネント | 状態 | ドキュメント | 実装場所 |
|---------------|------|------------|---------|
| DateRangeFilter | ✅ 実装済み | [DateRangeFilter.md](./DateRangeFilter.md) | `redish_shared_components/src/DateRangeFilter/` |
| AppShell | ✅ 実装済み | [AppShell.md](./AppShell.md) | `redish_shared_components/src/AppShell/` |
| FilterBar | ✅ 実装済み | [FilterBar.md](./FilterBar.md) | `redish_shared_components/src/FilterBar/` |

### 計画中

| コンポーネント | 優先度 | 使用予定 | ドキュメント |
|---------------|--------|---------|-------------|
| DataTable | A | 全システム | TBD |
| KPICard | A | SFA全分析ページ | TBD |
| StatusBadge | B | 全システム | TBD |
| FilterPanel | B | 全システム | TBD |
| EmptyState | B | 全システム | TBD |
| ChartWrapper | B | SFA分析ページ | TBD |

---

## 🚀 共通コンポーネントの使用方法

### 1. インストール

各システムの `frontend/package.json` に以下を追加：

```json
{
  "dependencies": {
    "redish_shared_components": "file:../../redish_shared_components"
  }
}
```

その後、`npm install` を実行。

### 2. Next.js での設定（Next.js を使用する場合）

`next.config.js` に以下を追加：

```javascript
const nextConfig = {
  transpilePackages: ['redish_shared_components'],
  // ... その他の設定
}
```

### 3. コンポーネントの使用

```typescript
import { DateRangeFilter, DateRange } from 'redish_shared_components'

export default function MyPage() {
  const [dateRange, setDateRange] = useState<DateRange | null>(null)
  
  return (
    <DateRangeFilter
      defaultPreset="thisMonth"
      onChange={setDateRange}
    />
  )
}
```

---

## 📝 ドキュメント作成ルール

### 新規コンポーネント追加時

1. **設計書を作成**: `01_共通コンポーネント設計/[コンポーネント名].md`
2. **実装**: `redish_shared_components/src/[コンポーネント名]/`
3. **README.md を更新**: 一覧に追加
4. **00_CommonDocs/README.md を更新**: 実装済み一覧に追加

### 設計書の必須項目

各コンポーネントの設計書には以下を含めること：

- **状態**: 実装済み / 計画中
- **概要**: コンポーネントの目的と機能
- **ディレクトリ構成**: 実装ファイルの構成
- **インストール方法**: パッケージの追加手順
- **使用方法**: 基本的な使用例とコードサンプル
- **Props定義**: TypeScript の型定義
- **使用システム**: どのシステムで使用されているか
- **技術詳細**: 依存関係、パッケージ情報
- **トラブルシューティング**: よくある問題と解決方法

---

## 🔗 関連ドキュメント

- [共通コンポーネント管理ルール](../README.md)
- [アーキテクチャガイド](../06_バックエンドガードレール/モジュラーモノリス_vs_共有コンポーネント.md)
- [redish_shared_components README](../../redish_shared_components/README.md)

---

## 📅 更新履歴

- **2026-01-10**: DateRangeFilter 実装完了、共通コンポーネントパッケージ化
- **2025-01-08**: フォルダー作成、DateRangeFilter 設計書作成
