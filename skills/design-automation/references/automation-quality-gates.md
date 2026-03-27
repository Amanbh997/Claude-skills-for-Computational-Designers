# Automation Quality Gates (Custom)

Use these gates before promoting automation from prototype to production.

## Gate 1: Input Robustness

- Validate all required inputs.
- Gracefully handle null or malformed data.
- Enforce unit and coordinate consistency.

## Gate 2: Repeatability

- Same input must produce same output.
- Include deterministic seed behavior for stochastic operations.
- Log runtime settings used for each run.

## Gate 3: Performance

- Time budget defined per run.
- Flag operations that exceed threshold.
- Profile hotspots for geometry-heavy loops.

## Gate 4: Interoperability

- Verify round-trip exchange with target tools.
- Preserve IDs and key parameters.
- Record known lossy transformations.

## Gate 5: Deliverable Readiness

- Generate human-readable summary.
- Export machine-readable result.
- Attach known limitations and manual QA items.

