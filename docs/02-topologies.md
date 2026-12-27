# 02 · Three Deployment Topologies & Zero-Refactor Evolution Path

> **English** | [简体中文](./zh-CN/02-topologies.md) · Prev: [01 · Architecture Skeleton](./01-architecture.md) · Next: [03 · Routing & Hard Gates](./03-routing-and-gates.md)

All three deployment topologies share the exact same Layers 0 through 4 mechanics, 5-tuple handoff directory layout, 6-field formal review receipt, and 5 local deterministic hard gates. Moving between topologies requires only updating role-to-family mappings with zero workflow refactoring.

## 1. Mode A: Tri-Family Joint (Maximum Rigor)

```mermaid
flowchart LR
    subgraph A["Family A · Orchestration & Core Design"]
        A1["Orchestration + High-Sensitivity Core Logic"]
        A2["Counter-Reviews Family B / C"]
    end
    subgraph B["Family B · High-Throughput Execution"]
        B1["Read-Only Exploration · Scribe · Batch Scripts"]
        B2["Parallel Implementation Under Frozen Spec"]
    end
    subgraph C["Family C · Independent Audit & Recalculation"]
        C1["Moments 1, 2, 3 Cross-Family Review"]
        C2["Independent Recalculation + 2nd-Line Arbiter"]
    end

    A -->|"Dispatch DAG Tasks"| B
    A -->|"Submit Core Edits"| C
    B -->|"Submit Batch Outputs"| C
    B -->|"Submit Framework Edits"| A
    C -->|"Submit Independent Recalc"| A
```

- **Omnidirectional Cross-Verification**: Every node records its true `producer_family`. Family A's output is audited by C, Family B's output is audited by A or C, and Family C's independent scripts are counter-reviewed by A, eliminating single-vendor blind spots.
- **Limited 3rd-Line Tie-Breaker Boundary**: A single 3rd-line arbitration ruling is permitted only when two high-tier reviewers issue explicitly conflicting verdicts on the exact same artifact version AND the third family had zero participation in producing that artifact. If no neutral third family exists or ambiguity persists, escalate immediately to a human decision maker.

## 2. Mode B: Dual-Family Joint (Recommended Default)

- **Execution Family** handles Layer 1 orchestration, Layer 3 primary development, large-task architectural planning, lightweight read-only exploration/scribing, and bounded parallel execution.
- **Verifier Family** focuses exclusively on Layer 4 high-leverage verification:
  - **Small-Task Fast Track**: When `changed_files <= 10`, `changed_lines <= 600`, and `touches_core_logic == false`, the Execution Family self-verifies and closes without cross-family overhead.
  - **Front & Back Dual Gates for Large or Core Work**: Moment 1 plan review `PASS` -> implementation -> Moment 3 delivery audit plus independent recalculation under frozen specs `PASS`.
  - **Bidirectional Counter-Review**: Whenever the Verifier Family directly writes an independent recalculation script or reference implementation, a fresh read-only session of the Execution Family counter-reviews it.
  - **2nd-Line Arbitration**: Handled by the non-producer family at its maximum reasoning tier (typically the Verifier Family), strictly capped at 1 use per original task and never reset across timeouts or window switches.

## 3. Mode C: Single-Family Standalone (Low-Barrier Entry / Failover Floor)

1. **Intra-Family Three-Tier Mapping**: Balanced high-reasoning tier for Primary Executor and parallel workers; maximum reasoning tier for large-task Strategist and 2nd-line Arbiter; fast lightweight tier for Explorer, Researcher, Scribe, and router fallback.
2. **Zero-History Isolated Review**: Reviewers must launch in brand-new read-only sessions with zero shared main-window chat history, fully preserving Goldfish Isolation, Paraphrase-First checks, and the 6-field formal receipt.
3. **Explicit Pending-Audit Tagging**: Any deliverable touching core business logic or key quantitative metrics must carry **`[PENDING_CROSS_FAMILY_REVIEW]`** (`pending_cross_family_review: true`) on its receipt and status card, placing it in a backfill audit queue whenever a second model family becomes available.
