# Prompt Audit Patterns

Signals are search patterns; a hit is a candidate, not a finding. Classify each hit by what the line does before judging it, and check it against the keep list at the end.

## Group 1: Dated prompt text

| Row | Pattern | Why it no longer fits | Fix |
| :--- | :--- | :--- | :--- |
| 1a | **Pressure language**: `CRITICAL`, `MUST`, `NEVER`, `IMPORTANT` in caps, `!!`, emphasis with no reason beside it | Current models follow instructions closely; volume written for less steerable models now causes over-triggering, rigid behavior and extra tool calls. When everything is critical, nothing is | Say it once at normal volume, with the reason. Keep emphasis only as a tested fix for one instruction that is demonstrably under-weighted |
| 1a | **Hedges on real requirements**: `try to`, `if possible`, `ideally` | Read literally as permission to skip | State the requirement plainly |
| 1a | **Generic boosters and caution**: "be thorough", "do not be lazy", "be extra careful", "a demanding reviewer will read this" | They name no risk, so they buy longer thinking and more hedging, not better work | Delete, or name the specific action at risk ("deleting rows can't be undone; confirm the IDs first"). Keep a line that says what to try before reporting that something can't be done |
| 1b | **Reasoning scaffolds**: "think step by step", `<scratchpad>` / `<thinking>` tags, "think harder", "don't overthink", required `reasoning` fields | Reasoning models think natively; the scaffold duplicates it as output tokens, and on some Claude models asking to reproduce reasoning can trigger a refusal | Control depth with the harness setting instead (Copilot custom agent `reasoning-effort`, Claude `effort`). Keep keywords the harness itself documents and acts on: they are configuration, not prose |
| 1b | **Format scaffolds** (`app` mode): assistant-turn prefill, "output ONLY valid JSON" with parse-retry loops, forced tool choice used to get JSON | Superseded by structured outputs; prefill and forced tool choice return errors on several current Claude models | Structured outputs; remove the retry and parsing code that only served the old mechanism |
| 1b | **Numeric output caps and update cadences**: "at most 100 words", "summarize every 5 tool calls" | Tuned against older models' verbosity; caps starve hard answers | Describe the reader and the length the task needs; remove cadence and caps together |
| 1c | **Choreography for judgment tasks**: `STEP 1 ... STEP 2 ...` | The model's own plan usually beats a hand-written script for open work | State the outcome, constraints and how to verify. Keep numbered steps only where order really matters |
| 1c | **Prohibition walls**: three or more `Do not / Never / Avoid` lines in a row | Describing success beats enumerating failure; an unneeded prohibition can anchor the model toward the failure | Keep prohibitions with a reason or a real policy behind them; restate the rest positively. Judge each line separately |
| 1c | **Single gold example; stale few-shot blocks** | The model copies an example's length, tone and structure | Several varied examples labeled illustrative, or none for judgment the model already has |
| 1c | **Padding and repetition**: generic virtues, `Remember,`, `As stated above`, the same rule in two places | Everything reads as actionable; duplicates drift apart | Say it once, in the right place |
| 1c | **Grader vocabulary**: "you will be graded", "hidden tests" | Describes the scoring apparatus instead of the requirement | State every requirement the grader checks |
| 1d | **Fossils**: retired model names, "known issue with model X", date conditionals, "X now works differently", "no longer" | Mitigations for retired models accumulate; relative phrasing describes a prompt version the model never saw | Remove workarounds for retired models (re-test); write the current rule as the only rule |
| 1d | **Standing delegation mandates**: "always use subagents", "fan out by default", "the orchestrator never writes code" | A mandate fires whether or not the work splits; each subagent re-reads context, so cost multiplies | Rewrite into when delegation pays (separable pieces, narrow hand-offs, a compact result back) and when to work directly. Keep rules that match how tools are actually divided and safety reviewers |
| 1d | **Generic verification rituals**: "double-check your work", "re-verify before responding" | Adds turns without naming a check | Replace with a specific check and the failure it catches ("the import script exits 0 on partial failure; read its log"), or remove |
| 1d | **Settled-answer lines**: "treat earlier answers as done" | Cuts follow-up thinking and makes the model less likely to correct its own earlier mistake | `flag`, with what it saves and what it costs |
| 1d | **Update suppressors and anti-formatting rules**: "hold all findings for the end", "don't narrate", "never use bullets" | Written against chatty, over-formatting models; current ones under-narrate with these present | Remove; if needed, say when user-facing text or formatting is wanted |
| 1d | **Limits that may not be real**: "you have 10 minutes", "you're running out of context" | The model plans around the limit it is told; a wrong one cuts work short | `flag`; give the real limit where the code shows it |
| 1d | **Identity stub as the only context**: "You are a helpful assistant" and nothing task-specific | A role line is fine; the defect is the missing audience, product and quality bar | `add` the missing context; don't flag a short role line |

