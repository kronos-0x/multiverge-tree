# 04 · Three Review Moments, Unbiased Protocols & Formal Receipts

> **English** | [简体中文](./zh-CN/04-review-and-receipts.md) · Prev: [03 · Routing & Hard Gates](./03-routing-and-gates.md) · Next: [05 · Failover & Testing](./05-failover-and-testing.md)

## 1. Three Fixed Review Moments

- **Moment 1 (Pre-Work Plan Review)**: Audits scope boundaries, dependencies, rollback steps, and quantitative acceptance checks. A `PASS` unlocks formal implementation.
- **Moment 2 (Consecutive Same-Error Debug)**: Breaks the Primary Executor out of local tunnel vision to diagnose root cause. **A Stage 2 `PASS` means only "a verifiable fix plan is ready" and never counts as delivery approval.**
- **Moment 3 (Pre-Delivery Audit & Recalculation)**: Inspects every real diff and objective check record, and independently recalculates key metrics against the frozen specification. **Delivery accepts only a Stage 3 `PASS` matching the current artifact fingerprint.**

## 2. Four Iron Laws of Unbiased Review

1. **Goldfish Isolation (Zero Main-Session History)**: Assemble every handoff package strictly from [`../templates/handoff-package.template.md`](../templates/handoff-package.template.md). Include only the original goal, frozen specification, real diff manifest, and objective check evidence. Never inject drafting debates, executor excuses, or leading conclusions.
2. **Paraphrase-First**: Every reviewer must begin with 2 to 3 sentences in their own words restating the change objective, business specification, and key assumptions. Any vague or distorted paraphrase immediately fails the review (`CHANGES` or `UNSURE`).
3. **Four-Dimension Audit Checklist**: (1) Alignment between frozen spec and code/outputs; (2) Core assumptions, edge cases, and cardinality stress tests; (3) Minimalist implementation without over-engineering; (4) Complete executable verification and independent recalculation of critical numbers.
4. **Three-Tier Severity & Evidence-Backed Contests**:
   - `Blocker` (must fix), `Major` (should fix), `Nit` (minor polish, skipped by default).
   - An executor contesting a finding (`CONTEST`) must cite verifiable evidence inside the codebase or frozen specification (excuses like "intentional" or unilateral downgrades are forbidden). Any justification outside project files escalates directly to the human decision maker. Each review gate is capped at **2 rounds maximum**.

## 3. Exact 5-Tuple Handoff Directory Convention

Fuzzy lookup such as "read the latest file" is strictly forbidden. Every handoff artifact must be addressed by its exact 5-tuple path:

```text
<handoff_root>/<session_id>/<task_id>/
  ├── plan-stage1-v1.md          # Moment 1 pre-work plan review package
  ├── debug-stage2-try1-v1.md    # Moment 2 consecutive same-error debug package
  ├── escalation-try1-v1.md      # 2nd-line arbitration package (exact filename required on invoke)
  └── review-stage3-v1.md        # Moment 3 pre-delivery audit package (increment to v2 on rework)
```

## 4. Mapping Between 6-Field Human Receipts and 10-Field Machine Schemas

See [`../templates/review-receipt.template.md`](../templates/review-receipt.template.md) for the human-readable template and [`../schemas/review-receipt.schema.json`](../schemas/review-receipt.schema.json) for the JSON Schema. Local hard gates validate the exact correspondence below:

| Human-Readable Receipt Section | Required JSON Schema Field(s) | Deterministic Hard-Gate Check |
|---|---|---|
| Paraphrase-First (2 to 3 sentences) | `paraphrase_summary` | Non-empty and at least 20 characters; omission rejects the receipt for re-review |
| Task | `task_id` | Exact match against the active task identifier |
| Stage | `stage` | Final delivery accepts only `stage3_delivery` |
| Actual Model Family | `reviewer_family` + `producer_family` | In multi-family modes, equality is strictly forbidden |
| Package & Artifact Version | `handoff_package` + `artifact_fingerprint` | Exact match against current artifact fingerprint; even 1 line edited afterward invalidates the receipt |
| Checks Summary | `checks_summary` | Verifies itemized check outcomes and independent recalculation summary |
| Verdict & Cross-Family Tag | `verdict` + `pending_cross_family_review` | Must set `true` and display `[PENDING_CROSS_FAMILY_REVIEW]` for core deliverables signed off in Single-Family or degraded mode |

Any missing required field, echoed template placeholder, same-family sign-off in multi-family mode, Stage 1/2 `PASS` masquerading as delivery sign-off, or post-review edit immediately fails the local hard gate.
