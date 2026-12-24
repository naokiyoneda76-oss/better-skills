# better-colors

Builds and checks color systems by generating palettes, naming semantic
tokens, converting between formats and measuring contrast.

## Contents

- `SKILL.md` — the skill itself
- `palette-generation.md`, `palette-structure.md`, `token-naming.md`,
  `contrast.md`, `color-formats.md`, `color-usage.md` — reference files
- `reporting.md` — severity ladder and report format
- `agents/openai.yaml` — agent interface metadata
- `examples/sample-output.md` — a worked sample: a generated ramp with
  computed OKLCH values and contrast ratios (added for this package; not
  part of the original skill)

## Source and license

This skill is from **jakubkrehel/skills** by **Jakub Krehel**
(https://github.com/jakubkrehel/skills), used under the **MIT License**.
The full license text is in `LICENSE` in this folder
(Copyright (c) 2026 Jakub Krehel).

The copy in this package is the version we installed locally on 2026-11-29
(upstream state as of about 2026-11-19). We have not edited the skill text:
`SKILL.md`, the reference files and `agents/openai.yaml` are included as
installed. Files added by us for this redistribution are this `README.md`,
`LICENSE`, and `examples/`. The upstream repository has been updated since
our snapshot, so the current upstream version may differ from this copy —
that difference comes from upstream changes, not from our edits.
