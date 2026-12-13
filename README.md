# EvalForge

## Start here

**Question:** When an AI workflow changes, which explicit expectations still pass, and which case failed?

The initial implementation loads JSONL cases, applies deterministic answer/citation assertions, and saves inspectable traces and JSON reports.

### Reproduce the offline example

From a clone of this repository:

```sh
git clone https://github.com/ronitpahuja08/evalforge.git
cd evalforge
python -m pip install -e ".[dev]"
python -m evalforge.cli run examples/support_cases.jsonl --report reports/demo.json
```

Read [the two input cases](examples/support_cases.jsonl), [the demo candidate](src/evalforge/cli.py), and the generated `reports/demo.json` together. The bundled answers satisfy the refund-window and account-deletion cases; changing a required phrase makes the relevant assertion fail.

**Scope:** the CLI runs a deterministic offline stand-in. A passing demo proves those assertions pass for those bundled answers; it does not benchmark a live LLM, validate citation contents, or establish production RAG quality. Human review and judge calibration remain roadmap work.

Citation requirements count distinct citation strings after whitespace trimming. Repeating the same citation cannot satisfy a higher minimum; this check does not determine whether different strings refer to the same source.

### Inspect a failing case

```sh
python -m evalforge.cli run examples/refund_regression.jsonl --report reports/regression.json
```

This synthetic case expects `60 days`, while the demo candidate says `30 days`. The command reports `FAIL refund-regression: required_phrase`, writes the report, and exits with status 1. Open `reports/regression.json` and inspect the `required_phrase` assertion and candidate response. Run the passing suite above for comparison. This is a deliberately mismatched test fixture, not a claim about a real refund policy; automated report-to-report comparison is still planned.

EvalForge is a local-first evaluation harness for AI and RAG workflows. It starts with the parts that should be cheap and dependable: representative cases, explicit success criteria, deterministic assertions, structured traces, and reproducible reports.

It is intentionally provider-independent. A candidate can be an LLM application, a RAG pipeline, or a deterministic function used in tests.

## Today’s vertical slice

- JSONL evaluation cases with feature and scenario labels
- deterministic answer and citation assertions
- immutable per-case traces and JSON reports
- a terminal runner for an offline demo

## Development

```powershell
python -m pip install -e ".[dev]"
python -m pytest
python -m ruff check src tests
python -m evalforge.cli run examples/support_cases.jsonl --report reports/demo.json
```

The [implementation plan](tasks/plan.md) describes the next five days: dataset coverage, human review, model-judge calibration, CI regression gates, and experiment readiness.

## Report artifacts

Each run produces JSON with an overall pass rate plus breakdowns by feature and assertion. Every trace retains the candidate version, response, citations, assertion outcomes, duration, and timestamp. That makes failures inspectable instead of collapsing them into one opaque score.

The included `support_cases.jsonl` is deliberately small but representative: each case carries the feature, scenario, success phrases, citation requirement, and tags that future coverage checks will use.

## Principles

1. Make success criteria specific to the user task.
2. Keep fast deterministic checks in the edit loop.
3. Preserve traces so failures can be inspected and reviewed.
4. Treat human labels as the reference for calibrating automatic judges.

