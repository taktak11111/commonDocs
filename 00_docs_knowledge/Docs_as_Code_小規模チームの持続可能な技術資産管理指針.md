---
type: A-knowledge
tower_layer: 2F
status: draft
version: v0.1
date: 2026-03-10
primary_author: 外部記事要約
concepts: [Docs-as-Code, doc-evolve, MkDocs, メタデータ戦略, Vale, textlint, Definition of Done, 情報の鮮度]
---

# Docs as Code による小規模開発チームの変革

> 持続可能な技術資産管理の徹底ガイドライン — ドキュメントを「生きた資産」へ

---

## 要約（10行）

ドキュメントはプロダクト品質の核心でありながら、多くのチームで「後回しの負担」として扱われてきた。Docs as Code（DaC）は、ドキュメントをソースコードと同様のツール・プロセス・ワークフローで管理する思想であり、情報の乖離（ドリフト）を防ぎ、開発の機敏性と正確性を両立させる。核心はプレーンテキスト形式、VCS統合、自動化テスト・ビルド、ピアレビューの4柱である。小規模チーム（3〜10名）はシンプルさを活かし、属人化解消・オンボーディング短縮・非同期意思決定を実現できる。MkDocs + Material テーマが小規模チームの「黄金律」であり、OpenAPI による API ドキュメント自動化、Git-backed CMS（TinaCMS/GitBook）による非エンジニアとの橋渡しが推奨される。Definition of Done への組み込み、CI/CD によるリンク切れ検知・プレビュー生成、Vale/textlint による文体一貫性、メタデータ（owner, review_cycle）による鮮度管理が持続可能性の鍵となる。

---

## REDISHにおける活用ポイント

- **00_CommonDocs と DaC の整合**: `00_CommonDocs/` 配下の規約・テンプレートを、DaC の推奨ディレクトリ構造（/docs, /api, /guides, /architecture, /reference, /ops）と照合し、`01_フォルダ構成` を補強する
- **Definition of Done への組み込み**: PR テンプレートに「ドキュメントは更新されましたか？」チェックボックスを追加。`07_Git運用` に明記する
- **MkDocs + Material の採用検討**: 既存の `.kiro/specs/`、`docs/` を MkDocs でビルドし、全文検索・ダークモード・レスポンシブを提供。IDP（2本目）の TechDocs と連携可能
- **API ドキュメントのスキーマ駆動**: OpenAPI/Swagger を必須とし、`13_インフラ・API` に「実装からドキュメントを自動生成」を追加。Redoc/Swagger UI プラグインでオープンソース範囲内で構築
- **非エンジニアとの橋渡し**: 企画書・要件定義書を Git 管理する際、TinaCMS / Decap CMS / GitBook を検討し、PM や CEO がブラウザで編集できる環境を整える
- **CI/CD による品質担保**: ビルド可能性テスト、リンク切れ検知、PR ごとのプレビュー（Vercel/Netlify）、自動デプロイを GitHub Actions で構築。リンク切れはマージブロック条件とする
- **textlint の導入**: `preset-ja-technical-writing` で日本語技術文書の品質を担保。一文100文字制限、二重否定禁止、専門用語辞書登録を CI に組み込む
- **メタデータ戦略**: Markdown フロントマターに `owner`、`last_reviewed`、`review_cycle`、`expires` を定義。180日経過で Issue/Slack 通知する GitHub Actions を構築
- **健康指標（Health Metrics）**: ドキュメント網羅率（85%以上）、情報の鮮度（90日以内）、リンク健全性（0）、実効性（コードサンプルビルド成功率100%）を `11_品質・ツール` に追加
- **AI 活用の基盤**: DaC で構造化されたプレーンテキスト群は AI エージェントの最適なコンテキストソースとなる。`08_AI開発ワークフロー` のコンテキスト Sharding と連携

---

## doc-evolve と Docs as Code の関係整理と提案

### 両者の役割分担

| 観点 | Docs as Code (DaC) | doc-evolve |
|------|-------------------|------------|
| **レイヤー** | インフラ・プロセス（How） | 意味・構造（What） |
| **責務** | 保存・バージョン・ビルド・デプロイのワークフロー | REDISH固有の型定義・メタデータ・AI解釈可能な構造 |
| **対象** | あらゆる Markdown ドキュメント | vaults sync / 設計哲学 / 企画書等の重要文書 |
| **自動化** | CI/CD、リンク切れ検知、プレビュー | init / format / check の3モード（format は承認ゲート付き） |

### 関係の整理

