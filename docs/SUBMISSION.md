# SchemeNotice AI — Patram Innovision Track 1 submission

**Track:** Track 1, BharatGen Playground (no-code workflow on Patram 1.5). Dec 18-28, 2026.

## The problem
Every year, central and state departments publish thousands of scheme notices: scholarship renewals, post-matric allowances, housing and pension schemes. The people these notices are written for often cannot parse them. The benefit amount, the eligibility income band, the document list and the last date sit inside dense bureaucratic prose, and the cost of misunderstanding is a missed deadline and a lost entitlement.

## The build (BharatGen Playground, zero code, zero GPU)
A three-block workflow on Patram 1.5:
1. **Document 1 (kind gate).** Reads the uploaded PDF and answers one question: is this a government scheme notice? If not, the workflow stops. Wrong-document inputs (a PWD tender, a recruitment exam notification) never reach extraction.
2. **Fields 1 (extraction).** Twelve fixed fields from the notice: document number, date, e-governance code, reference number and date, income limit (SC/ST and other), monthly allowance range, application deadline, helpline and office phone. Every field is "null unless it is on the page"; nothing is guessed.
3. **Question 1 (explainer).** A plain-language, step-by-step guide for a citizen applying under the scheme: who can apply, what they get, documents to keep ready, how and by when to apply, where to ask for help. It must end with a short list of what the notice leaves vague or says "as per norms", phrased as open questions.

## Evaluation on a 15-document synthetic bench
No labelled public corpus of scheme notices exists, so we built one: 15 synthetic notices (reportlab) mirroring real state circulars, 8 clean across 8 states and departments with varied but internally consistent values, 7 problem cases (blurred scan, missing deadline, missing contacts, PWD tender, exam notification, deadline before notice date, income limit above the statutory 2.5 lakh pattern). Ground truth in a CSV; every run output scored field by field.

**One number: 87% field-level accuracy** (132 of 156 opportunities exact; 85% strict, 87% counting 4 format-only slips).

- Kind gate 14 of 15. The exam notification was rejected and the workflow stopped before extraction; the tender slipped past the gate but extraction still abstained on every scheme-only money field.
- Abstention 7 of 7: where a field was physically absent the workflow returned null every time. Zero hallucinated fields on the whole bench.
- Degraded input held: the blurred low-contrast scan still extracted 10 of 12.
- The systematic weakness is the two phone fields (19 of 20 hard misses): helplines truncate to the toll-free prefix and office phones to the area code.
- Honest gap: the explainer did not flag the two planted contradictions (a deadline earlier than the notice date; an income cap far above the statutory pattern). Cross-check flagging is the next block on the roadmap.

## Why it matters
A fixed, auditable field set plus an abstention rule turns an unread PDF into a form a citizen can act on, and the field table makes the output checkable rather than vibes-based. The same workflow handles any department that publishes in this format; the bench and ground truth are reproducible by anyone with Playground credits.

## What ships
- `playground/My-workflow.json`: the exported workflow.
- `eval/`: 15 labelled test PDFs, ground-truth CSV, per-file results, raw run JSONs.
- `docs/`: this write-up.

## Roadmap
1. Anomaly cross-check block: deadline vs notice date, income vs statutory pattern, flagged in the explainer.
2. Full phone-number extraction prompt fix.
3. Multilingual explainers (Marathi, Kannada, Hindi) on the same pipeline; the extraction layer is language-agnostic.
4. Bigger labelled bench (50+ docs) from public gazette-style PDFs.
