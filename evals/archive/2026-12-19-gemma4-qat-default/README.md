# gemma4:12b-it-qat as the default model (2026-12-18 to 2026-12-19)

Kept for the record. These were the default model's eval results during slice 11 (ADR 0025), until slice 12 made
`gemma4:12b` the default again (ADR 0026). Prompts `extract-page/4` and `agent/1`; nothing about the eval changed,
only the model.

Files, as they stood: `REPORT.md`, `results.json` and `baseline.json` (golden set, dev split), `test-split/`
(held-out split), `scans/` (scans set, dev and `test-split/`) and `real/` (25 real invoices). The QAT build's
recordings stay in `evals/recordings/gemma4_12b-it-qat/`, so the sweep still replays it.
