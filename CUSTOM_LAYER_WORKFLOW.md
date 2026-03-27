# Custom Layer Workflow

This repository now uses a two-layer model:

- `main`: upstream baseline reference (minimize direct edits).
- `custom-workflow-layer`: your tuned working layer for ongoing workflow customization.

## Branching Rules

1. Keep `main` close to upstream.
2. Do all edits on `custom-workflow-layer`.
3. Use `baseline-upstream-main` tag as the initial baseline checkpoint.

## Periodic Upstream Sync

When you want to refresh from upstream:

1. Update local `main` from upstream source.
2. Switch back to `custom-workflow-layer`.
3. Merge/rebase from updated `main`.
4. Re-run `BENCHMARK_PROMPTS.md`.
5. Log outcomes in `CHANGELOG.md`.

## Why this model

- Keeps your customization history separate.
- Preserves a clean baseline for A/B quality comparisons.
- Reduces risk when upstream changes large reference files.

