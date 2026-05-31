# CLAUDE.md — Claude Code 用エントリ

このリポジトリの行動プロトコルは [`AGENTS.md`](./AGENTS.md) に集約されています。
内容を二重管理しないため、Claude Code はここでは詳細を繰り返しません。

## あなた（Claude Code）がやること

1. まず [`AGENTS.md`](./AGENTS.md) を最後まで読む。
2. 続いて `docs/01-interview.md` / `docs/02-design-rubric.md` / `docs/03-codex-org-primer.md` を把握する。
3. `AGENTS.md` のプロトコル（起動 → インタビュー → 設計 → 生成 → ガードレール）に従って、
   ユーザーと対話で「経営組織」のフォルダ構成を作る。

## Claude Code 固有の読み替え

- 生成する役割エージェントは、Codex 形式（`.codex/agents/<role>.toml`）に加えて、
  Claude Code 形式（`.claude/agents/<role>.md`）でも出力してよい。両形式の対応は
  `docs/03-codex-org-primer.md` の「ホスト別 対応表」を参照。
- 生成物の運用ルールは、各役割フォルダの `AGENTS.md` をそのまま正典として使う
  （Claude Code もサブディレクトリの `AGENTS.md` を読める。読めない設定なら `CLAUDE.md` に複製する）。

迷ったら `AGENTS.md` の記述を優先すること。
