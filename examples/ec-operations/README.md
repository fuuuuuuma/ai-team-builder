# 例: EC運営組織（ec-operations）

ネットショップを運営する事業者が、商品リサーチ〜ページ制作〜広告〜CS〜在庫分析を AI チームに任せる構成例。
テーマベース寄りで役割を分けたパターン。`max_threads = 6`（数人チーム規模）。

## 組織図

```
operations-director（司令塔）— 依頼を受けて各担当に割り振り、売上KPIで判断
├─ product-researcher — 売れ筋・competitor・仕入れ候補のリサーチ
├─ listing-writer     — 商品ページ（タイトル/説明/訴求）の作成
├─ ad-creative        — 広告コピー・バナー要件の作成
├─ customer-support   — 問い合わせ一次対応の下書き
└─ sales-analyst      — 売上・在庫・広告ROASの集計と打ち手提案
```

## フォルダ構成

```
ec-operations/
├── AGENTS.md
├── config.toml               # max_threads=6 / max_depth=1
├── .codex/agents/
│   ├── operations-director.toml
│   ├── product-researcher.toml
│   ├── listing-writer.toml
│   ├── ad-creative.toml
│   ├── customer-support.toml
│   └── sales-analyst.toml
├── roles/<各役割>/{AGENTS.md, workspace/}
├── shared/{memory/, assets/}
└── workflows/
    ├── new-product-launch.md   # 新商品を出すときの一連
    └── weekly-review.md        # 週次の数値レビュー
```

代表として `operations-director.toml` を同梱しています。他役割は同じ要領で生成されます。

## 使い方

```bash
cd ec-operations
codex
# 「operations-director として、新商品Xのページと広告を一式作って」
```
