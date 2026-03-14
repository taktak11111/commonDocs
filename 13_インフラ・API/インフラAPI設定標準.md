# 13 インフラ・API 設定標準

> **正本**: このファイル（全システム共通）
> **適用**: develop/ 配下の全プロジェクト

---

## Supabase 設定標準

### プロジェクト構成

| 環境 | 用途 |
|------|------|
| `{system}-prod` | 本番環境 |
| `{system}-dev` | 開発・ステージング |

### 必須設定

```sql
-- 全テーブルに RLS を有効化（省略禁止）
ALTER TABLE {table_name} ENABLE ROW LEVEL SECURITY;

-- auth.users と連携する場合の外部キー
user_id uuid NOT NULL REFERENCES auth.users(id) ON DELETE CASCADE
```

### クライアント初期化（共通パターン）

```typescript
// src/lib/supabase/client.ts
import { createBrowserClient } from '@supabase/ssr'

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  )
}

// src/lib/supabase/server.ts（Server Components用）
import { createServerClient } from '@supabase/ssr'
import { cookies } from 'next/headers'

export function createServerSupabaseClient() {
  const cookieStore = cookies()
  return createServerClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!,
    { cookies: { get: (name) => cookieStore.get(name)?.value } }
  )
}
```

---

## Vercel 設定標準

### ブランチ設定

| ブランチ | 環境 | URL |
|---------|------|-----|
| `main` | Production | `{system}.vercel.app` |
| `feature/*`, `fix/*` | Preview | 自動生成 |

### 必須設定

```json
// vercel.json（必要な場合）
{
  "framework": "nextjs",
  "buildCommand": "npm run build",
  "installCommand": "npm install"
}
```

### next.config.js（共通コンポーネント使用時）

```javascript
/** @type {import('next').NextConfig} */
const nextConfig = {
  transpilePackages: ['redish_shared_components'],
}

module.exports = nextConfig
```

---

## 環境変数命名規約

### プレフィックスルール

| プレフィックス | 用途 | 公開 |
|--------------|------|:----:|
| `NEXT_PUBLIC_` | クライアントサイドで使用する値 | 公開 |
| `SUPABASE_` | Supabase 管理キー（サーバーのみ） | 非公開 |
| `OPENAI_` / `ANTHROPIC_` | AI API キー（サーバーのみ） | 非公開 |

### 標準変数一覧

```bash
# .env.local テンプレート

# Supabase（必須）
NEXT_PUBLIC_SUPABASE_URL=https://xxxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=xxxx
SUPABASE_SERVICE_ROLE_KEY=xxxx     # サーバーサイドのみ使用

# AI API（使用する場合）
ANTHROPIC_API_KEY=xxxx
OPENAI_API_KEY=xxxx

# 外部サービス（必要に応じて）
SLACK_BOT_TOKEN=xxxx
```

### 命名規則

```
{サービス名}_{用途}_{詳細}

# 例
SUPABASE_SERVICE_ROLE_KEY    OK
NEXT_PUBLIC_SUPABASE_URL     OK
API_KEY                      NG（サービス名がない）
supabase_url                 NG（大文字でない）
```

---

## API Routes 設計規約

### エンドポイント命名

```
/api/{リソース}              # 一覧・作成
/api/{リソース}/{id}         # 詳細・更新・削除
/api/{リソース}/{id}/{action} # 特定のアクション

# 例
/api/orders
/api/orders/[id]
/api/orders/[id]/approve
```

### 標準レスポンス形式

```typescript
// 成功
{ success: true, data: T }

// 成功（一覧）
{ success: true, data: T[], total: number }

// エラー
{ success: false, error: string }
```

---

## 関連

- `06_バックエンドガードレール/バックエンドガードレール.md` — RLS・セキュリティ詳細
- `05_コード規約/コード規約.md` — 環境変数の使い方
