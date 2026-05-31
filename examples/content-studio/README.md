# 例: コンテンツ制作組織（content-studio）

「YouTube/note/X を1人で回している発信者」が、リサーチ〜執筆〜公開〜分析を AI チームに任せる構成例。
工程ベースで役割を分けたパターン。`max_threads = 4`（小規模）。

## 組織図

```
editor-in-chief（司令塔）— 依頼を受けて各担当に割り振り、KPI で最終チェック
├─ researcher    — テーマのリサーチ・一次情報の収集
├─ writer        — リサーチを元に本文を執筆
├─ seo-optimizer — 検索意図・タイトル・内部リンクを最適化
└─ analyst       — 公開後の数値を集計し、次テーマを提案
```

## フォルダ構成

```
content-studio/
├── AGENTS.md                 # 全社ルール＋司令塔の動き方
├── config.toml               # max_threads=4 / max_depth=1
├── .codex/agents/
│   ├── editor-in-chief.toml
│   ├── researcher.toml
│   ├── writer.toml
│   ├── seo-optimizer.toml
│   └── analyst.toml
├── roles/
│   ├── researcher/{AGENTS.md, workspace/}
│   ├── writer/{AGENTS.md, workspace/}
│   ├── seo-optimizer/{AGENTS.md, workspace/}
│   └── analyst/{AGENTS.md, workspace/}
├── shared/
│   ├── memory/        # ブランドの言葉遣い・過去の勝ちパターン
│   └── assets/        # サムネ素材・ロゴ
└── workflows/
    └── new-article.md  # 「記事1本作って」の台本
```

この例の実ファイルを `.codex/agents/` と `config.toml` に同梱しています（下敷きとして流用可）。

## 使い方

```bash
cd content-studio
codex            # または claude
# 「editor-in-chief として、"AI副業の始め方"で記事を1本作って」
```

司令塔が researcher → writer → seo-optimizer を回し、analyst が公開後に数値を見て次を提案します。
