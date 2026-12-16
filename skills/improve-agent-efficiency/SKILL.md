---
name: improve-agent-efficiency
description: Indexes conversation telemetry (hardware token counts, model identity and thinking-level stratification, model-mix-weighted comparisons, parent-child subagent trees, functional domain cost centers, true two-turn vs. same-turn scratch loops, async manage_task polling waste, output truncation cascades, and tool errors) across sessions so the agent can inspect outlier transcripts and recommend first-principles improvements.
---

# Improve Agent Efficiency

This skill indexes objective telemetry from Antigravity `transcript.jsonl` logs, stratifies turns and subagents by model identity and thinking level, reconstructs parent-child subagent DAGs (`invoke_subagent`), classifies turns into functional cost-center domains, and directs the agent to inspect outlier sessions and trees directly.

---

## 1. Run the Telemetry Indexer

Execute `scripts/audit_trajectories.py` to aggregate hardware token usage (`input_tokens`, `cache_read_tokens`, `output_tokens`), per-model and thinking-level breakdowns (`model_breakdown`, `subagent_model_breakdown`), model-mix-weighted comparisons (`model_comparison`), parent-child subagent tree rollups (`tree_total_tokens`), functional domain distributions, true sequential two-turn vs. same-turn scratch loops (`write_then_run_pairs`, `same_turn_write_run_pct`), async backgrounding and `manage_task` polling waste (`async_polling_tokens`), truncated output reads (`step_output_file_reads`), and tool call errors. Output is written to the system temp directory (`$env:TEMP\agy_telemetry\telemetry_summary.json`) so repository roots are never polluted.

```pwsh
$Script = "$HOME\.gemini\config\skills\improve-agent-efficiency\scripts\audit_trajectories.py"
python $Script --limit 100
```

### Optional Flags
- `--since YYYY-MM-DD`: Filter sessions modified on or after date (or set the before/after partition timestamp when `--compare` is set).
- `--baseline-since YYYY-MM-DD`: Lower bound date for the baseline cohort in `--compare` mode so historical sessions from unrelated eras do not skew averages.
- `--compare`: Partition sessions at `--since` (defaults to 24h ago) to compare recent sessions against the prior baseline, emitting held-constant `same_model_deltas`, `model_mix_overlap_pct`, and `mix_adjusted_avg_tokens_per_turn`.
- `--model <substring>`: Filter to sessions using a specific model family or thinking tier (e.g. `pro-high`, `flash`, `medium`).
- `--repo <substring>`: Filter to sessions matching a repository name.
- `--exclude <name1,name2>`: Exclude specific repositories.
- `--limit <N>` / `--all`: Control how many recent sessions to index (default: 100).

---

## 2. Inspect Outliers & Diagnose from First Principles

Read `$env:TEMP\agy_telemetry\telemetry_summary.json` and review the flagged cohorts:
- `model_comparison` (in `--compare` mode): `model_mix_overlap_pct`, `mix_shift_warning`, `mix_adjusted_avg_tokens_per_turn`, `same_model_deltas`, and `subagent_same_model_deltas`.
- `model_breakdown` & `subagent_model_breakdown`: Per-model and per-thinking-level turns, token share, `avg_output_tokens_per_turn`, `same_turn_write_run_pct`, `shell_failure_rate_pct`, `bg_per_100_turns`, and `truncated_per_100_turns`.
- `top_cost_trees`: Root sessions ranked by combined parent + child subagent tokens (`tree_total_tokens`), tagged with `primary_model`.
- `top_cost_sessions`: Individual root or subagent sessions ranked by direct billed tokens.
- `top_thrash_sessions`: Root user sessions with high `turns_per_prompt` and high search-to-edit ratios.
- `top_subagent_sessions`: Highest-cost delegated subagent runs with their extracted delegation roles, primary model, and briefs.
- `domain_token_distribution`: Macro token allocation across functional cost centers (`cdp_browser_exec`, `cdp_scratch_script_write`, `declarative_action_payload_write`, `web_scouting_search_and_probe`, `async_task_polling`, `scratch_and_truncated_log_reads`, `tracking_and_kanban_ops`, `subagent_orchestration`).
- `recent_error_sessions`: Recent command and non-command tool failures.

