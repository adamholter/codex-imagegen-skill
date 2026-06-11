# Generate Better Images With Codex

`codex-imagegen-skill` is a cleaned public extraction of a working `imagegen` skill for Codex.

It gives you a practical decision system for:

- using the built-in `image_gen` tool by default
- knowing when to switch to the fallback CLI
- handling transparent-background requests without guessing
- turning loose image asks into structured prompts
- saving final assets into a real project instead of leaving them in scratch space

![Preview](assets/preview.svg)

## Why This Exists

Most image-generation prompts are either too vague or too tool-specific. This skill sits in the middle:

- it defaults to the fast built-in path
- it keeps CLI fallback available when the user explicitly asks for it
- it treats true transparency as a real workflow decision
- it pushes the agent toward project-ready output paths and validation

The result is less prompt flailing and fewer broken asset handoffs.

## What You Get

- `SKILL.md`: the installable Codex skill
- `scripts/image_gen.py`: fallback CLI for explicit model/API workflows
- `scripts/remove_chroma_key.py`: local helper for built-in transparent-image cleanup
- `references/`: prompt, CLI, and API guidance
- `assets/preview.svg`: a truthful workflow diagram for screenshots and sharing

## Quick Start

Install into your Codex skills directory:

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R codex-imagegen-skill "${CODEX_HOME:-$HOME/.codex}/skills/imagegen"
```

The installed helper paths in this repo assume the public install target:

```bash
${CODEX_HOME:-$HOME/.codex}/skills/imagegen
```

Then use the skill in Codex when you need to:

- generate a new bitmap asset
- edit an existing image
- produce prompt-safe transparent cutouts
- batch up multiple image variants

## Workflow Summary

1. Default to built-in `image_gen`.
2. Decide whether the task is generate vs edit.
3. Decide whether the output is preview-only or project-bound.
4. Use the CLI only when the user explicitly wants CLI/API/model control, or confirms the true-transparency fallback.
5. For transparent requests, generate on a flat chroma-key background first, then remove it locally.
6. Save the final asset into the workspace and report the final path.

## Notes

- `OPENAI_API_KEY` is only required for the fallback CLI path.
- `Pillow` is required for `scripts/remove_chroma_key.py`.
- The built-in-first transparent workflow is one of the main reasons this skill is useful in practice.
- `scripts/image_gen.py` is intentionally treated as stable; the skill tells agents not to patch it ad hoc.

## Verified On 2026-06-11

These local checks passed in the public repo:

```bash
python3 scripts/image_gen.py --help
python3 scripts/remove_chroma_key.py --help
python3 scripts/remove_chroma_key.py \
  --input /tmp/codex-imagegen-smoke/input.png \
  --out /tmp/codex-imagegen-smoke/output.png \
  --auto-key border \
  --soft-matte \
  --despill
```

## Security And Privacy

This public extraction does not include local machine paths tied to Adam's home directory, browser state, OAuth tokens, API keys, cookies, or private project files.

## License

MIT
