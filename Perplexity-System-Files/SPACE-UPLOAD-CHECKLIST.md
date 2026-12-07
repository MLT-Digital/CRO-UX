# Perplexity Space Upload Checklist (v3)

Use this checklist before generating any CRO/UX JSON report.

## 1) Keep only active prompt files

Required in Space:

- `perplexity-master-prompt-v3.txt`
- `perplexity-structured-data-prompt-v3.txt`
- `master-thread-v3-concise.md`

## 2) Remove conflicting files

Delete from Space if present:

- `system-setup-source.md`
- any v1/v2 prompts
- any prompt that uses keys like:
  - `executive_summary`
  - `top_pages`
  - `source_mix`
  - `events_table`
  - `next_90_days`
  - `annual_plan`

## 3) Quick schema smoke test after each JSON generation

Top-level keys must be exactly:

- `meta`
- `executivesummary`
- `benchmarksliders`
- `baseline`
- `toppages`
- `sourcemix`
- `behaviourinsights`
- `tracking`
- `recommendations`
- `annualplan`

If any key differs, regenerate before importing into renderer.
