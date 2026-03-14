---
type: B-proposal
tower_layer: 2F
status: draft
version: v1.1
date: 2026-03-08
primary_author: AI-CTO
review_cycle:
  revision: 案件単位
  reference: 提案前
knowledge_state: Validated
granularity: Procedure
concepts: [開発プロトコル, 統合ハブ文書, 正本管理, SSOT]
links:
  - type: derives_from
    target: "[[REDISH設計哲学書_v0.7]]"
    note: "設計哲学書の原則を開発現場に具現化"
  - type: applies_to
    target: "[[develop/CLAUDE.md]]"
    note: "CLAUDE.mdのコード規約・ガードレールをプロトコルに統合"
  - type: extends
    target: "[[標準フォルダ構成]]"
    note: "既存フォルダ構成を開発プロトコルの正本として参照"
  - type: extends
    target: "[[新規システム作成チェックリスト]]"
    note: "既存チェックリストをプロトコル正本として参照"
---

# REDISH開発プロトコル 企画書

> **Knowledge State**: Validated | **Granularity**: Procedure
> 本企画書は開発六法L2（具体実装）として位置づけられる。設計哲学書（L0）の原則を、複数システムの開発現場で運用可能なプロトコルとして具体化する。

> 複数システム横断開発のための統合ハブ文書策定

**作成日**: 2026-03-08
**バージョン**: 1.1
**ステータス**: 企画提案
**作成者**: AI-CTO
**対象**: develop/00_CommonDocs、全REDISHシステム

| 項目 | 内容 |
|------|------|
| **プロジェクト名** | REDISH開発プロトコル（統合ハブ文書） |
| **目的** | 複数システムを効率的に開発するため、正本群への導線・共通判断基準・テンプレートを一元化したハブ文書を策定する |
| **対象システム** | develop 配下の全システム（付録A参照） |
| **技術スタック** | Next.js 14 + TypeScript + Tailwind CSS + Supabase + Vercel |
| **規模感（T-Shirt）** | M（既存資産の統合・拡張が中心） |

**関連文書**: 00_CommonDocs/README.md、develop/CLAUDE.md、REDISH_OPS_DASHBOARD.md
**準拠手法**: UIベースSDD、SPEC駆動開発

---

## 0. まず結論

### 0.1 価値要約

- **導線統合**: 分散した開発規範を1つのハブ文書から辿れるようにする
- **判断高速化**: AI・人間が「最初に何を見るべきか」を即時判断できるようにする
- **品質下支え**: デザイン、コード、ドキュメント、AI運用の最低限の共通基準を揃える

### 0.2 一言で言えば

> **「REDISH開発における正本群への入口を一元化する統合ハブ文書」**

### 0.3 現状との比較（Before/After）

| 項目 | 現状（Before） | 策定後（After） |
|------|----------------|-----------------|
| 規範の所在 | `00_CommonDocs`、`CLAUDE.md`、各システムdocs、vault に分散 | ハブ文書から正本へ到達 |
| 新規システム立ち上げ | 参照先を都度探索 | 手順・正本・テンプレートへの導線が明示 |
| デザインルール | 一部システムに偏在 | 共通化対象と個別管理対象を切り分け |
| AI参照 | 複数文書を横断して判断 | 起点文書から必要箇所を絞り込み |
| 正本管理 | 暗黙知寄り | 正本・要約・派生の役割分担を明文化 |

---

## 1. エグゼクティブサマリー

### 1.1 背景と課題

**課題**:
- 複数システムを並行開発するうえで、共通ルールの所在が分散している
- 既存資産は豊富だが、**一覧性** と **参照優先順位** が弱い
- 新規参画者やAIが「何を正本として参照すべきか」を即断しづらい
- デザイン・コード・ドキュメント・AI運用のばらつきが発生しやすい

### 1.2 提案内容

**REDISH開発プロトコル** を、以下の性質を持つ文書として策定する。

1. **正本を置き換えない**
2. **正本への導線を統合する**
3. **最低限の共通判断基準だけを明文化する**
4. **新規システムでは厳格運用、既存システムでは段階適用とする**

### 1.3 この文書の役割定義

| 区分 | 役割 |
|------|------|
| **正本** | 実ルール・実テンプレート・実運用が記載された原典 |
| **本プロトコル** | 正本の索引、要約、適用判断、運用ルールのハブ |
| **派生文書** | 各システム固有の差分ルール、補助資料 |

---

## 2. 基本方針

### 2.1 SSOT方針

- フォルダ構成の正本は `00_CommonDocs/04_運用ルール/標準フォルダ構成.md`
- テンプレートの正本は `00_CommonDocs/templates/` および関連一覧文書
- 共通コード規約・AI運用の正本は `develop/CLAUDE.md`
- SPEC運用の正本は `vaults sync` 側の定義文書
- 本プロトコルは **正本を再記述しすぎず、要約とリンクに留める**

