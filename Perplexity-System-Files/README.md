# Perplexity System Files

Central source of truth for Perplexity model prompts and supporting legal CRO/UX reference material.

## Perplexity Space upload (required)

Upload only these prompt files to the Space:

- `prompts/perplexity-master-prompt-v3.txt`
- `prompts/perplexity-structured-data-prompt-v3.txt`
- `prompts/master-thread-v3-concise.md`

Do not upload:

- `prompts/system-setup-source.md` (historical transcript with conflicting legacy schema)
- any v1/v2 prompt files
- duplicate prompt variants with different key naming styles

If `system-setup-source.md` is already in the Space, remove it before generating any new JSON.

## Folder layout

- `prompts/`: Canonical prompt files used in Perplexity.
- `references/`: Supporting framework docs (checklists, psychology, testing, benchmark logic).
- `data/`: Excel benchmark and standards files used as source references.

## Update workflow

1. Edit files in this folder first.
2. Keep prompt versions explicit (`v3`, `v4`, etc.).
3. When a prompt changes, update both prompt text and any dependent reference docs.
4. Keep one canonical copy per prompt to avoid duplicated, conflicting instructions.