- **DaC は基盤、doc-evolve はその上の意味レイヤー**  
  DaC が「Git で管理し、PR で更新し、CI で検証する」プロセスを提供する一方、doc-evolve は `type` × `tower_layer` の2軸、最上位定義、Progressive Disclosure など、REDISH の文書が「進化する媒介」として機能するための構造を定義する。

- **メタデータの接続**  
  DaC の `owner`, `last_reviewed`, `review_cycle`, `expires` と、doc-evolve の `review_cycle`（改訂/立ち返りサイクル）、`status`、`knowledge_state` は相互補完的。同一 frontmatter に統合し、鮮度管理と構造監査を一体的に扱える。

- **CI パイプラインでの連携**  
  DaC の CI に `doc-evolve check` 相当の構造監査を組み込む。`/doc-evolve check --all` を定期実行し、`type`/`tower_layer` 欠落、最上位定義の有無、目次乖離などを検出し、マージ前の品質ゲートとする。

### REDISH における統合提案

1. **doc-evolve = DaC 上の REDISH 意味レイヤー**  
   DaC のディレクトリ構造（/docs, /architecture, /reference）を前提に、doc-evolve の `type`（A-knowledge, B-plan 等）と `tower_layer`（B1〜5F）で配置と役割を定義する。

2. **frontmatter の統合スキーマ**  
   DaC の `owner`, `last_reviewed`, `review_cycle`, `expires` に加え、doc-evolve の `type`, `tower_layer`, `knowledge_state`, `concepts`, `birth_atoms` を必須/推奨として定義。`02_ドキュメントテンプレート` に統合テンプレートを追加する。

3. **CI への doc-evolve check 組み込み**  
   vaults sync および develop の docs 変更時に、`doc-evolve check` を実行。高・中重大度の検出時はマージをブロックするか、必須チェックとして扱う。

4. **format の適用範囲**  
   A/B 型（知的資産・企画・設計書）は doc-evolve format の対象。DaC の PR フローに「該当文書は doc-evolve format 済みか」をチェック項目として追加する。

5. **役割の分担**  
   - **DaC**: 執筆の摩擦削減、リンク切れ検知、プレビュー、自動デプロイ  
   - **doc-evolve**: AI が読んだ瞬間に文脈を理解できる構造、照合基準としての一貫性、進化する媒介としての設計

---

## 原文構造（見出し・要旨）

### ソフトウェアドキュメンテーションの進化と Docs as Code の哲学的背景

従来の Word/Wiki/CMS はコードの変更速度に追いつけず「情報の乖離（ドリフト）」を招く。DaC はドキュメントをコードと同じライフサイクルに乗せ、開発者の日常ワークフローに組み込む。

**核心的な4柱**:
1. プレーンテキスト形式
2. VCS（Git）への統合
3. 自動化されたテストとビルド
4. ピアレビューによる品質担保

---

### 小規模開発チームにおける Docs as Code 導入の戦略的優位性

#### 組織文化の醸成と属人化の解消

- 暗黙知をコードリポジトリという共有財産に還元
- エディタと Git で執筆 → 心理的障壁が低い
- 優れたドキュメントはオンボーディングの「スーパーパワー」
- 会議短縮・非同期意思決定で開発時間を守る

#### DaC 導入による定量的・定性的メリットの比較

| 評価軸 | 従来（Wiki/CMS） | Docs as Code | 小規模チームへの影響 |
|--------|-----------------|--------------|---------------------|
| 執筆の摩擦 | ブラウザ操作、ツール分離 | エディタで完結 | 更新頻度向上 |
| バージョン管理 | 履歴追いにくい | Git、Commit メッセージ | 変更理由が永久に残る |
| レビュープロセス | 属人的、承認不明確 | PR によるピアレビュー | 技術的正確性を担保 |
| 情報の鮮度 | 手動更新、忘れられがち | 同一 PR で更新、自動ビルド | コードと同期 |
| デプロイ | 手動アップロード | CI/CD 自動公開 | ミス排除、常に最新 |

---

### 実践的技術スタックの選定：小規模チームに適したツールの組み合わせ

#### 静的サイトジェネレーター（SSG）の選定基準

| ツール | 核心的特徴 | 推奨チーム | 小規模チーム向け |
|--------|------------|-----------|------------------|
| MkDocs (Material) | Python製、シンプル・高速、プラグイン豊富 | 技術ドキュメント全般 | **黄金律**。設定簡単、検索強力。Python 環境が必要 |
| Docusaurus | React/Meta製、多言語・バージョン管理 | フロントエンド中心 | 拡張性高いが構成が重い |
| Hugo | Go製、極めて高速 | コンテンツ量膨大 | ビルド短縮。テンプレート言語の学習コスト |
| Sphinx | Python標準、数式・相互参照・PDF | 科学計算・ハードウェア | 表現力高い。reStructuredText 習得が困難 |