### 2.2 運用原則

- **新規作成時は厳格適用**
- **既存システムは差分吸収を優先**
- **大きな方針変更は正本を更新し、本プロトコルは追従する**
- **本プロトコル単独では制度変更しない**

### 2.3 適用レベル定義

| ラベル | 意味 | 例 |
|--------|------|-----|
| **Required** | 直ちに従う | TypeScript any禁止、RLS必須 |
| **Recommended** | 原則推奨 | ESLint共通ルール、Prettier統一 |
| **Experimental** | 検証前提。明示承認なく標準適用しない | Tailwind CSS v4完全移行、Git Worktrees |
| **Future** | 将来候補 | Turborepo、Storybook、i18n |

---

## 3. 企画対象の整理

### 3.1 本プロトコルに含めるもの

1. フォルダ構成
2. ドキュメントテンプレート
3. デザインシステムの参照導線
4. 共通コンポーネント活用ルール
5. コード規約
6. バックエンドガードレール
7. Git運用
8. AI開発ワークフロー
9. 新規システム作成手順
10. SPEC駆動開発
11. 品質・ツール
12. AI開発環境
13. インフラ・API

### 3.2 記載レベル

| 項目 | 記載方針 |
|------|----------|
| 既に正本があるもの | 要約 + 正本リンク |
| 正本が弱いもの | 本プロトコルで暫定基準を定義 |
| まだ検証が足りないもの | Experimental または Future として扱う |

### 3.3 正本マッピング

