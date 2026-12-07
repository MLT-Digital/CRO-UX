# Manifest

This file maps the system package contents for quick maintenance.

## Prompts
- `prompts/perplexity-master-prompt-v3.txt` - Master instruction set.
- `prompts/perplexity-structured-data-prompt-v3.txt` - Strict JSON schema and scoring prompt.
- `prompts/master-thread-v3-concise.md` - Condensed operating and intake thread for Perplexity character limits.
- `prompts/system-setup-source.md` - Historical archive only. Do not upload to Perplexity Space.

## References
- `references/legal-sector-ux-best-practices-checklist.md`
- `references/legal-practice-area-conversion-psychology.md`
- `references/cro-quick-wins-testing-framework.md`
- `references/legal-firm-practice-mix-and-blended-benchmarks.md`
- `references/client-safe-language-and-terminology-style-guide.md`

## Data Sources
- `data/Legal-Sector-Conversion-Benchmarks-2026-1.xlsx`
- `data/Technical-Performance-Standards-Impact-1.xlsx`

## Update rule
When any prompt changes, update:
1. The prompt file in `prompts/`
2. `CHANGELOG.md`
3. Any affected supporting docs in `references/`
