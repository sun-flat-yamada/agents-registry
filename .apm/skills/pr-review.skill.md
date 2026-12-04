---
name: pr-review
description: X1 code review as a skill, for harnesses that do not load commands or prompt files (VS Code Copilot harness, Copilot CLI, Copilot app). Reviews a pull request with parallel reviewers, keeps only findings an independent check confirms, and checks the project's own instruction files. Run it explicitly with a PR number or URL.
argument-hint: "[PR number or URL]"
disable-model-invocation: true
---

# PR Review (X1, portable entry)

This is the X1 slot's entry point for harnesses that do not run `commands/code-review.md` as a command. In Claude Code, use the `/code-review` command instead; the procedure is the same.

Follow [references/code-review.md](references/code-review.md), the Anthropic official `code-review` command copied verbatim, with these adaptations for the harness you run in:

1. **Project instruction files.** Wherever the procedure says `CLAUDE.md`, read it as "the project's instruction files": `CLAUDE.md`, `AGENTS.md` (the root one and those in directories that contain changed files), `.github/copilot-instructions.md`, and the `.github/instructions/**/*.instructions.md` files whose `applyTo` matches a changed file. Apply the procedure's scoping rule to all of them: a file counts only for changed files in its directory or below (for `*.instructions.md`, only for the files its `applyTo` matches).
2. **No instruction files.** If none of those files exists, skip the compliance reviewers and say so. The final summary then reads "No issues found. Checked for bugs; no project instruction files were found, so rule compliance was not checked." instead of claiming a compliance check.
3. **Models.** Where the procedure names `haiku`, `sonnet` or `opus`, use the fast, standard and most capable models available in this session. If you cannot choose a model per subagent, use the current one.
4. **Subagents.** Where the procedure launches agents, use this harness's own way of delegating (Copilot's task tool, Claude Code's Agent tool). If you cannot start subagents, do the same passes yourself, one after another, and keep the separate validation pass for each finding.
5. **Earlier reviews.** "Claude has already commented" means a review comment left by this tool or this account's coding agent earlier on the PR.
6. **GitHub access.** The procedure uses the `gh` CLI. If it is not available or not signed in, stop and say what is missing rather than reviewing a partial diff.
