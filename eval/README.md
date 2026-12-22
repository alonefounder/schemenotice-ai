# Evaluation: 15-document synthetic test bench (Dec 22, 2026)

One number: **87% field-level accuracy** (132/156 exact; 87% counting 4 format-only slips) across the 13 scheme-type documents.

## Setup
15 synthetic government-notice PDFs built with reportlab, mirroring the structure of real state scheme circulars (header, e-governance code, reference line, numbered points). 8 clean notices across 8 states/departments with varied but internally consistent values; 7 problem cases: blurred scan, missing deadline, missing contacts, wrong document type (PWD tender), wrong document type (recruitment exam notification), deadline before notice date, income limit above the statutory 2.5 lakh pattern.

Ground truth for all 12 extracted fields per file: `labelled_set/expected_values.csv`.

## Runs
All 15 files were pushed through the exported Playground workflow (`playground/My-workflow.json`: Document 1 kind check -> Fields 1 extraction -> Question 1 explainer) on playground.bharatgen.com in 3 batches (raw outputs: `patram_run1.json`, `patram_run2.json`, `patram_run3.json`). Rate limits on the shared endpoint forced 2 re-batches; spend ~150 credits.

## Results
- **Kind gate: 14/15.** The exam notification was correctly rejected and the workflow stopped (nothing extracted, by design). The PWD tender wrongly passed as a scheme notice, though extraction then abstained on every scheme-only money field.
- **Field extraction (13 scheme-type docs, 156 field opportunities):** 132 exact (85%), 4 format-only slips (code punctuation, leading zero on a phone), 20 hard misses. 19 of the 20 hard misses are the two phone fields: helpline truncates to "1800" and phone to the area code. The remaining miss is one income-limit figure read an order of magnitude high.
- **Abstention: 7/7 correct.** Where a field was physically absent (deadline, both contacts, money fields on the tender), the workflow returned null every time. Zero hallucinated fields across the bench.
- **Degraded input:** the blurred low-contrast scan still extracted 10/12; the blur did not break the pipeline.
- **Known gap:** the explainer never flagged the two planted contradictions (deadline before notice date; income cap far above the statutory pattern). Flagging these is the next fix.

Per-file verdicts: `results_table.csv`.