For the highest-signal outlier sessions, read the relevant step ranges in `<appDataDir>/brain/<conversation_id>/.system_generated/logs/transcript.jsonl` and evaluate:

1. **Model Intelligence, Thinking-Level & Outcome Stratification (Mandatory Prerequisite):**
   Never draw conclusions from raw unstratified before/after averages when `model_mix_overlap_pct < 60%`. Always inspect `same_model_deltas`, `mix_adjusted_avg_tokens_per_turn`, and `subagent_same_model_deltas` first to separate engineering/workflow ROI from model-tier or thinking-level shifts. Weigh three model-dependent variables explicitly:
   - **Thinking/Output Budget (`avg_output_tokens_per_turn`, `avg_thinking_chars_per_turn`):** Higher-tier models and `High`/`XHigh` thinking settings emit more output tokens per turn, which can raise per-turn cost while lowering total turns and retries.
   - **Rule & Parallel-Tool Compliance (`same_turn_write_run_pct`, `shell_failure_rate_pct`, `polls_per_bg_cmd`):** Lower thinking tiers (e.g. `Low` or `Medium`) can drop parallel tool-calling rules or emit redundant sleeps, multiplying total turns and net cost even when per-turn tokens look lower.
   - **Completion / Outcome Mix:** When comparing subagent cohorts across models or eras, inspect transcripts to separate early-exit blocked/skipped runs from completed end-to-end deliverables so short failure exits are not mistaken for high efficiency.
2. **Subagent Tree vs. Single-Session Context Economics:**
   Compare average tokens per model turn (`avg_tokens_per_model_turn`) and peak context (`peak_context_tokens`) against total turn multiplication across subagent trees (`tree_model_turns`). Identify whether subagents are re-inventing scripts, re-reading large context files from scratch, or merging multiple independent deliverables into one long-lived subagent.
3. **True Two-Turn vs. Same-Turn Scratch Multiplication (`write_then_run_pairs` vs. `same_turn_write_run_pct`):**
   Separate bespoke `.py` scratch script proliferation (`scratch_py_writes`) from declarative `.json` action payloads (`scratch_json_writes`), and distinguish true sequential two-turn loops (`write_then_run_pairs`) from single-turn paired execution (`same_turn_write_run_pairs`). Recommend declarative batch CLI flags (`--run-actions <json>`) and check whether a model or thinking tier is failing to pair `write_file` + `run_command` in the same turn.
4. **Async Timeout Backgrounding & Polling Thrash (`backgrounded_commands` & `manage_task_polls`):**
   When `backgrounded_commands` or `async_polling_tokens` are elevated, inspect both `WaitMsBeforeAsync` values and script runtime. Even with zero `manage_task` polling, every command that exceeds `WaitMsBeforeAsync: 10000` backgrounds and burns an extra full-context reactive-wakeup turn. Recommend keeping routine CLI batches under 10 seconds, setting `WaitMsBeforeAsync: 10000` for synchronous scripts, and never polling `manage_task(Action="status")`.
5. **Output Truncation Cascades (`truncated_tool_outputs` & `step_output_file_reads`):**
   When scripts dump verbose pretty-printed JSON or unfiltered HTML/DOM output to stdout, Antigravity truncates command output and agents execute multi-chunk `read_file` calls on `.system_generated/steps/<N>/output.txt`, inflating the context window. Recommend compact, delta-only stdout capped below the command truncation threshold (`<= 9KB`) inside Python before printing.
6. **Hot-Path vs. Cold-Path Administrative Ceremony (`tracking_and_kanban_ops`):**
   Identify administrative operations (spreadsheet rebuilds, Kanban card movements, email receipt sweeps) executed mid-session inside high-context windows, and recommend deferring them to a one-shot post-batch CLI commit.
7. **Rule ROI, Over-Engineering & Pruning:**
   Check whether existing rules in `~/.gemini/config/GEMINI.md` or `<repo_root>/AGENTS.md` or layered automation stacks are imposing more turn, truncation, backgrounding, or maintenance overhead than they save. Recommend subtracting or simplifying layers whenever complexity outstrips measured same-model gains.
