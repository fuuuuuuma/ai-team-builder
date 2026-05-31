# 03 — Codex 経営組織 プライマー（正確仕様）

> AI が生成するファイルが Codex で実際に動くよう、仕様はここを正典とする。
> ここに書かれていない挙動を勝手に約束しない。出典は末尾。
> （内容は 2026年5月時点の OpenAI Codex 公式ドキュメントに基づく。バージョンで変わりうる点は「要確認」と明記。）

---

## 1. AGENTS.md — 組織の運用ルール

Codex は作業開始前に `AGENTS.md` を読み込む。経営組織でいう「就業規則・行動指針」。

### 読み込み場所と優先順位

1. **グローバル**（`~/.codex`）: `AGENTS.override.md` → なければ `AGENTS.md`。最初に見つかった非空ファイルのみ使用。
2. **プロジェクト**: Git ルートから現在の作業ディレクトリまで降りながら、各階層で
   `AGENTS.override.md` → `AGENTS.md` の順に探す。
3. **マージ順**: ルートから下へ連結し、空行で結合。**現在地に近いファイルほど後に来て上書き**が効く。

### 制約

- サイズ既定上限: **32 KiB**（`project_doc_max_bytes`）。合計がこの上限に達したら以降は追加されない。
- フォーマット: Markdown（`.md`）。空ファイルはスキップ。

### 推奨セクション

- Working agreements（チームの約束・必須手順）
- Repository expectations（プロジェクト固有の基準）
- Service-specific rules（特定ディレクトリ用のオーバーライド。例 `services/payments/AGENTS.override.md`）

> 経営組織への応用: **組織全体の AGENTS.md** をルートに置き、**役割ごとの AGENTS.md** を
> `roles/<role>/` に置けば、「全社ルール＋部署ルール」の階層がそのまま表現できる。

---

## 2. サブエージェント — 役割別の AI 社員

Codex は専門サブエージェントを並行で立ち上げ、結果を1つにまとめて返せる。
これが「役割別の AI 社員チーム」の実体。

### 定義ファイルの置き場所

- **個人用**: `~/.codex/agents/`
- **プロジェクト用**: `.codex/agents/`
- 1ファイル = 1エージェント（標準 TOML）。

### TOML スキーマ

必須フィールド:

| フィールド | 型 | 意味 |
|------------|----|------|
| `name` | string | 呼び出し時の識別子（例 `writer`） |
| `description` | string | いつ使うかの説明（司令塔が振り先を選ぶ手がかり） |
| `developer_instructions` | string | そのエージェントの中核となる行動指示 |

任意フィールド（省略時は親セッションから継承）:

| フィールド | 意味 |
|------------|------|
| `nickname_candidates` | string配列。表示名の候補プール |
| `model` | 使うモデル |
| `model_reasoning_effort` | 推論の深さ |
| `sandbox_mode` | サンドボックス権限 |
| `mcp_servers` | 使う MCP サーバ |
| `skills.config` | スキル設定 |

### 最小例（公式）

```toml
name = "explorer"
description = "Read-heavy codebase exploration agent"
developer_instructions = """
Trace execution paths and cite files.
Avoid proposing fixes unless explicitly asked.
"""
```

### グローバル設定（`config.toml` の `[agents]`）

| キー | 既定 | 意味 |
|------|------|------|
| `agents.max_threads` | `6` | 同時に開けるエージェントスレッド数の上限 |
| `agents.max_depth` | `1` | spawn のネスト深さ上限（深い再帰を防ぐ） |
| `agents.job_max_runtime_seconds` | `1800` | CSV ジョブのワーカー1つあたりのタイムアウト（秒） |

### オーケストレーション挙動

- サブエージェントは **明示的に要求されたときだけ** spawn される。
- 複数エージェントは **並行実行**。
- 親は **全員の結果が揃ってから** 統合して返す。
- ネスト深さは `max_depth`（既定1）、同時数は `max_threads`（既定6）で頭打ち。

> 経営組織への応用: 「司令塔（親）が、必要な担当（子）を並行で動かし、上がってきた成果を統合して納品」
> という流れがそのまま Codex の標準挙動に乗る。役割は6つ以内に収めると素直に回る。

---

## 3. config.toml — 組織の設定

役割の同時実行数・ネスト・タイムアウトなど、組織の「稼働ルール」をここに書く。
`[agents]` セクションが中心（上表）。役割固有の設定は各 TOML 側、共通設定はここ、と切り分ける。

---

## 4. ホスト別 対応表（Claude Code / Cursor への読み替え）

同じ「経営組織」を別ホストでも動かすための対応関係。

| 概念 | Codex | Claude Code |
|------|-------|-------------|
| 全体の運用ルール | `AGENTS.md`（階層マージ） | `CLAUDE.md`（＋サブディレクトリの `CLAUDE.md`/`AGENTS.md`） |
| 役割エージェント定義 | `.codex/agents/<role>.toml` | `.claude/agents/<role>.md`（frontmatter＋本文） |
| 役割の説明 | `description` | frontmatter `description` |
| 役割の指示 | `developer_instructions` | 本文（システムプロンプト） |
| 同時実行・深さ | `config.toml` の `[agents]` | ホスト側の既定に従う（明示設定は限定的・要確認） |
| 外部ツール | `mcp_servers` | MCP 設定 / `settings.json` |

> このリポジトリの方針: **生成物は Codex 形式（`.codex/agents/*.toml`）を基準**にし、
> Claude Code 利用時は `.claude/agents/*.md` を併せて出力する。各役割の運用ルールは
> サブディレクトリ `AGENTS.md` を正典とし、必要なら `CLAUDE.md` に複製する。

---

## 5. 設計上の原則（このキットの立場）

- 役割は「並行できる単位」で切る。依存は司令塔が直列に捌く。
- 役割数は規模相応（小規模3〜5）。`max_threads` を超える設計はしない。
- 役割ごとに「やること / 品質基準 / やらないこと」を明文化する（曖昧な指示書は事故る）。
- 秘密情報は `.env`。TOML / AGENTS.md には参照だけ。

---

## 出典

- Subagents – Codex | OpenAI Developers: https://developers.openai.com/codex/subagents
- Custom instructions with AGENTS.md – Codex | OpenAI Developers: https://developers.openai.com/codex/guides/agents-md
- Configuration Reference – Codex | OpenAI Developers: https://developers.openai.com/codex/config-reference
- CLI – Codex | OpenAI Developers: https://developers.openai.com/codex/cli
