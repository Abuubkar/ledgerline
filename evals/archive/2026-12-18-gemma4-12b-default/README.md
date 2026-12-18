# gemma4:12b as the default model (until 2026-12-18)

Kept for the record. These were the default model's eval results until slice 11 made `gemma4:12b-it-qat` the
default (ADR 0025). Prompts `extract-page/4` and `agent/1`; nothing about the eval changed, only the model.

Files, as they stood: `REPORT.md`, `results.json` and `baseline.json` (golden set, dev split, slice 6c),
`test-split/` (golden set, held-out split, slice 6d), `scans/` (scans set, dev and `test-split/`) and `real/` (25
real invoices). gemma4:12b's recordings stay in `evals/recordings/gemma4_12b/`, so the sweep still replays it.

Restored as the current results in slice 12 (ADR 0026); this copy stays as the record of 2026-12-18.
