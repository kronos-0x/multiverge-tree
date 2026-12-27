### 1. Paraphrase Goal, Spec, and Assumptions (2 to 3 Sentences)
<Restate the change objective, business specification, and key assumptions in your own words; if the package is ambiguous, return CHANGES or UNSURE immediately>

### 2. Four-Dimension Review Findings (Blocker / Major / Nit)
- **Blocker (Must Fix)**: <None, or list exact locations with verifiable objective evidence>
- **Major (Should Fix)**: <None, or list exact locations with verifiable objective evidence>
- **Nit (Optional Polish, Skip by Default)**: <None, or optional notes>

### 3. Formal Review Receipt (6 Mandatory Human-Readable Fields)
Task: <Task ID and short summary>
Stage: <Stage 1 Plan Review | Stage 2 Debug | Stage 3 Delivery Audit>
Actual Model Family: <True model family name executing this review>
Package & Artifact Version: <Exact handoff filename + artifact SHA-256 or diff fingerprint>
Checks Summary: <Verified itemized checks and independent recalculation comparison>
Verdict: <PASS | CHANGES | UNSURE>
Cross-Family Tag: <CROSS_FAMILY_VERIFIED | [PENDING_CROSS_FAMILY_REVIEW] (mandatory for core deliverables signed off in Single-Family or degraded mode)>
