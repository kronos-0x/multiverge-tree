# Contributing to Multiverge Tree

Issues and Pull Requests are welcome for improving the architecture specification, expanding boundary test baselines, or refining the machine-readable JSON Schemas.

## Submission Guidelines

1. **Stay strictly vendor-neutral**: This repository is a pure architecture and contract specification. Use generic capability roles and never hardcode specific model vendor product names, unreleased model codenames, or private local script paths.
2. **Keep contracts in sync**: Whenever you change any protocol field, update `schemas/*.schema.json`, the corresponding sections in `docs/` (and `docs/zh-CN/`), and `templates/` together.
3. **Update acceptance baselines**: Whenever you add a workflow gate or failover path, add a verifiable boundary test item to `templates/acceptance-checklist.json`.
4. **Verify locally before submitting**: Ensure all JSON Schemas parse cleanly, all SVG files are valid XML without text overflow, and the CI checks in `.github/workflows/validate.yml` pass.
