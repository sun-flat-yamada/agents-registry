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

## 対策案と実施状況

8 件すべてをこの PR で実施しました。

| 優先 | 対象 | 実施した対策 |
| :--- | :--- | :--- |
| 1 | #1 X1 | 明示呼び出し専用のスキル [`skills/pr-review`](../skills/pr-review/SKILL.md)（`disable-model-invocation: true`）を X1 の入口として追加。手順本体は取り込んだ `commands/code-review.md` の無改変コピー（`references/code-review.md`、`scripts/sync-copilot.py` が同期し CI で一致を確認）を参照します。Claude Code では従来どおりコマンドを使います。`registry.yml` では X1 の `components` に入れ、枠の中身は 1 つのままです |
| 2 | #3 CLAUDE.md 前提 | 使い方ガイドに「プロジェクトのルールは `AGENTS.md` に置く」推奨を追記 |
| 3 | #3 X1 の誤報 | `pr-review` の前置きで、`CLAUDE.md` に加えて `AGENTS.md`・`.github/copilot-instructions.md`・該当する `.github/instructions/*.instructions.md` を規約として扱い、どれも無いときは「規約は確認していない」と明記するようにしました |
| 4 | #2 APM | `sync-apm`（sh / ps1）がコマンドを `.apm/prompts/*.prompt.md` に出力するのをやめ、既存の `.apm/prompts/` を削除。各コマンドのスキル（`pr-review`、`retrospective-harness`、`update-harness`）が `.apm/skills/` に出ます。`apm.yml` から `prompts` を削除 |
| 5 | #7 ハーネス保守スキル | `update-harness` に [references/harness-targets.md](../skills/update-harness/references/harness-targets.md)（Claude Code と Copilot の出力先・書式の対応表）を追加し、Layer B / C とフックの確認手順を書き分け。`retrospective-harness` の配置ルール・例・参考資料も同表を参照するように変更 |
| 6 | #4 model 指定 | Copilot は `.github/plugin/plugin.json` を `.claude-plugin/plugin.json` より先に読むため、`scripts/sync-copilot.py` で Copilot 専用マニフェストを生成。コマンドを含めず、`model: sonnet` などを外したエージェントのコピー（`.github/plugin/agents/`）を指します。取り込み元は無改変のまま、変更内容は THIRD_PARTY_NOTICES.md に記載。Copilot CLI 1.0.121 で Copilot 専用マニフェストが読まれ 14 スキルが入ることを確認（エージェントの実行確認は認証が必要なため未実施） |
| 7 | #12 X2 | 使い方ガイドに、Copilot の管理設定がある組織では Claude Code CLI から実行するよう追記 |
| 8 | 全体 | `registry.yml` の `upstream_sources` に `microsoft/vscode-docs`（Copilot ハーネス関連の 6 ページ、`role: client-reference`）を追加し、`check-upstream.py` の月次レポートに差分が出るようにしました。`registry-monthly-review` の手順 5 に、その差分と Copilot のリファレンスを確認し、関連文書と `sync-copilot.py` を更新する手順を追加 |

あわせて、`security-audit.yml` の監視パスから旧形式の `chatmodes/**` を外し、`.github/plugin/**` を加えました（#11）。

### 残る制約

- APM の `.apm/skills/*.skill.md` は `SKILL.md` 1 ファイルだけを写すため、`references/` を持つスキル（`pr-review`、`prompt-audit`、`retrospective-harness` など）は APM 経由だと参照先が欠けます。プラグイン経由（Claude Code・Copilot CLI）では問題ありません。
- Copilot ハーネスでのエージェントの実行と、VS Code の Copilot ハーネスでのスキル呼び出しは、認証が必要なため実機で確かめていません。

## 再監査の手順

Copilot ハーネスのセッションで次を依頼すると、同じ監査をやり直せます。

```text
/prompt-audit copilot-harness
```

Claude Code では `prompt-auditor` エージェント、またはプラグインのスキル `/agent-registry-bundle:prompt-audit copilot-harness` を使います（Claude Code 自身の設定の監査は、組み込みの `/doctor prompt-audit` の方が適しています）。