| 既存資産 | プロトコルでの役割 | 適用レベル |
|---------|-------------------|:----------:|
| 00_CommonDocs/README.md | 共通コンポーネントの正本 | Required |
| 04_運用ルール/標準フォルダ構成.md | フォルダ構成の正本 | Required |
| 04_運用ルール/標準テンプレート一覧.md | テンプレートの正本 | Required |
| 04_運用ルール/新規システム作成チェックリスト.md | 新規作成の正本 | Required |
| templates/*.md | テンプレート実体 | Required |
| develop/CLAUDE.md | コード規約・ガードレール・AI運用の正本 | Required |
| docs_claude/開発ルール_共通.md | コード規約・ガードレールの補足 | Recommended |
| vaults sync/.../SPECの定義と運用原則_v2.0.md | SPEC運用の正本 | Required |
| REDISH_SFA/docs/.../デザインシステム.md | デザインシステムのベース候補 | Recommended |
| 02_設計パターン/Server-Driven-UI.md | 設計パターン補足 | Recommended |
| 02_設計パターン/UI状態永続化_usePersistedState.md | 設計パターン補足 | Recommended |
| redish_shared_components/ | 共通コンポーネント実装 | Recommended |
| 既存 .cursorrules（13システム） | AI環境テンプレートのベース | Recommended |
| 既存 AGENTS.md（develop, SFA, Billing） | AI環境テンプレートのベース | Recommended |

---

## 4. 網羅的チェックリスト — 項目一覧

### 4.1 開発フォルダ構造

| # | 項目 | 現状 | 適用レベル |
|:-:|------|------|:----------:|
| 1 | L1必須フォルダ | 標準フォルダ構成.md に定義済み | Required |
| 2 | L2標準docs構成 | 同上 | Required |
| 3 | L3拡張フォルダ | 同上 | Recommended |
| 4 | 特例（DevBridge等） | 同上 | Required |
| 5 | 採番ルール（00/01/99） | 同上 | Required |

**正本**: `00_CommonDocs/04_運用ルール/標準フォルダ構成.md`

### 4.2 ドキュメントテンプレート

| # | テンプレート | 現状 | UIベースSDD準拠ver | 正本 |
|:-:|-------------|------|:----------:|------|
| 1 | PROJECT_CONTROL | あり | v3.4 | templates/PROJECT_CONTROL_TEMPLATE.md |
| 2 | 企画書 | あり | v4.0（準拠手法: v3.6） | templates/企画書_TEMPLATE.md |
| 3 | 要件定義書 | あり | v4.0 | templates/要件定義書_TEMPLATE.md |
| 4 | 詳細設計書 | あり | v4.0 | templates/詳細設計書_TEMPLATE.md |
| 5 | 再開ガイド | あり | v3.2 | templates/再開ガイド_TEMPLATE.md |
| 6 | SPEC（.kiro/specs） | vaults sync に定義 | v2.0 | vaults sync/.../SPECの定義と運用原則_v2.0.md |

> **テンプレートバージョン体系の注記**: 各テンプレートのUIベースSDD準拠バージョンは個別に管理される。PROJECT_CONTROL(v3.4)・再開ガイド(v3.2)は旧版フォーマットのため、次回改訂時にv4.0へ統一を推奨。

**正本**: `00_CommonDocs/04_運用ルール/標準テンプレート一覧.md`

### 4.3 共通デザインシステム

| # | 項目 | 現状 | 適用レベル |
|:-:|------|------|:----------:|
| 1 | ブランドカラー（primary系） | SFAデザインシステムに定義 | Recommended |
| 2 | ニュートラル・セマンティックカラー | SFAに定義 | Recommended |
| 3 | タイポグラフィ（フォント・サイズ） | SFAに定義 | Recommended |
| 4 | コンポーネント（Button, Card, Badge等） | SFAに定義 | Recommended |
| 5 | レスポンシブブレークポイント | SFAに定義 | Recommended |
| 6 | カラー使用ルール（ハードコード禁止） | SFA・CLAUDE.md | Required |
| 7 | Design Tokens | 未整備 | Future |
| 8 | アクセシビリティ（WCAG） | 個別対応 | Future |
| 9 | Tailwind CSS v4 移行（CSS-first化） | 未定義 | Experimental |

**Tailwind CSS v4 対応方針（Experimental）**:

- v4では `tailwind.config.js` の color 直書きが廃止 → CSS変数（`@theme` ブロック）ベースへ移行
- 共通テーマ定義ファイル候補: `00_CommonDocs/06_共通デザインシステム/theme.css`

  ```css
  @theme {
    --color-primary: oklch(0.6 0.18 250);
    --color-secondary: oklch(0.5 0.12 200);
    --font-sans: "Inter", sans-serif;
  }
  ```

- 各システムは `theme.css` をインポートするのみでブランド統一
- **適用タイミング**: TBD #3 の判断後。新規案件から段階的に検証

**現状ベース候補**: `REDISH_SFA/docs/03_ルール・ガイドライン/デザインシステム.md`
**提案**: `00_CommonDocs/06_共通デザインシステム/` を新設。ただし共通化対象とSFA固有要素を分離してから反映（§5.1参照）

### 4.4 UIルール・コンポーネント活用

| # | 項目 | 現状 | 適用レベル |
|:-:|------|------|:----------:|
| 1 | 共通コンポーネント一覧 | 00_CommonDocs/README.md | Required |
| 2 | 新規UI作成時のチェック | 共通コンポーネントチェックルール | Required |
| 3 | 共通化提案条件 | 2箇所以上、他システム見込み等 | Required |
| 4 | redish_shared_components 使用方法 | READMEに記載 | Recommended |
| 5 | 00_CommonDocs 実装済み確認 | 運用フロー図 | Required |

**正本**: `00_CommonDocs/README.md`

### 4.5 コード規約

| # | 項目 | 現状 | 適用レベル |
|:-:|------|------|:----------:|
| 1 | TypeScript厳格モード | CLAUDE.md | Required |
| 2 | any型禁止（unknown推奨） | CLAUDE.md | Required |
| 3 | ハードコード色禁止 | CLAUDE.md | Required |
| 4 | 1ファイル1コンポーネント | CLAUDE.md | Required |
| 5 | 200-400行目安、800行上限 | CLAUDE.md | Required |
| 6 | API呼び出し try-catch 統一 | CLAUDE.md | Required |
| 7 | 環境変数管理（.env.local） | CLAUDE.md | Required |
| 8 | 日本語コメント推奨 | CLAUDE.md | Recommended |
| 9 | 命名規則（コンポーネント・ファイル） | 各システムでばらつき | Recommended |
| 10 | インポート順序・パスエイリアス | 未定義 | Recommended |

**正本**: `develop/CLAUDE.md`、`docs_claude/開発ルール_共通.md`

### 4.6 バックエンドガードレール

| # | 項目 | 現状 | 適用レベル |
|:-:|------|------|:----------:|
| 1 | 認証・認可（Supabase Auth統一） | CLAUDE.md | Required |
| 2 | RLSポリシー必須 | CLAUDE.md | Required |
| 3 | データ整合性（UUID、FK、NOT NULL） | CLAUDE.md | Required |
| 4 | セキュリティ（パラメータ化クエリ） | CLAUDE.md | Required |
| 5 | 監査証跡（created_at/updated_at） | CLAUDE.md | Required |
| 6 | エラーハンドリング | CLAUDE.md | Required |
| 7 | RLS SELECTラッパー | 未定義 | Required |
| 8 | フィルタリング列インデックス必須 | 未定義 | Required |
| 9 | SECURITY DEFINER関数 | 未定義 | Experimental |

**RLS最適化原則（#7, #8 = Required / #9 = Experimental）**:

1. **SELECTラッパー** [Required]: `auth.uid() = user_id` ではなく `((select auth.uid()) = user_id)` を常に使用
   - PostgreSQLが関数呼び出しを1回にキャッシュし、行ごとの再評価を排除
2. **インデックス強制** [Required]: ポリシー内フィルタリング列（user_id, org_id等）には必ずインデックスを付与
   - インデックスなし = 逐次スキャン = データ量比例で劣化
3. **SECURITY DEFINER関数** [Experimental]: 3テーブル以上の結合を伴う複雑な権限チェックは security definer 関数でRLSオーバーヘッドを回避
   - 関数内部で必ず `auth.uid()` 照合を実施（RLSバイパスのため厳格な内部チェックが必須）

**正本**: `develop/CLAUDE.md`、`docs_claude/開発ルール_共通.md`

### 4.7 Git・ブランチ運用

| # | 項目 | 現状 | 適用レベル |
|:-:|------|------|:----------:|
| 1 | Conventional Commits | CLAUDE.md | Required |
| 2 | ブランチ命名（feature/fix/hotfix） | CLAUDE.md | Required |
| 3 | main直接コミット禁止 | CLAUDE.md | Required |
| 4 | PRレビュー必須 | CLAUDE.md | Required |
| 5 | コミット前 tsc --noEmit | User Rules | Recommended |

### 4.8 AI開発ワークフロー

**人間/AI 役割分担（Delegate-Review-Own フレームワーク）**:

| 開発フェーズ | AIが担う（委譲） | 人間が担う（判断・所有） |
| --- | --- | --- |
| 計画・スコープ定義 | フィジビリティ分析・サブタスク分解・依存関係特定 | 戦略的優先順位・長期技術方針・リソース配分 |
| 設計・プロトタイピング | ボイラープレート生成・型定義の提案 | アーキテクチャパターン確立・UX方向性 |
| ビルド・実装 | API実装・UI構築・テストコード生成 | 正確性の検証・ドメインロジックの調整 |
| コードレビュー | any型乱用・ハードコード色・N+1問題の検出 | アーキテクチャ整合性確認・要件との一致検証 |

| # | 項目 | 現状 | 適用レベル |
|:-:|------|------|:----------:|
| 1 | セッション開始時プロトコル | CLAUDE.md | Required |
| 2 | セッション終了時（/session-close） | CLAUDE.md、session-closeスキル | Required |
| 3 | コンテキスト保護（_再開ガイド） | CLAUDE.md | Required |
| 4 | Ops Dashboard 参照 | CLAUDE.md | Required |
| 5 | CEOタスク・気づき管理 | ceo-task-managerスキル | Recommended |

**正本**: `develop/CLAUDE.md`

### 4.9 新規システム作成手順

| # | 項目 | 現状 | 適用レベル |
|:-:|------|------|:----------:|
| 1 | 作成前チェック | 新規システム作成チェックリスト | Required |
| 2 | L1必須項目 | 同上 | Required |
| 3 | L2推奨項目 | 同上 | Recommended |
| 4 | 作成後チェック | 同上 | Required |
| 5 | .env.local.example | 推奨のみ | Required（L1必須に格上げ） |

**正本**: `00_CommonDocs/04_運用ルール/新規システム作成チェックリスト.md`

### 4.10 SPEC駆動開発・設計パターン

**SPEC作成の判定基準**:
- SPECは全件必須ではない
- 以下の場合に必須とする:
  - 複数ファイル（3ファイル以上）に影響する機能開発
  - セキュリティ・パフォーマンス・データ整合性に関わる変更
  - 他システムとのAPI連携
- 軽微修正、1-2ファイル修正、試作は対象外とする

| # | 項目 | 現状 | 適用レベル |
|:-:|------|------|:----------:|
| 1 | SPEC作成判定基準 | CLAUDE.md、vaults sync | Required |
| 2 | 保管場所（.kiro/specs） | CLAUDE.md | Required |
| 3 | デュアルレイヤー要件定義 | vaults sync SPEC定義 | Required |
| 4 | Server-Driven UI | 00_CommonDocs/02_設計パターン | Recommended |
| 5 | UI状態永続化（usePersistedState） | 同上 | Recommended |

**正本**: `vaults sync/.../SPECの定義と運用原則_v2.0.md`、`00_CommonDocs/02_設計パターン/`

### 4.11 品質・ツール

| # | 項目 | 現状 | 適用レベル |
|:-:|------|------|:----------:|
| 1 | ESLint 共通ルール | 各システムで個別 | Recommended |
| 2 | Prettier | 未統一 | Recommended |
| 3 | 型チェック必須（tsc --noEmit） | User Rules で要求 | Required |
| 4 | コミット前フック（husky + lint-staged） | 未導入 | Future |
| 5 | テスト方針（単体・E2E） | Vitest/Playwright は一部のみ | Recommended |

### 4.12 AI・開発環境

| # | 項目 | 現状 | 適用レベル |
|:-:|------|------|:----------:|
| 1 | .cursorrules テンプレート | 各システムに個別定義（13件） | Recommended |
| 2 | AGENTS.md テンプレート | 削除済み（GitHub Copilot Agent未使用のため） | Future |
| 3 | CLAUDE.md 継承ルール | develop/CLAUDE.md を親とする | Required |
| 4 | MCP/Plugin 推奨構成 | CLAUDE.md | Recommended |
| 5 | Git Worktrees によるクロスリポジトリ作業 | 未定義 | Experimental |

**Git Worktrees によるクロスリポジトリ対応（Experimental）**:

複数リポジトリを跨ぐ作業時は Git Worktrees で単一作業ディレクトリにまとめ、AIに親ディレクトリ全体を読み込ませる。

```text
例: feature/login-revamp が frontend と ai-core の両方に影響する場合
/work/
├── redish_sfa/         (worktree: feature/login-revamp)
└── redish_ai_core/     (worktree: feature/login-revamp)
→ AIに /work/ 全体を読み込ませて作業
```

### 4.13 インフラ・デプロイ

| # | 項目 | 現状 | 適用レベル |
|:-:|------|------|:----------:|
| 1 | 環境変数命名規則 | 未定義 | Recommended |
| 2 | .env.local.example | 推奨のみ | Required（L1必須に格上げ） |
| 3 | Supabase マイグレーション命名 | 未統一 | Future |
| 4 | Vercel デプロイ設定 | 各システムで個別 | Future |
| 5 | ポート番号割当（3000番台） | 競合あり | Recommended |

### 4.14 API・データ

| # | 項目 | 現状 | 適用レベル |
|:-:|------|------|:----------:|
| 1 | API エラーレスポンス形式 | try-catch は推奨、形式は未定義 | Recommended |
| 2 | API バージョニング | 未定義 | Future |
| 3 | ページネーション形式 | 未統一 | Future |

### 4.15 ドキュメント・意思決定

| # | 項目 | 現状 | 適用レベル |
|:-:|------|------|:----------:|
| 1 | ADR（Architecture Decision Record） | vaults sync に ADR あり | Future |
| 2 | README 必須項目 | 未定義 | Future |
| 3 | CHANGELOG 形式 | 未定義 | Future |

### 4.16 セキュリティ・運用

| # | 項目 | 現状 | 適用レベル |
|:-:|------|------|:----------:|
| 1 | シークレット管理・誤コミット防止 | .env.local 推奨 | Required |
| 2 | 依存関係の脆弱性スキャン | 未定義 | Future |
| 3 | アクセシビリティ（WCAG） | 個別対応 | Future |

### 4.17 その他

| # | 項目 | 現状 | 適用レベル |
|:-:|------|------|:----------:|
| 1 | 環境構築手順（Node, Supabase CLI） | 各システムで個別 | Recommended |
| 2 | Node バージョン | 未統一 | Future |
| 3 | npm/pnpm の統一 | npm が主 | Future |
| 4 | Storybook | 未導入 | Future |
| 5 | オンボーディング手順 | 未整備 | Future |

---

## 5. 重要論点と方針

### 5.1 共通デザインシステム

**方針**:
- SFA文書はベース候補とするが、即時に全社正本へ昇格させる前提では扱わない
- まずは `共通化対象` と `SFA固有要素` を分離してから共通版を作る
- 分離結果に基づいて `00_CommonDocs/06_共通デザインシステム/` の構成を確定する

**リスク**: SFA正本の横展開は速いが、他システムの文脈差を潰す恐れがある。共通化対象の切り分けを先行させる。

### 5.2 SPEC運用

**方針**:
- SPECは全件必須ではない
- 既存ルールに従い、条件付き必須とする（§4.10参照）
- 軽微修正、1-2ファイル修正、試作は対象外

### 5.3 Experimental 項目の扱い

以下は Phase 1 で制度化せず、検討枠として扱う。

- Tailwind CSS v4 完全移行
- Git Worktrees の標準化
- Turborepo 導入
- SECURITY DEFINER の全体標準化

**運用ルール**: Experimental項目は、明示的なCEO承認なくRequired/Recommendedとして適用してはならない。

---

## 6. スコープ定義

### 6.1 In Scope（Phase 1A: ハブ文書整備）

- `REDISH開発プロトコル.md` の作成（章立て + 正本リンク + 役割明文化）
- `README` からの導線整備
- 正本マッピング表の確定

### 6.2 In Scope（Phase 1B: 共通デザインシステム設計）

- `06_共通デザインシステム/` の新設
- SFAデザインシステムを起点とした共通化対象の整理
- 共通化する項目 / しない項目の切り分け

### 6.3 In Scope（Phase 1C: テンプレート・チェックリスト反映）

- `.cursorrules` テンプレート案
- `新規システム作成チェックリスト` の更新案（.env.local.example L1必須化）

### 6.4 Out of Scope（Phase 1）

- 既存システムの全面改修
- 既存フォルダ構成の強制統一
- Tailwind CSS v4 の全システム一括移行
- Turborepo への移行実施
- Storybook、i18n、Vercel共通設定の制度化

---

## 7. 開発計画

### Phase 1A: ハブ文書整備（1-2日）

| # | タスク | 成果物 |
|:-:|--------|--------|
| 1 | 本企画書の承認 | 承認済み企画書 |
| 2 | ハブ文書の章立て確定 | `REDISH開発プロトコル.md` 骨子 |
| 3 | 正本一覧・導線整理 | 正本マッピング表 |
| 4 | `README` 導線更新案作成 | 更新案 |

### Phase 1B: 共通デザインシステム設計（2-4日）

| # | タスク | 成果物 |
|:-:|--------|--------|
| 1 | SFAデザインシステム分析 | 共通化候補一覧 |
| 2 | 共通項目 / 個別項目の切り分け | 分類表 |
| 3 | `06_共通デザインシステム/` 構成案作成 | フォルダ設計 |
| 4 | 共通版ドラフト作成 | 各文書ドラフト |

### Phase 1C: テンプレート・チェックリスト反映（1-2日）

| # | タスク | 成果物 |
|:-:|--------|--------|
| 1 | `.cursorrules` テンプレート案 | テンプレート |
| 2 | 新規システム作成チェックリスト更新案 | 更新案 |
| 3 | `.env.local.example` 必須化 | 反映案 |

### Phase 2: 実運用検証（1-2週間）

- 新規システムまたは改修案件で試験適用
- AI参照導線の有効性確認
- 過不足の抽出
- v1.1 反映

### Phase 3: 継続改善（四半期）

- 差分レビュー
- 正本との同期確認
- Experimental項目の昇格可否判断
- 運用負荷の見直し

---

## 8. 成功指標（KPI）

| 指標 | 目標値 | 測定方法 | 測定主体 |
|------|:------:|---------|---------|
| 新規システム立ち上げ時間 | 30-50%短縮 | 初回セットアップ所要時間比較 | AI-CTO |
| 正本参照迷いの削減 | 初回確認往復を半減 | 着手時の確認回数を記録 | AI-CTO |
| デザイン一貫性 | 共通トークン利用率の向上 | PRレビュー項目で確認 | 開発担当 |
| L1必須文書整備率 | 100% | 新規作成チェックリスト確認 | AI-CTO |
| プロトコル更新鮮度 | 四半期ごと更新判断 | 更新履歴確認 | AI-CTO |

---

## 9. リスクと対策

| リスク | 影響 | 対策 |
|--------|------|------|
| ハブ文書が肥大化し参照されない | 中 | 要約と正本リンク中心に保つ |
| 正本との乖離 | 高 | 正本更新時のみ追従。四半期レビュー実施 |
| SFA起点の共通化が過剰適用になる | 高 | 共通化対象と固有要素を分離してから反映 |
| 実験項目が必須ルールとして誤解される | 中 | ラベル管理で Required/Experimental を分離 |
| 既存システムへの負荷が高い | 中 | 新規優先、既存は段階適用 |

---

## 10. TBD（未決定事項）

### 制度判断

| # | 事項 | 判断材料 | 期限 |
|---|------|---------|------|
| 1 | 共通デザインシステムの正本を独立させるか | SFA固有要素の切り分け結果 | Phase 1B 完了時 |
| 2 | `develop/CLAUDE.md` にハブ文書参照を追加するか | CLAUDE肥大化と参照利便性の比較 | CEO判断 |

### 技術実験

| # | 事項 | 判断材料 | 期限 |
|---|------|---------|------|
| 3 | Tailwind CSS v4 を新規案件の標準にするか | 既存案件への影響、移行コスト | Phase 2 前 |
| 4 | Git Worktrees を標準運用にするか | 複数リポジトリ案件の頻度 | Phase 2 |
| 5 | Turborepo を検討対象に上げるか | 管理コスト、CI/CDボトルネック | Phase 2 開始前 |

---

## 11. 付録

### A. 対象システム一覧

対象システム数の正式定義は本付録を正本とする。本文では「複数システム横断」と記載し、数の固定表現は避ける。

| # | システム | フォルダ | 種別 |
|:-:|---------|---------|------|
| 1 | SFA | REDISH_SFA | システム |
| 2 | 開業 | redish_opening_system | システム |
| 3 | 開業Ops | redish_opening_ops | システム |
| 4 | CSD | redish_csd | システム |
| 5 | BPM | redish_bpm_system | システム |
| 6 | Billing | redish_billing_system | システム |
| 7 | Tax | redish_tax_system | システム |
| 8 | Evolution | redish_evolution_system | システム |
| 9 | DevBridge | redish_DevBridge | システム |
| 10 | ai-core | redish_ai_core | システム |
| 11 | CEO CC | redish_ceo_command_center | システム |
| 12 | DevOps | redish_devops_system | システム |
| 13 | Content | redish_content_system | システム |
| 14 | AI Partner | redish_ai_partner_system | システム |
| 15 | Data Ingestion | redish_data_ingestion | システム |
| 16 | Integration | redish_integration | システム |
| 17 | Management Dashboard | redish_management_dashboard | システム |
| 18 | Marketing Ops | redish_marketing_ops | システム |
| 19 | Structured Data Hub | redish_structured_data_hub | システム |
| 20 | Shared Components | redish_shared_components | 共有ライブラリ |

> **集計**: 19システム + 1共有ライブラリ = 20フォルダ。本プロトコルの対象範囲はこの全フォルダ。

### B. AI起動インストラクション標準テンプレート（改訂案）

`.cursorrules_TEMPLATE` および `AGENTS_TEMPLATE.md` の冒頭に組み込む共通インストラクション。

```text
あなたはREDISH開発プロトコルを参照しながら開発を支援するシニア・アーキテクトです。

【参照優先順位】
1. 対象システム固有ルール
2. develop/CLAUDE.md
3. 00_CommonDocs の正本群
4. 本プロトコル

【必須ルール】
- 実装前に、SPEC必須条件に該当するかを判定してください
- UI実装時は共通デザインシステムおよび既存コンポーネントを優先参照してください
- ハードコードカラーは禁止です
- TypeScript で any 型は禁止、unknown を優先してください
- コミット前に tsc --noEmit を実行してください

【補足】
- SPECは全件必須ではありません
- Experimental 項目は、明示承認なく標準ルールとして適用しないでください
```

### D. 実装パターン集（使い方早見表）

各改善項目の具体的な実装例。プロトコル本文の対応§を実際に使う際の参照先。

---

#### D-1. RLS最適化3原則（§バックエンドガードレール対応）

```sql
-- ❌ 現状（遅い）: 行ごとにauth.uid()が評価される
create policy "own_rows" on orders
  for select using (auth.uid() = user_id);

-- ✅ 修正後（速い）: SELECTラッパーで1回評価・キャッシュ
create policy "own_rows" on orders
  for select using ((select auth.uid()) = user_id);

-- ✅ インデックスも必ず追加
create index on orders(user_id);

-- ✅ 複雑な権限（3テーブル結合）はSECURITY DEFINER関数へ
create function check_member_access(org_id uuid)
returns boolean
language sql
security definer  -- RLSをバイパスするため内部チェック必須
as $$
  select exists (
    select 1 from org_members
    where organization_id = org_id
      and user_id = (select auth.uid())
      and role in ('admin', 'member')
  );
$$;
```

---

#### D-2. Tailwind CSS v4（§デザインシステム対応）[Experimental]

> **✅ Phase 1B 完了 (2026-03-08)**: `06_共通デザインシステム/` は新設済み。`theme.css`（v4用）・`theme-variables.css`（v3/v4共通）・ドキュメント群が揃っている。

```css
/* 実装済み: 00_CommonDocs/06_共通デザインシステム/theme.css（v4用） */
@theme {
  --color-primary-500: #00a4c5;  /* REDISH コーポレートカラー */
  --color-primary-600: #0083a0;
  --font-sans: "Noto Sans JP", sans-serif;
}
```

```css
/* 各システム src/app/globals.css */
@import "../../../../00_CommonDocs/06_共通デザインシステム/theme.css";
@import "tailwindcss";
```

```tsx
/* ✅ CSS変数を使う */
<button className="bg-[--color-primary] text-white">送信</button>

