# 🚀 インストールと利用ガイド (Usage & Deployment Guide)

本リポジトリは **Claude Code Plugin 形式と Agent Skills Standard** を Master (Source of Truth) とし、**Claude Code** をメインのクライアントにしています。GitHub Copilot CLI も `.claude-plugin/` のマニフェストを読み込めるため、同じリポジトリをそのまま **GitHub Copilot CLI** のプラグインとして導入できます。

---

## 1. Claude Code で利用する

### A. マーケットプレイスから導入（推奨）
```bash
/plugin marketplace add sun-flat-yamada/agents-registry
/plugin install agent-registry-bundle@agent-registry-marketplace
```

X2（セキュリティ）枠は Anthropic 公式マーケットプレイスから別に導入します：
```bash
/plugin marketplace add anthropics/claude-plugins-official
/plugin install claude-security@claude-plugins-official
```

### B. ローカル開発・検証モード
```bash
claude --plugin-dir /path/to/agents-registry
```

---

## 2. GitHub Copilot CLI で利用する

### A. マーケットプレイスから導入（推奨）
```bash
copilot plugin marketplace add sun-flat-yamada/agents-registry
copilot plugin install agent-registry-bundle@agent-registry-marketplace
```

導入後は `copilot skill list` でスキル、対話モードの `/agent` でエージェントを確認できます。

### B. ローカル開発・検証モード
```bash
copilot --plugin-dir /path/to/agents-registry
```

Copilot は `.github/plugin/plugin.json`（Copilot 専用マニフェスト）を `.claude-plugin/plugin.json` より先に読みます。Claude Code は `.claude-plugin/` だけを読みます。Copilot 専用マニフェストは `scripts/sync-copilot.py` が Claude 用から生成するもので、次の 2 点だけが違います。

- コマンドを含めません。VS Code の Copilot ハーネスはプロンプトファイルを読まないため、コマンドにはそれぞれスキルの入口があります（X1 `/code-review` → `pr-review`）。
- `model: sonnet` などの Claude Code 用のモデル指定を外したエージェントのコピー（`.github/plugin/agents/`）を指します。Copilot ではセッションで選んだモデルで動きます。

Copilot CLI はプラグインをキャッシュから読み込むため、マーケットプレイス経由で導入した場合は、変更後に `copilot plugin update agent-registry-bundle` で更新してください。

---

## 3. クライアントごとの対応範囲

| 要素 | Claude Code | GitHub Copilot CLI | 備考 |
| :--- | :--- | :--- | :--- |
| V1〜V8 のスキル (`skills/`) | ✅ | ✅ | Agent Skills Standard の `SKILL.md`。CI で Copilot CLI への読み込みを確認しています |
| エージェント (`agents/*.agent.md`) | ✅ | ✅ | Copilot CLI がエージェントとして読むのは `NAME.agent.md` 形式のため、この名前にそろえています。Copilot 向けには `model: sonnet` など Claude 固有の指定を外したコピーを配ります |
| X1 `/code-review` (`commands/`) / `pr-review` スキル | ✅ コマンド | ✅ スキル | Copilot では `/pr-review <PR>` で同じ手順（無改変のコピー）を実行します。Claude のモデル名は使えるモデルに読み替え、`CLAUDE.md` の代わりに `AGENTS.md`・`.github/copilot-instructions.md`・`.github/instructions/` も規約として扱います。`gh` CLI が必要です |
| X2 `claude-security` | ✅ | ❌ | Claude Code のワークフロー機能を使う公式プラグインです。Copilot CLI では Claude Code で実行してください。Copilot の管理設定（enterprise-managed settings）がある組織では VS Code 内の Claude ハーネスが無効になることがあるため、Claude Code CLI から実行してください |
| `prompt-audit` スキル / `prompt-auditor` エージェント | ✅ | ✅ | Claude Code の `/doctor prompt-audit`・`/claude-api prompt-audit` に相当する監査を、どのハーネスでも使えるようにしたもの。Claude Code 2.1.283 以降では組み込みのコマンドを優先してください |

### プロジェクトのルールは AGENTS.md に

取り込んだエージェント（`code-architect`、`code-simplifier`、`pr-test-analyzer`）と X1 `/code-review` は、プロジェクトのルールを `CLAUDE.md` から読む前提で書かれています。VS Code の Copilot ハーネスと Copilot CLI は `CLAUDE.md` を読まないため、Copilot でも使うプロジェクトでは、ルールを `AGENTS.md` に置くことをおすすめします（Claude Code も `CLAUDE.md` が無いときは `AGENTS.md` を読みます）。Copilot 向けの入口 `pr-review` は `AGENTS.md` などの指示ファイルも規約として扱い、どれも無いときは「規約は確認していない」と明記します。詳しくは [Copilot ハーネス移行の影響監査](copilot-harness-audit.md) を参照してください。

### エージェントファイルの命名

`agents/` のファイルは `NAME.agent.md` で統一しています。Claude Code は `.md` で終わるファイルをすべてエージェントとして読み、名前はフロントマターの `name` で決まるため、この命名でもそのまま動きます。Anthropic 公式から取り込んだエージェントも、内容は変えずにファイル名だけを `.agent.md` にしています。

---

## 4. Master と .apm レイヤーの同期

APM（Agent Package Manager）向けの `.apm/` は Master から自動生成します。スキルやエージェントを追加・変更したら、以下で同期・検証してください。APM の配信先 (`apm.yml` の `targets`) は `claude`、`copilot`、`agent-skills` です。

コマンド（`commands/`）は `.apm/prompts/*.prompt.md` として出力しません。Copilot ハーネスがプロンプトファイルを読まないためで、代わりに各コマンドのスキル（`pr-review`、`retrospective-harness`、`update-harness`）が `.apm/skills/` に出力されます。

Copilot 専用マニフェストとエージェントのコピーは別のスクリプトで同期します（CI で `--verify` を実行しています）。

```bash
python3 ./scripts/sync-copilot.py
python3 ./scripts/sync-copilot.py --verify
```

### Windows (PowerShell)
```powershell
powershell -ExecutionPolicy Bypass -File ./scripts/sync-apm.ps1
powershell -ExecutionPolicy Bypass -File ./scripts/sync-apm.ps1 -VerifyOnly
```

### Linux / macOS (Bash)
```bash
./scripts/sync-apm.sh
./scripts/sync-apm.sh --verify
```

---

## 5. 配信しないもの

以前はプラグインに含めていた次のものは、利用者の環境に常に影響するため配信から外し、[`archive/dev-retired/`](../archive/dev-retired/README.md) に退避しました。

- `hooks/`：`package.json` に lint / format があると、すべての Bash 実行の前に `npm run lint` と `npm run format` を走らせる PreToolUse フック
- `.mcp.json`：Filesystem / Memory の MCP サーバー（どの枠にも対応しない）
