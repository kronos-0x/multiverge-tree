# 03 · 7 Soft-Routing Heuristics & 5 Deterministic Hard-Gate Algorithms

> **English** | [简体中文](./zh-CN/03-routing-and-gates.md) · Prev: [02 · Deployment Topologies](./02-topologies.md) · Next: [04 · Review & Receipts](./04-review-and-receipts.md)

## 1. Standard Five-Step Execution Sequence & Dynamic Scale Recalculation

1. **Understand First**: Delegate multi-file scanning and codebase discovery to read-only Explorers to shield the primary window from raw context noise.
2. **Plan Draft & Pre-Consensus Write Lock**: Write a 1 to 3 line draft for small tasks, or a full scope manifest for large tasks. Formal files may not be edited while requirements remain open or core specs are unlocked. Once agreed upon, approved clauses engage a regression lock so localized edits cannot silently alter settled conclusions.
3. **Soft-Hard Routing Split**: The lightweight router proposes heuristic choices; local deterministic code enforces permission ceilings and hard risk boundaries.
4. **Tiered Execution**: Routine small tasks take the fast track; large tasks pass through the Strategist and join core-logic edits at Moment 1 plan review `PASS` before implementation begins.
5. **Continuous Mid-Run Scale Recalculation**: Local deterministic code recomputes scope directly from real `diff` output on every cycle:
   - `changed_files` = deduplicated total of added, modified, and deleted file paths (including code, scripts, and configs).
   - `changed_lines` = sum of `added_lines + deleted_lines` across all changed files.
   - `touches_core_logic` = `true` whenever edits touch core formulas, data filtering/join keys, model specifications, critical production configs, or key metric outputs.
   - If a task starts on the small-task track but exceeds `changed_files > 10` or `changed_lines > 600` or flips `touches_core_logic == true`, the hard gate immediately pauses further edits and mandates a retroactive plan review.

| Change Tier | Deterministic Criteria | Planning Requirement | Release Path |
|---|---|---|---|
| **Presentation-Only (Review-Free)** | Styling, palette, copy, filenames, or pure comments only; **strictly zero changes to numbers, units, label mappings, or data logic** | No planning required | Released directly after local code inspects the full `diff` |
| **Routine Small Task (Fast Track)** | `changed_files <= 10`, `changed_lines <= 600`, `touches_core_logic == false`, and clear objective | 1 to 3 line draft | Primary Executor closes once every itemized local check passes (optional Local Reviewer for sensitive minor logic) |
| **Large Task or Core Logic** | Exceeds thresholds OR `touches_core_logic == true` (even a 1-line edit) | Strategist enrichment required for large tasks | **Mandatory dual gates**: Moment 1 plan `PASS` + Moment 3 delivery & recalculation `PASS` |

> **Zero-Diff Rerun Rule**: Even when `changed_files == 0`, rerunning with modified inputs or parameters that alter output metrics still triggers verification according to the deliverable's risk tier.

## 2. Lightweight Router (7 Heuristic Recommendations)

- **Whitelist Sanitization Contract**: Strictly conforms to [`../schemas/router-input.schema.json`](../schemas/router-input.schema.json). Only integer counts, boolean flags, role enums, and a locally sanitized summary of at most 300 characters may be sent. **Truncating raw text is not sanitization**; command output, stack traces, real filesystem paths, and source code snippets are strictly forbidden.
- **Confidence Gate**: Strictly conforms to [`../schemas/router-output.schema.json`](../schemas/router-output.schema.json). Auto-adopt only when `confidence >= 0.90`; anything below `0.90` falls back immediately to the Primary Executor.
- **Failure Handling**: A single outage triggers one read-only fast-tier fallback attempt; repeated failures suspend the routing layer and return soft routing to the Primary Executor. Neither the router nor its fallback can override permission caps or acceptance hard gates.

1. Pre-work: Should the agent ask the human for clarification first?
2. Pre-work: Initial classification as small vs. large task
3. Pre-work: Can subtasks safely run in parallel?
4. Dispatch: Recommended target role (cannot escalate permissions)
5. Dispatch: Recommended reasoning tier (Strategist and Arbiter remain locked to max tier)
6. Running: Suspected stall warning (**alert for inspection only; auto-restart is forbidden**)
7. Wrap-up: Candidate lesson extraction (Primary Executor verifies original evidence before deduplicating into memory)

## 3. Local Deterministic Hard Gates (5 Non-Negotiable Code Checks)

State persistence follows [`../schemas/task-state.schema.json`](../schemas/task-state.schema.json):

1. **Itemized Check Ledger**: Each normalized verification command maintains its own ledger record. **Check B passing never clears Check A's failure.** Non-zero exit codes, error patterns in the trailing 30 output lines, unfinished background jobs, or output truncated through `head`/`grep`/`sed`/`awk`/`cut` pipes are all rejected as failures without clearing prior failure history.
2. **Consecutive Same-Error Detection**: Moment 2 debugging triggers only when the same check fails twice consecutively with matching `exit_code` and normalized `error_signature`.
3. **Real `diff` Scale & Core-Logic Inspection**: Parses actual local diffs and artifact hashes directly rather than trusting model self-reports.
4. **6-Field Receipt Verification & Arbiter Quota Lock**: Validates [`../schemas/review-receipt.schema.json`](../schemas/review-receipt.schema.json), verifying `stage == "stage3_delivery"`, `verdict == "PASS"`, exact `artifact_fingerprint` match, zero template echoing, and zero post-review edits.
5. **Context-Window & Resource Watermark Guard**: Enforces global concurrency slots (default 6), safe free memory headroom (e.g., >= 25%), and per-window context limits (~300k tokens for clean window handoffs; heavy batch workloads run one batch per fresh window).