/* ❌ ハードコード禁止 */
<button className="bg-blue-600 text-white">送信</button>
```

---

#### D-3. 人間/AI役割分担（§AI開発ワークフロー対応）

実際の進め方:

```text
CEOから: 「SFAに請求書一括送信機能を追加したい」

【AIが担う（委譲）】
→ 既存コードとの依存関係特定（受注テーブル・メール送信API等）
→ SPEC.md のドラフト生成
→ ボイラープレートコード生成
→ テストコード生成

【人間が担う（判断・所有）】
→ 「一括送信の上限は何件か」「失敗時の挙動はどうするか」を確定
→ SPEC.md の承認（Go / Hold）
→ デプロイ最終確認
```

---

#### D-4. Git Worktrees（§AI開発環境対応）[Experimental]

```bash
# SFAとai-coreを跨ぐ作業（例: ログイン周りの刷新）
mkdir /work/login-revamp && cd /work/login-revamp

git -C ~/develop/REDISH_SFA worktree add ./sfa feature/login-revamp
git -C ~/develop/redish_ai_core worktree add ./ai-core feature/login-revamp

# このディレクトリをClaude Codeで開く
# → AIが sfa/ と ai-core/ を横断してコードを追跡できる

# 作業完了後クリーンアップ
git -C ~/develop/REDISH_SFA worktree remove ./sfa
git -C ~/develop/redish_ai_core worktree remove ./ai-core
```

---

#### D-5. Turborepo導入判断チェックリスト（TBD #5対応）[Future]

以下のうち3つ以上該当したら Phase 2 前に本格検討:

```text
□ 週2回以上「ライブラリのバージョンが合わない」が発生している
□ 共通コンポーネント更新後の全システム反映に1日以上かかっている
□ CI/CDの待ち時間が15分超のシステムが3つ以上ある
□ 新システム作成時の依存関係設定に2時間以上かかっている
□ 同じバグが複数リポジトリに重複している
```

---

#### D-6. プロトコル自己進化（Phase 3 実施手順）

四半期ごとにClaude Codeへ渡すプロンプト:

```text
以下のタスクを実行してください。

