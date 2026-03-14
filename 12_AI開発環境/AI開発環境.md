# 12 AI開発環境

> **正本**: このファイル（全システム共通）
> **テンプレート**: `02_ドキュメントテンプレート/templates/`

---

## MCP サーバー構成

`~/.claude.json` に設定（全プロジェクト共通）。

| サーバー | 用途 | 認証方式 |
|---------|------|---------|
| `supabase` | DB操作・マイグレーション | OAuth |
| `github` | Issue/PR操作 | PAT |
| `notion` | ドキュメント連携 | OAuth |
| `playwright` | ブラウザE2Eテスト自動化 | 不要 |

---

## Claude Code Plugin 構成

`.claude/settings.json` または Cursor の設定で有効化。

| Plugin | 用途 |
|--------|------|
| `typescript-lsp` | TypeScript 型チェック・補完 |
| `pyright-lsp` | Python 型チェック（AI系システム） |
| `code-review` | コードレビュー自動化 |
| `feature-dev` | 機能開発ガイド |
| `pr-review-toolkit` | PR レビュー支援 |

---

## CLAUDE.md 構成ルール

### 親子の差分管理

```
develop/CLAUDE.md          ← 共通ルール（正本）
  └── redish_xxx/CLAUDE.md ← 差分のみ記載（システム固有）
```

**各システムの CLAUDE.md に書くこと**:
- システム概要（目的・スタック）
- 共通ルールと**異なる**ルールのみ（重複記載しない）
- システム固有のファイルパス・命名規則

**書かないこと**:
- `develop/CLAUDE.md` に既にあるルール（コーディング規約・ガードレール等）

### テンプレート

```markdown
# {システム名} — Claude Code ルール

> **共通ルール**: develop/CLAUDE.md を参照（このファイルには差分のみ記載）

## システム概要
- **目的**: {1行で}
- **技術スタック**: Next.js 14 + TypeScript + Tailwind CSS + Supabase + Vercel
- **主要ページ**: {一覧・詳細・分析等}

## システム固有ルール
### データモデル
- {このシステム特有のテーブル名・命名規則}

### コンポーネント配置
- {特有のフォルダ構成や命名規則があれば}
```

---

## .cursorrules 設定ガイド

`02_ドキュメントテンプレート/templates/cursorrules_TEMPLATE` をコピーして使用。

カスタマイズすべき箇所:
1. プロジェクト概要（冒頭の説明）
2. 使用しないライブラリ・パターン（例: Pages Router は使わない）
3. システム固有のコンポーネントパス

---

## AGENTS.md 設定ガイド

`02_ドキュメントテンプレート/templates/AGENTS_TEMPLATE.md` をコピーして使用。

AI エージェントに伝える情報:
- プロジェクト構造のサマリー
- 使ってはいけないパターン
- テスト実行コマンド
- デプロイ手順

---

## 関連

- `02_ドキュメントテンプレート/templates/` — 各種テンプレート
- `08_AI開発ワークフロー/AI開発ワークフロー.md` — Claude Code × Cursor 使い分け
