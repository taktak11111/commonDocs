---
type: A-knowledge
tower_layer: 2F
status: active
version: v1.0
date: 2026-03-08
primary_author: AI-CTO
knowledge_state: Codified
granularity: Procedure
concepts: [開発プロトコル, SSOT, 統合ハブ]
links:
  - type: derives_from
    target: "[[REDISH開発プロトコル_企画書]]"
    note: "企画書を正本として本ハブ文書を生成"
  - type: applies_to
    target: "[[develop/CLAUDE.md]]"
    note: "CLAUDE.mdのコード規約・ガードレールをプロトコルに統合"
  - type: implements
    target: "[[REDISH開発手法_2026]]"
    note: "開発手法の実装レイヤー。方法論→規約・テンプレートの具体化"
  - type: implements
    target: "[[REDISH開発プレイブック_2026]]"
    note: "プレイブックの規約・テンプレート参照先。セッション開始時の規約確認に使用"
  - type: supplements
    target: "[[REDISH開発手法_2026_参照資料]]"
    note: "参照資料の付録としてプロトコルを補足"
---

# REDISH開発プロトコル

> **役割**: 正本群への入口を一元化する統合ハブ文書
> **詳細版**: [共通プロトコル一覧](./共通プロトコル一覧.md) — チェックリスト・フェーズ別ガイド・必須ルール27項目
> **企画書**: [REDISH開発プロトコル_企画書](./_archive/docs/REDISH開発プロトコル_企画書.md)（v1.1）
> **原則**: 本文書は正本を再記述しない。要約とリンクに留める。

### 関係文書（vaults sync 開発手法群）

| 文書 | 役割 | パス |
|------|------|------|
| **REDISH開発手法_2026** | L1-2 開発手法の正本。HOW: どう作るか（原理・方法論） | `vaults sync/02_REDISH System/12_開発手法/REDISH開発手法_2026.md` |
| **REDISH開発プレイブック_2026** | 実践行動指針。誰が・いつ・何をするか | `vaults sync/02_REDISH System/12_開発手法/REDISH開発プレイブック_2026.md` |
| **REDISH開発手法_2026_参照資料** | 付録・補助資料・議論記録の集約 | `vaults sync/02_REDISH System/12_開発手法/REDISH開発手法_2026_参照資料.md` |

**位置づけ**: 本プロトコルは開発手法・プレイブックの**実装レイヤー**。方法論（なぜ・どう作るか）は開発手法に、行動指針（いま何をするか）はプレイブックに委ね、本プロトコルは**規約・テンプレート・フォルダ構成**等の具体的な仕様を集約する。

---

## 適用レベル定義

| ラベル | 意味 |
| --- | --- |
| **Required** | 直ちに従う（TypeScript any禁止、RLS必須 等） |
| **Recommended** | 原則推奨（ESLint、Prettier 等） |
| **Experimental** | 検証前提。明示承認なく標準適用しない |
| **Future** | 将来候補 |

---

## 1. フォルダ構成

**正本**: [標準フォルダ構成.md](./01_フォルダ構成/標準フォルダ構成.md)

| ルール | レベル |
| --- | --- |
| L1必須フォルダ・ファイルを作成する | Required |
| 採番ルール（00/01/99）を守る | Required |
| SPEC駆動開発使用時は `.kiro/specs/` `.kiro/steering/` フォルダを作成する | Required |

---

## 2. ドキュメントテンプレート

**正本**: [標準テンプレート一覧.md](./02_ドキュメントテンプレート/標準テンプレート一覧.md)

