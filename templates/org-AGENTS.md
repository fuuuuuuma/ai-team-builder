# AGENTS.md（雛形）— 組織全体の運用ルール / 司令塔の指示書

> 出力先ルートに置く。Codex が最初に読む「就業規則」。<> は生成時に置き換える。

## この組織について

- 事業: <業種・事業内容>
- 目的・最優先KPI: <Q4の回答>
- 規模: <Q2の回答>

## 司令塔（オーケストレーター）の動き方

あなたが司令塔（<orchestrator-name>）として依頼を受けたら:

1. 依頼を分解し、どの役割に振るかを `.codex/agents/` の各 `description` から判断する。
2. 並行できる作業は並行で投げる（同時上限は `config.toml` の `max_threads`）。
3. 各役割の成果を統合し、目的・KPI（上記）に照らして品質を確認する。
4. 基準を満たさなければ差し戻し、満たせば納品する。

## 役割一覧

| 役割 | いつ使うか | 定義ファイル |
|------|-----------|--------------|
| <orchestrator-name> | 依頼の受付・割り振り・最終確認 | `.codex/agents/<orchestrator>.toml` |
| <role-1> | <description> | `.codex/agents/<role-1>.toml` |
| <role-2> | <description> | `.codex/agents/<role-2>.toml` |

## 全社ルール（Working agreements）

- 共有知見・決定事項は `shared/memory/` を正典とし、重要な判断は追記する。
- 各役割の作業成果は `roles/<role>/workspace/` に置く。
- 取り消せない操作（公開・送信・課金・削除）の前は人間に確認する。
- 秘密情報は `.env`。ファイルに直書きしない。

## 代表的な業務フロー

`workflows/` に手順書がある。新しい依頼は近いフローを下敷きにする。