目的:
- REDISH開発プロトコルと現在のコードベースの乖離を検出する

対象:
- プロトコル: 00_CommonDocs/docs/REDISH開発プロトコル.md
- 現状コード: develop/ 配下のシステム（サンプル3-5件）

検出項目:
1. プロトコルで Required とされているが未実装のもの
2. 複数システムで実施されているがプロトコル未記載のパターン
3. バージョンが古いライブラリ・廃止API

期待結果:
- 乖離リスト（項目・該当システム・推奨対応）
- プロトコル更新案ドラフト（追加/削除/修正）
完了条件:
- [ ] 乖離リストをCEOに提示
- [ ] 更新案をプロトコルに反映（CEO承認後）
```

---

#### D-7. AIインストラクション標準テンプレート（付録B改訂版）

`.cursorrules_TEMPLATE` の先頭に配置する完全版:

```text
# REDISH開発プロトコル準拠

あなたはREDISH開発プロトコルを参照しながら開発を支援するシニア・アーキテクトです。

【参照優先順位】
1. 対象システム固有ルール（.cursorrules プロジェクト差分）
2. develop/CLAUDE.md
3. 00_CommonDocs の正本群
4. 本プロトコル

【Required（必須）】
- TypeScript any 禁止、unknown + 型ガードを使用
- Supabase RLS: 必ず ((select auth.uid())) ラッパーを使用
- RLS フィルタリング列（user_id, org_id等）にインデックスを付与
- ハードコードカラー禁止（Tailwind CSS変数または共通カラー定義を使用）
- コミット前: tsc --noEmit を実行

