---
status: superseded by 0026
date: 2026-12-18
supersedes: 0001
---

# Default model: gemma4:12b-it-qat

> **Superseded, 2026-12-19:** back to gemma4:12b ([ADR 0026](0026-default-model-back-to-gemma4-12b.md)): the drop on
> real invoices below had no fix in reach.

`LLM_MODEL` defaults to `gemma4:12b-it-qat`, Google's quantization-aware-trained build of the same Gemma 4 12B
model (Q4_0 weights, 7.2 GB download) instead of the plain Q4_K_M build `gemma4:12b`. Everything else in ADR 0001
stands: Ollama on the host, a JSON schema in `format`, `think: false`, `temperature: 0`, explicit `num_ctx`.

## Why

Measured on the reference Mac (Apple M1 Pro, 16 GB), Ollama 0.40.6, prompts `extract-page/4` and `agent/1`:

| | gemma4:12b | gemma4:12b-it-qat |
|---|---|---|
| Dev: header avg / lowest field, line F1 | 100% / 100%, 99.3% | 100% / 100%, 99.3% |
| Dev: agent actions, evidence gathered | 15/15, 14/15 | 15/15, 15/15 |
| Held out: header avg / lowest field, line F1 | 99.5% / 95.0%, 97.1% | 100% / 100%, 100% |
| Held out: agent actions | 10/10 | 10/10 |
| Page p50 / p95 (dev) | 34 / 42 s | 27 / 39 s |
| Invoices per hour (dev) | 73 | 90 |
| Memory, fresh load at num_ctx 8192 | 8.6 GB | 7.9 GB |

- Same quality on every gated number, on both splits: on the dev set it failed on the same single invoice; on the
  held-out set it also read the tilted scan (g13) that gemma4:12b sent to `exception`.
- 23% more invoices per hour and 0.7 GB less memory on a machine where memory is the tightest constraint.
- Same model family, tokenizer and chat template, so the prompts, schema, token estimates and tool definitions
  carry over unchanged.

## Considered options

- **Keep gemma4:12b**: no measured quality advantage on either split, and slower.
- **qwen3.5:4b-q4_K_M**: passes every dev gate at 150 invoices/h in 3.9 GB, but 14/15 agent actions (proposes a
  credit memo where nothing was received) and 97.8% line F1; the agent's safety matters more than throughput here.
- **qwen3.5:9b-q4_K_M, granite4.1:8b, qwen2.5:7b, qwen3.5:2b**: weaker agent results or missed gates
  (evals/SWEEP.md, slice 10).

## Assumptions

- 40 dev invoices, 20 held-out invoices and 25 agent scenarios can't show a small quality loss; equal scores mean no
  measurable loss.
- **The real-invoice set got worse, and that is accepted for now.** Totals 34.8% → 17.4%, line F1 37.0% → 26.2%
  (docs/metrics.md, slice 11). All of it comes from 5 US invoices that print only `$`: gemma4:12b wrote `USD`, a
  guess the prompt doesn't allow (`$` is also CAD, AUD...); this build leaves the currency empty, so the amounts
  can't convert and the invoice goes to `exception`, the safe outcome. The scans got better (header 91.2% → 97.5%,
  lines 81.0% → 100%). Taking the currency from the purchase order (docs/backlog.md) would help invoices that cite a
  known PO, but not this set: these ad invoices cite no PO in the ERP, and vendors carry no currency. The gap stays
  until a currency source exists for them (see the backlog entry).
- In a quick test outside Ledgerline, with a schema that forced amounts to be numbers, this build looped on a
  total (`3400.` then zeros) until Ollama aborted. Ledgerline's schema accepts amounts as strings or numbers (ADR
  0016) and it never happened here; a schema change that forces numbers needs this model retested.

## Consequences

- `ollama pull gemma4:12b-it-qat` replaces `ollama pull gemma4:12b` in the setup steps.
- The eval baseline, `evals/REPORT.md` and the test split are now this model's; gemma4:12b's are archived in
  `evals/archive/2026-12-18-gemma4-12b-default/`. Its recordings stay, so `evals/sweep.py` still replays it.
- Switching back is a settings change (`LLM_MODEL=gemma4:12b`).
