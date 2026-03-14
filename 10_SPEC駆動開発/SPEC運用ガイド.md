# 10 SPEC駆動開発 運用ガイド

> **正本**: このファイル（全システム共通）
> **詳細定義（正本）**: `vaults sync/.../SPECの定義と運用原則_v2.0.md`
> **適用**: develop/ 配下の全プロジェクト

---

## 基本原則

| 原則 | 内容 |
|------|------|
| 要件定義書 = デュアルレイヤー | Part A（CEO承認用）+ Part B（AI消費用）が同一文書に共存 |
| 詳細設計書 = SPEC = AI-First正本 | `.kiro/specs/` に保管。派生物ではなく**これ自体が正本** |
| What→Howの順序 | 要件変更は要件定義書 → 詳細設計書の順。逆はしない |

---

## SPEC が必要かの判断基準

| 条件 | SPEC |
|------|:----:|
| 軽微修正（1〜2ファイル）・プロトタイピング | 不要 |
| **3ファイル以上に影響する機能開発** | **必須** |
| **セキュリティ・パフォーマンス・データ整合性に関わる変更** | **必須** |
| **他システムとのAPI連携** | **必須** |

---

## 手続きフロー

```
[要件定義 — CEO + AI-CTO]
1. 企画書（L2）承認後 → 要件定義書を作成（デュアルレイヤー）
   Part A: ビジネスレイヤー（CEO向け）
   Part B: 仕様レイヤー（AI向け）
2. CEO承認（Part A）+ AI-CTO検証（Part B）

[設計 — AI-CTOが自律実行]
3. 詳細設計書=SPECを .kiro/specs/ に直接作成（AI-First）
4. tasks.md を作成（タスク分解）

[実装]
5. タスク単位で実装 → 受入基準で検証
6. 仕様変更時:
   - What変更 → 要件定義書を先に更新
   - How変更  → 詳細設計書を先に更新
```

---

## ファイル保管場所

| 文書 | 保管先 |
|------|--------|
| 要件定義書（デュアルレイヤー） | `docs/specs/` または `docs/要件定義書/` |
| 詳細設計書=SPEC（AI-First） | `.kiro/specs/<feature-name>/design.md` |
| tasks.md | `.kiro/specs/<feature-name>/tasks.md` |
| テンプレート | `02_ドキュメントテンプレート/templates/要件定義書_TEMPLATE.md` |

---

## .kiro/specs/ のフォルダ構成

```
.kiro/
└── specs/
    └── {feature-name}/        # 機能名（英語・ケバブケース）
        ├── design.md          # 詳細設計書（AI-First正本）
        ├── tasks.md           # タスク分解（実装順・依存関係）
        └── requirements.md    # 受入基準（任意）
```

---

## AI への SPEC の渡し方

```
Claude Code を開いて以下を指示する:

「.kiro/specs/{feature-name}/design.md を読んで、
 tasks.md のタスク1から順番に実装してください。
 各タスク完了後に受入基準を確認してから次に進んでください。」
```

---

## 関連

- `02_ドキュメントテンプレート/templates/要件定義書_TEMPLATE.md`
- `02_ドキュメントテンプレート/templates/詳細設計書_TEMPLATE.md`
- `develop/CLAUDE.md §SPEC駆動開発` — AI向け適用ルール（このファイルを正本として参照）
