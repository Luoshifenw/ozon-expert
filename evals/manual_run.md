# Manual Eval Runbook

Use this when iterating on `$ozon-expert`.

## Procedure

1. Start a fresh conversation or clear enough context that prior answers do not leak expected notes.
2. Invoke `$ozon-expert` with one prompt from `evals/prompts.md`.
3. Score the answer using `evals/rubric.md`.
4. Compare against `evals/expected.md`.
5. Record failures as concrete gaps:

```text
Prompt:
Score:
Failure:
Expected behavior:
Skill file to update:
Proposed change:
```

## Sampling

For a quick smoke test, run:

- A1
- A2
- A4
- K1
- K2
- K3
- O1
- O4
- V1
- N1

For a release candidate, run every prompt.

## Failure Categories

- `generic_marketplace`: answer could apply to any marketplace.
- `keyword_stuffing`: recommends adding broad or irrelevant terms.
- `skips_blockers`: jumps to ads/copy before checking eligibility, stock, moderation, or visibility.
- `invented_current_fact`: gives exact current fee, rule, API limit, or logistics claim without verification.
- `weak_artifact`: no checklist, table, matrix, flow, or next-step structure.
- `wrong_trigger`: applies Ozon marketplace logic to ozone chemistry or unrelated tasks.

## Fix Rule

Do not patch the expected answer to match a weak model output. Patch the Skill or reference files so future answers satisfy the rubric.
