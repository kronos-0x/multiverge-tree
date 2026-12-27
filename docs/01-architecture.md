# 01 · Unified Five-Layer Skeleton & Generic Role Permission Matrix

> **English** | [简体中文](./zh-CN/01-architecture.md) · Overview: [README.md](../README.md) · Next: [02 · Deployment Topologies](./02-topologies.md)

## 1. Five-Layer End-to-End Flow

```mermaid
flowchart TD
    L0["Layer 0 · Decision Maker (Human)<br/>Goal Definition · Consensus Approval · Final Escalation"]
    L1["Layer 1 · Tiered Orchestration (Two-Tier Memory Isolation)<br/>Top-Level General Stewards + Isolated Project Agents"]
    L2["Layer 2 · DAG Orchestration & 7/5 Soft-Hard Split<br/>DAG Dependencies · Single-Writer Lock · Lightweight Router (7) + Local Hard Gates (5)"]

    subgraph L3["Layer 3 · Multi-Role Execution Layer (Mapped to 1 / 2 / 3 Model Families)"]
        direction LR
        E1["Primary Executor<br/>Understand · Plan Draft · Implement & Self-Check"]
        E2["Strategist (Large Tasks Only)<br/>Risks · Dependencies · Rollback · Acceptance"]
        E3["Lightweight Read-Only Pool<br/>Explorer · Researcher · Scribe"]
        E4["Parallel Workers<br/>Isolated Workspaces · Bounded Concurrency"]
    end

    G1{"Moment 1<br/>Pre-Work Plan Review"}
    G2{"Moment 2<br/>Consecutive Same-Error Debug"}
    G3{"Moment 3<br/>Pre-Delivery Audit & Recalc"}

    subgraph L4["Layer 4 · Independent Verification & Arbitration (Read-Only · Zero Main History)"]
        direction LR
        V1["1st-Line Independent Reviewer<br/>Paraphrase-First · 4-Dim Audit · Formal Receipt"]
        V2["2nd-Line Arbiter<br/>Max Reasoning · Limit 1/Task · Exclude Producer"]
        V3["Limited 3rd-Line Tie-Breaker (Tri Only)<br/>Two High-Tier Conflicts & Zero 3rd-Family Edits"]
    end

    PASS["Current-Version Stage 3 PASS<br/>Deliver Upstream"]
    HOLD["Blocked Handoff / Human Hold<br/>Preserve Full Ledger · Never Lower Standards"]

    L0 --> L1 --> L2 --> L3
    L3 -->|"Large Task / Core Logic"| G1
    G1 -->|"Sanitized Plan Package"| V1
    V1 -->|"Moment 1 PASS / CHANGES"| L3
    L3 -->|"Same Check Fails Twice Identically"| G2
    G2 -->|"Sanitized Debug Package"| V1
    V1 -->|"Fix Plan (Moment 2)"| L3
    V1 -->|"UNSURE or Same Error Persists"| V2
    V2 -->|"High-Tier Conflict (Tri Mode)"| V3
    V2 -->|"Unresolved or Quota Exhausted"| HOLD
    V3 -->|"Still Unresolved"| HOLD
    V2 -->|"Root-Cause Fix"| L3
    V3 -->|"Final Ruling"| L3
    L3 -->|"Checkpoint + Manifest + Fingerprint"| G3
    G3 -->|"Sanitized Delivery Package"| V1
    V1 -->|"Current-Version Stage 3 PASS"| PASS
    V1 -->|"Stage 3 CHANGES (Max 2 Rounds)"| L3
    PASS --> L1 --> L0
    HOLD --> L0
```

## 2. Two-Tier Memory Isolation (Layer 1 Governance)

