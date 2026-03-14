---
type: A-knowledge
tower_layer: 2F
status: draft
version: v0.1
date: 2026-03-10
primary_author: AI-CTO
concepts: [AppShell, Sidebar, サイドメニュー, 共通コンポーネント]
---
# AppShell - アプリケーションシェル・サイドメニュー

> **状態**: 実装済み  
> **優先度**: A（高）  
> **作成日**: 2026-03-10  
> **バージョン**: 1.0.0

---

## 概要

REDISH SFA・BPM で共通のレイアウトを提供するアプリケーションシェル。
サイドバー（リサイズ・折りたたみ対応）とメインコンテンツ領域を構成し、ナビゲーション項目は config で差し替え可能。

---

## 使用システム

| システム | 用途 | 実装状況 |
|----------|------|---------|
| REDISH_SFA | サイドメニュー・レイアウト | 📋 移行予定 |
| redish_bpm_system | サイドメニュー・レイアウト | 📋 移行予定 |

---

## コンポーネント設計

### ディレクトリ構成

```
redish_shared_components/src/
├── AppShell/
│   ├── index.ts        # エクスポート
│   ├── AppShell.tsx    # メインシェル（公開ルート判定・レイアウト）
│   ├── Sidebar.tsx     # サイドバー（リサイズ・折りたたみ・ナビ）
│   └── types.ts        # 型定義
```

### 主要コンポーネント

| コンポーネント | 役割 |
|---------------|------|
| **AppShell** | 公開ルート判定、サイドバー+メインのレイアウト、topBanner スロット |
| **Sidebar** | ロゴ、ナビゲーション、ユーザーセクション、リサイズハンドル |

### ナビゲーション config 型

```typescript
// 単一アイテム
type NavItemConfig = { type: 'item'; href: string; label: string; icon?: ReactNode; badge?: string }

// セパレーター（見出し）
type NavSeparatorConfig = { type: 'separator'; label: string }

// 折りたたみセクション
type NavSectionConfig = { type: 'section'; label: string; defaultOpen?: boolean; children: NavItemConfig[] }
```

---

## 使用方法

### 基本例（Next.js）

```tsx
import { AppShell, Sidebar } from 'redish_shared_components'
import Link from 'next/link'
import { usePathname } from 'next/navigation'

const items = [
  { type: 'item' as const, href: '/dashboard', label: 'ダッシュボード', icon: <HomeIcon /> },
  { type: 'separator' as const, label: '営業活動' },
  { type: 'item' as const, href: '/leads', label: 'リード管理', icon: <UserIcon /> },
]

export default function Layout({ children }) {
  const pathname = usePathname()
  return (
    <AppShell
      currentPath={pathname}
      publicPaths={['/login', '/auth']}
      sidebar={{
        brandName: 'REDISH SFA',
        brandNameShort: 'REDISH',
        items,
        userSlot: <UserSection />,
        linkComponent: Link,
      }}
    >
      {children}
    </AppShell>
  )
}
```

### 認証の差し替え

`userSlot` に各システムの認証コンテキストに応じた UI を渡す。

- **SFA**: `useSession` (next-auth) → アバター・名前・ログアウト
- **BPM**: `useAuth` (Supabase) → 同上

---

## Props 定義

### AppShellProps

| Prop | 型 | 必須 | 説明 |
|------|-----|------|------|
| sidebar | AppShellSidebarProps | ○ | サイドバー設定 |
| children | ReactNode | ○ | メインコンテンツ |
| publicPaths | string[] | - | サイドバー非表示のパスプレフィックス |
| currentPath | string | - | アクティブ判定用（usePathname()） |
| topBanner | ReactNode | - | 上部バナー（DemoBanner 等） |

### AppShellSidebarProps

| Prop | 型 | 必須 | 説明 |
|------|-----|------|------|
| brandName | string | ○ | ブランド名 |
| brandNameShort | string | - | 折りたたみ時の短縮名 |
| logoHref | string | - | ロゴリンク先（デフォルト: /dashboard） |
| items | NavElementConfig[] | ○ | ナビゲーション設定 |
| userSlot | ReactNode | ○ | ユーザーセクション |
| linkComponent | ComponentType | - | Next.js Link 等 |
| currentPath | string | - | アクティブ判定（AppShell から自動渡し） |

---

## 技術メモ

- **リサイズ**: 64px〜400px、デフォルト 256px
- **折りたたみ**: 80px 以下でアイコンのみ表示
- **スタイル**: CSS 変数 `--color-primary-*` でテーマ対応
- **依存**: next/link は不要。linkComponent で注入