【Recommended（推奨）】
- 実装前に SPEC必須条件に該当するか判定し、該当すれば .kiro/specs/ に SPEC.md を作成
- 共通UIコンポーネント（redish_shared_components）を最優先で再利用
- 不明点は実装前に質問（Question-First アプローチ）

【注意】
- Experimental ラベルの項目は、明示承認なく標準ルールとして適用しないでください
- SPECは全件必須ではありません（判定基準はプロトコル §SPEC駆動開発 参照）
```

各システムの `.cursorrules` はこのテンプレートをコピーし、末尾にシステム固有ルールを追記するだけで完結します。

---

### C. 企画書の自己評価

| 観点 | 評価 |
|------|------|
| **Pros** | 既存正本を置き換えないハブ設計、Required/Experimental分離で制度リスク低減 |
| **Cons** | 共通デザインシステムの切り分けにSFA分析が先行して必要 |
| **総合スコア** | 8/10 |
| **次回アクション** | CEO承認後、Phase 1A着手 |

---

## 更新履歴

| 日付 | 内容 |
| ---- | ---- |
| 2026-03-08 | 初版作成（企画書 v1.0） |
| 2026-03-08 | 付録D 実装パターン集を追加（D-1〜D-7: RLS最適化・Tailwind v4・人間AI役割分担・Git Worktrees・Turborepo判断チェックリスト・プロトコル自己進化プロンプト・AIインストラクション完全版）。06_共通デザインシステム/の未作成状態を明記 |
| 2026-03-08 | v1.1: CEOレビュー反映。「唯一の開発規範」→「統合ハブ文書」に位置づけ変更。§1.3役割定義（正本/ハブ/派生）追加。§2基本方針（SSOT・運用原則）新設。Required/Recommended/Experimental/Futureラベル導入。Phase 1をA/B/Cに3分割。§5重要論点（デザインシステム慎重化・SPEC条件付き必須・Experimental運用ルール）新設。KPI計測主体追記。TBDを制度判断/技術実験に分離。付録A正本化+本文は数の固定表現を回避。付録B AI起動インストラクション改訂（参照優先順位・SPEC条件付き） |
