# Baseline Test Report (Upstream, Unmodified)

This report captures the initial baseline state of the upstream repository before customization.

## Repository Snapshot

- Source: `Amanbh997/Claude-skills-for-Computational-Designers`
- Local path: `c:/Users/jkubin/Desktop/Claude-Skills-for-Comp-Design`
- Branch: `main`
- Local modifications: none at baseline capture time

## Baseline Validation Checks

### 1) Structure check

Status: Pass

Observed:
- `.claude-plugin/plugin.json` exists.
- `skills/` exists with 18 skill directories.
- `skills/cd-calculator/scripts/` contains 7 calculator scripts.

### 2) Runtime availability check

Status: Blocked on local machine prerequisites

Observed blockers:
- `claude` command not installed or not on `PATH`.
- `python` command not installed or not on `PATH`.

Impact:
- Could not run live plugin invocation tests from CLI.
- Could not execute calculator scripts directly in this environment.

### 3) Routing consistency audit (static)

Status: Needs tuning

Findings:
- `skills/cd-foundations/SKILL.md` router references several skill slugs that do not exist as directories in `skills/`.
- This can reduce auto-routing precision and make guidance less predictable.

## Baseline Strengths

- Broad topical coverage across computational design, analysis, fabrication, BIM, and ML for AEC.
- Clear layered structure with foundation + specialist skills + calculators.
- Rich references and templates for deep dives.

## Baseline Risks

- Inconsistent skill router naming in foundation layer.
- No built-in benchmark harness for repeatable regression testing.
- Runtime assumptions (Claude CLI/Python) are not checked in docs for Windows setup.

## Benchmark Execution Plan

- Prompt suite: `BENCHMARK_PROMPTS.md`
- Run all 10 prompts on unmodified upstream plugin after runtime setup.
- Record scores with the rubric and preserve as baseline artifact.
- Re-run exactly the same suite after customization for A/B comparison.

## Next Step

Proceed with a custom layer while keeping baseline branch untouched.