| テンプレート | バージョン | パス |
| --- | :---: | --- |
| PROJECT_CONTROL | v3.4 | [templates/PROJECT_CONTROL_TEMPLATE.md](./02_ドキュメントテンプレート/templates/PROJECT_CONTROL_TEMPLATE.md) |
| 企画書 | v4.0 | [templates/企画書_TEMPLATE.md](./02_ドキュメントテンプレート/templates/企画書_TEMPLATE.md) |
| 要件定義書 | v4.0 | [templates/要件定義書_TEMPLATE.md](./02_ドキュメントテンプレート/templates/要件定義書_TEMPLATE.md) |
| 詳細設計書 | v4.0 | [templates/詳細設計書_TEMPLATE.md](./02_ドキュメントテンプレート/templates/詳細設計書_TEMPLATE.md) |
| 再開ガイド | v3.2 | [templates/再開ガイド_TEMPLATE.md](./02_ドキュメントテンプレート/templates/再開ガイド_TEMPLATE.md) |
| .cursorrules | v1.0 | [templates/cursorrules_TEMPLATE](./02_ドキュメントテンプレート/templates/cursorrules_TEMPLATE) |
| AGENTS.md | - | [templates/AGENTS_TEMPLATE.md](./02_ドキュメントテンプレート/templates/AGENTS_TEMPLATE.md)（Future — GitHub Copilot Agent未使用のため削除済み） |
| SPEC（.kiro/specs） | v2.0 | vaults sync / SPECの定義と運用原則_v2.0.md |

---

## 3. 共通デザインシステム

**正本**: [03_デザインシステム/](./03_デザインシステム/README.md)

| ファイル | 内容 | レベル |
| --- | --- | --- |
| `theme-variables.css` | CSS変数（Tailwind v3/v4 両対応） | Required |
| `theme.css` | Tailwind v4 用（@theme + コンポーネントクラス） | Experimental |
| `カラーシステム.md` | カラー一覧・用途・使用ルール | Required |
| `コンポーネント.md` | btn-primary / card / badge 等の使い方 | Required |
| `UIルール・チェックリスト.md` | 実装前後チェックリスト | Required |

**Tailwind v3 システム（SFA等）での導入方法**:

```css
/* src/app/globals.css の最上部に追記 */
@import "../../../../00_CommonDocs/03_デザインシステム/theme-variables.css";
@tailwind base;
@tailwind components;
@tailwind utilities;
```

**ハードコードカラー禁止（Required）**: `#00a4c5` 等の直書きは禁止。CSS変数 `var(--color-primary-500)` またはカスタムクラス `btn-primary` を使うこと。

**Figma → CSS変数マッピングルール（Required）**:

| Figmaトークン名パターン | 対応するCSS変数 |
| --- | --- |
| Primary / Brand color | `var(--color-primary-500)` |
| Primary Dark / Hover | `var(--color-primary-700)` |
| Secondary / Accent | `var(--color-secondary-500)` |
| Text / Foreground | `var(--color-text-primary)` |
| Text Muted / Subtle | `var(--color-text-secondary)` |
| Background / Surface | `var(--color-bg-base)` |
| Border / Divider | `var(--color-border)` |

- Figmaデザインに新色が必要な場合: CEO承認後に `theme-variables.css` に追記する（独断追加禁止）
- 対応する CSS変数が不明な場合は `カラーシステム.md` の対応表を参照すること

---

## 4. 共通コンポーネント

**正本**: [00_CommonDocs/README.md](./README.md)

新規UI作成前に必ず実装済み一覧を確認。該当コンポーネントがあれば先に使う。

**破壊的変更ルール（Required）**:

| ルール | 詳細 |
| --- | --- |
| semver準拠 | メジャーバージョンアップ（v1→v2等）は全使用システムの影響確認を先行する |
| 影響確認 | 変更前に `grep -r "コンポーネント名"` で全システムの使用箇所を確認 |
| PROJECT_CONTROL更新 | 変更時は各システムの `PROJECT_CONTROL.md` の依存コンポーネント欄を更新 |
| 後方互換Props | 破壊的Props変更はdeprecationフラグ（1スプリント猶予）を先行させる |

---

## 5. コード規約

**正本**: [05_コード規約/コード規約.md](./05_コード規約/コード規約.md)

| ルール | レベル |
| --- | --- |
| TypeScript 厳格モード（any禁止、unknown推奨） | Required |
| ハードコードカラー禁止 | Required |
| 1ファイル1コンポーネント、200-400行目安・800行上限 | Required |
| API呼び出し try-catch 統一 | Required |
| 環境変数は .env.local（.env.local.example を必ず作成） | Required |
| コミット前 `tsc --noEmit` | Required |
| 命名規則・インポート順序 | Recommended |