- **Top-Level Shared Memory Circle**: Shared only among a fixed set of general orchestration roles (Controller, Program Manager, Rules, Memory, Resources, Intelligence). Stores only active cross-project rules and lessons learned; never stores individual project progress.
- **Isolated Project Memory Slots**: Every long-running project mounts its own dedicated project agent and status card (the single source of truth for progress). Adding or archiving projects never touches top-level global rules, preventing cross-project context pollution.
- **Hands-Off Orchestration Rule**: Layer 1 decomposes work, validates receipts, raises human decision gates, and reports results. It never rereads massive source trees on behalf of worker windows and never edits project source code directly.

## 3. DAG Orchestration, Single-Writer Lock, and Idempotent Recovery (Layer 2)

1. **Explicit Directed Acyclic Graph (DAG)**: The DAG declares task order and parallel branches, but never advances blindly. Layer 1 verifies upstream artifacts and valid `PASS` receipts before explicitly dispatching downstream workers.
2. **Single-Writer Lock**: At most one execution unit may hold write permission on any target file or artifact directory at any time. Parallel workers must run in isolated workspaces or strictly disjoint paths.
3. **Idempotent Recovery Against Double Writes**: When an async dispatch times out or returns an ambiguous status, query the original request's terminal state first and attempt idempotent recovery. Only after confirming the prior process has terminated and failed may a retry spawn with a reference to the prior task ID.
4. **Lightweight Read-Only Quick-Query Channel (Optional)**: Short judgment queries may use a stateless read-only entry (stdin closed, scoped directory, strict timeout, sanitized question only). It offers advisory input only and can never substitute for a formal review receipt.

## 4. Generic Capability Roles & Hard Permission Boundaries

| Generic Role | Hard Tool-Permission Cap | Target Model Profile | Trigger & Responsibility Boundary |
|---|---|---|---|
| **Coordinator** | Orchestration APIs, status cards (no project code edits) | Strong instruction following + stable planning | Decompose DAG, verify upstream PASS receipts, raise human gates, consolidate delivery |
| **Primary Executor** | Scoped workspace read/write + shell execution | Balanced high reasoning + strong tool calling | Understand context, draft plans, enforce pre-consensus write lock, implement & self-verify |
| **Strategist** | Strictly read-only | Deep architectural reasoning (locked to max tier) | **Large tasks only**: enrich scope drafts with risks, dependencies, rollback plans, and quantitative checks |
| **Explorer** | Strictly read-only (local workspace only) | Fast, low-cost, long-context | Scan repositories and local docs; return exact pointers and concise summaries to isolate noise |
| **Researcher** | Strictly read-only (external retrieval only) | Fast search + source synthesis | Look up external documentation and standards; return conclusions with primary source links |
| **Scribe** | Write-only inside current task's handoff directory | Fast structured extraction | Assemble 5-tuple sanitized handoff and escalation packages while enforcing Goldfish Isolation |
| **Parallel Worker** | Isolated workspace read/write | Inherits Primary Executor profile | Execute path-disjoint subtasks in parallel under global concurrency and memory watermarks |
| **Lightweight Router** | Zero file or command permissions | Ultra-low-latency classifier model | Receives whitelist JSON only; outputs 7 heuristic routing recommendations with confidence scores |
| **Local Reviewer** | Strictly read-only (fresh isolated session) | Balanced high reasoning | Lightweight in-window independent check for non-core logic changes to save cross-family cost |
| **Cross-Family Verifier** | Strictly read-only (fresh isolated session, no recursive delegation) | High-rigor code & logic auditing | Runs Moments 1, 2, and 3 reviews for large/core tasks plus independent recalculation of key metrics |
| **Arbiter (2nd / 3rd Line)** | Strictly read-only (fresh isolated session, max 1/task) | Max reasoning ceiling | Excludes producer family; 2nd-line limited to 1 shot per original task (never reset); 3rd-line limited to Tri-Family high-tier conflicts |

> **Optional Plugin (Decoupled Creative Pool)**: If your workflow also covers long-form prose or complex visual charting, attach a separate creative pool that outputs text or plotting scripts only. The Primary Executor handles disk writes, rendering, and verification so creative workloads never mix into core verification gates.
