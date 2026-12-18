---
status: accepted
date: 2026-12-19
supersedes: 0025
---

# Default model: back to gemma4:12b

`LLM_MODEL` defaults to `gemma4:12b` again, the plain Q4_K_M build, instead of `gemma4:12b-it-qat` (ADR 0025).
Everything else in ADR 0001 stands: Ollama on the host, a JSON schema in `format`, `think: false`,
`temperature: 0`, explicit `num_ctx`.

## Why

The QAT build won on generated invoices and lost on real ones, and real invoices are what this system is for:

| Set | gemma4:12b | gemma4:12b-it-qat |
|---|---|---|
| Golden dev: header / line F1 / agent | 100% / 99.3% / 15/15 | 100% / 99.3% / 15/15 |
| Golden test (held out): header avg / lowest, line F1 | 99.5% / 95.0%, 97.1% | 100% / 100%, 100% |
| Scans dev (8): header avg, line F1 | 91.2%, 81.0% | 97.5%, 100% |
| **Real (23 invoices): totals right** | **34.8%** | 17.4% |
| **Real: line F1** | **37.0%** (104 of 267) | 26.2% (74 of 267) |
| Page p50, golden test / real | 33 / 80 s | 24 / 47 s |
| Memory | 8.6 GB | 7.9 GB |

On five `$`-only invoices gemma4:12b wrote `USD` and the QAT build left the currency empty, so none of their amounts
converted. ADR 0025 accepted that drop expecting the "currency from the purchase order" fix to close it; it can't
(those invoices cite no PO in the ERP, and vendors carry no currency; docs/backlog.md). With no fix in reach, the
model that gets more real invoices right is the default. The owner's decision, 2026-12-19.

## Considered options

- **Keep gemma4:12b-it-qat** and accept half as many correct totals on real invoices for 23% more throughput.
- **Prompt the QAT build to read `$` as USD**: wrong for CAD, AUD and every other dollar, and a prompt change
  re-records every model.

## Consequences

- Slower again: ~34 s per page, 73 invoices an hour, 8.6 GB.
- gemma4:12b's eval results, kept in `evals/archive/2026-12-18-gemma4-12b-default/`, are the current ones again
  (a replay of its recordings reproduces them); the QAT build's are in `evals/archive/2026-12-19-gemma4-qat-default/`.
- gemma4:12b's correct totals on `$` invoices rest on a guess the prompt doesn't ask for. The vendor-currency fix in
  docs/backlog.md is still the real fix.
