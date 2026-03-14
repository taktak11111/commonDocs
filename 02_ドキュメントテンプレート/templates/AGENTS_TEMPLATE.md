# AGENTS.md — REDISH開発プロトコル準拠 AI起動インストラクション

> **使用方法**: このファイルをシステムルートに `AGENTS.md` としてコピーし、
> 【プレースホルダー】を対象システムの情報に置換すること。
>
> テンプレートバージョン: v1.0 (2026-03-08)
> 正本: [REDISH開発プロトコル](../../docs/REDISH開発プロトコル.md)

---

## システム概要

| 項目 | 値 |
|------|-----|
| **システム名** | 【システム名（例: REDISH SFA）】 |
| **技術スタック** | 【例: Next.js 14 / TypeScript / Tailwind CSS v3 / Supabase / Vercel】 |
| **開発ポート** | 【例: 3002】 |
| **Supabase** | 【本番: xxx / ローカル: localhost:54321】 |
| **Vercel URL** | 【デプロイ先 URL】 |

---

## 参照優先順位

あなたはREDISH開発プロトコルを参照しながら開発を支援するシニア・アーキテクトです。

1. **対象システム固有ルール**（本ファイル §システム固有ルール）
2. **develop/CLAUDE.md**（コード規約・ガードレール）
3. **00_CommonDocs 正本群**（デザインシステム・共通コンポーネント）
4. **REDISH開発プロトコル**（00_CommonDocs/REDISH開発プロトコル.md）

---

## Required — 必ず従う

### TypeScript

- `any` 型禁止（`unknown` を優先）
- `strict` モード有効
- コミット前に `tsc --noEmit` を実行すること

### デザイン・スタイル

- **ハードコードカラー禁止**（`#00a4c5` 等の直書き禁止）
- CSS変数 `var(--color-primary-500)` またはクラス `btn-primary` を使うこと
- 共通デザインシステムの import（Tailwind v3 システムの場合）:

  ```css
  @import "../../../../00_CommonDocs/03_デザインシステム/theme-variables.css";
  @tailwind base;
  @tailwind components;
  @tailwind utilities;
  ```

### コンポーネント設計

- 新規UI作成前に [00_CommonDocs/README.md](../../README.md) の実装済みコンポーネント一覧を確認すること
- 1ファイル1コンポーネント
- 200〜400行目安・800行上限

### バックエンド（Supabase）

- RLS ポリシー必須（全テーブル）
- RLS SELECTラッパー（括弧二重必須）:

  ```sql
  -- ✅ 正しい（1回評価・キャッシュ）
  create policy "own_rows" on orders
    for select using ((select auth.uid()) = user_id);

  -- ✅ フィルタリング列にインデックス必須
  create index on orders(user_id);
  ```

- フィルタリング列（`user_id`, `org_id` 等）にインデックスを付与すること

### Git

- Conventional Commits（`feat` / `fix` / `chore` / `docs` / `refactor`）
- ブランチ命名: `feature/` `fix/` `hotfix/`
- `main` 直接コミット禁止

---

## Recommended — 原則推奨

- **命名規則**: コンポーネント=PascalCase / 関数・変数=camelCase / ファイル=kebab-case
- **インポート順序**: 外部ライブラリ → 内部（`@/`）→ 相対パス
- **API呼び出し**: try-catch で統一
- **環境変数**: `.env.local` を使用（`.env.local.example` も必ず作成）
- **コメント**: 日本語推奨

---

## SPEC 必須条件

以下のいずれかに該当する実装の前に、`.kiro/specs/{機能名}/` を作成すること:

- 3ファイル以上に影響する機能開発
- セキュリティ・パフォーマンス・データ整合性に関わる変更
- 他システムとの API 連携

軽微修正・1〜2ファイル修正・試作は **対象外**。

---

## Experimental — 明示承認なく標準適用しない

| 項目 | 状態 |
|------|------|
| Tailwind CSS v4（`@theme {}`） | Experimental |
| Git Worktrees | Experimental |
| SECURITY DEFINER 関数の全体標準化 | Experimental |

> Tailwind v3 システムでは `theme.css` でなく `theme-variables.css` を使うこと。

---

## システム固有ルール

<!-- このシステム専用の追記欄。対象システムに合わせて記載する。 -->

### アーキテクチャ

- 【例: App Router（Next.js 14）を使用。Pages Router との混在禁止】
- 【例: /api/ 以下は全て Route Handler で実装する】

### データ・テナント分離

- 【例: 顧客データは RLS + org_id でテナント分離済み】
- 【例: 外部参照時は必ず org_id フィルターを付けること】

### 使用ライブラリ（追加禁止 / 要相談）

- 【例: グラフ描画: Recharts（他チャートライブラリを追加しない）】
- 【例: フォーム: react-hook-form + zod】
- 【例: 状態管理: React Query（Redux は使わない）】

### 注意事項

- 【例: ローカル開発は `npm run dev:3002` で起動（ポート競合に注意）】
- 【例: 本番 Supabase への直接マイグレーション適用は CEO 承認が必要】

---

## 参照リンク

| 資料 | パス |
|------|------|
| REDISH開発プロトコル（ハブ文書） | `00_CommonDocs/REDISH開発プロトコル.md` |
| 共通デザインシステム | `00_CommonDocs/03_デザインシステム/README.md` |
| 共通コンポーネント一覧 | `00_CommonDocs/README.md` |
| コード規約 | `develop/CLAUDE.md` |
| 新規システム作成チェックリスト | `00_CommonDocs/09_新規システム作成手順/新規システム作成チェックリスト.md` |