---

## 6. バックエンドガードレール

**正本**: [06_バックエンドガードレール/バックエンドガードレール.md](./06_バックエンドガードレール/バックエンドガードレール.md)

### RLS 最適化 3 原則

```sql
-- ✅ SELECTラッパーで auth.uid() を1回評価（Required）
create policy "own_rows" on orders
  for select using ((select auth.uid()) = user_id);

-- ✅ フィルタリング列にインデックス必須（Required）
create index on orders(user_id);

-- ✅ 複雑な権限チェックは SECURITY DEFINER 関数へ（Experimental）
```

---

## 7. Git・ブランチ運用

**正本**: [07_Git運用/Git運用ルール.md](./07_Git運用/Git運用ルール.md)

| ルール | レベル |
| --- | --- |
| Conventional Commits（feat/fix/chore 等） | Required |
| ブランチ命名（feature/fix/hotfix） | Required |
| main 直接コミット禁止 | Required |

---

## 8. AI 開発ワークフロー

**正本**: [08_AI開発ワークフロー/AI開発ワークフロー.md](./08_AI開発ワークフロー/AI開発ワークフロー.md)

**Delegate-Review-Own フレームワーク**（AIが委譲を担い、人間が判断・所有）:

> **上位概念**: 本フレームワークはREDISH開発手法_2026 §5 Multi-Layer Cycle（B層CEO / T層AI-CTO / R層実装者）の**実装レイヤー**として機能する。B/T/R層の責任分界は開発手法_2026 §5 を参照。本フレームワークはセッション内の具体的役割分担を規定する。

| フェーズ | AI（委譲） | 人間（判断・所有） |
| --- | --- | --- |
| 計画 | 依存関係特定・サブタスク分解 | 戦略的優先順位・リソース配分 |
| 設計 | ボイラープレート生成・型定義提案 | アーキテクチャパターン確立 |
| 実装 | API・UI・テストコード生成 | ドメインロジック確認・正確性検証 |
| レビュー | any型・ハードコード・N+1検出 | アーキテクチャ整合性確認 |

**AI生成コードレビューチェックリスト（Required）**:

| 検出項目 | 内容 |
| --- | --- |
| `any` 型の使用 | TypeScript `any` を `unknown` または適切な型に置換 |
| ハードコード値 | カラー値・APIエンドポイント・マジックナンバーの禁止 |
| N+1クエリ | ループ内でDBクエリが発生していないか確認 |
| RLS欠落 | 新規テーブル作成時に RLS ポリシーが設定されているか確認 |
| try-catch漏れ | 外部API呼び出し・DB操作すべてにエラーハンドリングがあるか確認 |
| console.log残存 | デバッグログが本番コードに残っていないか確認 |

---

## 9. 新規システム作成

**正本**: [新規システム作成チェックリスト.md](./09_新規システム作成手順/新規システム作成チェックリスト.md) / [システム立ち上げ手順.md](./09_新規システム作成手順/システム立ち上げ手順.md)

- AI起動インストラクションは `.cursorrules` または `AGENTS.md` のテンプレートをベースに使うこと（§2テンプレート参照）

---

## 10. SPEC 駆動開発

**正本**: [10_SPEC駆動開発/SPEC運用ガイド.md](./10_SPEC駆動開発/SPEC運用ガイド.md) / vaults sync / SPECの定義と運用原則_v2.0.md（詳細定義）

**SPEC必須条件（いずれか該当で必須）**:
- 3ファイル以上に影響する機能開発
- セキュリティ・パフォーマンス・データ整合性に関わる変更
- 他システムとのAPI連携

軽微修正・1〜2ファイル修正・試作は対象外。

**SPECの双層構造（Part A / Part B）**:

| 層 | 対象 | 内容 | 格納先 |
| --- | --- | --- | --- |
| **Part A** | CEO自然言語 | ビジネス要件・受け入れ条件（EARS記法） | `.kiro/specs/{feature}/requirements.md` |
| **Part B** | AI消費フォーマット | 構造化データ（JSON/YAML形式、実装計画） | `.kiro/specs/{feature}/tasks.md` |