#### API ドキュメンテーションの自動化と同期

- OpenAPI (Swagger) によるスキーマ駆動
- コード変更を検知して API リファレンスを自動更新
- MkDocs/Docusaurus + Redoc/Swagger UI プラグインでオープンソース範囲内で構築可能

#### 非エンジニアとの橋渡し：Git-backed CMS

| ツール | 特徴 |
|--------|------|
| TinaCMS / Decap CMS | Markdown を Git に保持したまま、ブラウザで Notion 風編集。保存で自動 Git コミット |
| GitBook | GitHub/GitLab 同期。エンジニアは Markdown、非エンジニアはリッチエディタで双方向同期 |

---

### 運用ワークフローの設計：PR と CI/CD による品質の自動担保

#### 「完了の定義（Definition of Done）」への組み込み

- 新機能完了条件に「ドキュメントの更新」を明示
- PR テンプレートに「ドキュメントは更新されましたか？」チェックボックスを追加

#### CI/CD パイプラインによる継続的検証

1. **ビルド可能性のテスト**: SSG による HTML 変換がエラーなく完了するか
2. **リンク切れの自動検知**: マージのブロック条件とする
3. **プレビュー生成**: PR ごとに Vercel/Netlify/Cloudflare Pages で一時デプロイ
4. **自動デプロイ**: メインブランチマージで本番反映

---

### 品質管理の極意：リンターとスタイルガイドによる一貫性の確保

#### Vale による「散文のリンティング」

- 自然言語に対するリンター。スタイルガイドをコードで定義
- Oxford Comma 強制、不適切表現（simply, easily, just）の検知、ラテン語略語（e.g., i.e.）の禁止

#### 日本語ドキュメントにおける textlint の活用

- `preset-ja-technical-writing` で技術文書品質を維持
- 一文100文字（厳しめなら90文字）制限、二重否定禁止、専門用語辞書登録

---

### メンテナンス性の向上：情報の陳腐化を防ぐメタデータ戦略とガバナンス

#### ドキュメントの「鮮度」と「責任」の定義

```yaml
---
title: 本番環境のデプロイ手順
owner: @reliability_engineer
last_reviewed: 2025-01-15
review_cycle: 180  # 日数
expires: 2025-07-15
---
```

- GitHub Actions で「最終レビューから180日経過」を検知し、Issue 作成・Slack 通知

#### ドキュメントの健全性を可視化するメトリクス

| 指標 | 定義 | ターゲット | 改善アクション |
|------|------|-----------|---------------|
| ドキュメント網羅率 | Documented / Total × 100 | 85%以上 | 新機能リリース時の文書化プロセス見直し |
| 情報の鮮度 | Current - Last Review | Δt ≤ 90日 | 古いドキュメントの自動通知・廃棄 |
| リンク健全性 | Broken Links 数 | 0 | CI でリンクチェッカー導入 |
| 実効性 | コードサンプルビルド成功率 | 100% | doctest, mkdocs-gallery 活用 |

---

### 小規模チームのためのディレクトリ構造と階層化の標準

| パス | 内容 |
|------|------|
| /docs | 全ユーザー向けドキュメント |
| /api | OpenAPI スキーマ、API リファレンス |
| /guides | チュートリアル、ハウツー |
| /architecture | ADR、C4 モデル図 |
| /reference | 用語集、コーディング規約、設定パラメータ |
| /ops | 運用マニュアル、Runbooks |
| README.md | 全体像、クイックスタート |
| CONTRIBUTING.md | 修正・提出ルール |

**命名**: 小文字、ハイフン（ケバブケース）、OS 互換性・URL 一貫性を確保

---

### 結論：Docs as Code による持続可能な開発エコシステムの構築

成功の核心3点：

1. **小さく始める**: `docs/` フォルダを作り、README を一行直すことから
2. **自動化を味方につける**: MkDocs、PR チェックリスト、Vale/textlint をガードレールに
3. **執筆の摩擦を極限まで下げる**: エディタで完結、コードと同じ PR で更新

**AI との接続**: DaC で構造化されたプレーンテキスト群は、AI エージェントの最適なコンテキストソースとなる。今日の DaC ワークフロー確立は、将来の AI 活用の基盤を築く。