**Signals (Group 1):** `\b(MUST|NEVER|ALWAYS|CRITICAL|IMPORTANT)\b` (case-sensitive), `!!`, `try to|if possible|ideally`, `be (extra|very|especially) (careful|cautious)`, `do not be lazy|be thorough`, `step[- ]by[- ]step`, `<scratchpad>|<thinking>|<brainstorm>`, `think (harder|less)|don'?t overthink`, `at most [0-9]+ (words|sentences)`, `every [0-9]+ (tool calls|messages)`, `STEP [0-9]`, `Remember,|As stated above`, `graded|hidden test`, `claude-(2|3|instant)|gpt-3\.5|gpt-4(o)?\b`, `no longer|now works`, `(always|by default).{0,20}(sub-?agents?|delegat)`, `fan(s|ning)? out`, `double-?check|re-?verify`, `(earlier|previous) (answer|response).{0,40}(done|settled)`, `hold (all )?(findings|results)|don'?t narrate|never use (bullets|headers)`, `running (out|low) (of|on) (time|context|tokens)`, `^You are (a|an) (helpful|expert)`.

## Group 2: Brittle configuration files

Configuration files load at different moments (every session, per path, or only when triggered), so two files can rule on the same point without ever being read side by side. In the Copilot harness, instructions from several sources are combined **without any precedence rule**, so contradictions decide behavior unpredictably.

| Pattern | Fix |
| :--- | :--- |
| **Stale facts**: a path, script, command, flag or file name the repository no longer has | Check existence by reading (never run anything). A contradiction by the repository is high confidence: `rewrite` to the current fact or `remove`. Generated, git-ignored, placeholder and installed-tool paths are not contradicted by being absent. Proposed only, never auto-applied |
| **Contradictions**: two lines, or two files, that rule differently on the same point | Quote both. Order them with `git blame`, rewrite the older one, and say so. A narrower file whose rule is explained by its own path or task is an override, not a conflict. `flag` when the change would loosen a restriction or touch a safety rule |
| **Broad ask-first rules**: "ask before any change", "confirm with me before doing anything" with no named action or reason | `rewrite` into the named destructive, irreversible or outward-facing actions, with the reason; let routine reversible steps proceed. Something that must never run without approval belongs in the harness's permission rules or a hook as well |
| **Recency trap**: one session's stumble encoded as a permanent rule | Keep it only if it would help most sessions |
| **Volatile specifics and history**: version pins, incident or PR numbers, past tense, pinned model names | State the current rule; drop the archaeology |
| **Trigger bloat**: a `description` that lists near-synonym queries | Name categories of intent; trigger text may keep calibrated urgency |
| **Verbose skill body** explaining general knowledge | Apply the deletion rule paragraph by paragraph; move reference material to linked files |

**Signals (Group 2):** paths and commands in backticks (check each), `ask (me |the user )?(first|before)|confirm with|wait for (approval|sign-?off)|without (asking|approval)`, the same topic ruled on in two files, past tense in instruction files.

## Group 3: Tool descriptions

The rubric is precision, not brevity; the usual failure is under-description.

| Pattern | Fix |
| :--- | :--- |
| One-line description, parameters without descriptions, no "when not to use" | `add`: what it does, when to use and not use it, each parameter, limits, what it doesn't return |
| `You MUST use this tool when...` | `Use this tool when...` |
| Worked examples, fake dialogue or numbered workflows inside a description | `move` to a skill |
| Tool names listed in system-prompt prose | Delete; the tool list is the source of truth |

## Group 4: Request configuration (`app` mode)

Report next to prompt findings: parameters the target rejects or deprecates (look them up in the vendor's current docs), thinking or reasoning settings sized for another model, `max_tokens` too small for a thinking model, per-request timestamps or IDs above stable prompt text (breaks prompt caching), code that rewrites earlier history mid-session, and model calls whose inputs fully determine the output (move them to plain code).

## Keep list (binding)

1. Context is never cruft: audience, product, environment facts, quality bar, constraints and their reasons.
2. Length alone is never a reason to delete.
3. Fragile operations keep exact scripts (destructive commands, auth flows, compliance steps).
4. Tool contract detail stays and often grows.
5. Prohibitions against failures that still happen on the target stay.
6. Trigger text (a skill or agent `description`) may carry calibrated urgency.
7. Examples that pin a genuinely format-sensitive output stay.
8. Duplicates that agree and cause no errors are not a finding.
9. A one-line role statement is fine.
10. One deliberate recap at the end of a prompt is fine.
11. Fit cuts both ways: adding guidance for the target's own failure modes is a valid finding. Keep a line that names what to try before giving up ("run it and read the error first"); "never give up" alone is still a booster.
12. Safety controls stay: a security review, a policy classifier or a permission gate is never removed or rewritten by this audit, only flagged.