- Part B の最終仕様（JSON/DSL）は検討中（詳細: vaults sync / SPECの定義と運用原則_v2.0.md §5）
- SPEC作成タイミング: **企画書 投資判断（Go）後・実装着手前**（企画書作成マニュアル §0.1 フロー参照）

**フォルダ標準**:

```text
{project-root}/
  .kiro/
    specs/
      {feature-name}/
        requirements.md   ← Part A（EARS記法）
        design.md         ← 技術設計（任意）
        tasks.md          ← Part B（実装タスクリスト）
    steering/             ← AIへのプロジェクト文脈注入
```

---

## 11. 品質・ツール

**正本**: [11_品質・ツール/品質管理.md](./11_品質・ツール/品質管理.md)

| ルール | レベル |
| --- | --- |
| PR前に `tsc --noEmit` + ESLint エラー0 | Required |
| E2Eテスト（Playwright）クリティカルフロー全件 | Required |
| 単体テストカバレッジ 80% 以上 | Recommended |

**Phase別テスト方針**:

| フェーズ | テスト要件 |
| --- | --- |
| **Phase 1（Speed）** | `tsc --noEmit` + 手動動作確認で可。E2Eテスト省略可 |
| **Phase 2（Quality）** | E2Eテスト（Playwright）全件 Required。単体テストカバレッジ 80% Required |

**ビルドエラー対処プロトコル（Required）**:

| 試行回数 | アクション |
| --- | --- |
| 1〜2回目 | 原因調査 → 修正。`build-error-resolver` agent を活用 |
| 同一エラー2回目 | コンテキストリセット（`/clear`）→ 学びを組み込んで新プロンプトで再開 |
| 3回失敗 | 修正停止。アーキテクチャ疑義として ADR に記録 → CEO に設計判断を仰ぐ |

---

## 12. AI 開発環境

**正本**: [12_AI開発環境/AI開発環境.md](./12_AI開発環境/AI開発環境.md)

| ルール | レベル |
| --- | --- |
| 各システムの CLAUDE.md は差分のみ記載（共通ルール重複禁止） | Required |
| .cursorrules / AGENTS.md はテンプレートから作成 | Required |
| MCP サーバー構成は `~/.claude.json` に集約 | Required |

---

## 13. インフラ・API

**正本**: [13_インフラ・API/インフラAPI設定標準.md](./13_インフラ・API/インフラAPI設定標準.md)

| ルール | レベル |
| --- | --- |
| Supabase: 全テーブルに RLS 有効化 | Required |
| Vercel: main=Production / feature=Preview | Required |
| 環境変数: `NEXT_PUBLIC_` は公開前提のもののみ | Required |
| `.env.local` は `.gitignore` に必ず含める | Required |

---

## 14. Experimental 項目（現在の検証候補）

明示的 CEO 承認なく Required/Recommended として適用しない。

| 項目 | 状態 |
| --- | --- |
| Tailwind CSS v4 完全移行 | Experimental |
| Git Worktrees の標準運用 | Experimental |
| SECURITY DEFINER 関数の全体標準化 | Experimental |
| Turborepo 導入 | Future |

---

## 更新履歴

| 日付 | 内容 |
| --- | --- |
| 2026-03-08 | 初版作成（企画書 v1.1 を正本として生成） |
| 2026-03-08 | vaults sync 開発手法群との関連づけ追加（REDISH開発手法_2026、REDISH開発プレイブック_2026、REDISH開発手法_2026_参照資料） |
| 2026-03-08 | 整合性レビューに基づく7項目追加: §1（.kiro/specsフォルダ標準）/ §3（Figma→CSS変数マッピング）/ §4（破壊的変更ルール）/ §8（Multi-Layer Cycleクロスリファレンス + AIレビューチェックリスト）/ §10（SPEC双層構造・フォルダ詳細）/ §11（Phase別テスト方針 + ビルドエラー対処プロトコル） |
