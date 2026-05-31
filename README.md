# Codex 経営組織ビルダー 🏢🤖

**質問に答えるだけで、あなた専用の「AI 社員チーム（Codex 経営組織）」のフォルダ構成を、AI が対話で設計・生成するキットです。**

「AI に仕事を任せたいけど、どんなフォルダ構成にすればいいか分からない」——
そこを、このリポジトリを開いた AI エージェント自身が、あなたにいくつか質問しながら一緒に組み立てます。
正解の押し付けはしません。業種・規模・目的に合わせて、その人だけの組織図ができます。

---

## これは何をするもの？

1. あなたがこのリポジトリを **AI エージェント（Codex / Claude Code / Cursor など）で開く**
2. AI が業種・規模・任せたい仕事などを **5〜8問だけ** 質問する
3. 回答をもとに「役割別の AI エージェント組織」を設計（編集長・ライター・分析…のように役割で分ける）
4. その組織の **フォルダ構成とファイルを実際に生成**（`AGENTS.md`・役割ごとの指示書・`config.toml` など）
5. すぐに使い始められる状態でお渡し

できあがるのは、Codex の「サブエージェント」機能（役割ごとに専門 AI を並行で走らせる仕組み）を
そのまま活かした、**動く組織**です。

---

## 使い方（3ステップ）

### 1. 手元に持ってくる

```bash
git clone https://github.com/<your-account>/codex-org-builder.git
cd codex-org-builder
```

（`git` を使わない場合は、GitHub の「Code › Download ZIP」で落として展開してもOK）

### 2. AI エージェントで開く

お使いのツールで、このフォルダを開いて起動します。

- **Codex**: フォルダ内で `codex` を起動 → 「はじめる」と入力
- **Claude Code**: フォルダ内で `claude` を起動 → 「はじめる」と入力
- **Cursor 等**: チャットで「このリポジトリの AGENTS.md に従って始めて」と入力

### 3. 質問に答える

AI が順番に質問してきます。考え込まず、思いつくまま答えてOK。
分からない質問は「**おまかせ**」と答えれば、AI が一般的な最適解で埋めます。

最後に組織図を確認 → OK を出すと、`./org/`（既定）にあなたの組織が生成されます。

---

## できあがるフォルダ構成（例）

```
org/
├── AGENTS.md                 # 組織全体の運用ルール（司令塔の指示書）
├── README.md                 # この組織の使い方
├── config.toml               # 同時実行数などの設定（[agents]）
├── .codex/agents/            # 役割エージェントの定義（1ファイル1役割）
│   ├── orchestrator.toml      #   司令塔（編集長/PM）
│   ├── writer.toml            #   ライター
│   └── analyst.toml           #   分析担当 …
├── roles/                    # 各役割の作業領域と専用ルール
├── shared/                   # 組織横断の知見・共有素材
└── workflows/                # 「この依頼が来たらこう回す」の手順書
```

実際の中身は `examples/` に2例（コンテンツ制作組織 / EC運営組織）を同梱しています。
イメージが湧かなければ先に覗いてみてください。

---

## このリポジトリの構成

| パス | 役割 |
|------|------|
| [`AGENTS.md`](./AGENTS.md) | AI への指示書（ビルダーの頭脳・正典） |
| [`CLAUDE.md`](./CLAUDE.md) | Claude Code 用エントリ（`AGENTS.md` を参照） |
| [`docs/01-interview.md`](./docs/01-interview.md) | AI が聞く質問バンク |
| [`docs/02-design-rubric.md`](./docs/02-design-rubric.md) | 回答 → フォルダ構成への変換ルール |
| [`docs/03-codex-org-primer.md`](./docs/03-codex-org-primer.md) | Codex のサブエージェント/AGENTS.md/config.toml 正確仕様 |
| [`templates/`](./templates/) | 生成時の雛形 |
| [`examples/`](./examples/) | 生成結果のサンプル |

---

## よくある質問

**Q. Codex を持っていなくても使える？**
A. はい。Claude Code や Cursor でも同じ体験になるよう、`AGENTS.md` と `CLAUDE.md` の両対応です。
生成物は Codex 形式（`.codex/agents/*.toml`）が基準ですが、Claude Code 形式（`.claude/agents/*.md`）への
読み替えも `docs/03-codex-org-primer.md` に載せています。

**Q. 何度も作り直せる？**
A. できます。生成物は `./org/`（や任意の名前）の別フォルダに出るので、
ビルダー本体は壊れません。条件を変えて何度でも作り直せます。

**Q. 自分の業種が例に無い。**
A. 問題ありません。AI が業種から聞いて、近い例を下敷きに設計します（完全汎用）。

---

## ライセンス

MIT License. 自由に使い、改変し、再配布してください。
