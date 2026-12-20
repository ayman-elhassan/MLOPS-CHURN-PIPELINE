# 0030. Stage boundaries are enforced by import-linter in CI

- Status: Proposed. Becomes Accepted once the bad-import proof has run and CI is green.
- Date: 2026-12

## Context

- The convention in `docs/PROJECT_CONTEXT.md` says stages never import the config schema or another stage, and dependencies run `main` -> `pipeline` -> stage. It is only a written rule; nothing checks it.
- Two chat sessions edit the repo in parallel, so a stage can drift unnoticed.
- The config models live in `main.py`, a root file outside `src/`.

## Decision

1. Add import-linter as a pinned dependency in `requirements.txt` (there is no separate dev file).
2. Settings go in `pyproject.toml`, root package `src`.
   - Rule 1, independence: `src.ingestion`, `src.schemas`, `src.data_quality_stage`, `src.processing`, `src.feature_engineering_stage`, `src.splitting_stage`, `src.training_stage` and `src.evaluation` may not import each other, even indirectly.
   - Rule 2, forbidden: the same packages may not import `src.pipelines` or `src.config`.
3. Type-only (`TYPE_CHECKING`) imports count. The option that excludes them stays off.
4. Stages may use `src.core`, `src.storage` and `src.utils`. Tests sit outside the rules.
5. `lint-imports` runs in CI before pytest, and it is part of the local gate.
6. Proof: a deliberate bad import must fail the check, then is removed.

## Consequences

- A broken boundary fails CI instead of surviving review.
- `main.py` is not confirmed visible to the tool, so the config models are not covered until they move into `src/config/` (ADR 0008, item 12).
- The check reads imports as written. Coupling through data (column names, `DatasetRef`) is covered by contracts and tests, not by this check.
- A new stage package must be added to both contracts, or it is unguarded.
- If stages 3 and 4 merge, one entry leaves the independence list.

## Alternatives considered

- Convention only: free, but unenforced.
- Architecture tests inside pytest (ArchUnitPython): the same idea with the rules written as Python tests. Not chosen, because import-linter was already the owner's decision.
- A layers contract: stages are peers, not tiers, so independence plus forbidden says it more directly.
