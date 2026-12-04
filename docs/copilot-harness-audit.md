# 🔍 Copilot ハーネス移行の影響監査 (Copilot Harness Transition Audit)

VS Code の GitHub Copilot は、エディタ専用の **Local ハーネス**（非推奨、2027 年 2 月に削除予定）から、Copilot CLI・Copilot アプリと共通の **Copilot ハーネス**へ移行中です。ハーネスは「どのカスタマイズファイルを読むか」「どのツールが使えるか」「承認をどう扱うか」を決めるため、同じファイル・同じモデルでも移行後に振る舞いが変わる部分があります。

この文書は、本リポジトリを [`prompt-audit`](../skills/prompt-audit/SKILL.md) の `copilot-harness` モード（チェック項目 H1〜H17、[references/copilot-harness.md](../skills/prompt-audit/references/copilot-harness.md)）で監査した結果と対策案です。

- 監査日: 2026-12-04
- 対象: `main`（`57f0a5f`）時点の配信物（`.claude-plugin/plugin.json` に載っているもの）と、`.apm/`・`.claude/`・`.github/`
- 根拠: [Move from the Local to the Copilot harness](https://code.visualstudio.com/docs/agents/run/move-to-copilot)、[Migrate customizations to the Copilot harness](https://code.visualstudio.com/docs/agent-customization/migrate-customizations)、[Custom instructions reference](https://code.visualstudio.com/docs/agents/reference/custom-instructions-reference)、[Custom agent file reference](https://code.visualstudio.com/docs/agents/reference/custom-agent-file-reference)、[Agent skills reference](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference)、[Custom agents configuration (GitHub)](https://docs.github.com/en/copilot/reference/custom-agents-configuration)、[Copilot CLI plugin reference](https://docs.github.com/en/copilot/reference/cli-plugin-reference)（いずれも 2026-12-02 更新版を参照）
- 未確認のこと: Copilot のエージェント一覧は認証が必要なため、このクラウド環境では実機で確かめていません。「要実機確認」と書いた項目は、Copilot ハーネスのセッションで代表タスクを 1 回動かして確認してください。

## 結論

V1〜V8 のスキルは Copilot ハーネスでもそのまま動く見込みです（`skills/` の標準形式で、名前とフォルダ名も一致しており、CI で Copilot CLI への読み込みを確認済み）。影響が大きいのは次の 3 点です。

1. **X1 `/code-review` がコマンド（プロンプトファイル相当）であること。** Copilot ハーネスはプロンプトファイルを読まず、新しい Agent Plugins 1.0 形式ではコマンドを持ち運べません。VS Code の Copilot ハーネスで X1 が呼べなくなるおそれがあります（要実機確認）。
2. **取り込んだエージェントと X1 が「CLAUDE.md」を前提にしていること。** Copilot ハーネスは `CLAUDE.md` を読みません。Copilot で使うと、プロジェクトのルールを確認しないまま「ルール違反なし」と報告しうる状態になります。
3. **`update-harness` / `retrospective-harness` が Claude・Local 形式のフックと指示ファイルを出力先にしていること。** Copilot ハーネスのフックは書式・イベント名・入出力が異なり、自動変換もありません。

## 監査結果

重大度: **壊れる**（黙って動かなくなる）／**変わる**（動くが振る舞いが変わる）／**リスク**（動くが保証が失われる）／**影響なし**

| # | チェック | 箇所 | 重大度 | 内容 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | H1, H16 | `commands/code-review.md`（X1）、`commands/retrospective-harness.md`、`commands/update-harness.md` | 壊れる（要実機確認） | Copilot ハーネスは `*.prompt.md` を読みません。Copilot CLI の従来形式プラグインは `commands` を読みますが、Agent Plugins 1.0 形式ではコマンドは持ち運べる部品に含まれません。VS Code の Copilot ハーネスでプラグインのコマンドが呼べるかは文書に記載がありません |
| 2 | H1 | `.apm/prompts/*.prompt.md`（`sync-apm` が `commands/` から生成。`apm.yml` の配信先に `copilot` を含む） | 壊れる | APM 経由で Copilot に配る場合、プロンプトファイルとして配置され、Copilot ハーネスでは読み込まれません |
| 3 | H3 | `commands/code-review.md:25-100`、`agents/code-architect.agent.md:14`、`agents/code-simplifier.agent.md:13`、`agents/pr-test-analyzer.agent.md:71` | 変わる | 「CLAUDE.md に従う／CLAUDE.md 違反を確認する」と書かれています。Copilot ハーネスは `CLAUDE.md` を読まず、Copilot 利用者のプロジェクトは `AGENTS.md` や `.github/copilot-instructions.md` にルールを置くのが普通です。X1 は `CLAUDE.md` が見つからないと規約チェックを飛ばし、「No issues found. Checked for bugs and CLAUDE.md compliance.」と出しうるため、確認したように見えて実際は確認していない状態になります |
| 4 | H5 | `agents/code-explorer.agent.md`・`code-architect.agent.md`（`model: sonnet`）、`code-simplifier.agent.md`（`model: opus`）、`pr-test-analyzer.agent.md`・`type-design-analyzer.agent.md`（`model: inherit`） | 変わる（要実機確認） | Copilot の `model` は Copilot のモデル ID を想定しており、Claude Code の別名は該当しません。現在選んでいるモデルで動く見込みですが、文書には未知の値の扱いが書かれていません |
| 5 | H6 | `agents/code-explorer.agent.md`・`code-architect.agent.md` の `tools` | 影響小 | `Glob, Grep, Read, NotebookRead, WebFetch, WebSearch, TodoWrite` は Copilot の別名（search / read / web / todo）に対応します。`LS, KillShell, BashOutput` は無視されます。読み取り専用という意図は保たれます |
| 6 | H15 | `commands/code-review.md:15-56`（haiku / sonnet / opus エージェントを指定） | 変わる | Copilot では指定どおりのモデルにはならず、`Auto` や Copilot Fusion がタスクごとにモデルを選びます。既存の使い方ガイドに注意書きあり（⚠️） |
| 7 | H9, H2 | `skills/update-harness/SKILL.md:41-47`、`skills/retrospective-harness/SKILL.md:54,99`、`references/best-practices.md:9,46-47`、`references/idempotency-and-determinism.md:98-108` | 変わる | 出力先が `hooks/hooks.json`（`PreToolUse` などの PascalCase、Claude・Local 形式）と `CLAUDE.md`・`.cursorrules`・`instructions/` です。Copilot ハーネスのフックは `.github/hooks/*.json`（`version: 1`、`preToolUse` などの camelCase、`toolName`/`toolArgs`、トップレベルの `permissionDecision`）で、終了コードやタイムアウトの扱いも違い、自動変換はありません。指示ファイルは `AGENTS.md` か `.github/instructions/*.instructions.md` に置く必要があります |
| 8 | H8 | `.claude/skills/registry-monthly-review/` | 影響なし | Copilot ハーネスは `.claude/skills/` を読みませんが、これは Claude Code の定期タスクだけが使うレジストリ保守用で、配信対象外です |
| 9 | H9 | `.claude/settings.json` | 影響なし | Copilot ハーネスはリポジトリの `.claude/settings.json` のフックも読みますが、このファイルにフックはありません（帰属表示の設定のみ）。フックは配信から外し済みです |
| 10 | H10 | MCP 設定 | 影響なし | `.mcp.json` は配信から外し済みで、`.vscode/mcp.json` もありません |
| 11 | H4, H11 | `.github/workflows/security-audit.yml:12,24`（`chatmodes/**`） | 影響なし | 監視対象のパスに旧形式 `chatmodes/` が残っていますが、該当ファイルはありません |
| 12 | — | X2 `claude-security` | 変わる | 元から Claude Code 専用です。加えて、組織が Copilot の管理設定（`temporaryAllowLocalHarness: false` など）を配ると VS Code 内の Claude ハーネスも使えなくなるため、Claude Code CLI から実行する前提を明記した方が安全です |
| 13 | H12 | 新規 `agents/prompt-auditor.agent.md` | 影響なし | `tools: Read, Grep, Glob` は Copilot の read / search に対応し、読み取り専用がランタイム側で守られます |

## 対策案

優先度の高い順です。この PR で実施したのは「済」の行だけで、残りは判断をいただいてから別 PR で行う提案です。

| 優先 | 対象 | 対策 | 状態 |
| :--- | :--- | :--- | :--- |
| 1 | #1 X1 | 取り込んだ `commands/code-review.md` は無改変のまま、明示呼び出し専用のスキル（`skills/code-review/SKILL.md`、`disable-model-invocation: true`）を入口として追加し、手順本体はコマンドファイルを参照させる。Claude Code では従来どおりコマンドを使う。先に Copilot ハーネスで現状のコマンドが呼べるかを実機確認し、呼べるなら見送る | 提案 |
| 2 | #3 CLAUDE.md 前提 | 利用者向けには「プロジェクトのルールは `AGENTS.md` に置く」ことを推奨する（Copilot ハーネスと Claude Code の両方が読む。Claude Code は `CLAUDE.md` が無いときに `AGENTS.md` を読む）。取り込んだファイルは無改変方針のため、使い方ガイドに注意書きを追加 | 済（ガイドに追記） |
| 3 | #3 X1 の誤報 | 1 のスキル入口に「`CLAUDE.md` が無ければ `AGENTS.md`・`.github/copilot-instructions.md`・`.github/instructions/` を規約ファイルとして扱う」という前置きを入れ、取り込んだ本体を変えずに穴を塞ぐ | 提案 |
| 4 | #2 APM | `sync-apm` で `commands/` を `.apm/prompts/*.prompt.md` ではなくスキル形式でも出力するか、APM の `copilot` 配信からプロンプトを外す | 提案 |
| 5 | #7 ハーネス保守スキル | `update-harness` の Layer B / C と `retrospective-harness` の配置ルールを、ハーネスごとの出力先（Claude: `.claude/settings.json`・`CLAUDE.md`／Copilot: `.github/hooks/*.json`・`AGENTS.md`・`.github/instructions/`）に書き分け、フックの書式差は `prompt-audit` の H9 を参照させる。両方に同じフックを置いて二重に動かないよう注意書きを入れる | 提案 |
| 6 | #4 model 指定 | 実機で Copilot ハーネスが `sonnet` などをどう扱うか確認する。エラーになる場合は、`sync-apm` で Copilot 向けコピーから `model` を外す（取り込み元のファイルは無改変のまま） | 提案（要実機確認） |
| 7 | #12 X2 | 使い方ガイドに「Copilot の管理設定がある組織では VS Code 内の Claude ハーネスが無効になることがあるため、X2 は Claude Code CLI で実行する」と追記 | 済（ガイドに追記） |
| 8 | 全体 | 月次レビュー（`registry-monthly-review`）の確認先に VS Code の移行ガイドと Copilot CLI プラグインリファレンスを加え、Local ハーネス削除（2027 年 2 月）と Agent Plugins 1.0 への移行時期を追う | 提案 |

## 再監査の手順

Copilot ハーネスのセッションで次を依頼すると、同じ監査をやり直せます。

```text
/prompt-audit copilot-harness
```

Claude Code では `prompt-auditor` エージェント、またはプラグインのスキル `/agent-registry-bundle:prompt-audit copilot-harness` を使います（Claude Code 自身の設定の監査は、組み込みの `/doctor prompt-audit` の方が適しています）。
