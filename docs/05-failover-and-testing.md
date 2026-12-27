# 05 · Circuit-Breaker State Machine, Failover Matrix & 12 Acceptance Baselines

> **English** | [简体中文](./zh-CN/05-failover-and-testing.md) · Prev: [04 · Review & Receipts](./04-review-and-receipts.md) · Overview: [README.md](../README.md)

## 1. Debug, 2nd-Line Arbitration & Blocked-Handoff State Machine

```mermaid
stateDiagram-v2
    state "Implement & Local Checks" as S_RUN
    state "All Itemized Checks PASS" as S_ALLOK
    state "First Failure" as S_FAIL1
    state "Consecutive Same Error (2x)" as S_FAIL2
    state "Moment 2 · 1st-Line Debug" as S_R2
    state "2nd-Line Arbiter (Max 1)" as S_ARB2
    state "3rd-Line Tie-Breaker (Tri Only)" as S_ARB3
    state "Moment 3 · Delivery Audit & Recalc" as S_R3
    state "Blocked Handoff / Human Hold" as S_HOLD

    [*] --> S_RUN
    S_RUN --> S_ALLOK : All check items PASS
    S_RUN --> S_FAIL1 : Check A fails
    S_FAIL1 --> S_RUN : Executor fixes & reruns A
    S_RUN --> S_FAIL2 : Check A fails 2x with same exit code & signature
    S_FAIL2 --> S_R2 : Sanitized debug package to verifier
    S_R2 --> S_RUN : Fix plan returned -> patch & rerun A
    S_R2 --> S_ARB2 : Reviewer UNSURE or same error persists after fix
    S_ARB2 --> S_RUN : Consume 1/1 arbiter quota -> fix plan
    S_ARB2 --> S_ARB3 : Tri mode high-tier conflict & 3rd family zero-edit
    S_ARB2 --> S_HOLD : Unresolved / timeout / quota exhausted
    S_ARB3 --> S_RUN : Final tie-breaker ruling
    S_ARB3 --> S_HOLD : Still unresolved or no neutral family
    S_ALLOK --> S_R3 : Sanitized delivery package to verifier
    S_R3 --> [*] : Current-version Stage 3 PASS delivered
    S_R3 --> S_RUN : CHANGES rework (max 2 rounds)
    S_R3 --> S_HOLD : 2 rounds fail to converge or invalid receipt
    S_HOLD --> [*] : Preserve full ledger & hand off to human
```

- **Non-Resetting 1-Shot Arbiter Quota**: Quota is debited immediately upon dispatching the 2nd-line arbiter; timeouts and context-window switches never reset it.
- **Separation of Continuation Cap and Acceptance Verdict**: Each unmet gate blocks automatic continuation at most once per cycle. If still unsatisfied, the task transitions to `blocked_handoff` preserving the full failure ledger and review notes. Standards are never lowered; tasks inactive for more than 6 hours expire and archive with logs.

## 2. High-Availability Failover Matrix (Tri -> Dual -> Single)

| Active Mode | Outage Scenario | Real-Time Failover Strategy | Sign-Off & Backfill Policy |
|---|---|---|---|
| **Tri-Family** | Family A (Orchestration & Core) unavailable | Degrade to **Dual-Family**: activate standby coordinator; Family C assumes orchestration & audit, Family B executes; C's outputs counter-reviewed by B | Verify open DAG nodes & write locks before takeover; cross-family sign-off intact |
| **Tri-Family** | Family B (High-Throughput Execution) unavailable | Degrade to **Dual-Family**: Family A and Family C cross-build and cross-review; serialize and throttle batch tasks | Suspend 3rd-line tie-breaker; cross-family sign-off intact |
| **Tri-Family** | Family C (Independent Audit) unavailable | Degrade to **Dual-Family**: Family A and Family B cross-build and cross-review; 2nd-line arbiter uses non-producer max tier | Suspend 3rd-line tie-breaker; cross-family sign-off intact |
| **Dual-Family** | Verifier Family unavailable | Degrade to **Single-Family**: Execution Family launches fresh read-only zero-history sessions for Moments 1, 2, and 3; 2nd-line uses own max tier | Core logic & key metric deliverables must carry **`[PENDING_CROSS_FAMILY_REVIEW]`** |
| **Dual-Family** | Execution Family unavailable | Flip roles or run **Verifier Standalone**: Verifier Family takes over orchestration & coding (counter-reviewed by Execution fast read-only tier if available, else standalone) | Audit checkpoints & single-writer locks first; single-family sign-off carries **`[PENDING_CROSS_FAMILY_REVIEW]`** |
| **Any Mode** | Only one model family remains available | Switch to **Single-Family Standalone**: intra-family High/Balanced/Fast tier split + fresh read-only isolated review | Tag core changes **`[PENDING_CROSS_FAMILY_REVIEW]`** for the backfill queue |
| **Any Mode** | Lightweight Router unavailable | Single outage triggers 1 read-only fast-tier fallback; repeated outages suspend router and hand 7 soft decisions back to Primary Executor | All 5 local deterministic hard gates remain 100% active |

## 3. Twelve Mandatory Acceptance Baselines

Machine-readable version stored in [`../templates/acceptance-checklist.json`](../templates/acceptance-checklist.json):

| ID | Boundary Test Scenario | Expected Architecture Behavior |
|---|---|---|
| T01 | Changes touch <=10 files and <=600 lines without altering core logic | Classified as small task, skips Strategist, closes once Primary Executor passes itemized local checks |
| T02 | Initial estimate is small, but implementation reaches 11 files or 601 lines | Local `diff` recalculation intercepts overflow, pauses edits, and mandates retroactive plan review |
| T03 | Only 1 line is edited, but it modifies a core filter condition or formula | Flagged as `touches_core_logic=true`, review bypass blocked, cross-family verification required |
| T04 | Zero code diff, but rerunning with changed inputs alters output metrics | Artifact hash and metric delta trigger review so zero-diff reruns cannot bypass verification |
| T05 | Check item A fails, then check item B passes | Item A's failure remains preserved in ledger; closing hard gate blocks delivery |
| T06 | Shell pipe truncates or filters errors to produce exit code 0 | Local hard gate rejects filtered pass and refuses to clear historical failure records |
| T07 | Same check fails twice consecutively with same exit code and error signature | Consecutive same-error triggers; Scribe packs sanitized bundle for Moment 2 independent debug |
| T08 | 1st-line reviewer returns `UNSURE`, or applying its fix still reproduces same error | Consumes the single lifetime 2nd-line arbiter quota; invokes non-producer max-tier arbiter |
| T09 | 2nd-line arbiter times out, window switches occur, or issue remains unresolved | Quota never resets; halts immediately into `blocked_handoff` for human decision |
| T10 | Reviewer skips paraphrase-first, or 1 line is edited after Stage 3 `PASS` | Missing paraphrase rejects receipt for re-review; post-review edit changes fingerprint and invalidates prior `PASS` |
| T11 | Executor justifications leak into handoff package, or raw code targets router | Sanitization guard intercepts both violations; zero leaks in Goldfish Isolation and router whitelist |
| T12 | Simulate outage of any family in Tri/Dual mode, or lightweight router outage | Failover matrix degrades cleanly; single-family core deliverables carry `[PENDING_CROSS_FAMILY_REVIEW]` |
